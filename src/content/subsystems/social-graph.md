---
navLabel: "Social Graph"
title: Social Graph & Follows
teaser: Who do I follow, and who follows me — opposite queries over the same edges, and one of those lists can have 50 million entries. How do you store follows so both stay fast?
category: auxiliary
order: 1
techChoices: ["Dual Adjacency Lists", "Wide-Column Store", "Edge Cache", "Denormalized Counts", "Sharded Counters", "Follow-Request State"]
---

## Overview

The social graph is the set of directed **follow edges** between users.
Two questions dominate its traffic and they pull in opposite directions:
**"who does A follow"** (the following list — read for profile screens and
part of feed reads) and **"who follows B"** (the follower list — read by
feed fan-out on every post). A single row layout can only index one of
those cheaply, so the graph is stored as **two adjacency lists**, both
written on every follow, plus **denormalized counts** so a follower number
is never a row count.

## From a Follow Tap to a Queryable Edge

The question this subsystem answers is: **when A follows B, how is that
edge stored so that fan-out can list B's followers in milliseconds, A's
profile can list who A follows in milliseconds, and B's follower count is
instant — even when B has tens of millions of followers and is gaining
thousands a minute?**

- **One `follows(follower, followee)` table** — a row per edge, with an
  index on each column. Both directions are queryable, follower count is
  `SELECT COUNT(*)`. Fine to a few thousand followers; the count and the
  large-list reads get expensive fast, and the table doesn't shard cleanly
  for both directions at once.
- **Two adjacency lists** — `following[A]` (keyed by follower) and
  `followers[B]` (keyed by followee), both updated in one logical write.
  Each direction is now a single-key lookup. Counts are kept as maintained
  integers.
- **Graph service over a partitioned store, with caching and sharded
  counts** — the two lists live in a wide-column store partitioned by the
  list key so one user's 50M followers span many partitions; a service
  owns both-directions consistency; hot edge-existence checks and counts
  are cached; counts for fast-growing accounts are sharded.

```
follow(A,B) ──▶ append B to following[A] ─┐
             └▶ append A to followers[B] ─┴▶ inc following_count[A], inc follower_count[B] ──▶ emit follow event
```

Everything below builds that out.

## API Design

```
POST   /users/{id}/follow      -> 202 { state: "following" | "requested" }
DELETE /users/{id}/follow      -> 202 { state: "not_following" }

GET /users/{id}/followers?cursor=&limit=50  -> 200 { users: [...], next_cursor }
GET /users/{id}/following?cursor=&limit=50  -> 200 { users: [...], next_cursor }

GET /users/{id}/relationship?with={other_id}
  -> 200 { outbound: "following"|"requested"|"none", inbound: "follows_you"|"none", blocked: false }

# internal, used by feed fan-out
GET /internal/followers/{id}/page?cursor=&limit=1000
```

`follow` returns `202` because the write touches multiple keys
asynchronously reconciled; the caller gets the resulting *state*
immediately from the service's own view. The `relationship` endpoint backs
the follow button and is one of the hottest reads in the product — it must
be a cache hit essentially always.

## Database Schema

```sql
-- Wide-column / KV. Partition key = the list owner; clustering = the other end.
--   following : PK (follower_id) , CK (followee_id)   -> ordered, paginable
--   followers : PK (followee_id) , CK (follower_id)
--   value: { created_at, state }   state ∈ {active, pending}

CREATE TABLE follow_following (
  follower_id  BIGINT, followee_id BIGINT,
  state        TEXT, created_at TIMESTAMPTZ,
  PRIMARY KEY ((follower_id), followee_id)
);
CREATE TABLE follow_followers (
  followee_id  BIGINT, follower_id BIGINT,
  state        TEXT, created_at TIMESTAMPTZ,
  PRIMARY KEY ((followee_id), follower_id)
);

-- counts live on the users row (Metadata Storage), maintained not computed:
--   users.follower_count, users.following_count
```

Both tables describe the **same edges**; the write path is responsible for
keeping them in step. A crash between the two writes is repaired by an
idempotent reconciliation job that re-derives one list from the other.

## Basic Approach — A Single Edge Table

### How it works

```sql
CREATE TABLE follows (
  follower_id BIGINT, followee_id BIGINT,
  created_at  TIMESTAMPTZ,
  PRIMARY KEY (follower_id, followee_id)
);
CREATE INDEX ON follows (followee_id);   -- for "who follows B"
```

Follow = one insert. "Who does A follow" = scan by PK prefix. "Who follows
B" = scan the secondary index. Follower count = `SELECT COUNT(*) WHERE
followee_id = B`.

### Tradeoffs

- **Pro**: One table, obviously correct, trivial to write.
- **Pro**: Both directions are *possible* to query out of the box.
- **Con**: `COUNT(*)` for a follower number is O(followers) on a read
  that happens on every profile view and every hydrated post.
- **Con**: The secondary index on `followee_id` is a global hotspot for
  accounts with huge follower counts, and it doesn't co-locate with the
  primary key for sharding.
- **Con**: Sharding this table makes one direction a cross-shard scatter
  no matter which key you pick.

## Scaled Approach — Dual Adjacency Lists with Maintained Counts

### How it works

Every follow does one logical write with four effects: append to
`following[A]`, append to `followers[B]`, `follower_count[B] += 1`,
`following_count[A] += 1`. Each list is keyed by its owner, so both
"who follows B" and "who does A follow" are single-partition, paginable
range reads. Feed fan-out pages through `followers[B]`; profile screens
page through `following[A]` and read the counts directly off the user row.

```
follow(A,B):  put following[A → B]{active} ; put followers[B → A]{active}
              incr counts ; publish "A followed B"
list B's followers:  range-scan followers[B]
```

### Tradeoffs

- **Pro**: Both hot directions are O(1) to locate and O(page) to read; the
  follower count is a single field read.
- **Pro**: `followers[B]` is exactly the input feed fan-out needs, in a
  form it can page through at speed.
- **Pro**: Partitioning by list owner shards cleanly — a huge follower
  list is spread across many partitions, not one giant row.
- **Con**: The edge is stored twice, so writes do double the work and a
  mid-write crash leaves the two lists briefly inconsistent (reconciled
  asynchronously).
- **Con**: Counts maintained by increment can drift under failures and
  need periodic re-derivation against the lists.

## Advanced Approach — Graph Service, Edge Cache, and Sharded Counters

### How it works

A **graph service** fronts the store and owns the multi-key write as one
unit — retrying partial writes, emitting exactly one `follow`/`unfollow`
event, and being the single place consistency rules (blocking, privacy)
are enforced.

**Edge cache.** `relationship(A, B)` and follower/following counts are
served from an in-memory cache. The follow button's state check is one of
the highest-QPS reads in the app; it must almost never touch the store.

**Sharded counters.** For an account gaining thousands of followers per
minute (a viral moment, a celebrity signup), a single `follower_count`
field is a write-contention hotspot. The count is split into *K* shard
counters; each follow increments a random shard, and reads sum the shards.
The number is approximate and slightly delayed — completely fine for a
displayed follower count.

**Follow-request state.** Private accounts add a `pending` state: a follow
creates a request, and acceptance is the transition that actually
materializes the edge into both lists and bumps the counts.

```
relationship(A,B):  edge-cache hit ~always  (store on miss)
follow @ high rate:  incr follower_shard[B][rand(K)] ; read = Σ shards
private target:      put request{pending} → on accept → materialize edges + counts
```

### Tradeoffs

- **Pro**: The write hotspot on mega-follower accounts is removed; the
  button-state read is a guaranteed cache hit; one service is the single
  enforcement point for privacy and blocking.
- **Pro**: Request state reuses the same lists with a status flag rather
  than a parallel system.
- **Con**: Sharded counters give up exactness and add read-time fan-in
  over K keys.
- **Con**: A service tier plus a cache tier plus async events is
  materially more to run and more failure modes to reason about
  (cache/store skew, event replay).

## Tech Choices

- **Dual Adjacency Lists** — store each edge as both `following[owner]` and
  `followers[owner]` so both directions are single-key reads.
- **Wide-Column Store** — partition each list by its owner so a
  50M-entry follower list spans many partitions instead of one hot row.
- **Edge Cache** — in-memory `relationship` and count lookups to keep the
  follow button and profile headers off the store.
- **Denormalized Counts** — follower/following totals as maintained
  integers on the user row, periodically re-derived to correct drift.
- **Sharded Counters** — split a fast-growing follower count across K keys
  to remove write contention, summed (approximately) on read.
- **Follow-Request State** — a `pending` status on the same edge tables to
  model private-account approval without a separate system.

## How to Vocalize This in an Interview

Lead with the asymmetry: "'who I follow' and 'who follows me' are opposite
queries over the same edges, and a follower list can be 50 million long —
so I store two adjacency lists keyed by owner and write both on every
follow." Explain that `followers[B]` is precisely what feed fan-out
consumes, which ties this subsystem to the feed one. Say counts are
maintained, never `COUNT(*)`, and then raise the hotspot yourself: "for an
account gaining thousands of followers a minute, even one counter row is
contention, so the count is sharded across K keys and approximate." If
private accounts come up, note it's a `pending` state on the same tables,
not a new mechanism. That chain — asymmetry → dual lists → maintained
counts → sharded counters — is the whole answer.
