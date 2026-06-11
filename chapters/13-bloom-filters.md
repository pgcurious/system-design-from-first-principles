# 13. Bloom Filters — The Mathematics of "Probably"

> **The question.** You hold 100 million keys on disk. Before paying a disk read, you want to ask — in nanoseconds, in a handful of RAM — "is this key even here?" A hash set of the keys would cost gigabytes. You're offered a deal: answer in ~120 MB total, *if* you accept that "yes" sometimes means "actually no" — but "no" always means no. Should you take it, and how does it work?

## Relax the right requirement

An exact set must, information-theoretically, spend memory proportional to its contents — there's no way around storing enough bits to distinguish your 100M keys from the rest of the universe. The trick is noticing most callers don't need exactness symmetrically. For "should I bother reading the disk?", the two errors have wildly different prices:

- **False negative** ("not here" when it is) → you skip the read → *data loss*. Unacceptable.
- **False positive** ("maybe here" when it isn't) → you do one wasted disk read. Mildly annoying.

A structure forbidden to lie in one direction but permitted a tunable lie-rate in the other can be *astonishingly* small. That asymmetry is the entire product.

## The mechanism — three moving parts

Take a bit array of **m** bits (all 0) and **k** independent hash functions, each mapping a key to a position in `[0, m)`.

- **add(x):** set bits `h₁(x), h₂(x), …, h_k(x)` to 1.
- **contains(x):** if *all* of `h₁(x)…h_k(x)` are 1 → "probably yes"; if *any* is 0 → "**definitely no**".

Why no false negatives: adding x set all k of its bits, and bits are never cleared — if one is 0, x was categorically never added. Why false positives: other keys' bits can, by collision, happen to cover all k of x's positions. The filter never stores keys at all — only the shadow they cast on the bit array. (That's also why you can't enumerate members, and why deletion is forbidden: clearing a bit might be erasing the shadow of *other* keys → instant false negatives.)

> **Analogy.** A club bouncer with a strange memory: he remembers a few facial features of everyone who entered, none of the faces. If your features match nothing on his list, you were *definitely* never inside. If they all match, you were *probably* inside — or you're just unlucky enough to resemble three different regulars.

## The math — small enough to do on a napkin

m bits, n inserted keys, k hashes. Each insertion sets k bits at (assume) uniform random positions, so after n keys, the probability a given bit is still 0 is

```
P(bit=0) = (1 − 1/m)^(kn) ≈ e^(−kn/m)
```

A false positive needs all k probed bits to be 1:

```
p ≈ (1 − e^(−kn/m))^k
```

Two design results fall out by optimizing this:

- **Optimal hash count:** `k = (m/n)·ln 2` — at which point ~half the bits are 1 (maximum-entropy, intuitively right: a half-full array is most informative per bit).
- **Bits per key for a target p:** `m/n = −log₂(p)/ln 2 ≈ 1.44·log₂(1/p)`.

Plug in numbers and feel the absurdity: **1% false positives ≈ 9.6 bits ≈ 1.2 bytes per key, with k=7** — *independent of key size*. A 40-byte key, a 4 KB document, a URL — all cost ~10 bits. 100M keys at 1% ≈ **120 MB** (vs gigabytes for exact storage); accept 10% and it's ~60 MB. And p is a *dial*: every extra ~4.8 bits/key buys 10× fewer false alarms. Engineering notes: you don't need k independent hash functions — two 64-bit hashes combined as `h₁ + i·h₂ (mod m)` work fine in practice; and remember p is per-*absent*-query, so a workload that mostly asks about absent keys at 1M qps still generates 10k wasted reads/sec at p=1% — size for your *miss traffic*, not for aesthetics.

## Where the deal is taken

- **LSM engines (Chapter 12):** a filter per SSTable; "definitely not in this file" skips most files per point read. This is *the* canonical deployment.
- **Cache penetration:** attackers (or typos) querying keys that exist nowhere would bypass your cache and hammer the database every time (the cache can't hold a "nothing" it never saw). A filter of all-keys-that-exist answers "definitely not" at the front door for free. (Pairs with Chapter 14's stampede discussion.)
- **Dedup at scale:** "have we crawled this URL / sent this notification / seen this event-id?" — where a rare false positive means skipping one URL, not corrupting data.
- **Routing:** "which of 50 shards *might* hold this?" — broadcast becomes a couple of targeted asks.

When **not** to take it: you need deletes (see below), you need to enumerate members, n is small enough for an exact set, the FP cost is a *correctness* cost rather than a latency cost, or your data is adversarial and your hash isn't keyed (attackers can mine collisions and weaponize your false positives).

**Deletion variants, briefly:** a **counting Bloom filter** replaces bits with small counters (increment on add, decrement on delete) — deletes restored at 4–8× the memory. **Cuckoo filters** store short fingerprints with cuckoo hashing: deletes, often better space at low p, at the cost of a small failure probability on insert when overfull. The pattern repeats: each relaxation you buy back costs bits.

## The bigger idea — buying certainty by the bit

A Bloom filter is your first **probabilistic data structure**, and the family shares one philosophy: *exactness is a luxury good; correctness-with-known-error is a commodity.* Trade a precisely characterized error rate for orders-of-magnitude resource savings — and crucially, the error is **tunable and one-sided**, so you place it where your system can absorb it. Chapter 24 (HyperLogLog) spends the same currency to count a billion uniques in 12 KB; Chapter 8's TinyLFU spent it on admission control. Once you start seeing "what error can I afford here?", a lot of impossible-looking requirements become Tuesday.

## Build it yourself

1. Implement add/contains with `(h₁ + i·h₂) mod m`. Insert 1M random keys, query 1M *absent* keys, and plot measured FP rate vs m/n = 6, 8, 10, 12, 14 bits/key against the formula. They should hug.
2. Fix m/n = 10 and sweep k = 1…12; find the empirical optimum and compare to `(m/n)·ln 2 ≈ 7`.
3. Wire it into your Chapter 12 LSM engine (one filter per SSTable, persisted in the file). Measure point-read disk touches at 20 SSTables, before vs after. This is the payoff chart.
4. Implement a counting filter; verify deletes work and measure the memory multiple. Then overfill your plain filter to 2× design n and watch p rot — filters must be sized for their future, or rebuilt.

---

*We've been making single machines fast and honest. But one write per event still means every like, view, and click is a database row. Next: what to do when the writes themselves must be tamed.* [→ Chapter 14](14-counting-a-million-likes.md)
