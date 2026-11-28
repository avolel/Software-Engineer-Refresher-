# Databases: Deep Dive

This is the refresher most senior engineers actually need, because ORMs let you go years without thinking about what's underneath, and then a slow query ticket or a corrupted-data incident drags you back. This goes deep on indexes, transactions, the relational model, and how to choose and operate a data store, because these are the decisions with the longest blast radius.

## Indexes: the highest-leverage thing to understand

An index is a separate sorted data structure (almost always a B-tree) that lets the database find rows without scanning the whole table. Without an index, finding rows matching a condition means reading every row, a **full table scan**, which is O(n) and fine for hundreds of rows and catastrophic for hundreds of millions.

The B-tree matters specifically because it's shallow and wide: each node holds many keys and maps to a disk page, so finding any value takes only a handful of disk reads even in a huge table. That's why a B-tree index turns an O(n) scan into an O(log n) lookup.

The cost is real and worth stating clearly:

- Indexes **slow down writes**, because every insert, update, and delete must also update every relevant index.
- Indexes **take storage**, sometimes a lot.

So the two failure modes are missing an index on a column you filter or join by (slow reads), and having so many that writes crawl (slow writes). The balance is per-table and depends on your read/write ratio.

### Reading the query plan

The single most valuable database skill is reading `EXPLAIN` (and `EXPLAIN ANALYZE`, which actually runs the query and reports real timings). The plan tells you whether your query uses an index or scans the table, how many rows it estimates, and where the time goes. When you see `Seq Scan` (Postgres) or `type: ALL` (MySQL) on a large table in a query that should be selective, you've found your problem. Learn to read these and you'll fix most slow-query tickets you ever get.

### Composite index order matters

An index on `(a, b)` is sorted by `a` first, then `b` within each `a`. So it accelerates queries filtering on `a`, or on `a` and `b` together, but usually **not** `b` alone. The phone-book analogy: a directory sorted by last name then first name is useless for finding everyone named "James." Put the most selective and most frequently filtered column first, and order the rest by how queries use them. This "leftmost prefix" rule is the thing people most often get wrong about composite indexes.

One update: PostgreSQL 18 (released September 2025) added **skip scan** for B-tree indexes, which MySQL has had since 8.0. If the leading column has only a few distinct values (say `status` with five options), the planner can now jump through each value of `a` and use the index for a filter on `b` alone. It's a nice safety net, not a reason to stop thinking about column order. With a high cardinality leading column, skip scan doesn't help and the old rule applies in full.

### Other index types worth knowing

- **Covering index**: includes every column a query needs, so the database answers from the index alone without touching the table. A big win for hot queries.
- **Partial index**: indexes only rows matching a condition (for example, only active users), saving space and write cost when you only ever query that subset.
- **Unique index**: enforces uniqueness and accelerates lookups at once.
- **Hash index**: O(1) equality lookups but no range queries, useful in narrow cases.
- **Vector index**: HNSW or IVF indexes over embedding columns for similarity search (see the data structures deep dive). In Postgres this is the pgvector extension, and for most teams it's enough. You don't need a separate vector database until you've outgrown the one you already run.

### Primary keys: UUIDv7 over UUIDv4

Random UUIDs (v4) are popular as primary keys because any service can generate them without asking the database. The problem is that they're random, so every insert lands at a random spot in the B-tree index. That scatters writes across pages, hurts caching, and bloats the index. **UUIDv7**, standardized in RFC 9562 (2024), puts a timestamp in the first bits, so new IDs sort roughly in creation order and inserts land at the end of the index like an auto-increment would. PostgreSQL 18 ships a built-in `uuidv7()` function. If you're starting a new table in 2026 and want UUIDs, use v7.

## Transactions and ACID, in plain terms

A transaction groups operations so they succeed or fail as a unit. ACID names the four guarantees:

- **Atomicity**: all or nothing. A transfer that debits one account and credits another either does both or neither, never just the debit.
- **Consistency**: the database moves from one valid state to another, with all constraints (foreign keys, checks, uniqueness) holding before and after.
- **Isolation**: concurrent transactions don't corrupt each other. This is the one you'll actually wrestle with.
- **Durability**: once committed, the data survives a crash, because it's been written to durable storage (typically a write-ahead log).

### Isolation levels and the anomalies they prevent

Isolation is a dial trading correctness against concurrency. The standard levels, weakest to strongest, each prevent more anomalies but cost more throughput and risk more lock contention and deadlocks:

- **Read uncommitted**: can read another transaction's uncommitted changes (a **dirty read**). Almost never what you want.
- **Read committed**: only sees committed data, but the same query run twice in one transaction can return different results if another transaction commits in between (a **non-repeatable read**). This is the default in Postgres and Oracle.
- **Repeatable read**: a given row read twice gives the same value, but new rows matching your query can still appear (a **phantom read**). The default in MySQL's InnoDB.
- **Serializable**: behaves as if transactions ran one at a time. The strongest guarantee, the most contention.

The senior move is knowing your database's default and asking, for money-moving or invariant-critical code, whether it's strong enough. A common subtle bug: assuming repeatable reads under read-committed isolation and getting inconsistent data within a single transaction.

### MVCC and locking

Most modern databases use **MVCC (multi-version concurrency control)** so that readers don't block writers and writers don't block readers. Each transaction sees a consistent snapshot of the data as of when it started, and the database keeps multiple versions of rows to make that work. This is why a long-running read in Postgres doesn't lock out writes, and also why long transactions cause table bloat (old versions can't be cleaned up while a transaction might still need them). Understanding MVCC explains both the good behavior and the operational gotcha.

**Deadlocks** happen when two transactions each hold a lock the other needs. The database detects this and kills one, which surfaces as a deadlock error your code must be ready to retry. The prevention is the same as in concurrency generally: acquire locks in a consistent order.

## The relational model, normalization, and its limits

Normalization organizes data to eliminate redundancy and the **update anomalies** redundancy causes. The forms, briefly: first normal form means atomic column values, second and third mean every non-key column depends on the whole key and nothing but the key. In practice, "third normal form" is shorthand for "don't duplicate data that should live in one place."

The benefit is integrity: a customer's address lives in exactly one row, so updating it can't leave inconsistent copies. The cost is joins: assembling a full picture means joining several tables, which can be expensive at read time.

**Denormalization** deliberately duplicates data to avoid those joins when you're read-heavy and the join cost hurts. The tradeoff is that you now have to keep the copies in sync, which is its own source of bugs. The sane progression: start normalized, measure, and selectively denormalize the specific hot paths that need it. Starting denormalized everywhere is how you get a data-integrity nightmare that's nearly impossible to untangle later.

## SQL vs NoSQL: the right question is "what's my access pattern"

The framing "SQL or NoSQL for scale" is usually wrong. Relational databases scale very well now, and most teams that "needed NoSQL for scale" actually needed an index and a cache. The real question is the shape of your data and how you query it:

- **Relational** (Postgres, MySQL): the safe default. Strong consistency, flexible querying, mature tooling. Choose it unless you have a specific reason not to.
- **Document stores** (MongoDB): data that's genuinely schemaless and self-contained, where each record is a nested document you fetch whole.
- **Key-value stores** (Redis, DynamoDB): simple lookups by key, caching, sessions, blazing speed, minimal query flexibility.
- **Wide-column stores** (Cassandra): massive write throughput across many machines, with query patterns you must design for up front.
- **Graph databases** (Neo4j): when relationships are the primary thing you traverse, like social graphs or recommendation engines, and join-heavy queries dominate.

Choose by access pattern, not by hype. Two more categories show up constantly in 2026:

- **Vector stores** (pgvector, or dedicated ones like Pinecone, Qdrant, Weaviate): similarity search over embeddings for search and AI retrieval. Start with the extension in the database you already have.
- **Embedded analytics** (DuckDB, SQLite): a database that runs inside your process. DuckDB in particular has become the go-to for crunching big files and analytics queries on a laptop without standing up a warehouse.

Postgres in particular has turned into the default answer for a lot of these. Between JSONB for documents, pgvector for embeddings, full text search, and a huge extension ecosystem, "just use Postgres" is good advice more often than not. And note that "NoSQL" usually means trading the relational model's flexible ad-hoc querying for scale or schema flexibility, which is a real trade with a real cost when your query needs change later.

## The pitfalls that bite in production

- **N+1 queries**: you fetch a list, then loop and lazily load a related record for each item, firing one query plus N more. It looks fine with three test rows and melts with ten thousand. Watch your ORM's lazy loading and eager-fetch related data in one query (a join or a batched load) when you know you'll need it.
- **Connection pool exhaustion**: databases handle a limited number of connections. Opening one per request without pooling, or holding connections during slow external calls, exhausts the pool and stalls everything. Use a pool, size it deliberately, and hold connections for as short a time as possible.
- **Missing transactions around multi-step changes**: if two updates must both happen, they belong in one transaction, or a crash between them leaves inconsistent state.
- **Unbounded result sets**: `SELECT *` with no limit on a table that grew to millions of rows. Always paginate, always limit.
- **Trusting the ORM blindly**: ORMs are great until they generate a pathological query. When something's slow, drop to the SQL the ORM produces and read its plan.
- **Trusting generated SQL and migrations blindly**: the same goes for queries and schema migrations an AI assistant writes. They usually run, and they can still be missing an index, lock a hot table for minutes, or quietly change the isolation behavior. Run `EXPLAIN` on generated queries, and review migrations the way you'd review anything that touches production data. Never let a tool run them against production on its own.
- **Serverless connection storms**: serverless functions and edge runtimes can open hundreds of connections in seconds. Put a pooler (PgBouncer, or your provider's built-in one) between them and the database.

## The mindset

Treat the database as a system with its own performance model, not a magic box behind an ORM. Know what an index is and read your query plans. Understand isolation well enough to pick the right level for critical paths. Normalize by default and denormalize with intent. Choose the store by how you'll query, not by what's trendy. Most database incidents trace back to ignoring one of these, and most are preventable by someone who internalized this list.
