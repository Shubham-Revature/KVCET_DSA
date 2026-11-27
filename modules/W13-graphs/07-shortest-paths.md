# Shortest Paths: Dijkstra's Algorithm and Edge Relaxation

---

## Learning Objectives

By the end of this topic, you will be able to:

- Differentiate the **Single-Source Shortest Path (SSSP)** problem across **Unweighted Graphs (BFS)**, **Non-Negative Weighted Graphs (Dijkstra)**, and **Negative Weighted Graphs (Bellman-Ford)**.
- Define and execute **Edge Relaxation**: conditionally improving the shortest known path to vertex $v$ via intermediate vertex $u$.
- Implement **Dijkstra's Algorithm** using a **Min-Heap (`heapq`)** in optimal $O((V + E) \log V)$ time on Adjacency Lists.
- Reconstruct the optimal shortest path sequence from source to destination using a `parent` predecessor map.
- Prove why Dijkstra's greedy choice property **fails on graphs with negative edge weights**.
- Compare the operational trade-offs of **Min-Heap Dijkstra ($O((V + E) \log V)$)** on sparse graphs versus **Array-Based Dijkstra ($O(V^2)$)** on dense graphs.

---

## Overview

In [03-breadth-first-search.md](03-breadth-first-search.md), we proved that Breadth-First Search (BFS) computes the shortest path in unweighted graphs where every edge has a uniform cost of $1$.

In real-world networks, however, connections are rarely uniform:
- In Google Maps or road networks, highways have high speed limits, while mountain roads have physical delays. A route containing 3 short highway segments may take 20 minutes, while a direct single-edge route over a mountain might take 3 hours!
- In cloud networking and CDN routing, internet routes have varying latencies and financial bandwidth costs.

A path with fewer edges is not necessarily shorter when edges have **weights**.

Published in 1959 by Edsger W. Dijkstra, **Dijkstra's Algorithm** solves the Single-Source Shortest Path (SSSP) problem on weighted graphs with non-negative edge weights. By combining graph traversals with our **Min-Heap Priority Queue** from [Week 12](../W12-heaps-tries/02-priority-queues.md), Dijkstra's algorithm greedily expands the shortest distance frontier in optimal $O((V + E) \log V)$ time.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Single-Source Shortest Path (SSSP)** | Finding the minimum weight path from a single fixed source vertex to all other reachable vertices. |
| **Edge Relaxation** | The operation of testing whether going through vertex $u$ improves the current shortest path to vertex $v$: $d[v] = \min(d[v], d[u] + w(u, v))$. |
| **Dijkstra's Algorithm** | A greedy algorithm that computes SSSP on graphs with non-negative edge weights using a priority queue. |
| **Distance Table (`dist`)** | A dictionary or array storing the current shortest known distance from the source to every vertex. |
| **Stale Heap Entry** | An older, superseded tuple `(dist, u)` in the min-heap that is skipped because a shorter path to $u$ was already processed. |
| **Negative Weight Cycle** | A cycle whose total edge weight sum is negative, causing shortest path distances to spiral to $-\infty$. |

---

## 1. The Shortest Path Problem Spectrum

The choice of shortest path algorithm depends on edge weights and graph topology:

| Algorithm | Edge Weights Allowed | Source / Target Scope | Time Complexity | Best Suited For |
|---|---|---|---|---|
| **Breadth-First Search (BFS)** | Unweighted (all weights = 1) | Single-Source (SSSP) | $\Theta(V + E)$ | Unweighted networks, minimum hops |
| **DAG Shortest Path** | Any weights (even negative), **No Cycles** | Single-Source (SSSP) | $\Theta(V + E)$ | Topological Sort + linear relaxation |
| **Dijkstra's Algorithm** | **Non-Negative weights only** ($w \ge 0$) | Single-Source (SSSP) | $\Theta((V + E) \log V)$ | GPS routing, network latency |
| **Bellman-Ford Algorithm** | Arbitrary weights (detects negative cycles) | Single-Source (SSSP) | $\Theta(V \times E)$ | Financial arbitrage, distance-vector routing |
| **Floyd-Warshall Algorithm** | Arbitrary weights (no negative cycles) | All-Pairs (APSP) | $\Theta(V^3)$ | Dense distance matrices across all pairs |

---

## 2. The Core Mechanism: Edge Relaxation

The cornerstone of shortest path algorithms is **Edge Relaxation**.

Suppose $d[u]$ represents the shortest distance currently known from the source to vertex $u$. If an edge $(u, v)$ has weight $w(u, v)$, the path from source $\to u \to v$ has total distance:
$$\text{candidate\_distance} = d[u] + w(u, v)$$

If this candidate distance is smaller than the current shortest known distance $d[v]$, we **relax the edge** by updating $d[v]$ and setting $u$ as $v$'s predecessor:

```text
Before Relaxation:
      d[u] = 5                  w(u, v) = 4
       [ u ] --------------------------------> [ v ] (d[v] = 12)
Candidate path via u: 5 + 4 = 9 < 12!

After Relaxation:
       [ u ] --------------------------------> [ v ] (d[v] = 9, parent[v] = u)
The shortest path to v has been tightened!
```

```python
def relax(u, v, weight, dist, parent):
    if dist[u] + weight < dist[v]:
        dist[v] = dist[u] + weight
        parent[v] = u
        return True
    return False
```

---

## 3. Dijkstra's Algorithm (Min-Heap Implementation)

Dijkstra's algorithm greedily expands from the source by always selecting the **unvisited vertex with the smallest tentative distance**.

### Step-by-Step Algorithm:
1. Initialize a distance table `dist`:
   - $\text{dist}[\text{source}] = 0$
   - $\text{dist}[v] = \infty$ for all other vertices $v \ne \text{source}$.
2. Initialize a predecessor dictionary: $\text{parent} = \{\text{source}: \text{None}\}$.
3. Initialize a Min-Heap Priority Queue `pq` storing tuples: `(distance, vertex)`.
   - Push the source: `heapq.heappush(pq, (0, source))`.
4. While `pq` is not empty:
   - Pop the tuple with the smallest distance: `(curr_dist, u) = heapq.heappop(pq)`.
   - **Stale Entry Check:** If `curr_dist > dist[u]`, this is an outdated entry from a previously relaxed path. Skip it immediately!
   - For each adjacent neighbor `(v, weight)` of $u$:
     - If $\text{dist}[u] + \text{weight} < \text{dist}[v]$:
       - Update $\text{dist}[v] = \text{dist}[u] + \text{weight}$.
       - Update $\text{parent}[v] = u$.
       - Push the updated distance into the heap: `heapq.heappush(pq, (dist[v], v))`.
5. Return `dist` and `parent`.

```text
Sample Graph Trace from Source 0:
Edges: (0->1, 4), (0->2, 2), (2->1, 1), (1->3, 5), (2->3, 8), (2->4, 10), (3->4, 2)

Initial: dist = {0: 0, 1: inf, 2: inf, 3: inf, 4: inf}, pq = [(0, 0)]
Step 1: Pop (0, 0). Relax neighbors of 0:
        v=1: 0 + 4 = 4 < inf -> dist[1] = 4, push (4, 1)
        v=2: 0 + 2 = 2 < inf -> dist[2] = 2, push (2, 2)
        dist = {0: 0, 1: 4, 2: 2, 3: inf, 4: inf}

Step 2: Pop (2, 2) [smallest in pq]. Relax neighbors of 2:
        v=1: 2 + 1 = 3 < 4 (current dist[1]!) -> dist[1] = 3, push (3, 1)
        v=3: 2 + 8 = 10 < inf -> dist[3] = 10, push (10, 3)
        v=4: 2 + 10 = 12 < inf -> dist[4] = 12, push (12, 4)

Step 3: Pop (3, 1) [node 1 via 2]. Relax neighbors of 1:
        v=3: 3 + 5 = 8 < 10 (current dist[3]!) -> dist[3] = 8, push (8, 3)

Step 4: Pop (4, 1) [STALE entry for node 1]. 4 > dist[1] (3) -> Discard!

Step 5: Pop (8, 3). Relax neighbors of 3:
        v=4: 8 + 2 = 10 < 12 -> dist[4] = 10, push (10, 4)

Final Shortest Distances: {0: 0, 1: 3, 2: 2, 3: 8, 4: 10}
```

---

## 4. Complexity Analysis: Why $O((V + E) \log V)$?

When implemented with an Adjacency List and a Binary Min-Heap (`heapq`):
1. **Vertex Extractions (`heappop`):** Every vertex is extracted at most once as the true minimum. Each pop takes $O(\log |V|)$ time. Across all vertices:
   $$O(V \log V)$$
2. **Edge Relaxations (`heappush`):** In the worst case, every edge $(u, v)$ can trigger an update that pushes a new tuple onto the heap. Each push takes $O(\log |V|)$ time. Across all edges:
   $$O(E \log V)$$
3. Combining vertex extractions and edge relaxations yields the total asymptotic runtime:
   $$\text{Total Time} = \Theta((V + E) \log V)$$

### Memory Complexity: $O(V + E)$
- The distance table and predecessor map store $|V|$ entries: $O(V)$.
- The min-heap contains at most $|E|$ entries due to multiple relaxations: $O(E)$.
- Adjacency list representation: $O(V + E)$.
- Total auxiliary space is strictly bounded by $O(V + E)$.

---

## 5. Why Dijkstra Fails on Negative Edge Weights

Dijkstra's algorithm relies on a **greedy invariant**: once a vertex $u$ is popped from the min-heap, its shortest distance $\text{dist}[u]$ is assumed to be **permanently finalized** and can never decrease.

This assumption holds **if and only if all edge weights are non-negative ($w \ge 0$)**:
- Adding a non-negative edge to an existing path can only increase or maintain the total path length.
- Therefore, no subsequent path through other unvisited vertices could ever loop around and reach $u$ with a smaller distance.

### The Negative Weight Counterexample

Consider the directed graph below with a negative edge weight:

```text
               ( 2 )
        [ S ] ------> [ A ]
          \            ^
           \ (5)      / (-4)  (Negative weight!)
            v        /
             [ B ] -+
```

1. Start at $S$: $\text{dist}[S] = 0$, $\text{dist}[A] = \infty$, $\text{dist}[B] = \infty$.
2. From $S$, relax neighbors:
   - $\text{dist}[A] = 2$ (via direct edge $S \to A$)
   - $\text{dist}[B] = 5$ (via direct edge $S \to B$)
3. Next, Dijkstra pops the minimum: **Vertex $A$ with distance 2**.
4. In the **textbook version of Dijkstra's algorithm**, popped nodes are permanently marked in a `visited` set and never reopened:
   - $A$ is finalized at $\text{dist}[A] = 2$.
5. Next, Vertex $B$ is popped with distance 5.
   - It relaxes edge $B \to A$: $\text{dist}[B] + (-4) = 5 - 4 = \mathbf{1}$.
   - Because the textbook algorithm already finalized $A$, it ignores this shorter path, returning the incorrect distance $\text{dist}[A] = 2$.

If an implementation instead allows re-relaxing finalized nodes (re-pushing them to the heap whenever a smaller distance is found), it will correct $A$ to 1 in this small DAG. However, this breaks the $O((V + E) \log V)$ time guarantee:
- On worst-case graphs with negative edges, re-pushing can trigger exponential re-relaxations ($O(2^V)$).
- If the graph contains a **negative weight cycle** (a cycle whose sum of weights is negative), re-relaxations continue infinitely, crashing the program in an infinite loop!

**Rule:** If a graph contains negative edge weights, **Dijkstra's algorithm cannot be used**. You must use the **Bellman-Ford Algorithm** ($O(V \times E)$), which handles negative edges and detects negative cycles.

---

## 6. Complete Python Implementation

Below is a complete implementation of Dijkstra's Algorithm with path reconstruction:

```python
import heapq
from collections import defaultdict


def dijkstra(adj, source, all_vertices):
    """
    Computes single-source shortest paths using Dijkstra's Algorithm.
    adj maps: u -> list of (v, weight) tuples.
    Returns (dist, parent).
    Time Complexity: O((V + E) log V)
    Auxiliary Space: O(V + E)
    """
    dist = {v: float("inf") for v in all_vertices}
    parent = {v: None for v in all_vertices}

    dist[source] = 0
    # Min-Heap stores tuples: (distance, vertex)
    pq = [(0, source)]

    while pq:
        curr_dist, u = heapq.heappop(pq)

        # Stale Entry Check: skip if a shorter path to u was already processed
        if curr_dist > dist[u]:
            continue

        for v, weight in adj.get(u, []):
            new_dist = curr_dist + weight
            if new_dist < dist[v]:
                dist[v] = new_dist
                parent[v] = u
                heapq.heappush(pq, (new_dist, v))

    return dist, parent


def get_shortest_path(parent, target):
    """Reconstructs the shortest path sequence from source to target."""
    if target not in parent:
        return []

    path = []
    curr = target
    while curr is not None:
        path.append(curr)
        curr = parent[curr]

    path.reverse()
    return path
```

---

## 7. Comprehensive Verification and Edge Cases

```python
# -------------------------------------------------------------
# Test 1: Standard Weighted Graph
# -------------------------------------------------------------
# Graph:
# 0 -> (1, 4), (2, 2)
# 2 -> (1, 1), (3, 8), (4, 10)
# 1 -> (3, 5)
# 3 -> (4, 2)
graph = defaultdict(list)
edges = [
    (0, 1, 4),
    (0, 2, 2),
    (2, 1, 1),
    (1, 3, 5),
    (2, 3, 8),
    (2, 4, 10),
    (3, 4, 2)
]
for u, v, w in edges:
    graph[u].append((v, w))

vertices = [0, 1, 2, 3, 4]
distances, predecessors = dijkstra(graph, source=0, all_vertices=vertices)

# Expected shortest distances:
# 0 -> 0: cost 0
# 0 -> 2: cost 2
# 0 -> 2 -> 1: cost 2 + 1 = 3 (better than direct 0 -> 1 of cost 4!)
# 0 -> 2 -> 1 -> 3: cost 3 + 5 = 8 (better than 0 -> 2 -> 3 of cost 10!)
# 0 -> 2 -> 1 -> 3 -> 4: cost 8 + 2 = 10 (better than 0 -> 2 -> 4 of cost 12!)
assert distances[0] == 0
assert distances[1] == 3
assert distances[2] == 2
assert distances[3] == 8
assert distances[4] == 10

# Path reconstruction to node 4:
path_to_4 = get_shortest_path(predecessors, target=4)
assert path_to_4 == [0, 2, 1, 3, 4]


# -------------------------------------------------------------
# Test 2: Unreachable Target in Disconnected Graph
# -------------------------------------------------------------
vertices_with_isolated = [0, 1, 2, 3, 4, 99]
dist_iso, parent_iso = dijkstra(graph, source=0, all_vertices=vertices_with_isolated)
assert dist_iso[99] == float("inf")
assert parent_iso[99] is None


# -------------------------------------------------------------
# Test 3: Multiple Equal Paths (Tie-Breaking)
# -------------------------------------------------------------
# 0 -> 1 (cost 5), 0 -> 2 (cost 5), 1 -> 3 (cost 5), 2 -> 3 (cost 5)
tie_graph = defaultdict(list)
tie_graph[0].append((1, 5))
tie_graph[0].append((2, 5))
tie_graph[1].append((3, 5))
tie_graph[2].append((3, 5))

tie_dist, _ = dijkstra(tie_graph, 0, [0, 1, 2, 3])
assert tie_dist[3] == 10


# -------------------------------------------------------------
# Test 4: Single Node Graph
# -------------------------------------------------------------
solo_dist, solo_parent = dijkstra({}, 42, [42])
assert solo_dist[42] == 0
assert get_shortest_path(solo_parent, 42) == [42]

print("All Dijkstra Shortest Path algorithms and assertions verified successfully!")
```

---

## 8. Common Pitfalls and Clarifications

### 1. Forgetting the Stale Entry Check (`curr_dist > dist[u]`)
Because Python's standard `heapq` does not support an explicit `decrease_key` operation, when a shorter path to a vertex is discovered, we simply push a new tuple `(new_dist, v)` into the heap. The older, longer distance remains inside the heap.
```python
# Stale entry check:
if curr_dist > dist[u]:
    continue  # Discard outdated entry!
```
If you omit this check, the algorithm will re-explore neighbors of $u$ multiple times, degrading performance on dense graphs.

### 2. Assuming Dijkstra Finds Shortest Paths by Edge Count
Dijkstra finds the path with the **minimum total weight sum**, not the minimum number of edges. A path with 10 edges totaling weight 15 will be preferred over a 1-edge path of weight 20. If all weights are 1, use BFS instead.

---

## Key Takeaways

- **Dijkstra's Algorithm** solves the Single-Source Shortest Path problem on graphs with **non-negative edge weights**.
- Operates via **Edge Relaxation**: $d[v] = \min(d[v], d[u] + w(u, v))$.
- Using an Adjacency List and Min-Heap (`heapq`), Dijkstra runs in optimal **$O((V + E) \log V)$ time**.
- **Fails on negative edge weights** due to its greedy finalization invariant (which requires Bellman-Ford).
- In [08-graphs-practice.md](08-graphs-practice.md), we synthesize **BFS**, **DFS**, **Topological Sort**, **Union-Find**, and **Dijkstra** across a curated lab practice set.
