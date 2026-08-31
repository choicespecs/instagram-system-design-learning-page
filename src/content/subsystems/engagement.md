---
navLabel: "Likes & Comments"
title: Likes, Comments & Counters
teaser: A like is one tiny write — but a viral post takes millions of them an hour, all hitting the same row. How do you keep counts fast and roughly right without one hot post melting the database?
category: auxiliary
order: 2
techChoices: ["Idempotent Like Row", "Async Counter Update", "Sharded Counters", "In-Memory Aggregation", "Cursor-Paginated Comments", "Approximate Counts"]
---

## Overview

Likes and comments are the highest-write-rate feature in the product, and
their traffic is wildly skewed: most posts get a handful, a few get
millions in an afternoon. Two distinct problems fall out. The **like row**
must be exactly correct and idempotent — a user has either liked a post or
not, and a double-tap or a retried request must not count twice. The
**displayed count** does not need to be exact — "1.2M" being a few seconds
or a few hundred stale is invisible — but it must be *cheap to read* and
*safe under a write storm*. The design splits those: an idempotent row for
truth, a maintained (and, for hot posts, sharded) counter for the number.

## From a Tap to a Number on the Screen

Assume posts exist with IDs and are hydrated with their counts on every
feed render (Metadata Storage). The question this subsystem answers is:
**how does a like get recorded exactly once per user, and how does the
like count stay a fast read on a post getting millions of likes an
hour — without that post's counter becoming a database hotspot that
affects unrelated posts?**

- **Row per like, `COUNT(*)` on read** — `likes(post_id, user_id)` as the
  primary key makes the *like* idempotent for free, but reading the count
  means aggregating over every like row, on every one of the millions of
  views of a popular post.
- **Row per like + a single maintained counter** — the like still inserts
  a row; a `post_counts.like_count` field is incremented alongside it and
  read directly. O(1) reads, but every like on a hot post is a write to
  the *same row*, and that row-lock contention serializes them.
- **Row per like + sharded / aggregated counters** — the count for a post
  is split across K counter keys (or buffered in memory per node and
  flushed periodically); each like touches one shard, reads sum the
  shards. Contention disappears; the number goes slightly approximate and
  slightly delayed.

```
like ──▶ upsert likes(post_id,user_id)  (idempotent truth)
      └▶ increment like_count  (1 row → K shards / in-memory batch as heat rises)
read ──▶ like_count = single field  |  Σ shard counters  (from cache)
```

Everything below builds from the naive count to the sharded one, plus how
comments differ.

## API Design

```
PUT    /posts/{post_id}/likes/me     -> 200 { liked: true,  like_count: <approx> }   # idempotent
DELETE /posts/{post_id}/likes/me     -> 200 { liked: false, like_count: <approx> }

GET /posts/{post_id}/likes?cursor=&limit=30
  -> 200 { users: [ ... ], next_cursor }        # "liked by" list, paginated

POST /posts/{post_id}/comments
  Body: { text, client_token }                  # client_token dedupes retries
  -> 201 { comment_id, created_at }

GET /posts/{post_id}/comments?cursor=&limit=20
  -> 200 { comments: [ { comment_id, author, text, created_at, like_count } ], next_cursor }
```

`PUT .../likes/me` (not `POST`) makes the operation naturally idempotent —
applying it twice is the same as once. The returned `like_count` is
explicitly documented as approximate. Comments take a `client_token` so a
retried create doesn't produce a duplicate comment.

## Database Schema

```sql
-- Truth. Idempotent by primary key. Sharded by post_id.
CREATE TABLE likes (
  post_id   BIGINT NOT NULL,
  user_id   BIGINT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (post_id, user_id)
);

-- The number. One logical counter per post, physically K rows for hot posts.
CREATE TABLE post_like_counters (
  post_id   BIGINT NOT NULL,
  shard     SMALLINT NOT NULL,          -- 0 for cold posts; 0..K-1 once promoted
  count     BIGINT NOT NULL DEFAULT 0,
  PRIMARY KEY (post_id, shard)
);

-- Comments: rows keyed by post, read newest-first with a cursor. Sharded by post_id.
CREATE TABLE comments (
  post_id    BIGINT NOT NULL,
  comment_id BIGINT NOT NULL,           -- Snowflake; time-sortable
  author_id  BIGINT NOT NULL,
  text       TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (post_id, comment_id)
);
```

`likes` and `comments` shard by `post_id`, so all engagement with one post
is co-located — which is also why a single hot post concentrates load on
one shard and needs the counter split.

## Basic Approach — Count the Rows

### How it works

A like is `INSERT ... ON CONFLICT DO NOTHING` into `likes`. The count is
`SELECT COUNT(*) FROM likes WHERE post_id = ?`, run whenever a post is
rendered.

```
like  ──▶ INSERT (post_id, user_id) ON CONFLICT DO NOTHING
count ──▶ SELECT COUNT(*) WHERE post_id = ?
```

### Tradeoffs

- **Pro**: The like is idempotent with zero extra work — the PK does it.
- **Pro**: No denormalization to keep in sync; the count is always exactly
  right.
- **Con**: The count is O(likes) to compute, on the hottest read in the
  system — a million-like post counts a million rows per view.
- **Con**: Feed hydration renders dozens of posts at once; that's dozens
  of `COUNT(*)`s per feed page.

## Scaled Approach — Idempotent Row Plus an Async Maintained Counter

### How it works

The like still upserts the `likes` row. Separately — and derived from the
row actually being newly created, not from the request — a counter is
updated: publish a `liked`/`unliked` event, and a consumer applies
`+1`/`-1` to `post_like_counters` (single shard `0` at this stage). Reads
take the counter field, served through the post-metadata cache, so a
render never touches `likes`.

```
PUT likes/me ──▶ upsert row ──▶ (row was new?) ──▶ emit "liked" ──▶ consumer: count += 1
render ──▶ like_count from post-count cache
```

Because the increment is keyed off row creation, a retried `PUT` that
finds the row already present emits nothing — no double count.

### Tradeoffs

- **Pro**: Reads are O(1) and cacheable; the `COUNT(*)` is gone from the
  hot path.
- **Pro**: Deriving the delta from row creation (not the request) keeps
  the counter correct under retries and duplicate deliveries.
- **Con**: On a viral post, every like still updates the *same counter
  row* — lock contention serializes thousands of writes per second onto
  one key.
- **Con**: The counter can now drift from the true row count under
  failures, so a periodic reconciliation against `likes` is needed.

## Advanced Approach — Sharded Counters and In-Memory Aggregation

### How it works

Two mechanisms, applied to posts once they cross a heat threshold:

**Sharded counters.** A hot post's counter is promoted from one row to
**K rows** (`shard 0..K-1`). Each like increments a randomly chosen shard;
the displayed count is `SELECT SUM(count) FROM post_like_counters WHERE
post_id = ?`, cached with a short TTL. K independent keys mean K-way less
contention.

**In-memory aggregation.** Each application node keeps a local running
delta per hot post and flushes it — say once a second — as a single
`+= N` instead of N separate increments. A post taking 50K likes/sec
across 100 nodes becomes ~100 counter writes/sec, not 50K.

**Comments** don't need counters-as-numbers beyond a `comment_count`
maintained the same way; the comment *list* is the interesting part. It's
a cursor-paginated read over `comments` keyed by `post_id`, newest-first
by `comment_id` (Snowflake, so time-ordered). Deep threads and replies are
a tree keyed by parent comment ID, paginated the same way. No fan-out —
comments are pulled when someone opens the post.

```
hot post:  like ──▶ node-local delta += 1 ── (flush 1s) ──▶ counter[post][rand K] += N
           read ──▶ Σ shards  (cached ~1s)
comments:  POST ──▶ append row (client_token dedupes)      # comment_count maintained async
           GET  ──▶ ZREV-style range over comments[post] by comment_id, cursor-paged
```

### Tradeoffs

- **Pro**: A single post can absorb an essentially unbounded like rate
  with no hot key — contention is divided by K and again by the
  aggregation flush interval.
- **Pro**: The approximation is invisible at the scale where it matters
  (nobody checks whether it's 1,203,417 vs 1,203,390) and exactness is
  still recoverable from `likes`.
- **Con**: Real added complexity: a heat-detection/promotion path, K-way
  read fan-in, per-node buffers that lose a few unflushed increments if a
  node dies, and a reconciliation job.
- **Con**: `SUM` over shards plus short-TTL caching means the number can
  briefly go backwards on an unlike if shards are read mid-flush — needs
  clamping so it never visibly decreases wrongly.

## Tech Choices

- **Idempotent Like Row** — `PRIMARY KEY (post_id, user_id)` so a
  double-tap or retried request is a no-op, and "liked by" is a real
  query.
- **Async Counter Update** — the displayed count is maintained off a
  `liked`/`unliked` event derived from row creation, not computed with
  `COUNT(*)`.
- **Sharded Counters** — split a hot post's count across K keys to divide
  write contention; reads sum the shards.
- **In-Memory Aggregation** — per-node batched deltas flushed periodically,
  collapsing N increments into one write.
- **Cursor-Paginated Comments** — comment lists read newest-first over
  `comments` keyed by post, using time-sortable IDs as the cursor.
- **Approximate Counts** — displayed like/comment totals are explicitly
  eventually-consistent and clamped monotonic, with `likes` as the
  exact fallback.

## How to Vocalize This in an Interview

Split the problem out loud: "there are two things here — the like itself,
which must be exactly once per user, and the count, which just has to be
fast and roughly right." Make the like idempotent with a
`(post_id, user_id)` primary key and an idempotent `PUT`. Then attack the
count: `COUNT(*)` is O(likes) on the hottest read, so maintain it off an
event instead — and derive the increment from the row being newly
created so retries don't double-count. Finally raise the viral case
yourself: "one counter row is a hotspot at millions of likes an hour, so
for hot posts I shard the counter across K keys and aggregate increments
in memory per node before flushing — the number goes approximate, which
for a like count is completely fine, and `likes` is still the exact
source of truth." Note comments are a paginated list, not a fan-out. That
separation — exact row, approximate number — is the whole insight.
