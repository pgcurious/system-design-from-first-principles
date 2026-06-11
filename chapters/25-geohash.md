# 25. GeoHash — Indexing the Planet

> **The question.** A ride-hailing app: 300,000 drivers stream their GPS positions; a rider opens the app and asks "which drivers are within 2 km of me?" — answer in 30 ms, thousands of times a second. Your indexes (Chapter 7) sort *one* dimension beautifully. Location is two. Index the surface of the Earth.

## Why one B+ tree can't do it

The naive query:

```sql
SELECT * FROM drivers
 WHERE lat BETWEEN 22.55 AND 22.59
   AND lng BETWEEN 88.33 AND 88.37;
```

An index on `(lat, lng)` is sorted by latitude *first* (Chapter 7's leftmost-prefix rule): the engine range-scans everyone in the latitude band — a stripe around the *entire planet* — then filters by longitude. The Kolkata band includes drivers in Mexico at the same latitude. Two independent range predicates over two dimensions defeat any single sorted order… unless we manufacture a single dimension that *encodes both*.

## Interleave the bits

Encode a point by repeated halving — binary search on the map itself:

- **Longitude** [−180, 180): is the point in the right half? bit 1, else 0. Recurse into that half.
- **Latitude** [−90, 90): same game.

Each extra bit halves the interval — 20 bits of longitude ≈ 360°/2²⁰ ≈ 38 m at the equator. Now **interleave** the two bit-streams — lng bit, lat bit, lng bit, lat bit… — into one integer (the Z-order / Morton code). The crucial property of this single number:

**Two points sharing a long prefix of bits are geographically close** — each shared bit pair confines them to the same recursively-halved cell, and cells shrink exponentially with prefix length. We've flattened 2-D into 1-D *while approximately preserving locality* — which is exactly what a B+ tree needs.

**GeoHash** is this Morton code, base32-encoded (5 bits per character) for humans and prefix-friendly storage:

```
(22.5726° N, 88.3639° E)  →  "tunjs60p4"

precision by prefix length:
  4 chars ≈ 39 km × 19.5 km      6 chars ≈ 1.2 km × 0.61 km
  5 chars ≈ 4.9 km × 4.9 km      7 chars ≈ 153 m × 153 m
```

(Cell shapes alternate squarish/oblong because odd characters carry one extra longitude bit — cosmetic, not conceptual.) The string property that makes engineers grin: **truncation = zoom out.** `tunjs60p4` (a doorstep) starts with `tunjs` (the neighborhood) starts with `tun` (the region). Nested containment as string prefixes — postal addressing, derived from arithmetic.

> **Analogy.** An address already *is* a coarse geohash: Country → State → City → Pin code → Street → House. Each term narrows the previous region; sharing a prefix ("same pin code") implies proximity; dropping terms zooms out. GeoHash makes the hierarchy mathematical: every "term" is one base32 character, every level a precise rectangle.

## Proximity search = prefix search (almost)

Store each driver's geohash in any ordinary ordered index — a B+ tree column (`WHERE gh LIKE 'tunjs6%'` is a range scan, Chapter 7), a sorted set, a trie. "Drivers within 2 km":

1. Compute the rider's geohash at the precision whose cell ≳ the radius (2 km → 6 characters).
2. Range-scan that prefix → candidate drivers.
3. Compute true distance (haversine) on candidates; filter to ≤ 2 km. *Filter-then-verify* — the cheap index over-approximates; exact math runs on survivors (the same pattern as Chapters 13 and 23 — by now you can smell it).

**The edge problem — never skip this.** A rider standing near a cell's western edge has nearby drivers whose geohash shares *no prefix* (they're in the adjacent cell; two points a meter apart can even differ in the *first* bit if they straddle a halving line — the Z-curve's locality is approximate, with seams). The standard fix: query the rider's cell **plus its 8 neighbors** — 9 prefix scans, each trivial. Neighbor computation is bit arithmetic; every geohash library ships it. Forgetting the 8 neighbors is *the* classic geo bug: works in testing (riders mid-cell), loses real matches in production (riders near edges — i.e., constantly).

For curiosity's worth: space-filling-curve choice matters at the margins — the Z-curve has those discontinuous seams, while a Hilbert curve (used by S2-style cell systems) turns instead of jumping, preserving locality better and shrinking the neighbor-set pathology; hexagonal grids (H3-style) make "neighbors" uniform for movement analytics. Same architecture — hierarchical cells, prefix logic — different curve through the plane.

## The live system around the index

Drivers *move* — this index is write-heavy (Chapter 14's instincts apply):

- **Storage:** an in-memory sorted structure beats a disk B+ tree here — the canonical deployment stores members in a sorted set keyed by their Morton code (Redis GEO commands are exactly this: a sorted set whose score is the 52-bit interleaved code; `GEOSEARCH` performs the 9-cell dance internally).
- **Updates:** a driver ping = delete old entry + insert new (one sorted-set update). 300k drivers × ping/4s ≈ 75k updates/s — shardable by *coarse geohash prefix* (Chapter 15: shard key = first 3 characters ⇒ city-region locality; queries hit one shard… and hot cities become hot shards — airport surge meets Chapter 15's celebrity problem; salt or split the hot prefix).
- **Zoom UX** (map clustering): counts per prefix at each zoom level = a **trie** over geohash strings with per-node counters — increment along the path on insert; a zoom level is one trie depth. (Or maintain counters per prefix-length in plain hash maps — same idea, flatter clothes.)
- **Matching** (assign nearest driver): proximity gives *candidates*; assignment wants score = f(distance, rating, vehicle type, heading...) — compute in the service layer on the 9-cell candidate set. Keep the index dumb and the policy in code; policies change weekly, indexes shouldn't.

## Trade-offs that matter

| Decision | Buys | Costs |
|---|---|---|
| GeoHash on ordinary indexes | no special infra; works on any B+ tree / sorted set | 9-cell queries; seam awareness |
| Finer precision (longer prefix) | fewer false candidates to verify | more neighbor scans for big radii; pick precision ≈ radius |
| Shard by coarse prefix | query locality (one shard per search) | geographic hot shards (Ch. 15 tools apply) |
| PostGIS/R-tree instead | exact geometry, polygons, true nearest-k | heavier infra; for points-in-radius, geohash is usually enough |
| Hilbert/S2, H3 | better locality / uniform neighbors | library + ecosystem commitment |

## Build it yourself

1. Implement encode/decode from scratch: interval-halving, bit interleaving, base32. Round-trip random coordinates; verify error matches the precision table. (No libraries — the bit-twiddling *is* the understanding.)
2. Implement neighbor computation, then the full radius search: 9-cell candidates + haversine verify, over 1M random points in a sorted map. Now *delete the neighbor step* and measure recall for riders placed near cell edges — quantify the classic bug (expect dramatic misses).
3. Build the trie-based zoom: insert 1M points with per-node counts; render ASCII heat-grids at depths 3/4/5; pan and zoom by walking the trie.
4. Capstone: the mini dispatch service — drivers ping (update), riders query (9-cell + verify + rank by distance×rating), all on Redis sorted sets; load-test, then shard by 3-char prefix and engineer the airport hot-spot away with a split. Every chapter of Part V, on one map.

---

*The planet is indexed; the book closes. The appendix gathers every "build it yourself" into one graded ladder — pick a rung and go make something measurable.* [→ Appendix](appendix-build-ladder.md)
