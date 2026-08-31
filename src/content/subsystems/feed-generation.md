---
navLabel: "Feed Generation"
title: Feed Generation — Fan-out on Write vs. Read
teaser: Do you build each user's home feed when they open the app, or the moment someone they follow posts? The push/pull decision the entire system is shaped around — and why Instagram needs both.
category: data-flow
order: 2
techChoices: ["Fan-out on Write", "Fan-out on Read", "Per-User Feed Cache (Redis)", "Hybrid Threshold", "Post-ID Hydration", "Feed Ranking"]
---

## Overview

The home feed is a newest-first list of recent posts from every account a
user follows. The core decision — the one that shapes storage, caching,
and the write path — is **when** that list gets assembled. **Fan-out on
read** builds it at feed-load time by querying everyone you follow.
**Fan-out on write** builds it incrementally by pushing each new post into
its followers' precomputed feeds the moment it's published. Reads
outnumber writes by hundreds to one, so the default is to pay on
write — but a single account with 50 million followers breaks that, so
Instagram runs a **hybrid**: push for normal accounts, pull for
celebrities, merged at read time.

## From a New Post to Every Follower's Feed

Assume posts are already stored with time-sortable IDs (Media Upload,
Metadata Storage) and the follow graph is queryable in both directions
(Social Graph). The question this subsystem answers is: **how does a newly
published post end up in the home feed of each of its author's followers,
newest-first, fast enough that opening the app shows content
immediately — when some authors have a handful of followers and some have
tens of millions?**

- **Fan-out on read (pull)** — at feed-load, look up everyone the user
  follows, query each one's recent posts, merge and sort. No write-time
  work, but a read is now a large scatter-gather that gets slower as
  follow counts and post volume grow, and it repeats on every single feed
  open.
- **Fan-out on write (push)** — when a post is published, look up the
  author's followers and append the post ID to each follower's stored
  feed list. Reads become a single range query on one list. But
  publishing a post now costs one write per follower — fine for hundreds,
  ruinous for tens of millions.
- **Hybrid** — push for the vast majority of accounts; for accounts above
  a follower-count threshold, skip fan-out entirely and pull their recent
  posts in at read time, merging them with the pushed feed.

```
Push:  New post ──▶ read followers ──▶ append post_id to each follower's feed list
Read:  range-read user's feed list ──▶ merge in recent posts from followed celebrities ──▶ hydrate IDs ──▶ return
```

Everything below builds from pull, to push, to why the hybrid is the
actual answer.

## API Design

```
GET /feed?cursor={opaque}&limit=20
  -> 200 {
       items: [ { post_id, author_id, created_at } , ... ],   # ordered, newest-first
       next_cursor: "..."
     }

GET /feed/hydrate?post_ids=1,2,3,...
  -> 200 { posts: [ { post_id, author, caption, media: {...}, like_count, comment_count } ] }

# internal, called by the publish pipeline
POST /internal/fanout
  Body: { post_id, author_id, created_at }
  -> 202
```

The feed read is deliberately two calls (or two stages of one): get the
ordered **list of IDs**, then **hydrate** them into renderable posts. The
list is per-user and cheap to store; the post bodies are shared across
millions of feeds and cached once by post ID. The cursor is opaque so the
implementation can change (offset, timestamp, score) without a client
change.

## Database Schema

```sql
-- Precomputed per-user feed (Redis): a capped, sorted list of post IDs.
--   ZADD feed:{user_id}  {created_at_ms}  {post_id}
--   ZREVRANGEBYSCORE feed:{user_id} {cursor} -inf LIMIT 0 20
--   ZREMRANGEBYRANK feed:{user_id} 0 -501     # keep newest ~500

-- Source of truth for the pull path: recent posts per author.
CREATE TABLE posts_by_author (
  author_id   BIGINT NOT NULL,
  post_id     BIGINT NOT NULL,        -- time-sortable
  created_at  TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (author_id, post_id)
);

-- Which accounts are "pull" (too big to fan out).
CREATE TABLE fanout_policy (
  author_id      BIGINT PRIMARY KEY,
  mode           TEXT NOT NULL,       -- 'push' | 'pull'
  follower_count BIGINT NOT NULL
);
```

The feed cache is intentionally **capped** — a few hundred entries per
user. Nobody scrolls a thousand posts back; older history is reconstructed
from `posts_by_author` on the rare deep scroll. Capping is what keeps
total feed-cache memory proportional to (users × a constant), not to post
volume.

## Basic Approach — Fan-out on Read

### How it works

On every feed load: read the user's following list, query recent posts
from each followed author, merge, sort by time, return the top N.

```
GET /feed ──▶ following = graph[user] ──▶ SELECT ... WHERE author IN (following) ORDER BY created_at DESC LIMIT 20
```

### Tradeoffs

- **Pro**: Zero write-time work — publishing a post is just one insert,
  regardless of follower count. No celebrity problem at all on the write
  side.
- **Pro**: Always current — the feed reflects exactly what's been posted,
  with no fan-out lag.
- **Con**: Every feed open is a scatter-gather across hundreds or
  thousands of authors, merged and sorted at request time — expensive, and
  paid on the most frequent operation in the system.
- **Con**: The `IN (…thousands of IDs…)` query is hostile to sharding —
  the authors are spread across every shard, so one feed read fans out to
  all of them.

## Scaled Approach — Fan-out on Write to a Per-User Feed Cache

### How it works

When a post is committed, a **fan-out worker** reads the author's follower
list and does `ZADD feed:{follower_id} {ts} {post_id}` for every follower,
trimming each list back to its cap. A feed read becomes a single
`ZREVRANGE` on the user's own list, followed by hydration of the returned
IDs against a post cache.

```
Post committed ──▶ fanout worker ──▶ for each follower: ZADD feed:{follower} ──▶ trim to cap
GET /feed ──▶ ZREVRANGE feed:{user} ──▶ hydrate post_ids ──▶ return
```

### Tradeoffs

- **Pro**: Reads are O(1) list slices — no joins, no cross-shard scatter,
  trivially cacheable. The expensive work moved to the rarer operation.
- **Pro**: The feed list is tiny (IDs + scores), so per-user cost is a
  small constant and the whole working set fits in memory.
- **Con**: Write amplification equals follower count. A user with 30M
  followers generates 30M cache writes per post — a latency spike and a
  thundering write against Redis.
- **Con**: Fan-out lag — a post isn't in every follower's feed instantly;
  under load the tail of a large fan-out can be seconds behind.
- **Con**: Wasted work for inactive followers — you push into the feeds of
  users who won't open the app for a week.

## Advanced Approach — Hybrid Push/Pull with a Follower-Count Threshold

### How it works

Each account has a **fan-out mode**. Below a follower-count threshold
(say, tens of thousands), it's `push` — exactly the scaled approach. At or
above it, it's `pull` — the publish pipeline does **no** fan-out; the
post only goes into `posts_by_author`.

A feed read then has two sources:

1. `ZREVRANGE feed:{user}` — the pushed feed from all the normal accounts
   the user follows.
2. For each `pull` account the user follows (a short list — you don't
   follow thousands of celebrities), read its recent posts from
   `posts_by_author`.

Merge the two by timestamp, apply the cursor, hydrate, return. The result
is identical to what pure fan-out would have produced, but the 30M-write
spike never happens — a celebrity's post is instead pulled once per
reader who actually opens the app.

```
publish: mode == push  ? fan-out to followers' feed caches
                        : write only to posts_by_author
read:    pushed_feed = ZREVRANGE feed:{user}
         pulled = ⋃ recent posts_by_author[c] for c in celebs_followed(user)
         return merge_by_time(pushed_feed, pulled) [cursor:limit]
```

On top of the merged, time-ordered candidate set, an optional **ranking**
pass can reorder by predicted relevance (engagement likelihood, recency,
affinity) instead of strict recency — a separate scoring system that
consumes this subsystem's output rather than replacing it.

### Tradeoffs

- **Pro**: Bounded write amplification — no single post ever fans out to
  more than the threshold — while reads stay a small list slice plus a
  short, bounded celebrity merge.
- **Pro**: The threshold is a tuning knob, not a redesign: move it to
  trade write cost against read-merge cost as the follower distribution
  shifts.
- **Con**: Two code paths on both publish and read, plus mode transitions
  to handle when an account crosses the threshold (backfill or let it
  converge naturally).
- **Con**: The pull side still grows with how many celebrities a user
  follows; a user following thousands of large accounts is a (rare) heavy
  read.

## Tech Choices

- **Fan-out on Write** — the default: pay list-append cost per follower at
  publish time so the frequent feed read is a single range query.
- **Fan-out on Read** — the fallback for high-follower accounts and deep
  history: query `posts_by_author` at read time instead of pre-pushing.
- **Per-User Feed Cache (Redis)** — a capped sorted set of post IDs per
  user; the precomputed feed that makes reads O(1).
- **Hybrid Threshold** — a follower-count cutoff that assigns each account
  push or pull, bounding worst-case write amplification.
- **Post-ID Hydration** — separating the per-user ordered ID list from the
  shared, cached post bodies so popular posts are stored once.
- **Feed Ranking** — an optional relevance-scoring pass over the merged
  candidate set, layered on top of chronological merge.

## How to Vocalize This in an Interview

Frame it as one decision: "when do I assemble the feed — on read or on
write?" Give both profiles crisply: pull is cheap writes / expensive
repeated reads, push is cheap reads / write amplification equal to
follower count. Say the read/write ratio makes push the default, then
immediately raise the celebrity case yourself: "fan-out on write falls
over at 30 million followers, so those accounts are pull-only and merged
in at read time — a hybrid with a follower-count threshold." Mention that
a feed read is really "get ordered IDs, then hydrate," so popular post
bodies are cached once across millions of feeds. Landing on "hybrid,
threshold-tuned" rather than picking one side is the answer that shows
you've thought past the textbook version.
