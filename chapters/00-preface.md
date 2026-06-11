# Preface — The First-Principles Method

There are two ways to learn system design.

The first is to collect *patterns*: cache-aside, leader-follower, fan-out-on-write. This is fast, and it works right up until the interviewer — or production — asks a question that sits between two patterns. Then the collection fails you, because patterns memorized without their derivation are like idioms in a language you don't speak: you can repeat them, but you can't say anything new.

The second way is slower and permanent: derive every design from the constraints that forced it into existence. There are surprisingly few of these constraints, and none of them are software:

1. **Physics.** Light in fiber travels ~200,000 km/s, so Mumbai to Virginia and back can never beat ~130 ms. A disk head takes milliseconds to move; a sequential read costs almost nothing extra after the first byte. RAM forgets when power dies.
2. **Mathematics.** You cannot compress arbitrary data losslessly and unboundedly. You cannot have exactness, tiny memory, and streaming simultaneously — but probability lets you trade exactness for the other two at astonishing rates.
3. **Economics.** One huge machine costs superlinearly more than many small ones, and it still has a ceiling. Failures are not anomalies; at scale they are a steady-state workload.
4. **People.** Users will not wait. Two of them will always click the same button in the same millisecond. Traffic is never uniform — there is always a celebrity, a flash sale, a hot key.

Every box and arrow in every architecture diagram is downstream of these four. A cache exists because of constraint 1. A bloom filter exists because of constraint 2. Sharding exists because of constraint 3. Optimistic locking exists because of constraint 4.

## How each chapter works

We open with **a question** — concrete, slightly annoying, the kind that actually happens. We then refuse to use any standard component until we have *re-derived the need for it*. Naive solutions are not strawmen here; they are the genuine first drafts, and we measure exactly where they break. By the time the standard solution appears, it should feel inevitable rather than clever.

We end each chapter with **Build it yourself** — because reading about a log-structured store and writing one are different kinds of knowledge. The exercises form a ladder: each rung is small, runnable on a laptop, and produces a measurement you can argue with.

## A note on analogies

You will find one analogy per chapter, drawn from queues at tea stalls, wedding rituals, library branches, and festival crowds. Analogies are scaffolding, not proof — they help the idea land, and then the mathematics makes it stand. If an analogy ever fights the precise mechanism, trust the mechanism.

## On the collaboration

This book is a collaboration between a human architect and an AI. Pradipta Gure has spent 14+ years building systems for banks, insurers, and airlines, and mentors engineers in exactly the method this book uses. Claude (Anthropic) drafted, derived, and coded alongside him. We believe this kind of pairing — human judgment about what matters, machine patience for derivation — is itself a preview of how engineering will be learned from now on.

Let's start with the most innocent-looking question in computing.

[→ Chapter 1: What Happens When You Type a URL and Press Enter?](01-url-to-response.md)
