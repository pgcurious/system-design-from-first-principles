# 23. Forgiving Search — Typos, Sounds, and Synonyms

> **The question.** Your contacts search gets the query `pradeep`. The stored contact is `Pradip`. Exact match fails; Chapter 22's inverted index — built on exact (stemmed) tokens — fails too. Users also type `hedphones`, `mobille`, and a dozen spellings of the same Bengali surname. Build search that forgives — and know precisely what each layer of forgiveness costs in precision.

## Three different ways to be "almost right"

A failed match can be *almost right* in three distinct senses, each needing different machinery:

1. **Typography** — finger slips: `hedphones` is `headphones` minus one letter. (Edit distance.)
2. **Phonetics** — same sound, different letters: `Pradeep`/`Pradip`, `Geoffrey`/`Jeffrey`. (Sound encoding.)
3. **Semantics** — different word, same meaning: `mobile`/`cellphone`/`phone`. (Synonyms/embeddings.)

A forgiving search engine is these three layers stacked over exact match, each tried (or blended) in order of decreasing precision. Derive each.

## Layer 1 — Typos: edit distance, then escaping the scan

Define the distance between two strings as the minimum number of single-character **insertions, deletions, or substitutions** to turn one into the other (Levenshtein distance). It's computed by dynamic programming on the obvious recurrence — match the last characters and recurse, or pay 1 for the best of insert/delete/substitute:

```
dist("hedphones", "headphones") = 1   (insert 'a')
```

O(len²) per pair — fine for two strings, fatal as `for word in vocabulary: dist(query, word)` over a million-word vocabulary per keystroke. We need to find all words within distance k *without* touching most of the vocabulary. Two industrial escapes:

**BK-tree — prune by the triangle inequality.** Edit distance is a metric, and metrics obey `|d(q,c) − d(c,w)| ≤ d(q,w)`: if your query q is far from a pivot word c, then any word w close to q must sit in a *narrow band of distances from c*. So build a tree: root = any word; each child hangs on an edge labeled with its distance to the parent. To search within radius k of q: compute `d = dist(q, node)`; report if `d ≤ k`; recurse **only into children whose edge label lies in `[d−k, d+k]`** — the triangle inequality guarantees nothing outside that band can qualify. Each comparison eliminates whole subtrees; queries touch a small fraction of the vocabulary (dramatically so for k=1–2, which is all users need).

**N-gram indexing — recycle Chapter 22.** Decompose words into character trigrams (`headphones` → `hea, ead, adp, …`) and build an inverted index from trigram → words. A word within edit distance k of q must share many trigrams with q (one edit disturbs at most 3 trigrams) — so: look up q's trigrams, take words sharing ≥ threshold as *candidates*, verify each with real edit distance. The filter-then-verify pattern: a cheap, slightly-too-generous index prunes the world; the expensive exact test runs only on survivors. (Bloom-filter thinking, Chapter 13, in a new costume. Production engines also precompile distance-k automata — same goal, heavier machinery.)

Ranking matters more than finding: among corrections, prefer smaller distance, then *higher query-log frequency* (`hte`→`the` not `hue`), then keyboard-adjacency-weighted edits (a `q`↔`w` substitution is likelier than `q`↔`p`). Spell correction is candidates + a likelihood model, even a crude one.

## Layer 2 — Names: index the sound, not the spelling

Edit distance misjudges names: `Pradeep`/`Pradip` differ by 2 edits (far, for short strings), yet are the *same name*; `Sen`/`Sun` differ by 1, yet are different names. The failure is structural — for names, **sound is identity; spelling is an accident of transliteration**.

So index sound. A phonetic algorithm canonicalizes a string into a code such that same-sounding strings collide. The ancestor (Soundex, a century old: keep the first letter, bucket consonants by sound class, drop vowels) is crude; modern families (Metaphone descendants) encode actual pronunciation rules — silent letters, `ph`→`F`, context-dependent consonants — and emit *two* codes (primary/alternate) to cover ambiguous pronunciations:

```
phonetic("Pradeep")  → PRTP        phonetic("Geoffrey") → JFR
phonetic("Pradip")   → PRTP   ✓    phonetic("Jeffrey")  → JFR   ✓
```

Implementation is pure Chapter 22: at index time, store each name's phonetic code as another field; at query time, encode the query and look up the code's posting list. One subtlety: phonetic rules are *language-specific* (English-tuned rules mangle Indian, Arabic, Chinese names differently) — serious people-search systems use transliteration-aware or per-language encoders. Phonetic matching is high-recall, low-precision: never auto-correct with it; *offer* its matches, ranked below exacts.

## Layer 3 — Meaning: expansion, then embeddings

No string algorithm connects `mobile` to `cellphone`. Two escalating answers:

**Query expansion** — a curated/mined synonym table; rewrite the query `mobile` → `mobile OR cellphone OR phone` before hitting the index. Cheap, debuggable, instantly effective — and forever incomplete, needing curation (brand names, domain jargon, regional usage: `brinjal`/`eggplant`/`baingan`). Expand the *query*, not the index: re-indexing to change a thesaurus is self-inflicted pain.

**Embeddings / vector search** — learn a function mapping text into a high-dimensional space where semantic similarity ≈ geometric closeness; search = nearest-neighbor lookup (made fast by approximate-NN indexes — graph-based methods like HNSW — because exact NN in high dimensions degenerates to a scan). This buys what no thesaurus can — `laptop won't turn on` matching `computer fails to boot` — at real costs: a model to choose/serve, an ANN index to operate, results that can't be explained term-by-term, and *approximate* recall. The pragmatic production pattern is **hybrid**: BM25 (Chapter 22) and vector retrieval in parallel, merge candidates, re-rank. Lexical anchors precision; vectors add semantic recall.

> **Analogy.** Hearing "Pradeep?" called at a noisy party. You forgive mishearing (`Pradeep`/`Prateek` — edit distance), accent (`Pradip` — phonetics), and nickname (`PD` — synonymy). Three different forgiveness engines run in your head at once — and you still glance around to *confirm* before waving (verify, rank, never blindly trust the fuzzy match).

## Assembling the ladder

Run layers in precision order, stopping early when confident; blend scores when not:

| Layer | Recall gained | Precision risk | Cost |
|---|---|---|---|
| Exact + stemming (Ch. 22) | baseline | minimal | baseline |
| Edit distance k≤2 (BK-tree / n-gram) | typos | moderate — cap k by word length | CPU per keystroke; prune hard |
| Phonetic codes | name variants | high — same-sound ≠ same-thing | one extra indexed field |
| Synonym expansion | vocabulary gaps | curation-dependent | query rewrite |
| Embeddings (hybrid) | paraphrase, intent | opaque, approximate | model + ANN infra |

Tag results with *which layer matched* (UI: "showing results for **headphones**") — forgiveness without transparency reads as wrongness. And measure: judged query sets, precision@k per layer (Chapter 22's exercise) — fuzzy features are where search quality goes to die *unmeasured*.

## Build it yourself

1. Implement Levenshtein DP, then a BK-tree over a large word list (system dictionary or any public word corpus). Measure: % of vocabulary touched per query at k=1,2,3. Watch pruning collapse as k grows — fuzziness has a budget.
2. Build trigram filter-then-verify over the same vocabulary; race it against the BK-tree at k=1 and k=2. Different winners at different k is the lesson.
3. Implement a Metaphone-style encoder (or use a library), index your phone contacts, and unify the spellings of names in your own contact list — the most honest test data you own.
4. Build the full ladder over your contacts: exact → fuzzy → phonetic → a 50-entry synonym/nickname table; score-blend, tag match sources, and tune until `pradeep`, `hedphones`-style typos, and `PD` all find the right person *ranked first*.

---

*Search forgives strings. The last two chapters index things strings can't express at all: cardinality and the surface of the Earth.* [→ Chapter 24](24-hyperloglog.md)
