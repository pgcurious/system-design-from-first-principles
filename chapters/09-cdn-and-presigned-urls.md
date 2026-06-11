# 9. The Edge — CDNs and Pre-Signed URLs

> **The question.** Your image-heavy site runs in one Mumbai region. Users in São Paulo wait 2+ seconds for images that Mumbai users get in 90 ms. Separately, users upload 200 MB videos, and every byte currently flows *through* your API servers, saturating them. Solve both ends — serving and accepting bytes — without trusting anyone you shouldn't.

## Part 1 — Serving: you cannot out-engineer the speed of light

Mumbai → São Paulo is ~14,000 km. Light in fiber: ~200,000 km/s. One round trip ≥ ~140 ms *by physics*, realistically 250–300 ms with routing — and a page with images makes many round trips (Chapter 1). The only fix is to **move the bytes closer**: copies of your content in hundreds of cities, so the round trip is 10 km, not 14,000. That fleet of edge caches is a **CDN**.

Mechanics, derived from "cache near the user":

- **Routing to the nearest edge** — `img.yoursite.com` CNAMEs to the CDN, which uses geo-DNS and/or **anycast** (same IP announced from every PoP; BGP delivers each user to the closest — Chapter 1's trick at commercial scale).
- **Origin pull** — the edge is a read-through cache: hit → serve locally; miss → fetch from your origin, store with a TTL, serve. You don't push content out; the first viewer in each city pulls it. (Chapter 8's cache logic, geographically distributed.)
- **Tiered origins / request coalescing** — 300 edges each missing simultaneously would stampede your origin (the thundering herd, Chapter 14), so edges funnel misses through regional "shield" PoPs, and a PoP collapses concurrent identical misses into one origin fetch.

### The two hard sub-problems

**Cache keys.** The edge caches by URL (plus chosen headers/query params). Decide deliberately: `?w=300&fmt=webp` *should* be part of the key (different bytes); a tracking param `?utm_source=…` should *not*, or every campaign click is a cache miss. Modern CDNs also transform at the edge (resize/re-encode from one cached master) — compute moving to the data, the recurring theme.

**Invalidation.** You re-upload `logo.png`; 300 cities hold the old bytes for the rest of their TTL. Purge APIs exist but propagate in seconds-to-minutes and are rate-limited — too slow to be your correctness mechanism. The professional answer: **never change a published URL's content**. Publish `logo.a3f9c2.png` (content hash in the name — content-addressed, Chapter 10's idea), set TTL to a year, and "update" by deploying HTML that references the new name. Immutable content + versioned names converts the hardest cache problem (invalidation) into the easiest (naming). Short TTLs are then reserved for the few genuinely mutable paths — even a 5-second TTL on a "popular searches" JSON collapses thousands of QPS to origin into 0.2.

> **Analogy.** One central reservoir can't water a city; neighborhood water tanks can — refilled from the mains (origin pull), each tank serving its own street. And when the water *formula* changes, you don't drain every tank; you start filling a new tank and repaint the signs (versioned URLs).

## Part 2 — Private content at the edge: capability URLs

CDNs cache *public* bytes happily. But `invoice-8841.pdf` must reach exactly one customer. Session auth lives at your app servers; the edge has no idea who's logged in. The pattern that bridges this: **signed URLs** — make the URL itself carry tamper-proof, expiring permission.

```
https://cdn.yoursite.com/invoices/8841.pdf?expires=1718102400&sig=HMAC(secret, path + expires)
```

Your app authenticates the user, then mints this URL. The edge — which shares the secret — recomputes the HMAC and checks the clock: valid signature + not expired → serve; anything altered (path, expiry) → signature breaks → 403. No call back to your origin per request; cryptography replaced the round trip. This is a **capability**: possession of the (unforgeable) link *is* the permission, for a bounded time.

## Part 3 — Accepting bytes: the pre-signed upload

Uploads invert the flow but suffer the same disease: a 200 MB video crossing your API server occupies a worker, its memory, and its bandwidth for minutes — your *control plane* is doing *data plane* work. Object stores (S3 and friends) fix it with the same capability idea:

1. Client: `POST /videos` (a tiny JSON request) → your API.
2. API authorizes, picks a key (`videos/u123/v9.mp4`), and uses its cloud credentials to mint a **pre-signed PUT URL** — the storage service's URL with an HMAC-signed policy (this key, this method, this content-type, expires in 10 min) baked into query params.
3. Client PUTs the 200 MB **directly to object storage**, which verifies the signature exactly as the CDN did.
4. Client confirms (or you consume the bucket's event notification) → mark the video ready, kick off processing.

Your servers handled a few hundred bytes of JSON; the elephant walked straight to the system built for elephants. For multi-GB files, the same idea per-part: **multipart upload** — split into parts, each part its own signed PUT (parallelizable, individually retryable — a failed byte 1.9 GB in costs one part, not the file), then a "complete" call stitches them.

The security fine print that separates juniors from seniors: sign a *narrow* policy. Exact key (never a client-chosen path — or someone uploads `keys/../../app.js`), bounded content-length, short expiry, content-type pinned. And treat what lands as **untrusted input**: validate/scan/transcode before anything serves it — possession of an upload permit is not endorsement of the bytes.

## Trade-offs that matter

| Decision | Buys | Costs |
|---|---|---|
| Long TTL + versioned URLs | near-100% hit ratio, instant "invalidation" | discipline in build pipeline |
| Short TTL on mutable JSON | bounded staleness, origin survives spikes | stale-by-up-to-TTL reads |
| Signed URLs | per-object auth at edge speed, no origin round trip | secret rotation, clock skew handling, links are bearer tokens (leakable until expiry) |
| Direct-to-storage upload | API fleet does control-plane only | more moving parts: events/confirm step, orphaned-object cleanup |
| Multi-CDN (weighted DNS) | survives a CDN's bad day | config × 2, cache hit ratio halves during shifts |

## Build it yourself

1. Put a free-tier CDN in front of a tiny static site. Measure TTFB from two continents (online RUM tools work) before/after. Then purge a file and *time* how long the purge takes to truly propagate — versus deploying a renamed file.
2. Implement URL signing yourself: a 30-line "edge" (nginx + a tiny auth service, or a script) that validates `expires` + HMAC before serving from disk. Try to forge a URL; fail; understand exactly which byte breaks.
3. Implement pre-signed uploads against S3 or MinIO (self-hosted): mint the URL server-side, upload client-side, receive the bucket notification. Then do a 5 GB file multipart with deliberate failure of part 3 and resume.
4. Stretch: build a toy CDN — two "edge" caches in front of one origin, request coalescing on miss, `Cache-Control` honored, and a weighted 80/20 split between two origins to mimic failover drills.

---

*Everything so far optimized reading. Time to flip the workload: systems whose job is to swallow writes — starting from the physics of a spinning disk.* [→ Chapter 10](10-bitcask-append-only.md)
