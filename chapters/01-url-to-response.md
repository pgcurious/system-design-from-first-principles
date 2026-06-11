# 1. What Happens When You Type a URL and Press Enter?

> **The question.** You type `https://example.com/feed` and press Enter. Roughly 300 milliseconds later, pixels appear. Account for every one of those milliseconds — and explain why each piece of machinery in the path *had* to exist.

This question is a favorite in interviews precisely because it has no bottom. We'll walk the path once, but our real goal is the *why* at each hop.

## Step 0 — The fundamental problem: names are for humans, addresses are for routers

The internet routes packets to **IP addresses**, not names. So the first constraint is translation: `example.com` → `93.184.216.34`. The naive design is a global table that every machine downloads. That fails arithmetic immediately: hundreds of millions of domains, changing constantly, queried trillions of times a day. No single table, no single server, can do this.

**DNS** is the derived solution: a *hierarchical, delegated, aggressively cached* database.

- Your browser checks its cache. Then the OS cache. Then your configured **recursive resolver** (your ISP's, or 8.8.8.8).
- On a miss, the resolver walks the hierarchy: a **root server** ("ask the `.com` servers"), a **TLD server** ("ask example.com's nameservers"), the **authoritative server** (here's the IP — and a TTL).
- Every answer carries a **TTL**, so the next million people asking your resolver get an instant cached answer.

Why does this scale "infinitely"? Because *delegation* spreads write authority (every domain owner runs or rents their own authoritative servers) and *caching with TTLs* absorbs read load near the edge. The root servers survive because almost nobody actually reaches them — and because each "root server" is hundreds of physical machines sharing one IP via **anycast** (BGP routes you to the nearest instance). Hierarchy plus caching plus anycast: remember this trio, it reappears in CDNs.

> **Analogy.** Asking for "Sharma-ji's house" in a city of 20 million doesn't work. Asking which *state*, then which *city*, then which *neighborhood*, then asking a local — that works, and the local remembers the answer for the next person who asks.

## Step 1 — A reliable conversation over an unreliable network: TCP

IP packets can be dropped, duplicated, or reordered. HTTP assumes a reliable byte stream. Something must bridge that gap, and that something is **TCP**: sequence numbers, acknowledgments, retransmission, congestion control.

But reliability requires *shared state*, and you cannot share state without agreeing to start: the **three-way handshake** (SYN → SYN-ACK → ACK). Why three messages and not two? Because both sides must prove they can both *send and receive*, and each must learn the other's initial sequence number. Two messages prove it only in one direction.

Cost: **one round trip** before a single byte of your request moves. Mumbai↔Virginia, that's ~130 ms of pure physics (light in fiber ≈ 200,000 km/s, ~13,000 km each way, plus router hops). No code optimization recovers this. This single fact justifies: persistent connections, connection pools (Chapter 2), CDNs (Chapter 9), and regional deployment.

## Step 2 — Trust between strangers: TLS

You're about to send a session cookie across networks owned by strangers. You need **confidentiality** (encryption), **integrity** (tamper detection), and **authentication** (is this really example.com?).

Symmetric encryption is fast but needs a shared secret; you have none. Asymmetric encryption solves key exchange but is ~1000× slower. The derived design uses each for what it's good at: an asymmetric handshake (server proves identity with a certificate chain signed by a CA your browser already trusts; both sides derive a fresh symmetric key, with ephemeral keys for forward secrecy) and then symmetric encryption (AES) for the actual data. TLS 1.3 squeezed the handshake to **one round trip**, and to zero for resumed sessions — round trips, again, being the currency.

## Step 3 — The request finally leaves: HTTP

`GET /feed`, headers, maybe a body. HTTP is *stateless by design* — each request carries everything needed to serve it (cookies, auth tokens). Why? Because stateless servers are *interchangeable*: any of 200 identical app servers can answer you. Statelessness is not a limitation; it's the property that makes horizontal scaling trivial. The moment you store per-user state in app-server memory, you've welded users to machines and bought yourself sticky-session pain.

## Step 4 — Who actually answers: the layered front door

`93.184.216.34` is almost never "the server". The request typically passes through:

1. **CDN edge** (if the path is cacheable) — answer from 20 km away instead of 13,000 km. (Chapter 9.)
2. **L4 load balancer** — operates on TCP/IP only; forwards *connections* by hashing (srcIP, srcPort, dstIP, dstPort). Blazingly fast, content-blind, often implemented with ECMP/anycast + consistent hashing so a balancer dying doesn't reset every connection.
3. **L7 reverse proxy / load balancer** (nginx, Envoy) — terminates TLS, reads the HTTP request, and routes on *content*: `/api/*` to one fleet, `/img/*` to another. Also: retries, timeouts, rate limiting, compression.
4. **App server** — your code, finally. It consults caches and databases (Parts II–V of this book) and renders a response.

Why both L4 and L7? Division of labor under different cost models. L7 work (parsing, TLS) burns CPU and must scale out; L4's job is to spray traffic across the L7 fleet at line rate. A **forward proxy**, by contrast, sits in front of *clients* (corporate egress, anonymity) — same word, opposite direction of trust.

## Step 5 — Render

HTML parses to a DOM; CSS and JS fetches fan out (each one re-running this entire story, hopefully against warm caches); pixels paint. A page with 80 subresources is this chapter ×80 — which is why HTTP/2 multiplexes many streams over one TCP connection rather than opening 80.

## The 300 ms budget, itemized

| Cost | Typical | Avoidable? |
|---|---|---|
| DNS (cold) | 20–120 ms | Cache, long TTLs |
| TCP handshake | 1 RTT | Keep-alive, pools |
| TLS handshake | 1 RTT (1.3) | Session resumption |
| Request + response transfer | ≥1 RTT + size/bandwidth | CDN proximity, compression |
| Server think time | 5–200 ms | The rest of this book |

Every system design conversation is ultimately about shaving rows off this table.

## Build it yourself

1. Trace DNS by hand: `dig +trace example.com` (or `nslookup -debug`). Identify the root, TLD, and authoritative answers and each TTL.
2. Run `curl -v https://example.com` and annotate every line of output: name resolution, TCP connect, TLS version and cipher, request, response headers.
3. Write a ~100-line TCP **reverse proxy**: accept a connection, read the HTTP request line, forward to one of two backends round-robin, stream the response back. You will viscerally learn why L7 costs CPU.
4. Measure RTT to a server on another continent (`ping`), then compute the theoretical minimum from great-circle distance ÷ 200,000 km/s. The gap is routing and queueing.

---

*Next: the very first thing your app server does with a request is borrow a database connection — from a pool whose existence we can now derive.* [→ Chapter 2](02-connection-pools.md)
