# Practice: Graph Algorithms and Connectivity

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Solve high-frequency graph interview challenges across **BFS**, **DFS**, **Topological Sort**, **Union-Find**, and **Dijkstra's Algorithm**.
- Model 2D grid maps as implicit graphs and execute connected component flood-fills (**Number of Islands**).
- Deep copy interconnected cyclic object graphs using hash maps (**Clone Graph**).
- Solve prerequisite scheduling and circular dependency detection (**Course Schedule I & II**).
- Implement multi-source level-by-level BFS expansions (**Rotting Oranges**).
- Compute single-source shortest path latencies on weighted graphs using Dijkstra (**Network Delay Time**).
- Identify redundant cycle-causing edges using Disjoint Set Union (**Redundant Connection**).
- Validate all solutions with self-contained unit assertions covering edge cases.

---

## Overview

This lab practice module provides tested Python implementations for seven canonical algorithmic problems across Graph Theory.

These problems test the direct application of:
- Grid-to-graph modeling and in-place component marking.
- Graph cloning using visited hash maps to preserve pointer identity.
- In-degree BFS for dependency resolution.
- Simultaneous multi-source wavefront expansion.
- Priority-queue edge relaxation on weighted networks.
- Near-constant time cycle elimination with Union-Find.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Multi-Source BFS** | Initializing a BFS queue with multiple starting nodes at time 0 to simulate simultaneous outward spreading. |
| **Grid Graph** | A 2D matrix where cells are vertices and adjacent (up/down/left/right) cells share implicit edges. |
| **Deep Clone** | Creating an exact copy of a graph with identical topology and new memory references. |
| **Flood Fill** | Traversing and recoloring all connected cells of a component in a grid. |
| **Prerequisite Resolution** | Identifying a valid linear task sequence via Topological Sort. |

---

## Problem 1: Number of Islands

### Problem Statement
Given an $m \times n$ 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the number of islands.
An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically.

**Example:**
```text
grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Output: 3
```

### Algorithmic Strategy
1. Iterate over every cell $(r, c)$ in the grid.
2. When cell $(r, c) == '1'$ is encountered:
   - Increment the island counter by 1.
   - Launch a BFS or DFS flood-fill starting at $(r, c)$.
   - During traversal, sink visited land by mutating `grid[r][c] = '0'` (avoiding extra visited space).
   - Explore all 4 orthogonal directions: up, down, left, right.

```python
from collections import deque
from typing import List


def num_islands(grid: List[List[str]]) -> int:
    """
    Counts connected components in a 2D grid using BFS.
    Time Complexity: O(M * N)
    Auxiliary Space: O(min(M, N)) queue size.
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    island_count = 0

    def bfs(start_r, start_c):
        queue = deque([(start_r, start_c)])
        grid[start_r][start_c] = "0"  # Mark visited in-place

        while queue:
            r, c = queue.popleft()
            for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                    grid[nr][nc] = "0"  # Sink land immediately upon push
                    queue.append((nr, nc))

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                island_count += 1
                bfs(r, c)

    return island_count
```

---

## Problem 2: Clone Graph

### Problem Statement
Given a reference of a node in a connected undirected graph, return a **deep copy (clone)** of the graph.
Each node in the graph contains a value (`int`) and a list (`List[Node]`) of its neighbors.

### Node Definition
```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
```

### Algorithmic Strategy
We use a hash map `cloned = {original_node: new_cloned_node}` alongside BFS:
1. If `node is None`, return `None`.
2. Initialize `cloned[node] = Node(node.val)`.
3. Use a queue to traverse the original graph.
4. For each neighbor of the current node:
   - If neighbor is not in `cloned`: create its clone and push original neighbor to queue.
   - Attach `cloned[neighbor]` to `cloned[current].neighbors`.

```python
from collections import deque


def clone_graph(node: "Node") -> "Node":
    """
    Deep clones an undirected graph using BFS and a hash map.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    if not node:
        return None

    cloned = {node: Node(node.val)}
    queue = deque([node])

    while queue:
        curr = queue.popleft()

        for neighbor in curr.neighbors:
            if neighbor not in cloned:
                cloned[neighbor] = Node(neighbor.val)
                queue.append(neighbor)
            # Link cloned neighbor to cloned current
            cloned[curr].neighbors.append(cloned[neighbor])

    return cloned[node]
```

---

## Problem 3: Course Schedule (Cycle Detection)

### Problem Statement
There are a total of `num_courses` courses labeled from `0` to `num_courses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a, b]` indicates that you must take course `b` first if you want to take course `a` ($b \to a$).
Return `True` if you can finish all courses; otherwise, return `False`.

### Algorithmic Strategy
Use **Kahn's Algorithm (Topological Sort)**:
1. Build adjacency list: `b -> a` and track `in_degree[a]`.
2. Enqueue all courses with `in_degree == 0`.
3. Pop from queue and decrement neighbors' in-degrees.
4. Return `courses_processed == num_courses`.

```python
from collections import defaultdict, deque
from typing import List


def can_finish_courses(num_courses: int, prerequisites: List[List[int]]) -> bool:
    """
    Checks if a valid course schedule exists (DAG check).
    Time Complexity: O(V + E)
    Auxiliary Space: O(V + E)
    """
    adj = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        adj[prereq].append(course)
        in_degree[course] += 1

    queue = deque([c for c in range(num_courses) if in_degree[c] == 0])
    processed = 0

    while queue:
        curr = queue.popleft()
        processed += 1

        for neighbor in adj[curr]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return processed == num_courses
```

---

## Problem 4: Rotting Oranges (Multi-Source BFS)

### Problem Statement
You are given an $m \times n$ grid where:
- `0`: empty cell
- `1`: fresh orange
- `2`: rotten orange
Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten.
Return the minimum number of minutes that must elapse until no cell has a fresh orange. If impossible, return `-1`.

### Algorithmic Strategy: Multi-Source BFS
1. Scan the grid: count total `fresh` oranges, and enqueue **all rotten oranges at time 0**.
2. While queue is not empty and `fresh > 0`:
   - Increment `minutes += 1`.
   - Process the current snapshot size of the queue (`level_size = len(queue)`).
   - For each rotten orange, infect adjacent fresh oranges (`grid[nr][nc] = 2`), decrement `fresh -= 1`, and push to queue.
3. If `fresh == 0`, return `minutes`; else return `-1`.

```python
from collections import deque
from typing import List


def oranges_rotting(grid: List[List[int]]) -> int:
    """
    Calculates time to infect all oranges using Multi-Source BFS.
    Time Complexity: O(M * N)
    Auxiliary Space: O(M * N)
    """
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    # Step 1: Collect all initial rotten oranges
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))
            elif grid[r][c] == 1:
                fresh += 1

    if fresh == 0:
        return 0

    minutes = 0
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    # Step 2: Multi-source BFS level-by-level
    while queue and fresh > 0:
        minutes += 1
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2  # Infect orange
                    fresh -= 1
                    queue.append((nr, nc))

    return minutes if fresh == 0 else -1
```

---

## Problem 5: Network Delay Time (Dijkstra)

### Problem Statement
You are given a network of `n` nodes labeled `1` to `n`. You are also given `times`, a list of travel times as directed edges `times[i] = (u, v, w)`. We send a signal from a given node `k`. Return the **minimum time** it takes for all `n` nodes to receive the signal. If it is impossible, return `-1`.

### Algorithmic Strategy
1. Build adjacency list: `u -> (v, w)`.
2. Run Dijkstra's algorithm from source `k`.
3. If any node remains at $\infty$ distance, return `-1`.
4. Otherwise, the answer is the **maximum shortest distance** among all nodes: $\max(\text{dist.values()})$.

```python
import heapq
from collections import defaultdict
from typing import List


def network_delay_time(times: List[List[int]], n: int, k: int) -> int:
    """
    Finds maximum latency to reach all nodes using Dijkstra.
    Time Complexity: O((V + E) log V)
    Auxiliary Space: O(V + E)
    """
    adj = defaultdict(list)
    for u, v, w in times:
        adj[u].append((v, w))

    dist = {i: float("inf") for i in range(1, n + 1)}
    dist[k] = 0
    pq = [(0, k)]

    while pq:
        curr_dist, u = heapq.heappop(pq)
        if curr_dist > dist[u]:
            continue

        for v, weight in adj.get(u, []):
            if curr_dist + weight < dist[v]:
                dist[v] = curr_dist + weight
                heapq.heappush(pq, (dist[v], v))

    max_time = max(dist.values())
    return max_time if max_time != float("inf") else -1
```

---

## Problem 6: Redundant Connection (Union-Find)

### Problem Statement
In this problem, a tree is an undirected graph that is connected and has no cycles.
You are given a graph that started as a tree with `n` nodes labeled `1` to `n`, with one additional edge added.
Find and return the edge that can be removed so that the resulting graph is a tree of `n` nodes.

### Algorithmic Strategy
Use **Union-Find with Path Compression and Union by Rank**:
1. Iterate through edges `[u, v]`.
2. Call `union(u, v)`.
3. If `union` returns `False`, $u$ and $v$ are already connected in the same component. The edge `[u, v]` creates a cycle and is the redundant connection!

```python
from typing import List


class DSU:
    def __init__(self, size):
        self.parent = list(range(size))
        self.rank = [0] * size

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        if self.rank[rx] < self.rank[ry]:
            self.parent[rx] = ry
        elif self.rank[rx] > self.rank[ry]:
            self.parent[ry] = rx
        else:
            self.parent[ry] = rx
            self.rank[rx] += 1
        return True


def find_redundant_connection(edges: List[List[int]]) -> List[int]:
    """
    Finds cycle-causing edge using Union-Find.
    Time Complexity: O(N * alpha(N)) ~= O(N)
    Auxiliary Space: O(N)
    """
    n = len(edges)
    dsu = DSU(n + 1)
    for u, v in edges:
        if not dsu.union(u, v):
            return [u, v]
    return []
```

---

## Problem 7: Word Ladder (Shortest Transformation Sequence)

### Problem Statement
A transformation sequence from word `begin_word` to word `end_word` using a dictionary `word_list` is a sequence of words `begin_word -> s_1 -> s_2 -> ... -> s_k` such that:
- Every adjacent pair of words differs by exactly one letter.
- Every $s_i$ is in `word_list`.
Return the **number of words** in the shortest transformation sequence, or `0` if no such sequence exists.

### Algorithmic Strategy
Shortest path in an unweighted graph $\implies$ **BFS**:
1. Convert `word_list` to a hash set for $O(1)$ lookups.
2. Initialize BFS queue: `queue = deque([(begin_word, 1)])`.
3. In each step, generate all 1-letter substitutions by trying `'a'` through `'z'` for each position.
4. If a word matches `end_word`, return its distance!
5. If found in `word_set`, remove it from `word_set` (marking visited) and enqueue it.

```python
from collections import deque
from typing import List


def ladder_length(begin_word: str, end_word: str, word_list: List[str]) -> int:
    """
    Finds shortest word transformation length using BFS.
    Time Complexity: O(M^2 * N) where M is word length and N is word list size.
    Auxiliary Space: O(M * N)
    """
    word_set = set(word_list)
    if end_word not in word_set:
        return 0

    queue = deque([(begin_word, 1)])
    visited = {begin_word}

    while queue:
        word, length = queue.popleft()
        if word == end_word:
            return length

        # Try changing each character to 'a'..'z'
        for i in range(len(word)):
            original_char = word[i]
            for c in "abcdefghijklmnopqrstuvwxyz":
                if c == original_char:
                    continue
                next_word = word[:i] + c + word[i+1:]
                if next_word in word_set and next_word not in visited:
                    visited.add(next_word)
                    queue.append((next_word, length + 1))

    return 0
```

---

## Comprehensive Unit Verification

```python
# -------------------------------------------------------------
# Test 1: Number of Islands
# -------------------------------------------------------------
grid1 = [
    ["1", "1", "0", "0", "0"],
    ["1", "1", "0", "0", "0"],
    ["0", "0", "1", "0", "0"],
    ["0", "0", "0", "1", "1"]
]
assert num_islands(grid1) == 3


# -------------------------------------------------------------
# Test 2: Clone Graph
# -------------------------------------------------------------
# Triangle: 1 - 2, 2 - 3, 3 - 1
n1 = Node(1)
n2 = Node(2)
n3 = Node(3)
n1.neighbors = [n2, n3]
n2.neighbors = [n1, n3]
n3.neighbors = [n1, n2]

cloned_n1 = clone_graph(n1)
assert cloned_n1.val == 1
assert cloned_n1 is not n1  # Different memory address!
assert len(cloned_n1.neighbors) == 2
neighbor_vals = [nb.val for nb in cloned_n1.neighbors]
assert 2 in neighbor_vals and 3 in neighbor_vals


# -------------------------------------------------------------
# Test 3: Course Schedule
# -------------------------------------------------------------
assert can_finish_courses(2, [[1, 0]]) is True
assert can_finish_courses(2, [[1, 0], [0, 1]]) is False  # Cycle!


# -------------------------------------------------------------
# Test 4: Rotting Oranges
# -------------------------------------------------------------
oranges1 = [
    [2, 1, 1],
    [1, 1, 0],
    [0, 1, 1]
]
assert oranges_rotting(oranges1) == 4

# Impossible to rot isolated orange:
oranges_unreach = [
    [2, 1, 1],
    [0, 1, 1],
    [1, 0, 1]
]
assert oranges_rotting(oranges_unreach) == -1


# -------------------------------------------------------------
# Test 5: Network Delay Time (Dijkstra)
# -------------------------------------------------------------
times = [[2, 1, 1], [2, 3, 1], [3, 4, 1]]
assert network_delay_time(times, n=4, k=2) == 2
assert network_delay_time([[1, 2, 1]], n=2, k=2) == -1  # Node 1 unreachable from 2


# -------------------------------------------------------------
# Test 6: Redundant Connection (Union-Find)
# -------------------------------------------------------------
assert find_redundant_connection([[1, 2], [1, 3], [2, 3]]) == [2, 3]
assert find_redundant_connection([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]]) == [1, 4]


# -------------------------------------------------------------
# Test 7: Word Ladder (BFS)
# -------------------------------------------------------------
begin = "hit"
end = "cog"
words = ["hot", "dot", "dog", "lot", "log", "cog"]
# Shortest path: "hit" -> "hot" -> "dot" -> "dog" -> "cog" (length 5)
assert ladder_length(begin, end, words) == 5

# Target not in word list:
assert ladder_length("hit", "cog", ["hot", "dot", "dog"]) == 0

print("All Week 13 Graph practice problems passed successfully!")
```

---

## Key Takeaways

- **Grid Graph Problems:** Use in-place marking (`grid[r][c] = '0'`) to eliminate auxiliary visited memory.
- **Graph Cloning:** Maintain a dictionary `cloned = {original: copy}` to ensure cycles are preserved without duplicating nodes.
- **Topological Sorting:** Kahn's in-degree BFS is the gold standard for cycle detection in dependency scheduling.
- **Multi-Source BFS:** Enqueue all starting sources at time 0 to model simultaneous expansion.
- **Dijkstra:** Computes single-source shortest path latencies on non-negative weighted graphs in $O((V + E) \log V)$ time.
- **Union-Find:** Solves undirected dynamic connectivity and redundant cycle detection in $O(\alpha(N)) \approx O(1)$ time.
- In **Week 14 (Greedy Algorithms & Dynamic Programming)**, we culminate the course with algorithmic optimization techniques: greedy choice strategies and top-down memoization to bottom-up tabulation.
