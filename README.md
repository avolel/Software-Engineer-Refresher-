# Software Engineer's Refresher

A set of deep-dive refreshers on the core competencies every backend-leaning software engineer is expected to keep sharp. Each fundamental gets its own file with full detail, written for people who are past the beginner stage and just need to knock the rust off and go deeper than a summary allows.

It came out of a simple observation: you can spend two years buried in one codebase, get very good at that one thing, and quietly lose your edge on the fundamentals. Then a design review or an interview asks you to explain database isolation levels, reason about a system at 100x its current load, or recover a botched rebase, and you realize the knowledge went stale. These documents are for refilling that tank properly, not just skimming it.

## What's new for 2026-2027

The fundamentals haven't changed, and that's the point of this repo. What has changed is the setting around them. Most of us now write code next to an AI assistant that can produce a working function in seconds, which makes it more important, not less, to know whether that function is actually right. If you can't spot a race condition, a missing index, or a broken idempotency story, you'll merge them faster than ever.

This revision (November 2026) updates every file for that reality and for the tooling shifts of the last two years:

- **AI assisted coding** shows up where it actually matters: reviewing generated code, testing it, debugging with an assistant, and keeping your own judgment in charge.
- **Language and runtime changes** like free-threaded Python, Java virtual threads, Go's new map implementation, and the JavaScript Temporal API.
- **Data layer updates** like PostgreSQL 18 (skip scan, async I/O, built-in `uuidv7()`), UUIDv7 keys, and vector search living inside your existing database.
- **API updates** like OAuth 2.1, passkeys, RFC 9457 error responses, HTTP/3, and designing APIs that AI agents will call.
- **System design for 2026** including LLM calls as a dependency, cost as a real requirement, OpenTelemetry as the default, and multi-region lessons from recent cloud outages.
- **Git's move to SHA-256** and `main` as the default branch, plus worktrees for running several tasks (or agents) side by side.

## The deep dives

Ten files, each a full refresher on one fundamental. They're meant to be read on their own, in any order. Start with whichever you've gone rustiest on.

| # | File | What it covers |
|---|------|----------------|
| 1 | [Programming Fundamentals](01-programming-fundamentals.md) | Memory model, value vs reference, mutability, type systems, closures, error handling, concurrency and races, numeric and time traps, pure functions |
| 2 | [Data Structures](02-data-structures.md) | Internals and real-world performance of arrays, hash maps, trees, heaps, graphs, and friends, plus a decision table for picking the right one |
| 3 | [Algorithms](03-algorithms.md) | Complexity analysis done properly, plus the patterns that recur: two pointers, binary search on the answer, DP, backtracking, greedy, graph algorithms |
| 4 | [Databases](04-databases.md) | Indexes and query plans, transactions and isolation levels, MVCC, normalization, SQL vs NoSQL by access pattern, and the pitfalls that bite in production |
| 5 | [APIs](05-apis.md) | HTTP semantics, idempotency, versioning, pagination, auth (sessions, JWT, OAuth), rate limiting, error design, and REST vs GraphQL vs gRPC |
| 6 | [System Design](06-system-design.md) | Estimation, scaling, load balancing, caching and its failure modes, CAP, replication and sharding, queues, observability, and a way to approach any design question |
| 7 | [Testing](07-testing.md) | The pyramid, testing behavior over implementation, the test double zoo, flakiness, what to actually test, property-based and contract testing |
| 8 | [Git](08-git.md) | The object model, the three areas, merge vs rebase, reset/revert/restore, the reflog safety net, interactive rebase, bisect, and commit hygiene |
| 9 | [Debugging](09-debugging.md) | Systematic search, reproduction, hypothesis testing, reading errors, the right tools, the bugs that hide, questioning assumptions, root-cause habits |
| 10 | [Problem Solving](10-problem-solving.md) | Understanding the real problem, decomposition, simplifying when stuck, reasoning about tradeoffs, make it work/right/fast, knowing when to stop |

## Who it's for

Mid to senior engineers. The writing assumes you know how to ship software and have opinions about it. It skips the basics on purpose and spends its time on nuance, tradeoffs, gotchas, and the things that are easy to forget under the surface. If you're brand new to programming, these will move too fast and skip too much; a structured beginner course will serve you better first.

## How to use it

You don't need to read them in order, and you don't need to read all ten. A few ways people find them useful:

- **Interview prep.** Skim all ten a couple of weeks out, then go deep on Algorithms, Data Structures, and System Design in the final days. Interview formats are shifting in 2026, with some companies now allowing AI tools in the room and grading how you use them. Either way, they're testing whether you can explain and defend the code, so practice talking through your reasoning out loud.
- **Targeted refresh.** About to start a project heavy in one area? Read just that deep dive. Each one stands alone.
- **A periodic tune-up.** Reread one or two a quarter. Different parts land differently depending on what you've been working on lately.
- **A shared team baseline.** Point the team at these as a common reference for what "knowing the fundamentals" means, so reviews and mentoring have something concrete to anchor on.

## How they connect

The topics aren't really separate, and the deep dives cross-reference each other where it matters:

- **Data Structures** and **Algorithms** are two halves of one whole. The B-tree in Data Structures is the index in Databases. The BFS in Algorithms reappears in graph problems everywhere.
- **Databases**, **APIs**, and **System Design** stack into how real services are built: the data layer, the contract, and the architecture that holds it together at scale. Caching, consistency, and idempotency thread through all three.
- **Testing**, **Git**, and **Debugging** are the daily craft: how you change code safely, track those changes, and fix them when they break.
- **Problem Solving** sits underneath all of it. Every other file is a set of tools; this one is about choosing the right tool and making sure you're solving the right problem at all.

## Files

| File | What it is |
|------|------------|
| `01-programming-fundamentals.md` through `10-problem-solving.md` | The ten deep dives |
| `tutorial.md` | The condensed version: all ten topics in one file, for a quick pass |
| `README.md` | This file |

Open any file in a Markdown viewer, or read it as plain text. They render cleanly on GitHub or in any editor with Markdown preview.

## A note on philosophy

The source that inspired this made one point above all: stop worrying about which language is best. Everything in these files transfers across every language and stack. The fundamentals are the durable investment. Languages and frameworks come and go, and you'll learn several more before your career is over, but the ability to model data, design systems, and debug methodically pays off in all of them.

That goes double now that AI tools write a growing share of the code. The tools change every few months. The ability to tell good code from plausible code doesn't expire.

None of this is learned once and kept forever. It's kept sharp through use. Treat these as sharpening stones, not textbooks, and come back to them whenever the edge dulls.

## Contributing

Last reviewed: November 2026, for 2026-2027.

If you spot something wrong, dated, or worth adding, change it. These are meant to be living documents. The best refresher is one that reflects how the work actually gets done, and that keeps shifting.
