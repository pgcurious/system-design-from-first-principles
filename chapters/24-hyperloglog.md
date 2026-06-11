# 24. Counting Unique Visitors in 12 Kilobytes — HyperLogLog

> **The question.** "How many *distinct* users did each of our 10 million pages get this month?" Distinct is the cruel word: a `HashSet<UserId>` per page means storing every id — gigabytes for popular pages, terabytes across the site. Your dashboard budget is ~12 KB per counter and one pass over the stream. Exact answers are provably impossible in that budget. Get within 1% of the truth anyway.

## Where the information hides

Counting *events* in O(1) memory is trivial (one integer). Counting *distinct* values requires remembering what you've seen — unless you can find a statistic that (a) ignores duplicates by construction and (b) reveals how many distinct values produced it.

Hash every id to uniform random bits (a good hash makes duplicates hash identically — duplicates therefore change *nothing*, requirement (a) free of charge). Now look at one statistic of the hashed stream: **the longest run of leading zeros seen in any hash**.

- Half of all hashes start with `1` (zero leading zeros).
- A hash starting `01…` happens 1/4 of the time; `001…` 1/8; `0…0 (r zeros)` with probability 2^−(r+1).

Seeing a hash with r leading zeros is a 1-in-2^r event — so if the *maximum* run you've witnessed is r, you've plausibly seen on the order of **2^r distinct values**. One tiny register (the max) summarizes cardinality, because rare bit-patterns are *evidence of many independent draws*. That's the Flajolet–Martin observation, and it's the whole engine.

> **Analogy.** Estimate a festival crowd without counting: ask people their birthdays. If somebody in the crowd was born on Feb 29 (a ~1/1461 event), the crowd is plausibly a thousand-plus. The rarer the rarest thing you've verified, the larger the crowd that produced it — *and meeting the same person twice doesn't change anyone's birthday* (duplicate-immunity, by construction).

## From clever to reliable: bucketing

One max-register has terrible variance — a single freakishly zero-rich hash ("one lottery winner") inflates the estimate by orders of magnitude, and the estimate only moves in powers of two. The statistician's standard cure: **many independent experiments, averaged**.

Split the hash itself: use the first **b** bits to pick one of **m = 2^b** buckets, and count leading zeros only in the *remaining* bits. Each bucket ends up tracking the max-zeros statistic of its own ~n/m-sized slice of the distinct values — m independent experiments from one pass, no extra hashing.

Averaging the buckets needs care: a plain arithmetic mean of exponents is wrecked by the same outlier problem (one bucket's lottery winner dominates). HyperLogLog's refinement is the **harmonic mean** — which is dominated by *small* values and thus shrugs at upward outliers — plus a bias-correction constant derived from the analysis:

```
estimate ≈ α_m · m² / Σ_j 2^(−R_j)        (R_j = bucket j's max-leading-zeros)
```

with small-range and large-range corrections at the extremes (when many buckets are still empty, a linear-counting estimate is more accurate; engines switch automatically). The accuracy result worth memorizing:

```
standard error ≈ 1.04 / √m
```

m = 16,384 buckets → ~0.81% typical error. Each bucket stores only a max-leading-zeros count (a number ≤ ~64, fits in 6 bits): 16,384 × 6 bits ≈ **12 KB** — the number in this chapter's title, counting *billions* of distinct values within ~1%. The cost structure is the miracle: memory is **fixed** regardless of n; only the error percentage, set by m, is your choice. (1.04/√m has diminishing returns — 4× memory halves the error; choose m from your dashboard's honesty requirements.)

## The operational superpower: merge

Your traffic lands on 40 servers. Each keeps its own HLL per page. The month-end union:

```
merged.bucket[j] = max(serverA.bucket[j], serverB.bucket[j], …)
```

Taking per-bucket **max** is *exactly* the state you'd have reached processing the combined stream — not an approximation of the union, the *identical sketch*. (Max is commutative, associative, idempotent — merge in any order, any grouping, any number of times.) This single property makes HLL native to distributed systems: shard freely (Chapter 15), aggregate hierarchically (server → region → global), re-merge after retries without double-counting — the duplicate-immunity extends across machines. Set *intersection*, by contrast, has no such operator (inclusion–exclusion over sketches compounds error fast) — unions are HLL's home turf; intersections are where you reach for other sketches or exact methods.

Day-to-day, you rarely implement it: it ships inside Redis (`PFADD`/`PFCOUNT`/`PFMERGE` — 12 KB per key, merge across keys), warehouse `APPROX_COUNT_DISTINCT`, and every serious analytics engine. Your job is *recognizing the trade*: any time someone says "distinct count" and "dashboard" in one sentence, the exact answer costs a terabyte-scale `GROUP BY` and the 1%-wrong answer costs 12 KB. (Same family, different statistics: Chapter 13's Bloom filter answers *membership*; Count-Min Sketch answers *per-item frequency*; HLL answers *cardinality*. One philosophy — hash, keep a tiny summary, accept characterized error — three different questions.)

## Trade-offs that matter

| | Exact (set / GROUP BY) | HyperLogLog |
|---|---|---|
| Memory | O(distinct values) | fixed (≈12 KB at 0.8%) |
| Error | 0 | ~1.04/√m, well-characterized |
| Streaming, one pass | needs the full set resident | native |
| Distributed union | shuffle/merge sets — expensive | per-bucket max — free |
| Deletions / intersections | easy / easy | no / poorly |
| Billing-grade answers | yes | **no — never bill on a sketch** |

## Build it yourself

1. Implement single-register Flajolet–Martin. Feed it exactly 1M distinct values 100 times (fresh hash seed each run); plot the 100 estimates. The spread — often 4× off — *is* the motivation for everything that follows.
2. Add bucketing: m = 1,024 with harmonic-mean combination. Re-run the experiment; verify the error distribution tightens to ≈ 1.04/√1024 ≈ 3.3%. Then m = 16,384 → ~0.8%. Watching √m discipline the chaos is the best statistics lesson a systems engineer gets.
3. Prove duplicate-immunity and mergeability: (a) stream with 90% duplicates → estimate tracks *distinct* count; (b) split a stream across 8 "servers", merge sketches, compare against one global sketch — assert bit-identical buckets.
4. Race it for real: `SELECT COUNT(DISTINCT user_id)` on a 100M-row synthetic table vs Redis `PFCOUNT` fed the same stream. Record memory, latency, and error. Present all three numbers together — that triple is the entire argument.

---

*One chapter left: indexing latitude and longitude so that "what's near me?" becomes a string prefix — the trick under every map app.* [→ Chapter 25](25-geohash.md)
