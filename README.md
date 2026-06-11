# System Design from First Principles

*Twenty-five questions. No magic. Every answer rebuilt from the ground up.*

**A collaboration between [Pradipta Gure](mailto:pradipta.gure@gmail.com) and Claude (Anthropic).**

---

## What this book is

Most system design material teaches you *vocabulary*: "use a cache", "shard the database", "add a message queue". This book teaches you *derivation*. Every chapter starts with a concrete engineering problem — two people buying the last airline seat, a counter that loses increments, a search box that must tolerate typos — and rebuilds the standard solution from constraints you can verify yourself: the physics of disks and networks, the mathematics of probability, the economics of hardware.

The goal is that by the end, you don't *remember* that LSM trees are good for writes — you could *reinvent* them, because you know which constraint forced each design decision.

## Who it's for

- Engineers preparing for system design interviews who are tired of memorizing boxes and arrows.
- Backend developers who use databases, caches, and queues daily and want to know what's actually happening underneath.
- Anyone who believes the question "but *why* is it built this way?" deserves a real answer.

You need basic programming knowledge and some familiarity with SQL. Everything else is derived in place.

## How to read it

Each chapter follows the same shape:

1. **The question** — a concrete scenario, the kind you'd face at work or in an interview.
2. **From first principles** — we start from zero and derive the solution, examining why naive approaches fail.
3. **Trade-offs that matter** — every design buys something by selling something else; we name the price.
4. **Build it yourself** — a hands-on exercise ladder, because you don't own an idea until you've implemented it.

Chapters are self-contained but cross-referenced. If you read linearly, each part builds on the previous one.

---

## Table of contents

**[Preface — The First-Principles Method](chapters/00-preface.md)**

### Part I — The Path of a Request

- [1. What Happens When You Type a URL and Press Enter?](chapters/01-url-to-response.md)
- [2. Why Every Backend Has a Connection Pool](chapters/02-connection-pools.md)
- [3. Pushing, Not Polling — Real-Time Updates from a Server That Can't Call You](chapters/03-pushing-not-polling.md)

### Part II — Correctness Under Concurrency

- [4. Why `count++` Loses Updates](chapters/04-why-count-plus-plus-is-not-atomic.md)
- [5. The Last Seat on the Plane — Pessimistic and Optimistic Locking](chapters/05-the-last-seat-on-the-plane.md)
- [6. What Your Database Actually Promises — Isolation Levels](chapters/06-isolation-levels.md)

### Part III — Reading Fast

- [7. B+ Trees, Indexes, and the Pagination Trap](chapters/07-btrees-indexes-pagination.md)
- [8. Caches with a Good Memory — O(1) LRU and LFU](chapters/08-cache-eviction.md)
- [9. The Edge — CDNs and Pre-Signed URLs](chapters/09-cdn-and-presigned-urls.md)

### Part IV — Writing Fast, Durably

- [10. Append-Only — Bitcask and the Speed of Sequential I/O](chapters/10-bitcask-append-only.md)
- [11. Surviving the Crash — WAL, Torn Pages, and Checksums](chapters/11-crash-safety.md)
- [12. LSM Trees and SSTables — Engines Built for Writes](chapters/12-lsm-trees.md)
- [13. Bloom Filters — The Mathematics of "Probably"](chapters/13-bloom-filters.md)
- [14. Counting a Million Likes — Aggregation Under Write Pressure](chapters/14-counting-a-million-likes.md)

### Part V — More Than One Machine

- [15. Sharding Without Tears](chapters/15-sharding.md)
- [16. Unique IDs Without a Single Counter](chapters/16-unique-ids.md)
- [17. Consistent Hashing — Growing Without Reshuffling the World](chapters/17-consistent-hashing.md)
- [18. Replication and the Read-Your-Own-Writes Problem](chapters/18-replication.md)
- [19. Two-Phase Commit — Atomicity Across Machines, at a Price](chapters/19-two-phase-commit.md)

### Part VI — Asynchronous Machinery

- [20. Message Brokers from Scratch — Queues vs Logs](chapters/20-message-brokers.md)
- [21. A Fault-Tolerant Task Scheduler](chapters/21-task-scheduler.md)

### Part VII — Specialized Indexes

- [22. The Inverted Index — How Search Engines Find Needles](chapters/22-inverted-index.md)
- [23. Forgiving Search — Typos, Sounds, and Synonyms](chapters/23-forgiving-search.md)
- [24. Counting Unique Visitors in 12 Kilobytes — HyperLogLog](chapters/24-hyperloglog.md)
- [25. GeoHash — Indexing the Planet](chapters/25-geohash.md)

**[Appendix — The Build Ladder: 30 Projects That Teach You Systems](chapters/appendix-build-ladder.md)**

---

## How this book came to be

It grew out of weekly study notes and a long list of build-it-yourself exercises collected while studying large-scale systems. Rather than publish the notes, we rebuilt every topic from scratch as a question, and answered it from first principles. Pradipta brought 14+ years of architecture experience across banking, insurance, and airline systems — and the conviction that curiosity is a discipline that can be taught. Claude (Anthropic's AI model) drafted derivations, code, and the mathematics, working interactively with him.

Errors are ours; corrections are welcome — open an issue or a pull request.

## License

Text and illustrations are licensed under [CC BY 4.0](LICENSE.md). Code samples are MIT. Use it, teach from it, remix it — just attribute.
