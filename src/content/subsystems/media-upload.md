---
navLabel: "Media Upload"
title: Media Upload & Processing
teaser: How does a photo or video get from a phone to durable storage and become servable at every screen size — without the app tier ever touching the bytes, and without a half-processed post ever appearing in a feed?
category: data-flow
order: 1
techChoices: ["Pre-signed URLs", "Object Storage", "Processing Queue", "Transcode Workers", "Derivative Ladder", "Resumable Uploads"]
---

## Overview

The one idea underneath this subsystem: **a post is not a row with a photo
in it — it's an upload of bytes, an async pipeline, and then a metadata
row, in that order.** A user picks a photo; the bytes go straight to
object storage over a pre-signed URL; a background pipeline transcodes and
resizes them into every derivative the product will ever serve; and only
once all of those exist does a post row get committed and become visible.
Keeping those three stages ordered and separate is what makes the upload
fast, keeps the stateless app tier off the bandwidth path, and guarantees
a post is never seen half-processed.

## From Raw Bytes to a Visible Post

The question this subsystem exists to answer is: **when a client has
hundreds of megabytes of video to upload, how do those bytes get stored
durably and turned into every resolution and format the feed and the CDN
will need — without tying up an app server, and without the post appearing
anywhere until it's fully ready?**

- **Multipart POST through the app server** — the client uploads the whole
  file to an application endpoint, which holds it in memory or on local
  disk and writes it. Trivial, but the app tier is now on the bandwidth
  path for every byte, large uploads block workers and time out, and the
  bytes live on one box.
- **Direct-to-storage with a pre-signed URL, synchronous processing** —
  the client PUTs bytes straight to object storage, but the request that
  finalizes the upload also does the transcoding inline before returning.
  Bytes are off the app tier, but the user now waits seconds-to-minutes
  for a video to encode before the call succeeds.
- **Direct-to-storage plus an async processing pipeline** — the client
  PUTs to object storage, a job is enqueued, workers generate derivatives
  in the background, and the post row is committed only when they finish.
  The upload call returns as soon as the bytes are durable; visibility
  follows when processing completes.

```
Pre-signed URL ──▶ Client PUTs bytes to object storage ──▶ Enqueue job ──▶ Workers transcode/resize ──▶ Commit post row ──▶ Fan-out
```

Everything below is about how that pipeline is built so it's fast,
retryable, and never leaks a partial post.

## API Design

```
POST /media/uploads
  Body: { media_type: "image" | "video", byte_size, sha256, content_type }
  -> 200 { upload_id, put_url, put_headers, expires_in }

PUT  {put_url}                        (client → object storage, not the API)
  Body: <raw bytes>
  -> 200 (ETag)

POST /media/uploads/{upload_id}/complete
  Body: { etag }
  -> 202 { upload_id, status: "processing" }

POST /posts
  Body: { upload_id, caption, location? }
  -> 202 { post_id, status: "processing" }     # visible once status: "ready"
     409 { reason: "media_not_ready" }          # derivatives not all present yet

GET  /media/uploads/{upload_id}
  -> 200 { status: "processing" | "ready" | "failed", derivatives: [...] }
```

The `put_url` points at object storage directly — the API issues it and
never sees the payload. `sha256` and `byte_size` let the pre-signed URL be
scoped to exactly one object of one size, so a leaked URL can't be reused
to upload arbitrary content. `POST /posts` returns `202`, not `200`: the
post exists but is not yet visible, and the client polls (or gets a push)
until `status: "ready"`.

## Database Schema

```sql
CREATE TABLE media_uploads (
  upload_id     UUID PRIMARY KEY,
  user_id       BIGINT NOT NULL,
  media_type    TEXT NOT NULL,               -- 'image' | 'video'
  original_key  TEXT NOT NULL,               -- object storage key of the raw upload
  byte_size     BIGINT NOT NULL,
  sha256        BYTEA NOT NULL,
  status        TEXT NOT NULL,               -- 'awaiting_bytes'|'processing'|'ready'|'failed'
  created_at    TIMESTAMPTZ NOT NULL
);

CREATE TABLE media_derivatives (
  upload_id     UUID NOT NULL REFERENCES media_uploads,
  variant       TEXT NOT NULL,               -- 'thumb'|'small'|'medium'|'full'|'video_720p'|...
  object_key    TEXT NOT NULL,
  width         INT, height INT, byte_size BIGINT,
  PRIMARY KEY (upload_id, variant)
);

CREATE TABLE posts (
  post_id       BIGINT PRIMARY KEY,          -- time-sortable (Snowflake) ID
  author_id     BIGINT NOT NULL,
  upload_id     UUID NOT NULL REFERENCES media_uploads,
  caption       TEXT,
  created_at    TIMESTAMPTZ NOT NULL
);
```

The `posts` row is written **last**, in the same step that flips
`media_uploads.status` to `ready`. Nothing reads a post whose row doesn't
exist, so the ordering itself — not a lock or a flag check on the read
path — is what prevents a partial post from being served.

## Basic Approach — Multipart Upload Through the App Server

### How it works

The client sends the whole file as a `multipart/form-data` POST to an
application endpoint. The server buffers it, writes it to local disk or a
BLOB column, creates the post row, and returns.

```
Client ──▶ POST file to app server ──▶ write to local disk + DB ──▶ 200
```

### Tradeoffs

- **Pro**: One endpoint, no extra infrastructure, easy to reason about.
- **Con**: The app tier is on the bandwidth path for every uploaded byte —
  a few large concurrent uploads saturate a worker's network and memory
  and block unrelated requests.
- **Con**: A 200MB video upload over a flaky mobile connection either
  completes or restarts from zero — no resumability.
- **Con**: Bytes live on whichever box handled the request; no redundancy,
  no separation between "raw upload" and "servable derivatives."

## Scaled Approach — Direct-to-Storage Upload with an Async Pipeline

### How it works

The client asks the upload service for a **pre-signed URL** — a
short-lived, single-use URL scoped to one object key, size, and checksum —
and PUTs the bytes straight to object storage. The app tier only handles
the small "give me a URL" and "I'm done" control-plane calls. On
completion, a job lands on a **processing queue**. **Transcode/resize
workers** pull jobs, read the original from object storage, generate the
required **derivative ladder** (a thumbnail, a few display sizes, and for
video one or more encoded renditions), and write each back to storage as
its own key. When every required variant exists, the worker commits the
`posts` row and marks the upload `ready`, which is the signal for feed
fan-out to begin.

```
GET pre-signed URL ──▶ PUT bytes to object storage ──▶ /complete ──▶ queue
   ──▶ worker: read original, emit thumb/small/medium/full (+ video renditions)
   ──▶ all variants present? ──▶ commit posts row + status=ready ──▶ fan-out
```

### Tradeoffs

- **Pro**: The stateless app tier never touches media bytes, so it scales
  on request count alone and large uploads can't starve it.
- **Pro**: The upload call returns as soon as bytes are durable; the
  slow work (encoding) happens off the request path and is fully
  retryable from the queue.
- **Pro**: The "commit the row last" ordering makes partial posts
  structurally impossible rather than something the read path has to guard
  against.
- **Con**: More moving parts — a queue, a worker fleet, a derivative
  catalog — and a new user-visible state (`processing`) the client has to
  handle instead of a single synchronous success.
- **Con**: Processing lag is now a thing that can grow: a backlog in the
  queue means posts take longer to go live, which needs its own
  monitoring.

## Advanced Approach — Resumable Uploads, a Parallel Ladder, and CDN Pre-warm

### How it works

Three refinements once upload volume and media size are both large:

**Resumable, chunked uploads.** The client splits the file into chunks
tied to an upload session and uploads them independently; object storage
assembles them. A dropped connection resumes from the last acknowledged
chunk instead of restarting a large video from zero.

**A parallel derivative ladder.** Instead of one worker doing every
variant in sequence, the pipeline probes the media once, picks an encoding
profile, and fans the variants out as independent tasks that run in
parallel — the post goes `ready` as soon as the slowest required variant
lands, not after a serial chain.

**CDN pre-warm.** The most-requested derivatives (feed-size image, video
poster + first segments) are pushed to edge caches *before* the post is
made visible, so the first followers to load it hit a warm edge instead of
a cold origin — this matters most for high-follower accounts where "goes
live" means a traffic spike in the same second.

```
Chunked PUTs ──▶ storage assembles ──▶ probe + profile
   ──▶ [thumb ‖ small ‖ medium ‖ full ‖ video_720p ‖ video_1080p]  (parallel)
   ──▶ pre-warm hot variants to edges ──▶ commit posts row ──▶ fan-out
```

### Tradeoffs

- **Pro**: Large uploads survive flaky networks; a parallel ladder cuts
  time-to-visible; pre-warm removes the cold-origin spike when a big
  account posts.
- **Pro**: Because everything keys off "all required variants exist,"
  adding a new variant later (a new format, a new size) is a pipeline
  change, not a schema migration on the read path.
- **Con**: Chunked upload state, a task graph per job, and a pre-warm step
  are real added complexity — justified at Instagram's scale, overkill for
  a small product.
- **Con**: Pre-warming everything wastes edge capacity; it has to be
  limited to the variants and accounts where the spike is real.

## Tech Choices

- **Pre-signed URLs** — let the client upload straight to object storage
  with a URL scoped to one object, size, and checksum, keeping the app
  tier off the byte path without exposing storage credentials.
- **Object Storage** — durable, effectively infinite blob store for the
  original and every derivative; immutable objects mean an edit is a new
  key and cached copies never need invalidation.
- **Processing Queue** — decouples the fast upload from slow encoding,
  absorbs bursts, and makes every job retryable.
- **Transcode / Resize Workers** — a horizontally scaled fleet that turns
  one original into the full derivative ladder.
- **Derivative Ladder** — the fixed set of sizes and formats the feed and
  CDN serve, generated once so the read path never resizes on demand.
- **Resumable Uploads** — chunked upload sessions so a dropped connection
  resumes rather than restarts.

## How to Vocalize This in an Interview

Open with the ordering: "an upload is three stages — bytes to object
storage, async pipeline to make them servable at every size, then the post
row — and the row is committed last, so a half-processed post can't
appear." Then justify direct-to-storage: "the app tier should never be on
the bandwidth path for media; a pre-signed URL lets the client PUT
straight to storage and keeps the stateless tier scaling on request count
alone." Name the async pipeline and the new `processing` state it
introduces, and close with the failure story unprompted: "a worker crash
just re-runs the job from the queue — the original is already durable —
and nothing downstream ever saw the post because the row wasn't written
yet." That progression is what shows you understand why the stages are
separate, not just that S3 exists.
