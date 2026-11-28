# System Design: Deep Dive

System design is the discipline of making software work when there's too much traffic, too much data, or too many failures for one machine to handle gracefully. It's where senior engineers earn the title, because the problems have no single right answer, only tradeoffs you choose deliberately. This deep dive covers the building blocks and, just as importantly, a way to reason about them so you're not just reciting components.

## Start with the numbers, always

Before drawing a single box, estimate. The design for 100 requests per second and the design for 100,000 are completely different, and you can't choose between them without the numbers.

The back-of-envelope quantities to estimate:

- **Traffic**: requests per second, average and peak. Peak is often several times the average, and it's the peak that breaks things.
- **Data volume**: how much new data per day, total over a year, per-record size.
- **Read/write ratio**: a 100:1 read-heavy system (most consumer apps) is optimized completely differently from a write-heavy one (logging, telemetry).
- **Latency target**: is this a sub-100ms user-facing request or a background job that can take minutes?
- **Cost**: what does each request, each GB stored, and each GB moved between regions cost? In 2026 this belongs on the list from the start. Cloud bills get real scrutiny, and once you add LLM calls, a single request can cost cents instead of fractions of a cent. A design that works but costs ten times the budget isn't a working design.

Most bad designs come from skipping this step and then either over-engineering for scale that never arrives or under-engineering for scale that the math made obvious. Doing the estimation also signals seniority in an interview more than any buzzword does.

## Scaling: vertical, then horizontal

**Vertical scaling** is buying a bigger machine: more CPU, RAM, faster disk. It's wonderfully simple because nothing about your software changes, but it has a ceiling (machines only get so big) and remains a single point of failure. For a lot of systems, vertical scaling plus a read replica is genuinely enough, and reaching for distributed complexity before you need it is a common mistake.

**Horizontal scaling** is adding more machines. It scales effectively without limit and tolerates individual failures, but the moment you have more than one server, you inherit the hard problems of distributed systems: how to spread load, how to handle shared state, how to stay consistent. That jump is where the interesting design begins.

The enabler for horizontal scaling is the **load balancer**, which distributes incoming requests across your servers. It also health-checks them and stops routing to dead ones. A key design choice it forces: are your servers **stateless**? If each request can go to any server because no server holds session state locally, scaling is easy. If servers hold local state, you need sticky sessions or shared session storage, and you've made scaling harder. Statelessness is the property that makes horizontal scaling clean, which is why session state usually moves to a shared store like Redis.

## Caching: the first lever, and it has teeth

A cache stores the results of expensive operations so you don't redo them. It's usually the highest-impact and cheapest performance improvement available, which is why it's the first lever you pull. Layers exist everywhere: the browser, a CDN, an application-level cache like Redis, and the database's own buffer cache.

The hard part is never reading the cache. It's **invalidation**: knowing when the cached value is stale and must be refreshed. The famous quip that the two hard problems in computer science are cache invalidation and naming things is a joke for a reason.

The common pattern is **cache-aside**: check the cache, and on a miss, read from the source, populate the cache, and return. Write paths either invalidate the cached entry or update it.

The failure modes to design against:

- **Thundering herd (cache stampede)**: a popular key expires, and a thousand requests simultaneously miss and hammer the database before any of them can repopulate the cache. Mitigations include locking so only one request rebuilds the value, staggered expiry, or serving slightly stale data while one request refreshes in the background.
- **Stale reads**: invalidation was missed, so clients see old data. Sometimes acceptable (a like count), sometimes not (a price). Decide per data type how much staleness you tolerate.
- **Cache penetration**: requests for keys that don't exist bypass the cache and always hit the database. A bloom filter or caching the "not found" result helps.

The discipline: cache what's read often and changes rarely, set expiries deliberately, and know your invalidation strategy before you add the cache, not after it causes a stale-data incident.

## The CAP theorem, stated honestly

When the network partitions, meaning some nodes can't talk to others, and it will, you must choose between **consistency** and **availability**. You cannot have both during a partition. That's the whole theorem, and the honest framing is:

When a node can't reach its peers, do you refuse to answer to avoid serving possibly-wrong data (choosing **consistency**), or do you answer with whatever you have, possibly stale (choosing **availability**)?

A bank balance leans toward consistency: better to error than to show wrong money. A social media like count leans toward availability: better to show a slightly stale count than an error. There's no universally correct choice, only the right choice for that specific data. The practical world mostly lives in **eventual consistency**, where replicas converge over time and you accept brief windows of disagreement in exchange for availability and performance. Knowing which of your data can tolerate eventual consistency and which cannot is a core design judgment.

## Databases at scale: replication and sharding

**Replication** keeps copies of your data on multiple machines. It gives you read scaling (route reads to replicas) and failover (promote a replica if the primary dies). The cost is **replication lag**: a read from a replica right after a write to the primary might return stale data, because the write hasn't propagated yet. This "read your own writes" problem is a classic source of confusing bugs, like a user updating their profile and then not seeing the change.

**Sharding (partitioning)** splits data across machines by some key, so each machine holds a slice. This is how you scale writes beyond one machine's capacity. The costs are significant:

- **Cross-shard queries** become painful, because data you want to join or aggregate now lives on different machines.
- **Choosing the shard key** is a high-stakes, hard-to-reverse decision. A bad key creates **hot shards**, where one machine gets disproportionate load (sharding by country when most users are in one country, for instance).
- **Rebalancing** when you add machines is operationally complex.

Both replication and sharding are powerful and both add real operational weight. Reach for them when you've measured the need, not preemptively.

## Asynchronous processing with queues

A message queue (or stream) sits between a producer and a consumer and decouples them. The producer drops a message and moves on; the consumer processes it when ready. This buys you three things:

- **Resilience**: if the consumer is down or slow, messages wait in the queue instead of failing or blocking the producer.
- **Load smoothing**: a traffic spike fills the queue, and consumers drain it at their own pace rather than being overwhelmed.
- **Decoupling**: producer and consumer can scale, deploy, and fail independently.

The cost is that you've made part of your system **asynchronous and eventually consistent**, and you now must handle **duplicate delivery** (most queues guarantee at-least-once, not exactly-once, so make consumers idempotent) and **out-of-order delivery**. Worth it constantly, but go in knowing the bill. Common uses: sending emails, processing uploads, propagating events between services, and any work that doesn't need to happen synchronously within the request.

## Other essential pieces

- **CDN (content delivery network)**: caches static assets at edge locations near users, cutting latency and offloading your origin servers. Essential for anything global with images, video, or static files.
- **Microservices vs monolith**: microservices let teams deploy independently and scale services separately, at the cost of network calls, distributed transactions, operational complexity, and harder debugging. The strong default advice, even from microservices advocates, is to start with a well-structured monolith and extract services only when you feel specific, concrete pain. Premature microservices are a top way to make a small team miserable.
- **Observability**: at scale you can't attach a debugger, so you instrument. Metrics (numeric time series for dashboards and alerts), logs (structured, with a request ID threaded through every service so you can reconstruct one request's journey), and traces (the path of a request across services). Without these, a distributed system is a black box, and you find out about problems from users. By 2026, **OpenTelemetry** is the default way to do all three. Instrument once with the OpenTelemetry SDKs and send the data to whichever backend you use, so switching vendors doesn't mean re-instrumenting everything.
- **Failure handling**: assume everything fails. Timeouts so a slow dependency doesn't hang you, retries with exponential backoff and jitter so you don't synchronize a thundering herd, circuit breakers that stop calling a failing service to let it recover, and graceful degradation so a non-critical dependency failing degrades a feature rather than taking down the whole app.
- **Multi-region and the shared dependency problem**: the big cloud outages of the last couple of years kept teaching the same lesson. Lots of companies that thought they were resilient went down together because they all leaned on one region, or on a single control plane service inside it. Know which of your dependencies are regional, which are secretly global, and what actually happens when one disappears. Multi-region is expensive, so it's a business decision, but it should be a decision and not an assumption.
- **Durable execution**: for long running, multi-step processes (an order that waits on payment, shipping, and an email), workflow engines like Temporal, AWS Step Functions, or similar tools persist each step so a crash resumes where it left off instead of starting over or leaving things half done. If you're hand rolling state machines with retry tables and cron jobs, it's worth a look.

## Designing with LLMs in the system

In 2026 a lot of systems have a call to a large language model somewhere in the request path. Treat it like any other external dependency, with a few traits that make it unusual:

- **It's slow.** Seconds, not milliseconds. Stream responses to users so they see progress, and move anything that doesn't need to be live into a background job behind a queue.
- **It's expensive and rate limited** by tokens as well as requests. Cache what you can (identical prompts, and provider side prompt caching for long shared context), route simple tasks to smaller and cheaper models, and set per user budgets.
- **It's non-deterministic.** The same input can give different output, so your design needs validation on the output (schemas, structured output modes, checks before acting) rather than trusting it.
- **It fails in new ways.** Besides timeouts and 5xx errors, you get wrong answers delivered confidently. Anything with real consequences (moving money, deleting data, emailing customers) deserves a human approval step or a hard rule check.
- **It needs context.** Retrieval augmented generation (RAG) means fetching relevant documents, often through a vector index, and putting them in the prompt. Now you have a search system to design, with all the freshness and permissions questions that come with it. A user should never get an answer built from documents they're not allowed to see.
- **Agents multiply all of this.** An agent that makes ten tool calls per task has ten times the latency, cost, and chances to go wrong. Put limits on steps, time, and spend, and log every action so you can reconstruct what it did.

None of this replaces the rest of this file. It's the same caching, queuing, rate limiting, and failure handling, applied to a dependency that is slower, pricier, and less predictable than most.

## A sane way to approach any design question

1. **Clarify requirements and constraints.** Functional (what it must do) and non-functional (how many users, how fast, how consistent). Don't design until you know what you're designing. Asking good questions here is half the evaluation in an interview and most of the value on the job.
2. **Estimate scale and cost.** Get the rough numbers, because they determine everything downstream.
3. **Sketch the high-level architecture.** Client, load balancer, application servers, data stores, caches, queues. Show the data flow.
4. **Go deep on the genuinely hard parts.** Usually one or two: the data model, the consistency requirement, the scaling bottleneck. Don't spread thin; show depth where it counts.
5. **Name the bottlenecks and how you'd address them.** There are always bottlenecks. Identifying yours and articulating the tradeoff in addressing them is the entire point of the exercise.

The recurring theme: every choice is a tradeoff, and seniority is choosing deliberately with the tradeoff stated out loud, rather than cargo-culting an architecture because it worked somewhere else at a scale you don't have.
