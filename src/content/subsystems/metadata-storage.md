---
navLabel: "Metadata Storage"
title: Metadata Storage & Sharding
teaser: Posts, users, and media pointers are small rows — but there are trillions of them and they're read millions of times a second. How do you store them so both a single post lookup and a whole feed hydration stay fast?
category: scaling
order: 2
techChoices: ["Read Replicas", "Post-ID Cache", "Sharding by User ID", "Snowflake IDs", "Denormalized Counts", "Secondary Index"]
---

## Overview

This is the structured-data side of the system: the `posts` row (author,
caption, media pointers, timestamp), the `users` row, and the counters
that hang off them. Individually these are tiny; collectively they're a
dataset no single machine can hold and a query rate no single machine can
serve. The path is the standard one, said deliberately: **one database →
add a cache and read replicas → shard by user ID**, with **time-sortable
IDs** so ordering and shard-routing fall out of the key itself.

## From a Post ID to a Rendered Post

Assume the feed subsystem has produced an ordered list of post IDs (Feed
Generation) and the media bytes are served separately (Media Delivery).
The question this subsystem answers is: **how do you turn tens of post IDs
into full post objects on every feed load, and a single post ID into a
post on every permalink open, when the corpus is far too large for one
node and the read rate is in the millions per second?**

- **One relational database** — every read and write hits a single
  primary. Correct and simple; the ceiling is one machine's write
  throughput, RAM, and disk.
- **Primary + cache + read replicas** — writes go to the primary, reads to
  a post-ID cache backed by replicas. Absorbs read scale and is enough for
  a long time, but every replica still holds the entire dataset, and
  writes still funnel through one primary.
- **Horizontal sharding by user ID** — the corpus is partitioned across N
  independent shards keyed by author (or user) ID, each with its own
  primary and replicas. Now both data size and write throughput scale
  with shard count.

```
post_ids ──▶ multi-get post cache ──▶ (misses) group by shard ──▶ per-shard batch read ──▶ assemble
```

Everything below builds that up and names what sharding by user ID costs.

## API Design

```
GET /posts/{post_id}
  -> 200 { post_id, author: {...}, caption, created_at, media: { variants: {...} },
           like_count, comment_count }
     404

POST /internal/posts:mget
  Body: { post_ids: [ ... up to a few hundred ... ] }
  -> 200 { posts: { "<id>": {...}, ... }, missing: [ ... ] }

GET /users/{user_id}
  -> 200 { user_id, handle, display_name, avatar, follower_count, following_count }
```

The batch `mget` is the primitive feed hydration is built on — one call
per feed page, not one call per post. `post_id` is a **Snowflake-style
64-bit ID**: a millisecond timestamp in the high bits, then a
shard/worker ID, then a per-ms sequence. That single value is globally
unique, roughly time-ordered (so `ORDER BY post_id` ≈ `ORDER BY
created_at`), and carries its own shard hint.

## Database Schema

```sql
-- Sharded by author_id: shard = hash(author_id) % N  (or a range map)
CREATE TABLE posts (
  post_id      BIGINT PRIMARY KEY,     -- Snowflake; time-sortable
  author_id    BIGINT NOT NULL,
  upload_id    UUID   NOT NULL,
  caption      TEXT,
  created_at   TIMESTAMPTZ NOT NULL
);
CREATE INDEX ON posts (author_id, post_id DESC);   -- "recent posts by author" (pull path)

-- Also sharded by user_id
CREATE TABLE users (
  user_id         BIGINT PRIMARY KEY,
  handle          TEXT UNIQUE,
  display_name    TEXT,
  avatar_key      TEXT,
  follower_count  BIGINT NOT NULL DEFAULT 0,   -- denormalized, maintained
  following_count BIGINT NOT NULL DEFAULT 0
);
```

`like_count` and `comment_count` are **not** computed from the likes and
comments tables on read — they're maintained numbers (see Likes, Comments
& Counters) so hydrating a post never triggers a `COUNT(*)`.

## Basic Approach — One Relational Database

### How it works

A single Postgres/MySQL primary holds `posts`, `users`, `follows`,
everything. All reads and writes go to it.

```
App ──▶ single primary ──▶ rows
```

### Tradeoffs

- **Pro**: Joins, transactions, secondary indexes — all free and correct.
  Nothing to route.
- **Con**: Read throughput caps at one machine; feed hydration alone will
  exceed it.
- **Con**: The whole dataset must fit one server's storage and its working
  set one server's RAM.
- **Con**: It's a single point of failure for the entire product.

## Scaled Approach — Cache + Read Replicas

### How it works

Writes still go to one primary, which streams replication to several **read
replicas**. In front sits a **post-ID cache** (and a user-ID cache): feed
hydration and permalink loads do a multi-get against the cache and only
fall through to a replica on a miss, then backfill the cache.

```
read:  post_ids ──▶ cache mget ──▶ (misses) ──▶ read replica ──▶ backfill cache
write: ──▶ primary ──▶ replicate ──▶ replicas
```

### Tradeoffs

- **Pro**: Read capacity scales by adding replicas; the cache carries the
  bulk of traffic because the same recent posts sit in millions of feeds
  simultaneously — hit rates are very high.
- **Pro**: Replication lag is harmless here — a post a second stale in a
  feed is invisible, and permalink loads can pin to the primary if they
  ever need read-your-writes.
- **Con**: Every replica still stores the entire dataset — this scales
  reads, not data size.
- **Con**: All writes still serialize through one primary; post-creation
  and count-update throughput has a ceiling.
- **Con**: Cache-stampede and cold-start behavior after a flush need
  handling (request coalescing, staggered TTLs).

## Advanced Approach — Sharding by User ID with Snowflake IDs

### How it works

The dataset is split across **N shards**, each an independent
primary-plus-replicas cluster. A row's shard is a function of its **owner's
user ID** — `hash(user_id) % N`, or a range map for easier rebalancing.
`posts` shards by `author_id`, `users` by `user_id`.

**ID generation** is decentralized: each ID-generating worker emits
Snowflake IDs from its own timestamp + worker-ID + sequence, so there's no
global allocator to bottleneck on, and IDs remain globally unique and
time-ordered.

**Reads:** a `post_id` lookup extracts the shard from the ID (or
re-derives it from a cached `post_id → author_id` mapping) and hits one
shard. Feed hydration takes the page of IDs, **groups them by shard**, and
issues one batched read per shard in parallel — a bounded scatter-gather
(N shards), not one call per post.

**Writes:** a new post routes to its author's shard. Because a user's
posts all live together, "recent posts by this author" (the pull path in
Feed Generation) is a local index scan on one shard.

```
hydrate:  ids ──▶ group_by(shard) ──▶ parallel per-shard mget ──▶ merge in original order
by-id:    post_id ──▶ shard bits / mapping ──▶ single shard read
```

### Tradeoffs

- **Pro**: Data size and write throughput both scale linearly with shard
  count; a shard failure affects 1/N of users, not everyone.
- **Pro**: Sharding by user ID keeps each user's posts and profile
  co-located, which is exactly the access pattern for profiles and the
  celebrity pull path.
- **Con**: Any query that doesn't align with the shard key — "all posts
  with #sunset", "global trending" — has to scatter to every shard or be
  served from a **separate secondary index** (e.g. a search cluster) fed
  asynchronously.
- **Con**: Cross-user transactions and joins are gone; consistency between
  shards is the application's problem now.
- **Con**: Resharding (going from N to 2N) is a real operational project —
  range maps and consistent hashing reduce the pain but don't remove it.

## Tech Choices

- **Read Replicas** — scale read throughput by replicating the primary;
  replication lag is acceptable for feed and profile reads.
- **Post-ID Cache** — a multi-get cache keyed by post ID that absorbs feed
  hydration; hit rates are high because popular posts are in every feed.
- **Sharding by User ID** — partition posts and users by owner ID so data
  size and write rate scale with shard count and each user's data stays
  co-located.
- **Snowflake IDs** — decentralized 64-bit IDs (timestamp + worker +
  sequence): globally unique, time-sortable, no central allocator.
- **Denormalized Counts** — follower/like/comment counts stored as
  maintained integers so a read never runs `COUNT(*)`.
- **Secondary Index** — an async-fed search/index cluster for queries that
  don't match the shard key (hashtags, trending, discovery).

## How to Vocalize This in an Interview

Walk the ladder explicitly and say why each rung is forced: "one DB is
fine until read rate exceeds one box — add a cache and replicas. That's
still one primary and every replica holds everything — so shard, by user
ID, because that co-locates a user's posts and profile and matches the
profile and celebrity-pull access patterns." Introduce Snowflake IDs as
solving two things at once — uniqueness without a central allocator, and
time-ordering so `ORDER BY id` sorts the feed. Then volunteer the cost:
"sharding by user ID makes hashtag and trending queries not fit the key,
so those go to a separate index fed asynchronously." Naming that trade-off
before the interviewer asks is the tell that you've actually run a sharded
system, not just read about one.
