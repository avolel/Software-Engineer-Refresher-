# Data Structures: Deep Dive

The goal here is not to memorize Big O tables for an interview. It's to build the reflex of reaching for the right container instantly and knowing exactly what tradeoff you made. Every structure is an answer to "what operation do I want to be fast, and what am I willing to make slow in exchange." This goes through each one with its internals, its real-world performance, and the language standard library that implements it.

## Dynamic arrays: your default sequence

The dynamic array (`ArrayList` in Java, `vector` in C++, `list` in Python, slices in Go) is the workhorse, and it's worth understanding why it's almost always the right default even when theory suggests otherwise.

Internally it's a contiguous block of memory with a length and a capacity. Appending is O(1) **amortized**: most appends just write to the next slot, but when capacity runs out, it allocates a bigger block (typically 1.5x or 2x) and copies everything over. Averaged across many appends, the occasional expensive copy works out to constant time per append. This amortized analysis is why "append is O(1)" is true despite individual appends sometimes being O(n).

The superpower is **cache locality**. Because elements sit next to each other in memory, iterating an array is dramatically faster than iterating a linked list, often by an order of magnitude, even though both are O(n). The CPU loads whole cache lines at once, so the next elements are already there. This is why a linear scan of an array frequently beats a "smarter" pointer-chasing structure in practice.

The weakness: inserting or removing in the middle is O(n) because everything after the insertion point shifts. If you do that constantly, you might want a different structure, but measure first, because the constant factors usually favor the array anyway.

## Hash maps: the most powerful and most misused

The hash map (`HashMap`, `dict`, `unordered_map`, `map` in Go) gives average O(1) insert, lookup, and delete, which makes it the answer to an enormous fraction of problems. Understanding the internals explains its failure modes.

A hash function turns your key into an integer, which is reduced (modulo the array size) to a bucket index. To find a key, you hash it, jump to the bucket, and check. Average constant time, because you skip straight to the right spot instead of scanning.

Two keys can hash to the same bucket: a **collision**. The two common resolutions:

- **Chaining**: each bucket holds a small list of entries, and you scan that short list. Simple and what most languages historically used.
- **Open addressing**: on collision, probe to the next slot by some rule. Better cache behavior, used by many modern implementations.

The current state of the art is the **Swiss table** design, an open addressing scheme that keeps a small array of metadata bytes next to the slots and checks many of them at once with SIMD instructions. Rust's standard `HashMap` and Abseil's C++ maps use it, and Go switched its built-in `map` to Swiss tables in Go 1.24 (2025). You don't need to implement one. It's a good example of the theme in this file, though: same O(1) on paper, a lot faster in practice because of how it uses the cache.

The **load factor** (entries divided by buckets) controls performance. As it climbs, collisions rise and operations slow toward O(n). So the map resizes (doubling the bucket count and rehashing everything) when it crosses a threshold. That resize is an occasional O(n) latency spike, which matters in real-time systems where a single slow operation is unacceptable. If you know the size ahead of time, pre-sizing the map avoids the resizes.

Critical rules for keys:

- The key's hash and equality must be **stable**. If you mutate a key after inserting, its hash changes, and you can never find it again. Use immutable keys.
- Hash and equality must be **consistent**: equal objects must hash equal. In Java, override `hashCode` whenever you override `equals`, or you'll get objects that are equal but land in different buckets and appear lost.

Hash maps have **no inherent order**. If you need keys sorted, use a tree map. If you need insertion order, use an ordered variant (Python's `dict` preserves insertion order as of 3.7, Java has `LinkedHashMap`).

## Hash sets

A hash set is a hash map without values, optimized for two questions: "is this present?" and "give me the unique elements." Membership testing in O(1) and deduplication are its bread and butter. Any time you're about to write a nested loop to check whether you've seen something before, a set turns it into a single pass.

## Linked lists: smaller niche than the textbook implies

A linked list stores each element in a node holding the value and a pointer to the next node (and previous, for doubly linked). The textbook sells O(1) insertion and deletion, but with a catch the textbook understates: that O(1) only applies **if you already hold a reference to the node**. Finding the node is O(n), and the pointer chasing destroys cache locality.

In practice you reach for linked lists rarely: when you're implementing other structures (queues, adjacency lists), when you need stable references to elements that survive insertions elsewhere, or in concurrent lock-free designs. For a general sequence, the dynamic array wins almost always.

Where the linked-list idea genuinely shines is the **LRU cache**: a doubly linked list plus a hash map gives O(1) move-to-front and O(1) eviction of the least recently used item, and that combination is a classic worth knowing cold.

## Stacks, queues, and deques

These are usually built on arrays or linked lists and defined by their access discipline:

- **Stack** (LIFO): push and pop from one end. The call stack, undo history, expression evaluation, depth-first traversal, balanced-bracket checking. Anything that's naturally "last in, first out."
- **Queue** (FIFO): enqueue at the back, dequeue from the front. Task scheduling, breadth-first traversal, buffering between a fast producer and slow consumer.
- **Deque** (double-ended): push and pop from both ends. A superset that serves as either. Python's `collections.deque` is the right tool for a queue, because using a `list` as a queue is O(n) per dequeue (everything shifts).

## Trees and the importance of balance

A binary search tree keeps elements ordered: left subtree smaller, right subtree larger. This gives O(log n) search, insert, and delete, plus ordered traversal and range queries that a hash map can't do.

The catch is balance. Insert sorted data into a naive BST and it degenerates into a linked list, with everything O(n). That's why production code uses **self-balancing** trees that rotate to keep height logarithmic. You'll rarely implement these, but you should know they back your standard ordered containers:

- **Red-black trees** back `TreeMap`/`TreeSet` in Java and `std::map`/`std::set` in C++. Good balance with cheap rebalancing.
- **AVL trees** are more strictly balanced, slightly faster lookups, slightly slower writes.

Two specialized trees worth knowing:

- **B-trees and B+ trees** are the backbone of database indexes and filesystems. They're "fat" trees where each node holds many keys, which minimizes disk reads because each node maps to a disk page. When you understand why databases use B-trees (shallow trees mean few disk seeks), database indexing stops being magic.
- **Tries (prefix trees)** store strings by character, sharing common prefixes. They power autocomplete, IP routing tables, and dictionary lookups, giving you all-keys-with-prefix queries that a hash map can't.

## Heaps and priority queues

A heap is a tree (almost always stored compactly in an array) maintaining the heap property: every parent is smaller than its children (min-heap) or larger (max-heap). This gives O(1) peek at the extreme element and O(log n) insert and extract.

The priority queue is criminally underused relative to how often it's the clean answer:

- **Top K elements** from a large stream: keep a heap of size K, and you never sort the whole thing.
- **Scheduling**: always process the highest-priority task next.
- **Merging K sorted lists**, **Dijkstra's algorithm**, **median of a stream** (two heaps), and **event simulation** all lean on heaps.

Whenever a problem says "smallest," "largest," "top," "nearest," or "next to process," check whether a heap is the answer before reaching for repeated sorting.

## Graphs

A graph is nodes connected by edges, and once you see it, it's everywhere: social networks, dependencies, maps, state machines, recommendation systems. The first decision is representation, and it drives everything after:

- **Adjacency list**: each node stores a list of its neighbors. Space is proportional to edges, efficient for **sparse** graphs (most real graphs). The default.
- **Adjacency matrix**: a grid where cell (i, j) marks an edge. O(1) edge lookup but O(n²) space, worth it only for **dense** graphs or when you constantly ask "is there an edge between these two."

Get the representation right and the algorithms (covered in the algorithms deep dive) fall out naturally. Get it wrong and you fight the structure the whole way.

## Probabilistic structures: trading certainty for space

At scale you often don't need an exact answer, and giving up a little accuracy buys you enormous savings in memory.

- **Bloom filter**: answers "have I seen this?" with either "definitely not" or "probably yes," using a tiny fraction of the memory a hash set would need. Databases use them to skip disk reads for keys that aren't there, and caches use them to block lookups for keys that don't exist.
- **HyperLogLog**: estimates how many distinct items you've seen (unique visitors, distinct IPs) within a couple percent, using a few kilobytes no matter how many items there are. Redis has it built in.
- **Count-min sketch**: estimates how often each item appears in a stream, good for "top trending" and rate limiting by key.

The thing to remember is which way each one can be wrong. A Bloom filter never gives a false negative, only false positives. If your use case can live with that error, these structures are close to magic.

## Vector indexes: the newest structure in the toolbox

With AI features everywhere, a lot of teams now store **embeddings**: lists of a few hundred or thousand numbers that represent the meaning of a piece of text, an image, or a product. The question you ask of them is "which stored vectors are closest to this one?" A hash map can't do that, and a B-tree can't either, because closeness in hundreds of dimensions doesn't sort.

The answer is an **approximate nearest neighbor (ANN) index**. The one you'll meet most is **HNSW** (hierarchical navigable small world), a layered graph where search starts at a sparse top layer and zooms in. It's fast and accurate but memory hungry. **IVF** style indexes cluster the vectors first and only search the nearest clusters, trading some recall for less memory. Both are approximate on purpose: they'll occasionally miss the true nearest neighbor in exchange for answering in milliseconds instead of scanning everything.

You probably won't build one. You will choose and tune one (in Postgres with pgvector, or a dedicated vector store), and knowing it's a graph or a set of clusters under the hood explains why it uses so much memory and why recall drops when you tune it for speed.

## The decision table

| Need | Reach for | Why |
|------|-----------|-----|
| General sequence, iterate often | Dynamic array | Cache locality, O(1) append |
| Keyed lookup, any order | Hash map | O(1) average access |
| Membership / dedup | Hash set | O(1) contains |
| Sorted keys, range queries | Balanced tree map | O(log n) with ordering |
| Top K, scheduling, next-to-process | Heap | O(log n) priority access |
| LIFO behavior | Stack | Natural for recursion, undo |
| FIFO behavior | Queue / deque | Natural for BFS, buffering |
| Prefix / autocomplete | Trie | Shared-prefix queries |
| Relationships, paths | Graph (adjacency list) | Models connections directly |
| On-disk sorted lookup | B-tree | Minimizes disk reads |
| "Seen it?" at huge scale | Bloom filter | Tiny memory, no false negatives |
| Count distinct at huge scale | HyperLogLog | Fixed few KB, ~2% error |
| "Most similar to this" | Vector index (HNSW, IVF) | Fast approximate nearest neighbor |

## The senior reflex

The mark of experience isn't knowing these exist. It's that when a problem appears, the right structure suggests itself before you've finished reading the requirements, and you can immediately name what you traded away to get the fast operation you wanted. "I'll use a heap, which costs me O(log n) inserts but gives me the running minimum for free" is the kind of sentence that should come automatically. When it does, most of your code is fast by construction rather than by later optimization.
