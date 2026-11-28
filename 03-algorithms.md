# Algorithms: Deep Dive

Most production code is not clever algorithms, and that's healthy. But the thinking behind them is exactly what you reach for when the naive approach is too slow, and it's still what interviews probe hardest. This deep dive covers complexity analysis properly, then the patterns that actually recur, with the goal of recognizing which one a problem is wearing as a costume.

A note for 2026-2027: an AI assistant can now spit out a correct sliding window or Dijkstra in seconds. That hasn't made this material less useful. It's made recognition more valuable than recall. You need to know that a problem is a binary search on the answer so you can ask for the right thing, spot when the assistant picked an O(n²) approach for a million rows, and explain the solution when someone asks you why it works.

## Complexity analysis, properly

Big O describes how an algorithm **scales**, not how fast it runs. It's the shape of the curve as input grows, with constants and lower-order terms dropped because they stop mattering at scale.

The crucial nuance senior engineers should hold: **Big O is for the architecture decision, constant factors are for the hot path.** An O(n²) algorithm can beat an O(n log n) one for small n, because the constant factors and cache behavior dominate when n is tiny. This is why real sort implementations switch to insertion sort for small subarrays. So always know both: the asymptotic class tells you what happens at 100x scale, the constants tell you what happens right now.

A few subtleties people forget:

- **Best, average, and worst case differ.** Quicksort is O(n log n) average but O(n²) worst case. Hash map lookup is O(1) average but O(n) worst case under adversarial collisions. Know which case matters for your situation, because a worst case you can trigger is a denial-of-service vector.
- **Amortized analysis** spreads occasional expensive operations across many cheap ones. Dynamic array append is O(1) amortized despite occasional O(n) resizes. Amortized is a real guarantee over a sequence of operations, distinct from average case.
- **Space complexity is half the picture** and often ignored. A solution that's fast but allocates O(n) extra memory may lose to a slower in-place one when memory is the constraint. Recursion uses stack space proportional to its depth, which is easy to forget.

## Sorting: know the landscape, not the implementations

You will almost never implement a sort. You should know the landscape so you can reason about library behavior:

- **Comparison sorts** are bounded at O(n log n) in the worst case. That's a proven lower bound, not a current limitation. Merge sort (stable, O(n) extra space), quicksort (in place, fast in practice, O(n²) worst case), and heapsort (O(n log n) guaranteed, poor cache behavior) are the classics.
- **Stable** sorts preserve the relative order of equal elements, which matters when you sort by one key then another. Know whether your language's sort is stable (Python's and Java's object sort are; many C++ `sort` implementations are not, that's what `stable_sort` is for).
- **Non-comparison sorts** like counting sort and radix sort beat the O(n log n) bound by exploiting structure (small integer ranges), running in linear time. Niche but powerful when applicable.

The practical skill is knowing that sorting is O(n log n), and that sorting first often unlocks a linear or two-pointer solution to what looked like a quadratic problem.

## The patterns that actually recur

### Two pointers and sliding window

If you're writing a nested loop over the same array, stop and ask whether two indices moving cleverly would do it in one pass.

**Two pointers** from opposite ends solves "find a pair summing to target in a sorted array," "is this a palindrome," "container with most water." Two pointers moving the same direction at different speeds detects cycles (Floyd's algorithm) and finds midpoints.

**Sliding window** maintains a contiguous range and expands or contracts it, solving "longest substring without repeating characters," "smallest subarray with sum at least K," and most "longest/shortest contiguous range satisfying a property" problems in O(n) instead of O(n²).

```python
# Longest substring without repeating characters, O(n)
def longest_unique(s):
    seen = {}
    start = best = 0
    for end, ch in enumerate(s):
        if ch in seen and seen[ch] >= start:
            start = seen[ch] + 1     # shrink window past the duplicate
        seen[ch] = end
        best = max(best, end - start + 1)
    return best
```

### Binary search, beyond sorted arrays

Everyone knows binary search on a sorted array. The level-up is recognizing it whenever the answer space is **monotonic**: there's a threshold below which everything fails and above which everything succeeds. Then you can binary search the answer itself, even with no array in sight.

"What's the smallest ship capacity that delivers all packages within D days?" is a binary search on capacity. "What's the minimum time for these workers to finish?" is a binary search on time. The pattern: define a feasibility check `canDo(x)` that's monotonic, then binary search for the boundary. Recognizing this turns many "optimization" problems into a check plus a search.

```python
def min_feasible(lo, hi, can_do):
    while lo < hi:
        mid = (lo + hi) // 2
        if can_do(mid):
            hi = mid            # mid works, try smaller
        else:
            lo = mid + 1        # mid fails, go bigger
    return lo
```

### Recursion, memoization, and dynamic programming

These are one idea seen from three angles, and the way to get them right is to build up in order rather than jumping to the table:

1. Write the **brute-force recursion** that's obviously correct. Define the problem in terms of smaller subproblems.
2. Notice it **recomputes the same subproblems**. Cache the results keyed by the inputs. That's **top-down DP (memoization)**, and it's usually a one-line change.
3. If you want, flip it to fill a table from base cases upward. That's **bottom-up DP**, which avoids recursion overhead and sometimes lets you reduce space.

```python
# Fibonacci shows the whole arc
# Brute force: exponential, recomputes constantly
def fib_slow(n):
    return n if n < 2 else fib_slow(n-1) + fib_slow(n-2)

# Memoized: linear, same recursion plus a cache
from functools import cache   # Python 3.9+, same as lru_cache(maxsize=None)
@cache
def fib_memo(n):
    return n if n < 2 else fib_memo(n-1) + fib_memo(n-2)

# Bottom-up: linear time, constant space
def fib_dp(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

The mistake people make is trying to write the table first. Don't. Start with the recursion you trust, prove it works on small cases, then optimize. The hard part of DP is finding the recurrence (the state and the transition), and that's much easier to see in recursive form.

### Backtracking

Backtracking is recursion that explores choices, undoing each one before trying the next. It's the engine behind permutations, combinations, subsets, Sudoku solvers, N-queens, and constraint satisfaction. The pattern: make a choice, recurse, undo the choice. The art is **pruning**: detecting dead-end branches early so you don't explore them. A backtracking solution that prunes aggressively can solve problems that look exponentially hopeless.

### Greedy, and why it's dangerous

A greedy algorithm makes the locally optimal choice at each step, hoping it leads to a global optimum. It's seductive because it's simple, and wrong more often than you'd hope.

Greedy works only when a locally optimal choice is **provably** globally optimal. Interval scheduling (always pick the earliest-finishing compatible interval), Huffman coding, and Dijkstra's algorithm are correct greedy algorithms with proofs behind them. Making change with arbitrary coin denominations is a classic case where greedy fails. So when you reach for greedy, test it against a small adversarial example before trusting it, and ideally know the proof. If you can't argue why the local choice is safe, assume it isn't.

## Graph algorithms

Most graph interview problems are one of these wearing a costume:

- **BFS (breadth-first search)** uses a queue, explores level by level, and finds the **shortest path in an unweighted graph** (fewest hops). Also good for "what's reachable within K steps."
- **DFS (depth-first search)** uses a stack or recursion, goes deep before wide, and answers "is there a path," finds connected components, detects cycles, and produces topological orderings.
- **Topological sort** orders a directed acyclic graph so every edge points forward. It's how you resolve dependencies: build order, task scheduling, course prerequisites. If a topological sort is impossible, you have a cycle.
- **Dijkstra's algorithm** finds shortest paths with **non-negative weighted** edges, using a priority queue to always expand the closest unvisited node. For graphs with negative edges, you need Bellman-Ford.
- **Union-Find (disjoint set union)** tracks connected components with near-constant-time union and find operations. It's the cleanest tool for "are these two connected," cycle detection in undirected graphs, and Kruskal's minimum spanning tree. Underrated and worth having in your back pocket.

```python
# BFS shortest path in an unweighted graph
from collections import deque
def shortest_hops(graph, start, goal):
    queue = deque([(start, 0)])
    seen = {start}
    while queue:
        node, dist = queue.popleft()
        if node == goal:
            return dist
        for nxt in graph[node]:
            if nxt not in seen:
                seen.add(nxt)
                queue.append((nxt, dist + 1))
    return -1
```

## Bit manipulation and other tools

Worth knowing exist, useful occasionally:

- **Bit tricks**: `x & (x - 1)` clears the lowest set bit, `x & -x` isolates it, XOR finds the single non-duplicated element, bitmasks compactly represent sets for DP over subsets.
- **Prefix sums** precompute cumulative totals so any range sum is O(1), turning repeated range queries from O(n) each into O(1).
- **Hashing for strings** (rolling hashes) enables fast substring search and comparison.
- **Approximate nearest neighbor search** is the algorithm behind semantic search and retrieval for AI features. Exact nearest neighbor in high dimensions is basically a linear scan, so ANN algorithms (HNSW, IVF, covered in the data structures deep dive) accept a small chance of missing the best match to get answers in milliseconds. It's a good reminder that "approximately right, fast" is often the correct engineering answer.

## How to actually approach an algorithm problem

1. Restate the problem and confirm the constraints. The size of n tells you the target complexity. n up to a million rules out O(n²). n up to twenty suggests exponential is fine.
2. Find a brute-force solution that's clearly correct. A correct slow answer beats a fast wrong one, and it's your baseline.
3. Identify the bottleneck and ask which pattern attacks it. Repeated subproblems point to DP. A sorted-able input points to two pointers or binary search. A monotonic answer space points to binary search on the answer.
4. Refine, then check edge cases: empty, single element, all-same, maximum size, duplicates.

The recognition is the skill. The patterns are few, and most problems are a combination of two of them. The more problems you see, the faster the costume comes off.

## Algorithm interviews in 2026

The format is in flux. Some companies still run classic whiteboard or shared editor rounds with no tools. Others now allow an AI assistant in the interview and watch how you use it. A few have moved toward practical rounds: debug this code, extend this small project, review this pull request.

What's constant across all of them is that the interviewer is grading your thinking, not your typing. Say the brute force out loud, name the pattern, state the complexity, and walk through an edge case before you run anything. If you're allowed an assistant, treat it like a junior pair: tell it exactly what you want, then read what it gives you as if you have to defend it, because you do.
