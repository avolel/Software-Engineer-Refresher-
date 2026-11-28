# The Mid to Senior Engineer's Refresher

A practical run through the fundamentals that matter, written for people who already know how to ship software but want to sharpen the edges. This is not a beginner's course. You won't find an explanation of what a `for` loop is. Instead this is the stuff that tends to fade when you spend two years deep in one codebase and then suddenly need it again: in a design review, in an interview, or when a system falls over at 3am.

Updated for 2026-2027. The fundamentals are the same, but most of us now write code alongside an AI assistant, and that changes where the effort goes. The assistant can write the code. You still have to know whether it's right. Each section below has a short note on what's changed.

Read it front to back, or jump to whatever section you've gone rusty on.

## Table of Contents

1. [Programming Fundamentals](#1-programming-fundamentals)
2. [Data Structures](#2-data-structures)
3. [Algorithms](#3-algorithms)
4. [Databases](#4-databases)
5. [APIs](#5-apis)
6. [System Design](#6-system-design)
7. [Testing](#7-testing)
8. [Git](#8-git)
9. [Debugging](#9-debugging)
10. [Problem Solving](#10-problem-solving)

---

## 1. Programming Fundamentals

You know the syntax. The refresher here is about the mental models that separate code that works from code that lasts.

**Memory and references.** Whatever language you write, you should be able to answer instantly whether you're passing a value or a reference. Pass a list into a function in Python, mutate it inside, and the caller sees the change. Pass an `int`, and they don't. Java does the same split between primitives and objects. The bugs that come from forgetting this are the worst kind: silent, intermittent, and far from where the mutation happened. When in doubt, copy at the boundary.

**Mutability is a design decision, not an afterthought.** Immutable data is easier to reason about because nothing can change it behind your back, which is why functional patterns keep winning in concurrent code. The cost is allocation and copying. The skill is knowing when to pay it. A config object that's read by twenty threads should be immutable. A buffer you're appending to in a tight loop should not.

**Scope, closures, and the "why is this variable wrong" classic.** Closures capture variables, not values. The loop that creates ten callbacks all printing `10` instead of `0` through `9` still trips people up in JavaScript and Python. The fix is binding the value per iteration, either with a fresh scope or a default argument. If you can explain why the bug happens, you understand closures.

**Error handling is part of the contract.** A function's signature is a lie if it can throw three undocumented exceptions. Decide early whether your codebase uses exceptions or returns errors as values (Go and Rust lean one way, Python and Java the other), then be consistent. The worst pattern is the swallowed exception, the `catch` block that logs nothing and continues as if all is well. That's how you get a corrupt state that surfaces an hour later with no trace of the cause.

**Time and money are not floats.** Floating point can't represent `0.1` exactly, so `0.1 + 0.2` is not `0.3`. Use decimal types for currency and integer cents when you can. For time, store UTC, convert at the edges, and never assume a day is 24 hours (daylight saving will embarrass you). These two categories cause a disproportionate share of "impossible" bugs.

**What's changed.** Python's free-threaded build (officially supported since 3.14) lets threads run truly in parallel, which will surface races the GIL used to hide. Java's virtual threads make blocking code cheap again. And AI generated code tends to get exactly these fundamentals wrong (floats for money, swallowed exceptions, shared mutable state) while looking perfectly clean, so read it with these traps in mind.

**Quick gut check before you commit:**

- Can this function be called twice with the same input and give the same output? If not, is that intentional?
- What happens when the input is empty, null, or enormous?
- If two threads hit this at once, what breaks?

---

## 2. Data Structures

The point of this section is not to memorize Big O tables. It's to develop the reflex of reaching for the right container without thinking, and knowing the tradeoff you just made.

**Arrays vs linked lists.** In practice you almost always want the array (or the dynamic array: `ArrayList`, `vector`, Python `list`). Cache locality means iterating a contiguous array crushes a linked list even when the theory says they're comparable. Linked lists earn their keep when you need cheap insertion in the middle and you're already holding the node, which is rarer than textbooks suggest.

**Hash maps are your default, and your trap.** Average O(1) lookup makes them the answer to a huge fraction of problems. The things to actually remember: they have no order (use an ordered or sorted variant if you need one), their performance depends on a decent hash function, and resizing causes occasional latency spikes that matter in real time systems. Also, anything you use as a key needs stable equality and hashing. Mutate a key after inserting it and you've lost the entry.

**Trees and when balance matters.** A binary search tree gives you sorted order with logarithmic operations, but only if it stays balanced. That's why the real world uses self balancing variants (red black trees back most ordered maps in standard libraries). You rarely implement these yourself. You should know they exist and why your `TreeMap` or `std::map` is logarithmic rather than constant.

**Heaps for "the top K" and scheduling.** A priority queue gives you the smallest or largest element in log time without sorting everything. Reach for it whenever you need a running minimum or maximum, a scheduler, or the K largest items from a stream. It's one of the most underused structures relative to how often it's the clean answer.

**Graphs are everywhere once you see them.** Social networks, dependency resolution, routing, state machines. The decision that matters is the representation: adjacency list for sparse graphs (most of them), adjacency matrix when the graph is dense or you need constant time edge lookups. Get the representation right and the algorithms fall out naturally.

**What's changed.** Vector indexes (HNSW and friends) are now a normal part of the toolbox, because AI features need "find the most similar item" lookups that neither hash maps nor trees can do. And probabilistic structures like Bloom filters and HyperLogLog are worth knowing whenever an approximate answer at huge scale beats an exact one.

A rough cheat sheet for the common operations:

| Structure | Lookup | Insert | Ordered? | Use when |
|-----------|--------|--------|----------|----------|
| Dynamic array | O(n) by value, O(1) by index | O(1) amortized at end | Insertion order | Default sequence |
| Hash map | O(1) avg | O(1) avg | No | Keyed lookup |
| Balanced tree map | O(log n) | O(log n) | Yes | Sorted keys, range queries |
| Heap | O(1) peek | O(log n) | Partial | Top K, scheduling |
| Hash set | O(1) avg | O(1) avg | No | Membership, dedup |

---

## 3. Algorithms

Most production code is not clever algorithms. But the thinking behind them is exactly what you need when a naive approach is too slow, and it's still what interviews probe.

**Big O is about how things scale, not how fast they run.** An O(n²) solution can beat an O(n log n) one for small n because constants and cache behavior dominate. The reason Big O matters is that it tells you what happens when your data grows by 100x. The senior move is knowing both: the asymptotic class for the architecture decision, and the constant factors for the hot path.

**Two pointers and sliding windows** handle a surprising number of array and string problems in linear time. If you find yourself writing a nested loop over the same array, ask whether one pass with two indices would do. "Longest substring without repeats," "pair that sums to target in a sorted array," and most window problems collapse this way.

**Binary search is more general than searching sorted arrays.** Anytime your answer is monotonic (below some threshold it fails, above it succeeds), you can binary search the answer itself. "Smallest capacity that ships everything in D days" is a binary search even though there's no array in sight. Recognizing this pattern is a genuine level up.

**Recursion, memoization, and dynamic programming** are one idea viewed from three angles. Write the brute force recursion first, notice it recomputes the same subproblems, then cache them. That's top down DP. Flip it to fill a table from the base cases up and it's bottom up. Don't start by trying to write the table. Start with the recursion that's obviously correct, then optimize.

**Graph traversal: BFS for shortest path in unweighted graphs, DFS for "is there a path" and topological ordering.** Dijkstra when edges have weights and they're non negative. If you remember only one thing: BFS uses a queue and finds the fewest hops, DFS uses a stack (or the call stack) and goes deep. Most graph interview questions are one of these wearing a costume.

**A note on greedy.** Greedy algorithms are seductive because they're simple, and wrong more often than you'd hope. They work when a locally optimal choice is provably globally optimal (interval scheduling, Huffman coding). When you reach for greedy, sanity check it against a small adversarial example before you trust it.

**What's changed.** An assistant can write any of these patterns in seconds, so recognizing which pattern a problem needs matters more than remembering the code. Interviews are shifting too, with some companies allowing AI tools and grading how you use them. Either way, you're being graded on whether you can explain the approach and its complexity.

---

## 4. Databases

The refresher most senior engineers actually need, because ORMs let you go years without thinking about what's underneath.

**Indexes are the single highest leverage thing to understand.** An index is a sorted structure (usually a B-tree) that lets the database find rows without scanning the table. The cost is slower writes and more storage. The two failure modes: missing an index on a column you filter or join by (full table scans, slow queries), and adding so many that writes crawl. Learn to read your database's query plan (`EXPLAIN`). It tells you whether your query uses an index or scans the whole table, and that one skill will fix most slow query tickets you'll ever get.

**Composite index order matters.** An index on `(a, b)` helps queries filtering on `a`, or `a` and `b`, but usually not `b` alone. Think of it like a phone book sorted by last name then first name: useless for finding everyone named "James." Put the most selective and most frequently filtered column first.

**Transactions and ACID, in plain terms.** Atomicity means all or nothing. Consistency means constraints hold before and after. Isolation means concurrent transactions don't step on each other. Durability means committed data survives a crash. The one you'll actually wrestle with is isolation, because the levels (read committed, repeatable read, serializable) trade correctness against concurrency. Higher isolation prevents anomalies like dirty reads and phantom reads but costs throughput and risks deadlocks. Know your database's default and whether it's strong enough for your money-moving code.

**Normalization vs denormalization is a real tradeoff, not a dogma.** Normalize to avoid update anomalies and keep data consistent. Denormalize (duplicate data) to avoid expensive joins at read time when you're read heavy. Most systems start normalized and selectively denormalize the hot paths. Doing it the other way around, starting denormalized everywhere, usually ends in a data integrity nightmare.

**SQL vs NoSQL is the wrong question; the right one is "what's my access pattern."** Relational databases are the safe default and have gotten very good at scale. Reach for a document store when your data is genuinely schemaless and self contained, a key value store for caching and simple lookups, a wide column store for massive write throughput, a graph database when relationships are the primary thing you query. Most teams that "needed NoSQL for scale" actually needed an index and a cache.

**N+1 queries are the ORM tax.** You fetch a list of 100 orders, then loop and lazily load each one's customer, firing 101 queries. It looks fine in dev with three rows and melts in production. Watch for it, and load related data in one query (a join or an eager fetch) when you know you'll need it.

**What's changed.** PostgreSQL 18 added skip scan, so a composite index can sometimes help a query on its second column, but only when the first column has few distinct values. Prefer UUIDv7 over random UUIDv4 for primary keys so inserts stay ordered in the index. And for vector search, pgvector inside the Postgres you already run is usually enough. Run `EXPLAIN` on any query an assistant writes for you, just like you would on ORM output.

---

## 5. APIs

An API is a contract. Most of the craft is in designing a contract that's hard to misuse and easy to evolve.

**REST, but understand the constraints behind the buzzword.** The useful parts in practice: resources identified by URLs, the HTTP verbs meaning what they say (GET is safe and idempotent, PUT and DELETE are idempotent, POST is neither), and status codes carrying real meaning. Returning `200 OK` with `{"error": "not found"}` in the body is a sin that breaks every client's error handling. Use the actual status codes.

**Idempotency is not optional for anything that mutates.** Networks retry. If a client sends "charge this card" twice because the first response timed out, you'd better not charge twice. The standard fix is an idempotency key the client generates and you deduplicate on. Any payment, any "create," any operation with side effects should think about what happens when it's delivered twice.

**Versioning, because your first design will be wrong.** Decide up front how you'll evolve: a version in the path (`/v2/users`), a header, or careful additive only changes. The cardinal rule is never break existing clients. Adding a field is safe. Removing one, renaming one, or changing its type is a breaking change that needs a new version and a migration window.

**Pagination, or how to not return a million rows.** Offset pagination (`?page=3&size=20`) is simple and breaks when data shifts under you (rows appear twice or get skipped). Cursor based pagination (give the client an opaque pointer to where they left off) is stable and the right choice for anything large or real time. Whichever you pick, never return an unbounded list. Someone will eventually have a million of whatever it is.

**Auth: know the difference between the two.** Authentication is "who are you," authorization is "what are you allowed to do." Conflating them causes real security holes. For service to service and modern web auth, you'll meet JWTs (stateless, self contained, but hard to revoke) and OAuth (delegated access). The thing to remember about JWTs: they're signed, not encrypted, so don't put secrets in them, and revocation needs a plan because the token is valid until it expires.

**Design for the client's failure, not just the happy path.** Good error responses are consistent in shape, machine readable, and tell the client whether retrying will help. Rate limit, and say so in the response (a `429` with a `Retry-After`). Document the thing. An API nobody can figure out how to call correctly is a support burden no matter how elegant it is inside.

**What's changed.** Build auth to OAuth 2.1 (PKCE everywhere, no implicit flow) and offer passkeys for anything consumer facing. Use RFC 9457 Problem Details for error responses instead of inventing your own shape. And expect AI agents as clients, often through the Model Context Protocol (MCP). Agents retry a lot and read your docs literally, so clear descriptions, actionable errors, idempotency, and tightly scoped tokens matter more than ever.

---

## 6. System Design

The discipline of making something work when there's too much traffic, too much data, or too many failures for one machine to handle. This is where senior engineers earn their title.

**Start with the numbers, always.** Before drawing boxes, estimate. How many users, how many requests per second, how much data per day, what's the read to write ratio? A system serving 100 requests a second and one serving 100,000 are completely different designs. Most bad designs come from skipping this and over engineering for scale that will never arrive, or under engineering for scale that's obvious from the math.

**Vertical vs horizontal scaling.** Vertical is buying a bigger machine: simple, has a ceiling, single point of failure. Horizontal is adding more machines: harder (now you have distributed systems problems) but scales further and tolerates failures. The jump to horizontal is where the interesting problems start, because the moment you have more than one server you need to think about load balancing and shared state.

**Caching is the first lever you pull, and it has teeth.** A cache trades freshness for speed. The hard part is never reading the cache, it's invalidation: knowing when the cached value is stale. Learn the patterns (cache aside is the common one) and the failure modes: the thundering herd when a popular key expires and a thousand requests hit the database at once, and stale data served because invalidation was missed. "There are only two hard things in computer science" is a joke about cache invalidation for a reason.

**The CAP theorem, stated honestly.** When the network partitions (and it will), you choose between consistency and availability. You cannot have both during a partition. In practice this means deciding: when a node can't talk to its peers, do I refuse to answer (stay consistent) or answer with possibly stale data (stay available)? A bank balance leans consistent. A social media like count leans available. There's no universally right answer, only the right answer for that data.

**Databases at scale: replication and sharding.** Replication (copies of the data) gives you read scaling and failover, at the cost of replication lag, where a read right after a write might see old data. Sharding (splitting data across machines by some key) gives you write scaling, at the cost of cross shard queries becoming painful and the dread of picking a shard key that turns out to be skewed. Both are powerful and both add operational weight. Reach for them when you've measured the need.

**Queues decouple and absorb.** A message queue between two services lets the producer keep working when the consumer is slow or down, smooths out traffic spikes, and enables retries. The cost is that you've made the system asynchronous and eventually consistent, and you now have to handle duplicate and out of order delivery. Worth it constantly, but go in knowing the bill.

**A sane way to approach any design question:**

1. Clarify requirements and constraints. Don't design until you know what you're designing.
2. Estimate scale. Get the rough numbers.
3. Sketch the high level components and the data flow between them.
4. Go deep on the one or two genuinely hard parts.
5. Name the bottlenecks and how you'd address them. There are always bottlenecks. Knowing yours is the whole point.

**What's changed.** Cost is now a first class requirement, not an afterthought, especially once LLM calls are in the request path. Treat an LLM like any external dependency that happens to be slow, expensive, rate limited by tokens, and occasionally wrong with total confidence: stream, cache, queue, validate the output, and put a human or a hard rule in front of anything with real consequences. OpenTelemetry is the default for observability, and the big cloud outages of recent years are a reminder to know which of your dependencies are tied to one region.

---

## 7. Testing

Tests are not about proving code works. They're about being able to change code without fear. That reframing is the whole game.

**The pyramid, and why its shape matters.** Lots of fast unit tests at the base, fewer integration tests in the middle, a handful of end to end tests at the top. The shape comes from cost: unit tests are fast and pinpoint failures, end to end tests are slow, flaky, and tell you only that "something" broke. An inverted pyramid (mostly slow E2E tests) is a common and painful anti pattern. You want most of your coverage where it's cheap to run and easy to diagnose.

**Test behavior, not implementation.** A test that breaks every time you refactor, even when behavior is unchanged, is testing the wrong thing. Assert on what the function returns and the effects it has, not on which private methods it called along the way. The mark of good tests is that they survive refactoring and fail only when behavior actually changes.

**Mock at the boundaries, not in the middle.** Mock the external things: the network, the clock, the filesystem, third party services. Don't mock the code you're testing. Over mocking produces tests that pass while the real system is broken, because you've replaced the thing under test with a fiction that always behaves. If your test has more mock setup than assertions, something's off.

**The properties of a good test.** Fast, isolated (order independent, no shared state leaking between tests), repeatable (no flakiness from timing or randomness), and clear about what it's checking. A flaky test is worse than no test, because the team learns to ignore red, and then they ignore the real failure too.

**What to actually test.** The edge cases and the boundaries: empty input, a single element, the maximum size, null, negative numbers, the off by one at the edge of a range. Happy path tests catch almost nothing. The bugs live at the boundaries, so that's where the tests should live. And every time you fix a bug, write the test that would have caught it. That's how a suite gets genuinely valuable over time.

**What's changed.** The test suite is what makes AI generated changes safe to accept, so it matters more now, not less. Be skeptical of tests an assistant writes: they often mirror the current code (bugs included), mock everything, or assert almost nothing. Mutation testing is a good check on whether tests really catch anything. Testcontainers makes real database integration tests cheap. And if your product uses an LLM, you need evals, a scored set of example inputs you run before changing prompts or models.

---

## 8. Git

You use it daily. The refresher is for the moments when something goes wrong and you need to know what's actually happening rather than pasting a command from memory and hoping.

**Git tracks snapshots, and commits form a graph.** A commit points to its parent (or parents, for merges). A branch is just a movable pointer to a commit. Once that clicks, most "scary" Git situations stop being scary, because you understand you're moving pointers around a graph, not destroying anything. Almost nothing in Git is truly lost until garbage collection runs, and `git reflog` is your time machine for recovering "lost" commits.

**Merge vs rebase, and the actual tradeoff.** Merge preserves history exactly as it happened, including the branchy mess, and creates a merge commit. Rebase rewrites your commits onto a new base for a clean linear history, at the cost of changing commit hashes. The one rule that prevents disasters: never rebase commits you've already pushed and others have based work on. Rewriting shared history is how you ruin a teammate's afternoon. Rebase your local work, merge shared work.

**Reset, revert, and checkout do different things people constantly confuse:**

- `git revert` makes a new commit that undoes a previous one. Safe for shared history because it adds rather than rewrites.
- `git reset` moves your branch pointer backward. `--soft` keeps changes staged, `--mixed` (default) keeps them in the working directory, `--hard` throws them away. The `--hard` is the one that actually loses work, so respect it.
- `git restore` and `git switch` are the newer, clearer commands that split apart what `checkout` used to overload. Prefer them.

**Interactive rebase is the underused power tool.** `git rebase -i` lets you squash messy work in progress commits into clean ones, reword messages, reorder, and drop commits before you share them. Cleaning up your branch before opening a pull request is a courtesy to your reviewers and your future self reading the history.

**Commit hygiene that actually helps.** Small, focused commits with messages that explain why, not what (the diff already shows what). A commit titled "fix stuff" is a message to nobody. "Fix race condition in session cleanup that dropped active users" is a gift to whoever bisects this bug in six months. And yes, `git bisect` exists and will find the commit that introduced a bug by binary search. It feels like magic the first time it saves you.

**What's changed.** Git is moving from SHA-1 to SHA-256 hashes, and Git 3.0 plans to make `main` the default branch name. `git worktree` has become the standard way to work on several branches at once, including running more than one AI agent side by side without conflicts. Turn on secret scanning, sign commits with your SSH key, and don't accept an assistant's `reset --hard` or force push suggestion unless you understand exactly what it moves.

---

## 9. Debugging

The skill that compounds more than any other, because every engineer debugs forever, and most do it inefficiently out of habit.

**It's a search problem, so be systematic.** The instinct is to start changing things. The discipline is to first reproduce the bug reliably, then narrow where it can possibly be. Binary search your system: confirm the data is correct at the halfway point. If it's good there, the bug is downstream; if bad, upstream. Repeat. This beats randomly adding print statements every single time, and it converges fast.

**Form a hypothesis, then test exactly one thing.** "I think it's the cache returning stale data" is a hypothesis you can check. Changing five things at once and seeing if the bug goes away teaches you nothing, because even if it's fixed you don't know which change did it, or whether you introduced two new bugs that cancel out. One variable at a time.

**Read the actual error, all of it.** The stack trace usually names the file and line. The exception message usually says what went wrong. An astonishing amount of debugging time is wasted by people who skim the error, assume they know the cause, and chase the wrong thing. Read it slowly. The answer is often right there in line three of the trace you scrolled past.

**Reach for the right tool before the print statement.** A real debugger lets you pause execution, inspect every variable, and step through line by line, which is faster than the print, run, repeat loop for anything non trivial. For the bugs you can't pause (production, concurrency, distributed), logging and tracing are how you reconstruct what happened. Structured logs with a request ID threaded through every service turn an unsolvable distributed mystery into a query.

**The bugs that hide.** Race conditions (timing dependent, won't reproduce under the debugger because the debugger changes the timing), memory issues, and "it works on my machine" environment differences. These need a different toolkit: thread sanitizers, careful logging of ordering, and reproducing the exact environment. When a bug refuses to reproduce, that refusal is itself a clue. It's telling you the cause is something environmental or timing related, not logical.

**When you're truly stuck.** Step away. Explain the problem out loud to a colleague or a rubber duck (saying it forces you to articulate assumptions, and half the time you spot the flaw mid sentence). Question the assumption you're most confident about, because the bug is usually hiding behind the thing you're sure is fine. And check whether the thing you "know" is true is actually still true: the config you set last week, the data you assume is clean, the dependency version you think you're running.

**What's changed.** An AI assistant makes a good debugging partner if you use it the right way: give it the full error, ask for hypotheses instead of a fix, and still change one thing at a time. Be suspicious of generated code that calls functions or options that don't exist in your version. Python 3.14 can now attach a debugger to a running process (`python -m pdb -p <pid>`), and continuous profiling in production is common enough that you may already have the flame graph you need.

---

## 10. Problem Solving

The meta skill underneath all the others. The image puts it last, but it's really the thing the whole list is in service of.

**Understand the problem before you solve it.** The most expensive mistakes are solutions to the wrong problem, built quickly and correctly. Before writing code, make sure you can state what success looks like, what the constraints are, and what's explicitly out of scope. In interviews this is asking clarifying questions. On the job it's not trusting the ticket's framing, because the person who wrote it may have already guessed at a solution and described that instead of the actual need.

**Decompose. Big problems are small problems wearing a trench coat.** Break the thing into parts you can reason about independently, solve those, and compose them. The art is finding the seams: the places where the problem naturally splits into pieces that don't depend too heavily on each other. If you can't break it down, you don't understand it yet, and that's the signal to step back rather than push forward.

**Solve a simpler version first.** Stuck on the general case? Solve it for one element, or for a sorted input, or with infinite memory, and see what the simplified solution teaches you. Often the real solution is the simple one plus a tweak, and you'd never have seen it by staring at the full complexity. This is how most hard algorithm problems actually get solved, and it works for system design and debugging too.

**Make it work, make it right, make it fast, in that order.** Get a correct solution first, even an ugly one. Then clean it up so it's maintainable. Only then optimize, and only if measurement says you need to. Premature optimization burns time making fast the thing that didn't need to be fast, while the actual bottleneck sits untouched. Correctness first buys you a baseline to compare against and something that ships if you run out of time.

**Know when to stop.** Perfect is the enemy of shipped. Part of senior judgment is recognizing the point of diminishing returns, where more polish costs more than it's worth, and the solution that's good enough today beats the perfect one next month. The flip side is recognizing when "good enough" is actually a trap that'll cost ten times more later. Telling those two apart is judgment, and it's most of what experience buys you.

**The loop that ties it together:** understand, plan, do, reflect. The reflect step is the one people skip and the one that compounds. After you solve something, spend a minute on what worked, what you'd do differently, and what you learned. That's the difference between ten years of experience and one year repeated ten times.

**What's changed.** With AI tools making code cheap to write, the bottleneck has moved to the thinking. A clear statement of the goal, constraints, and what done looks like is now the most valuable thing you can hand an assistant, because it builds exactly what you describe, fast. Use cheap prototypes to compare real options. And solve some hard problems yourself on purpose, so the skill doesn't fade.

---

## Closing Note

The original image had it right: stop worrying about which language is best. Every item on this list transfers across every language you'll ever use. A senior engineer who understands data access patterns, can design a system that survives its own success, debugs methodically, and actually thinks before coding is valuable in any stack. The syntax is the easy part and always was. In 2026, with AI writing more of the syntax for us, that's more obvious than ever.

Pick the section you're rustiest on, go deep, and come back to the rest as you need them. None of this is learned once. It's all kept sharp through use.
