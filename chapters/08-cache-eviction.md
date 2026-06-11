# 8. Caches with a Good Memory — O(1) LRU and LFU

> **The question.** Your cache holds 1 million entries; the working set wants 10 million. Every `get` and `put` must run in O(1) — at 500k ops/sec there is no budget for anything else — yet when the cache is full you must evict the entry *least likely to be needed again*. Predicting the future in constant time: design it.

## Eviction is a prophecy problem

The provably optimal policy (Bélády's) evicts the entry whose *next use is farthest in the future* — unimplementable, since it requires the future. Every real policy is a bet that the past predicts it:

- **LRU** (least recently used) bets on *temporal locality*: used recently → likely used again. Matches most interactive traffic (sessions, hot posts, recent orders).
- **LFU** (least frequently used) bets on *long-run popularity*: used often → likely used again. Matches catalog-style traffic with stable stars and a long cold tail.

Neither is universally right (LRU is blind to an item used 9,000 times that went quiet for ten minutes; LFU is blind to yesterday's star that's dead today). First get each to O(1); then handle their blind spots.

## O(1) LRU: hash map + doubly linked list

Requirements: `get(k)` O(1); on every access, mark k "most recent" in O(1); evict the "least recent" in O(1). A hash map alone has no notion of order; any list/array alone can't find k in O(1). The classic move — **compose two structures, each covering the other's weakness**:

- `HashMap<K, Node>` — teleport to any node in O(1).
- Doubly linked list of nodes, ordered most→least recent. *Doubly*, because unlinking a node from the middle requires its neighbors in O(1).

`get`: hash to the node, unlink it, re-link at head. `put` when full: drop the tail node (LRU victim), remove it from the map, insert the new node at head. Every operation is a handful of pointer swaps:

```java
final class LRUCache<K, V> {
    private final int capacity;
    private final Map<K, Node<K, V>> map = new HashMap<>();
    private final Node<K, V> head = new Node<>(), tail = new Node<>(); // sentinels

    V get(K k) {
        Node<K, V> n = map.get(k);
        if (n == null) return null;
        unlink(n); linkAtHead(n);          // O(1) "promote"
        return n.value;
    }
    void put(K k, V v) {
        Node<K, V> n = map.get(k);
        if (n != null) { n.value = v; unlink(n); linkAtHead(n); return; }
        if (map.size() == capacity) { Node<K, V> lru = tail.prev; unlink(lru); map.remove(lru.key); }
        Node<K, V> fresh = new Node<>(k, v); map.put(k, fresh); linkAtHead(fresh);
    }
}
```

(Java's `LinkedHashMap(capacity, 0.75f, /*accessOrder=*/true)` with `removeEldestEntry` *is* this structure — useful to know in interviews and in production.)

## O(1) LFU: the frequency-bucket trick

LFU's naive forms fail the budget: a min-heap by count costs O(log n) per access; scanning for the minimum costs O(n). The blocker: when frequencies change one access at a time, we must *find the minimum frequency* in O(1).

Exploit that increments are by exactly +1. Keep **a doubly linked list of frequency buckets** (1, 2, 3, …), each bucket holding a doubly linked list of its nodes, plus a `minFreq` pointer:

- `get(k)`: find node via map; move it from bucket f to bucket f+1 (creating the bucket if absent — it's adjacent, so O(1)); if bucket f emptied and f was `minFreq`, `minFreq = f+1`.
- evict: take any node (e.g., LRU within the bucket — giving frequency-then-recency order for free) from the `minFreq` bucket.

Every step is pointer surgery on neighbors: O(1). The structure is "a list of lists, indexed by a map" — worth deriving once by hand, because the *pattern* (bucketize by an integer that changes by ±1) recurs across schedulers and rate limiters.

**LFU's disease — staleness.** An item that earned count 90,000 last Diwali never gets evicted on merit again. Real LFUs therefore **age**: periodically halve all counts, or compute frequency with exponential decay. Aging turns "frequency forever" into "frequency lately", which is usually what you meant.

> **Analogy.** LRU is a wardrobe where every worn shirt returns at the front of the rail; the dusty back gets donated. LFU counts how often each shirt was *ever* worn — and without aging, your school uniform tops the chart forever.

## What production actually does

Two refinements matter beyond the textbook pair:

- **Approximation beats bookkeeping.** A strict global LRU list is a *contention point* — every `get` on every thread fights to edit one list head (Chapter 4's hot spot, reborn). Redis instead samples ~5 random keys and evicts the best candidate among them — statistically near-LRU with zero shared list. Caffeine keeps a tiny popularity sketch (**TinyLFU**, built on Chapter 13-style counting filters) to decide *admission*: a new key must be more popular than the key it would evict, which stops one-hit-wonder scans from flushing your hot set. Strict algorithms are for whiteboards; great caches are statistically sloppy on purpose.
- **Eviction is only half of lifecycle.** The other half is **TTL** (staleness control, Chapter 9) and **invalidation on write**. An eviction policy decides what to forget when full; your write path decides what's *wrong*. Don't ask LRU to fix stale data.

| Policy | Bet | Fails when | Cost |
|---|---|---|---|
| LRU | recent → again | scans/one-pass traffic flush it | 2 pointers/entry |
| LFU + aging | popular lately → again | sudden regime change | counter + bucket/entry |
| Sampled LRU | as LRU, statistically | tiny caches (sampling noise) | near-zero contention |
| W-TinyLFU | admission by popularity | adversarial/odd workloads | sketch (bits/entry) |

## Build it yourself

1. Implement both O(1) structures from scratch; property-test against a brute-force reference model (random ops, compare states).
2. Replay two traces against LRU and LFU at 10% capacity: (a) Zipf-distributed reads, (b) Zipf + a full sequential scan in the middle. Measure hit rate; watch the scan destroy LRU and barely dent LFU.
3. Add aging to your LFU (halve counts every N ops); re-run a "popularity flips at half-time" trace and find the N that adapts fastest without forgetting too eagerly.
4. Make your LRU thread-safe: one global lock vs striped locks vs sampled eviction. Benchmark at 16 threads — feel Chapter 4 happen to your list head.

---

*We've decided what to keep near the CPU. Next, the same instinct at planetary scale: keeping bytes near* people. [→ Chapter 9](09-cdn-and-presigned-urls.md)
