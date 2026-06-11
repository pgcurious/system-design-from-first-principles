# 22. The Inverted Index — How Search Engines Find Needles

> **The question.** Ten million product descriptions. A user types `wireless noise cancelling headphones` and expects the best twenty results in 50 milliseconds. `LIKE '%wireless%'` scans every row (Chapter 7's B+ tree can't help — indexes accelerate *prefixes and ranges of whole values*, and these words live mid-text). Build the data structure that makes text searchable — and the math that decides what "best" means.

## Invert the direction of the question

A table maps **document → its words**. The query asks the opposite: **word → its documents**. So build the opposite map — the **inverted index**, the same inversion a book's back-index performs on its pages:

```
"wireless"   → [doc 3, doc 17, doc 102, …]      ← a "posting list", SORTED by doc id
"noise"      → [doc 17, doc 56, doc 102, …]
"cancelling" → [doc 17, doc 102, doc 988, …]
```

Construction is a pipeline — **tokenize** (split on word boundaries; non-trivial for CJK languages and for `"state-of-the-art"`), **normalize** (lowercase; strip punctuation; **stem** so `cancelling/cancelled/cancel` share one posting list — buying recall at a small cost in precision: `university ≠ universe`, choose your stemmer's aggression), optionally drop **stop words** (`the`, `of` — posting lists so long they carry almost no signal) — then append each surviving `(term → doc_id, position)` pair. Store positions if you want phrase queries (`"noise cancelling"` adjacent, in order) and proximity scoring.

Queries become **set algebra on sorted lists**:

- `wireless AND noise` → intersect two sorted lists: walk both with two fingers, O(len₁+len₂); or, when one list is tiny and the other huge, *gallop* — binary-search the big list for each small-list entry. Intersect rarest-term-first so the candidate set collapses immediately.
- `OR` → merge; `NOT` → subtract; phrases → intersect, then verify positions are consecutive.

Sorted posting lists are the load-bearing decision: intersections become linear merges (Chapter 12's k-way merge, again), and delta-encoding (store gaps between doc ids, not ids) compresses the index by multiples — which matters because the index for big corpora must mostly live in RAM to hit 50 ms.

## Ranking — deriving "best" from surprise

Boolean matching returns 40,000 products containing all four words. Ordering them needs a score. Derive it from two intuitions:

**TF — repetition signals aboutness.** A doc mentioning `headphones` six times is more *about* headphones than one mentioning it once. But not linearly — the 6th mention adds less than the 2nd (and an attacker stuffing a word 500 times shouldn't own the results), so damp it: `tf = 1 + log(count)`, or the saturating `count/(count + k)`.

**IDF — rarity signals information.** In the query `the wireless headphones`, matching `the` tells you nothing (every doc has it); matching `wireless` tells you a lot. Information theory makes this precise: the information content of an event is `−log(probability)`. A term appearing in `df` of `N` docs has match-probability ≈ `df/N`, so its informativeness is

```
idf(term) = log(N / df)
```

`the` → log(10M/10M) = **0**: the math *discovers* stop words rather than needing a hand-list. `cancelling` (in 50k docs) → log(200) ≈ 5.3: rare terms dominate the score, exactly as intuition wants. Score = Σ over query terms of `tf × idf` — and you have invented TF-IDF from first principles.

Production engines refine this into **BM25** — same skeleton, two patches: tunable TF saturation (a cap on how much repetition can ever earn), and **length normalization** (a 50-word title mentioning `headphones` twice is denser evidence than a 5,000-word manual doing the same; divide TF's contribution by relative doc length). Beyond BM25 lies the modern layered stack: retrieve a few hundred candidates cheaply with BM25, then re-rank the top with heavier signals (popularity, freshness, click feedback, ML models — and Chapter 23 touches the embedding world). The inverted index's job is *recall at speed*; final ordering is a second, smaller problem.

> **Analogy.** A detective triangulating a suspect's location from witnesses. "He was in India" (term: `the`) narrows nothing. "He was near a cricket stadium" narrows usefully. "He was at a shop selling hand-pulled noodles in Kolkata" — *rare* evidence — nearly pins it. Each clue's worth is the logarithm of how much it shrinks the world; the best suspect is where the rare clues intersect (and a witness repeating the same clue six times adds conviction, not six times the information).

## Updates — you've seen this movie

Posting lists are densely packed and shared; inserting one document means appending to hundreds of term lists *in the middle of* compressed structures. So search engines don't update in place — they buffer documents in RAM, flush periodically as an immutable **segment** (a self-contained mini-index), search all segments and merge results at query time, and **merge segments** in the background; deletes are per-doc tombstone bitmaps applied at query time until a merge physically drops them.

Read that sentence again: memtable, flush, immutable runs, background compaction, tombstones — it is Chapter 12's LSM tree, rediscovered independently by the search world (Lucene's segment architecture, beneath Elasticsearch and friends). Same constraint (random in-place writes are poison), same shape. The corollary is **near-real-time** visibility: a document is searchable after the next segment flush (sub-second to seconds), not after its commit — search engines are *eventually consistent indexes over your system of record*, fed by CDC or an outbox (Chapters 19–20), never the system of record itself.

## Trade-offs that matter

| Decision | Buys | Costs |
|---|---|---|
| Stemming / aggressive normalization | recall | precision (`universe` ~ `university`) |
| Positions stored | phrases, proximity boost | index size ×2–3 |
| Stop-word removal | smaller/faster index | can't search "to be or not to be" (keep them; IDF already nullifies their weight) |
| Segment architecture | fast ingest, immutability wins | NRT lag; background merge I/O (Ch. 12's bill) |
| BM25 over raw TF-IDF | robustness on long/spammy docs | two parameters to tune (defaults are fine) |

## Build it yourself

1. Build the pipeline over a few thousand documents of any corpus you like: tokenizer → normalizer → in-memory inverted index with sorted posting lists. Implement AND/OR/phrase queries with two-finger merges.
2. Implement TF-IDF scoring, then BM25. Create a handful of test queries with judged relevant docs; measure precision@10 for boolean-order vs TF-IDF vs BM25. Watch the math earn its keep.
3. Add segments: flush every 1,000 docs, query across segments, background-merge, tombstone deletes. Measure ingest rate vs a rebuild-the-index-per-doc baseline. (You have now re-derived the architecture of every production search engine.)
4. Delta-encode + varint-compress posting lists; measure index size and intersection speed before/after. Compression that *speeds up* queries (better cache fit) is the kind of result worth internalizing.

---

*Exact-word search is built. But users type* `hedphones`*, search for* `mobile` *meaning* `phone`*, and spell names by sound. Next: making search forgive.* [→ Chapter 23](23-forgiving-search.md)
