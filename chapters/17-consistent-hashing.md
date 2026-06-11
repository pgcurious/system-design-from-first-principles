# 17. Consistent Hashing — Growing Without Reshuffling the World

> **The question.** Ten cache servers hold 500 GB of hot data via `server = hash(key) mod 10`. Black Friday approaches; you add an eleventh. Suddenly your hit rate craters to ~9%, the database behind the cache gets the full read load, and the site browns out. Adding capacity *caused* the outage. Explain — then design placement where change is proportional to change.

## The crime scene: mod arithmetic

With `mod 10`, key k lives on `hash(k) mod 10`. Change the modulus to 11 and a key keeps its home only when `hash(k) mod 10 == hash(k) mod 11` — true for roughly **1/11** of keys. About **10/11 ≈ 91% of all keys change owners simultaneously**. For a cache fleet, that's an instant ~91% miss rate (the stampede lands on your origin — Chapter 14's herd at maximum size). For a storage fleet, it's a fleet-wide data migration triggered by one box.

The requirement, stated precisely: adding or removing one node out of N should relocate **~1/N of keys** — the theoretical minimum, since the new node must end up owning *something* — and everything else must stay put.

## The fix: hash both sides into one space

Mod's flaw is that every key's placement depends on N — N changes, everything changes. Decouple them: map **keys and servers into the same fixed space** that never resizes — the integers `[0, 2⁶⁴)`, visualized as a **ring** (wrap around at the top).

- Place each server at `hash(server_id)` on the ring.
- A key belongs to the **first server clockwise** from `hash(key)`.

Now add server S11: it lands somewhere on the ring and captures exactly the arc between its position and the previous server — keys on that arc move to S11; **every other key's nearest-clockwise-server is unchanged**. Remove a server and its arc merges into its clockwise successor; nobody else notices. Movement ≈ 1/N. Lookup is a sorted array of server positions + binary search: O(log N), no central authority, and any client with the server list computes the same answer — placement *is* the hash function.

> **Analogy.** A circular langar (community dinner). Guests sit wherever their name-token points on the circle; each is served by the first server station clockwise. A new station opens between two others and quietly takes over its arc of guests. Nobody else changes seats. With `mod`, opening one station would mean re-seating the entire hall mid-meal.

## Two flaws in the naive ring — and one fix for both

1. **Lumpy arcs.** N random points on a circle produce wildly unequal arc lengths — with 10 servers, expect some owning 2–3× their fair share. Random placement is fair only *in expectation*, not in any actual draw.
2. **Avalanche on failure.** When a server dies, its **entire arc** dumps onto one neighbor — which was already running warm, and now may die too: cascading failure by geometry.

The fix is **virtual nodes**: place each physical server at many ring positions — `hash(S3#0), hash(S3#1) … hash(S3#199)`. With 100–200 vnodes per server:

- **Statistics smooth out:** each server's total ownership is the sum of ~200 small arcs — by averaging, within a few percent of fair. (Law of large numbers, employed as an engineer.)
- **Failure diffuses:** S3's 200 little arcs are scattered around the ring, so its load redistributes in slivers across *all* survivors — each absorbs ~1/(N−1) extra, not 100%.
- **Heterogeneity is free:** the new box with 2× RAM simply gets 2× the vnodes. Capacity-weighted placement falls out of the design.

Cost: the lookup table holds N×V entries (16 servers × 200 = 3,200 — trivial), and per-server membership changes touch V positions. Nobody runs the naive ring; vnodes *are* consistent hashing in practice.

**Replication rides the same geometry:** store each key on its owner *plus the next R−1 distinct physical servers* clockwise (skip vnodes of the same machine — and, in serious deployments, of the same rack/zone). Successor lists give every key a deterministic, coordination-free replica set — this is the placement spine of Dynamo-style stores (Cassandra, Riak) and of distributed hash tables generally; Chapter 18 picks up what "replica" must promise.

**One residual honesty note:** consistent hashing balances *keyspace*, not *load* — the celebrity key from Chapter 15 still burns whichever server owns it. Hot keys need caching/salting/special-casing on top; and where placement must follow observed load rather than hash, you're back to a directory (Chapter 15) — different tool, different trade.

## Where you'll meet it

Cache client libraries (memcached's ketama tradition), Dynamo-family databases, load balancers with **affinity** (same client → same backend, surviving backend churn — including consistent-hash LB policies in modern proxies), distributed rate limiters, sticky work assignment (Chapter 21's schedulers assigning jobs to workers). Any time the sentence is "the same key should keep landing on the same node, even as nodes come and go" — it's a ring.

| Strategy | Move on +1 node | Balance | Lookup | State |
|---|---|---|---|---|
| `mod N` | ~all keys | perfect | O(1) | none |
| Plain ring | ~1/N | lumpy | O(log N) | N points |
| Ring + vnodes | ~1/N | within a few % | O(log N) | N×V points |
| Directory (Ch. 15) | exactly as chosen | as managed | lookup hop | the service |

## Build it yourself

1. Implement the ring (sorted array + binary search). Load 1M keys over 10 servers; add an 11th; **count** moved keys. Compare against `mod` empirically — make the 91% disaster real, then watch it become ~9%.
2. Plot per-server ownership at vnodes = 1, 10, 50, 100, 500 (10 servers). Watch the spread tighten; find your diminishing-returns point.
3. Kill one server with and without vnodes under a live load generator; graph per-survivor load. The avalanche vs the drizzle, in one picture.
4. Use your ring as an HTTP load-balancer policy keyed on session-id; verify session affinity survives scaling the backend fleet from 4→6→3. Then give one "session" 100× traffic and watch the hot-key truth reassert itself.

---

*The ring decides* where *copies live. Now the harder promise: keeping copies* honest *— what replicas owe each other, and what they owe the user who just clicked "save".* [→ Chapter 18](18-replication.md)
