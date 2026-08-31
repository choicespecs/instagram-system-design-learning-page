---
navLabel: "Media Delivery"
title: Media Delivery & CDN
teaser: Uploads are thousands per second; media reads are millions per second. How do you serve that much image and video traffic without the origin — or the bill — falling over?
category: scaling
order: 1
techChoices: ["CDN Edge Caching", "Regional Shield", "Request Coalescing", "Immutable Object Keys", "Responsive Derivatives", "Adaptive Bitrate"]
---

## Overview

Media delivery is the read side of the byte path, and it's where the
system's scale actually lives: for every upload, the resulting media is
viewed hundreds or thousands of times. Serving that from object storage
directly would make origin bandwidth the binding constraint on the whole
product. The answer is a **CDN**: a global mesh of edge caches that
absorbs virtually all of that traffic close to users, backed by a
**regional shield** tier so that even cache misses collapse into a
trickle of origin fetches. Because media objects are **immutable**, this
caching has no invalidation problem — the hard part of caching simply
isn't present here.

## From an Object Key to a Pixel on a Screen

Assume the processing pipeline has already produced a ladder of
derivatives, each at its own object-storage key (Media Upload). The
question this subsystem answers is: **how does each of those derivatives
get to every viewer who scrolls past the post — potentially millions of
them, worldwide, within the same hour — without every view becoming an
origin request?**

- **Serve from the origin** — the client requests the object-storage URL
  directly. Simple, but every view is an origin GET: bandwidth, latency
  (one faraway region for everyone), and cost all scale linearly with
  popularity, and popularity is unbounded.
- **Single CDN cache in front of the origin** — an edge caches objects on
  first request. Cuts origin load and latency dramatically, but a cold
  object requested simultaneously from 500 edges is still 500 origin
  fetches, and a global flash crowd can still stampede the origin.
- **Multi-tier CDN with a regional shield and request coalescing** —
  edges front a regional mid-tier cache; concurrent misses for the same
  object at each tier are merged into one upstream request. The origin
  sees at most a handful of fetches per object per region, ever.

```
Client ──▶ nearest edge (hit → done) ──▶ regional shield (hit → done) ──▶ object storage origin
             ▲ ~99%+ of requests           ▲ most of the rest            ▲ a trickle
```

Everything below is how that hierarchy is built and tuned.

## API Design

```
GET https://cdn.example.com/m/{upload_id}/{variant}.{ext}
  Headers (request):  Accept: image/avif,image/webp;  DPR: 3;  Viewport-Width: 1170
  Headers (response): Cache-Control: public, max-age=31536000, immutable
                      ETag: "…";  Vary: Accept, DPR
  -> 200 <bytes>  |  304 Not Modified

# Video (HLS/DASH)
GET https://cdn.example.com/v/{upload_id}/master.m3u8       # rendition manifest
GET https://cdn.example.com/v/{upload_id}/{rendition}/seg-{n}.ts
```

Two things make this cacheable to the maximum: the URL contains the
**variant**, so every distinct rendition is its own cache key, and the
path is **content-addressed** by `upload_id` (never mutated), so
`Cache-Control: immutable` with a one-year TTL is safe. A post edit
produces a new `upload_id` and thus new URLs — the old ones just age out.

## Database / Cache Topology

```
Edge PoP cache        LRU/LFU, tens of TB per PoP, ~ms from the user
  └─ Regional shield  larger, one per region, shared by all that region's edges
       └─ Origin      object storage — durable, authoritative, rarely hit

Key:   m/{upload_id}/{variant}      (immutable; no invalidation path needed)
Fill:  edge miss → shield → origin, with single-flight coalescing at each hop
```

There's no invalidation table and no purge queue on the hot path, because
nothing is ever overwritten. The only purge that exists is for
**takedowns** (policy/legal removal), which is rare and can afford to be
slow and global.

## Basic Approach — Serve Directly from the Origin

### How it works

Media URLs point straight at object storage (or a thin proxy in front of
it). Every client fetch is an origin read.

```
Client ──▶ GET object-storage URL ──▶ bytes
```

### Tradeoffs

- **Pro**: Nothing to operate beyond the store itself; always consistent
  with what was uploaded.
- **Con**: Origin egress bandwidth is now the ceiling on how popular
  content can get — a single viral post can saturate it.
- **Con**: One physical location serves the world; users far from it get
  hundreds of milliseconds of latency per image, and a feed is many
  images.
- **Con**: Egress pricing on a hyperscaler makes this the most expensive
  possible way to serve bytes.

## Scaled Approach — A CDN in Front of the Origin

### How it works

Media is served from `cdn.example.com`. On a request, the nearest **edge
PoP** checks its cache; a hit is served locally with no backend contact. A
miss is filled from the origin once, cached at the edge with a long
`immutable` TTL, and served. Subsequent requests for that object anywhere
near that PoP are hits.

```
Client ──▶ edge PoP ──(miss)──▶ origin ──▶ fill edge cache ──▶ serve
Client ──▶ edge PoP ──(hit)───▶ serve            # the common case
```

### Tradeoffs

- **Pro**: The origin now sees only cache misses — typically a few percent
  of traffic — so its bandwidth stops being the product's scaling limit.
- **Pro**: Users are served from a nearby PoP; feed images load in tens of
  milliseconds instead of hundreds.
- **Pro**: Immutable keys mean the TTL can be a year and there's no
  invalidation logic to get wrong.
- **Con**: A brand-new object in a global flash crowd is still a
  cold-cache miss at every PoP at once — potentially hundreds of
  simultaneous origin fetches for the same bytes.
- **Con**: Cache footprint is finite; long-tail objects get evicted and
  re-fetched, so the effective hit rate depends on the popularity
  distribution.

## Advanced Approach — Shield Tier, Coalescing, and Responsive Delivery

### How it works

**Regional shield.** Every edge in a region fills through a shared
regional mid-tier cache instead of going straight to origin. The first
viewer in a region warms the shield; every other edge in that region then
fills from the shield, not the origin. Origin fetches per object drop from
"once per PoP" to "once per region."

**Request coalescing (single-flight).** When many requests for the same
not-yet-cached object arrive at a tier within the same short window, only
one upstream fetch is issued; the rest wait and are served from its
result. A million simultaneous first-views become one origin read.

**Responsive derivatives.** The client sends `DPR` and `Viewport-Width`
(and an `Accept` listing AVIF/WebP support); the CDN maps that to the
smallest sufficient variant from the ladder, keyed independently via
`Vary`. Nobody downloads a 1080p image to render it 320px wide.

**Adaptive bitrate for video.** Video is delivered as a manifest of
renditions plus short segments. The player starts low, measures
throughput, and steps up or down the ladder; every segment is a normal
immutable cache object, so ABR needs no special CDN support.

```
500 edges, 1 region, cold object:
  without shield: up to 500 origin fetches
  with shield + coalescing: 1 origin fetch → shield → 500 edge fills
```

### Tradeoffs

- **Pro**: Origin load is now near-constant regardless of how viral a post
  goes — the shield plus coalescing caps amplification at a tiny number
  per region.
- **Pro**: Responsive variants and ABR cut bytes-on-the-wire and speed up
  perceived load, especially on mobile.
- **Con**: More cache tiers means more places for a config or TTL mistake
  to hide, and a shield outage degrades a whole region to origin-direct.
- **Con**: `Vary`-based variant selection multiplies cache keys per
  object; get the normalization wrong and hit rate quietly drops.

## Tech Choices

- **CDN Edge Caching** — geographically distributed caches that serve the
  overwhelming majority of media reads with no backend contact.
- **Regional Shield** — a mid-tier cache between edges and origin so
  cache-fill traffic collapses from once-per-PoP to once-per-region.
- **Request Coalescing** — merge concurrent misses for the same object
  into a single upstream fetch, defeating cold-object stampedes.
- **Immutable Object Keys** — content-addressed URLs that are never
  overwritten, making year-long TTLs safe and eliminating invalidation.
- **Responsive Derivatives** — serve the smallest variant that fits the
  device via `DPR` / `Viewport-Width` / `Accept`, keyed with `Vary`.
- **Adaptive Bitrate** — segmented video renditions the player switches
  between as bandwidth changes; each segment caches like any other object.

## How to Vocalize This in an Interview

Start from the ratio: "reads are hundreds of times writes, and each read
is bytes, so origin bandwidth is the real scaling constraint — which is
why media goes through a CDN, not a design detail I'd add later." Explain
the tiering: edges serve ~99%, a regional shield plus request coalescing
means even a global flash crowd is a few origin fetches per region, not
hundreds of thousands. Call out that media objects are immutable, so this
is caching without the invalidation problem — an edit is a new key.
Finish with the client-side wins: responsive variants so mobile doesn't
download desktop-size images, and ABR for video as just more immutable
segments. That progression — origin-direct, single CDN, shielded
multi-tier — is the one to walk.
