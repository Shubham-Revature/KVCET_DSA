# Practice: Graph Algorithms and Connectivity

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Model 2D grid maps as implicit graphs and execute component flood-fills (**Number of Islands**, **Flood Fill**).
- Compute connected component statistics including maximum component area (**Max Area of Island**).
- Simulate simultaneous wavefront spread using multi-source BFS (**Rotting Oranges**).
- Find the shortest path through a binary grid maze using BFS (**Shortest Path in Binary Matrix**).
- Count connected components in graphs given as adjacency matrices (**Number of Provinces**).
- Deep copy interconnected cyclic object graphs using hash maps (**Clone Graph**).
- Compute single-source shortest path latencies on weighted networks using Dijkstra (**Network Delay Time**).
- State the time and space complexity for graph and grid traversal algorithms.

---

## Overview

This lab practice module provides tested Python implementations for eight canonical graph problems.

These problems test the direct application of:
- Grid-to-graph modeling with 4-directional and 8-directional exploration.
- In-place grid mutation vs. auxiliary visited sets.
- Connected component counting on both implicit grids and explicit adjacency matrices.
- Simultaneous multi-source wavefront expansion.
- Shortest path search on unweighted grids (BFS) and weighted graphs (Dijkstra).
- Graph cloning using visited hash maps to preserve pointer identity.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Implicit Graph** | A data structure like a 2D matrix where vertices are coordinates and edges are implied by adjacency rules. |
| **Multi-Source BFS** | Initializing a BFS queue with multiple starting nodes at time 0 to simulate simultaneous outward spreading. |
| **Flood Fill** | Traversing and recoloring all connected cells of a component in a grid. |
| **Connected Component** | A maximal group of vertices in a graph such that every pair is connected by a path. |
| **Deep Clone** | Creating an exact copy of a graph with identical topology and new memory references. |
| **Dijkstra's Algorithm** | A greedy priority-queue algorithm finding the shortest paths from a source to all nodes in a non-negative weighted graph. |

---

## Problem 1: Number of Islands

### Problem Statement
Given an $m \times n$ 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the number of islands. An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically.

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
2. When cell `grid[r][c] == "1"` is found:
   - Increment island count.
   - Launch BFS/DFS to sink the entire island by setting connected land cells to `"0"`.
   - Explore the 4 cardinal directions: up, down, left, right.

```python
from collections import deque
from typing import List


def num_islands(grid: List[List[str]]) -> int:
    """Counts connected components in a 2D grid using BFS."""
    # O(M * N) time, visits each cell at most twice. O(min(M, N)) space for the BFS queue.
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    islands = 0

    def bfs(start_r, start_c):
        queue = deque([(start_r, start_c)])
        grid[start_r][start_c] = "0"

        while queue:
            r, c = queue.popleft()
            for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                    grid[nr][nc] = "0"
                    queue.append((nr, nc))

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                islands += 1
                bfs(r, c)

    return islands
```

---

## Problem 2: Flood Fill

### Problem Statement
An image is represented by an $m \times n$ integer grid `image` where `image[i][j]` represents the pixel value. You are also given three integers `sr`, `sc`, and `color`. You should perform a flood fill on the image starting from the pixel `image[sr][sc]`.

To perform a flood fill: consider the starting pixel, plus any pixels connected 4-directionally to the starting pixel of the same color, plus any pixels connected 4-directionally to those pixels (also with the same color), and so on. Replace the color of all of the aforementioned pixels with `color`. Return the modified image.

**Example:**
```text
image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2
Output: [[2,2,2],[2,2,0],[2,0,1]]
```

### Algorithmic Strategy
1. Check if the starting pixel already has the target `color`. If so, return `image` immediately to avoid an infinite loop.
2. Record `original_color = image[sr][sc]`.
3. Use recursive DFS to repaint `image[r][c] = color` and recurse on all 4 adjacent neighbors matching `original_color`.

```python
from typing import List


def flood_fill(image: List[List[int]], sr: int, sc: int, color: int) -> List[List[int]]:
    """Performs a flood fill recoloring starting from (sr, sc)."""
    # O(M * N) time, visits each connected pixel once. O(M * N) space for the recursion call stack.
    rows, cols = len(image), len(image[0])
    original_color = image[sr][sc]

    if original_color == color:
        return image

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols or image[r][c] != original_color:
            return
        image[r][c] = color
        dfs(r - 1, c)
        dfs(r + 1, c)
        dfs(r, c - 1)
        dfs(r, c + 1)

    dfs(sr, sc)
    return image
```

---

## Problem 3: Max Area of Island

### Problem Statement
You are given an $m \times n$ binary matrix `grid`. An island is a group of `1`'s (representing land) connected 4-directionally. You may assume all four edges of the grid are surrounded by water.

The **area** of an island is the number of cells with a value `1` in the island. Return the maximum area of an island in `grid`. If there is no island, return `0`.

**Example:**
```text
grid = [
  [0,0,1,0,0],
  [1,1,1,0,0],
  [0,1,0,0,1]
]
Output: 5 (from the island with 5 connected cells)
```

### Algorithmic Strategy
1. Iterate over every cell in the grid.
2. When cell $(r, c)$ has value `1`, launch DFS to compute the area of that component:
   - Mark the cell visited by setting `grid[r][c] = 0`.
   - Area = $1 + \sum \text{area of 4-directional neighbors}$.
3. Maintain and return the maximum area found.

```python
from typing import List


def max_area_of_island(grid: List[List[int]]) -> int:
    """Finds the maximum area of a 4-directionally connected island."""
    # O(M * N) time, processes each grid cell once. O(M * N) space for the DFS call stack.
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    max_area = 0

    def dfs(r, c) -> int:
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] != 1:
            return 0
        grid[r][c] = 0  # Mark visited in-place
        area = 1
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            area += dfs(r + dr, c + dc)
        return area

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                max_area = max(max_area, dfs(r, c))

    return max_area
```

---

## Problem 4: Rotting Oranges (Multi-Source BFS)

### Problem Statement
You are given an $m \times n$ grid where:
- `0`: empty cell
- `1`: fresh orange
- `2`: rotten orange

Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten. Return the minimum number of minutes that must elapse until no cell has a fresh orange. If impossible, return `-1`.

### Algorithmic Strategy
1. Enqueue all initial rotten oranges at time 0 and count total fresh oranges.
2. Run multi-source level-order BFS:
   - Process the entire current queue snapshot (`level_size = len(queue)`).
   - For each rotten orange, infect adjacent fresh oranges (`grid[nr][nc] = 2`), decrement fresh count, and append to queue.
   - Increment `minutes` after each level if any infection occurred.
3. If `fresh == 0`, return `minutes`; otherwise return `-1`.

```python
from collections import deque
from typing import List


def oranges_rotting(grid: List[List[int]]) -> int:
    """Calculates time to infect all oranges using Multi-Source BFS."""
    # O(M * N) time, each cell is enqueued at most once. O(M * N) space for the queue.
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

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

    while queue and fresh > 0:
        minutes += 1
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    queue.append((nr, nc))

    return minutes if fresh == 0 else -1
```

---

## Problem 5: Shortest Path in Binary Matrix

### Problem Statement
Given an $n \times n$ binary matrix `grid`, return the length of the shortest **clear path** in the matrix. If there is no clear path, return `-1`.

A clear path from top-left $(0, 0)$ to bottom-right $(n-1, n-1)$ is a path such that:
- All visited cells are `0`.
- All adjacent cells of the path are connected **8-directionally** (horizontal, vertical, or diagonal).
- The length of a clear path is the number of visited cells.

**Example:**
```text
grid = [
  [0,1],
  [1,0]
]
Output: 2 (path: (0,0) -> (1,1))
```

### Algorithmic Strategy
1. If `grid[0][0] != 0` or `grid[n-1][n-1] != 0`, return `-1`.
2. Launch BFS from $(0, 0)$ with distance 1.
3. For each cell, explore all 8 directions.
4. Mark cells visited immediately upon enqueuing to prevent duplicate work.
5. First time $(n-1, n-1)$ is reached, return its path length.

```python
from collections import deque
from typing import List


def shortest_path_binary_matrix(grid: List[List[int]]) -> int:
    """Finds shortest 8-directional clear path in a binary matrix using BFS."""
    # O(N^2) time, visits each cell at most once. O(N^2) space for the queue and visited set.
    n = len(grid)
    if grid[0][0] != 0 or grid[n - 1][n - 1] != 0:
        return -1
    if n == 1:
        return 1

    queue = deque([(0, 0, 1)])  # (row, col, path_length)
    grid[0][0] = 1  # Mark visited in-place

    directions = [
        (-1, -1), (-1, 0), (-1, 1),
        (0, -1),           (0, 1),
        (1, -1),  (1, 0),  (1, 1)
    ]

    while queue:
        r, c, length = queue.popleft()
        if r == n - 1 and c == n - 1:
            return length

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < n and 0 <= nc < n and grid[nr][nc] == 0:
                grid[nr][nc] = 1  # Mark visited
                queue.append((nr, nc, length + 1))

    return -1
```

---

## Problem 6: Number of Provinces

### Problem Statement
There are `n` cities. Some of them are connected, while some are not. If city `a` is connected directly with city `b`, and city `b` is connected directly with city `c`, then city `a` is connected indirectly with city `c`.

A **province** is a group of directly or indirectly connected cities and no other cities outside of the group.

You are given an $n \times n$ matrix `is_connected` where `is_connected[i][j] = 1` if the $i$-th city and the $j$-th city are directly connected, and `is_connected[i][j] = 0` otherwise. Return the total number of provinces.

**Example:**
```text
is_connected = [
  [1,1,0],
  [1,1,0],
  [0,0,1]
]
Output: 2
```

### Algorithmic Strategy
1. Maintain a `visited = set()`.
2. Iterate through cities `i = 0` to `n - 1`.
3. If city `i` is not yet visited, it represents a new province:
   - Increment province count.
   - Launch BFS/DFS to visit all cities connected directly or indirectly to city `i`.

```python
from collections import deque
from typing import List


def find_circle_num(is_connected: List[List[int]]) -> int:
    """Counts connected components (provinces) from an adjacency matrix."""
    # O(N^2) time, traverses the N x N adjacency matrix. O(N) space for visited set and queue.
    n = len(is_connected)
    visited = set()
    provinces = 0

    for i in range(n):
        if i not in visited:
            provinces += 1
            visited.add(i)
            queue = deque([i])

            while queue:
                city = queue.popleft()
                for neighbor in range(n):
                    if is_connected[city][neighbor] == 1 and neighbor not in visited:
                        visited.add(neighbor)
                        queue.append(neighbor)

    return provinces
```

---

## Problem 7: Clone Graph

### Problem Statement
Given a reference of a node in a connected undirected graph, return a **deep copy (clone)** of the graph. Each node in the graph contains a value (`int`) and a list (`List[Node]`) of its neighbors.

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
```

### Algorithmic Strategy
1. Maintain a hash map `cloned = {original_node: cloned_node}`.
2. Initialize `cloned[node] = Node(node.val)`.
3. Traverse the original graph using BFS. For each neighbor:
   - If not yet in `cloned`: instantiate its clone and enqueue original neighbor.
   - Append `cloned[neighbor]` to `cloned[curr].neighbors`.

```python
from collections import deque
from typing import Optional


def clone_graph(node: Optional["Node"]) -> Optional["Node"]:
    """Deep clones an undirected graph using BFS and a hash map."""
    # O(V + E) time, visits each vertex and edge once. O(V) space for cloned map and queue.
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
            cloned[curr].neighbors.append(cloned[neighbor])

    return cloned[node]
```

---

## Problem 8: Network Delay Time

### Problem Statement
You are given a network of `n` nodes labeled `1` to `n`. You are also given `times`, a list of travel times as directed edges `times[i] = (u, v, w)`. We send a signal from a given node `k`. Return the **minimum time** it takes for all `n` nodes to receive the signal. If it is impossible for all `n` nodes to receive the signal, return `-1`.

### Algorithmic Strategy
1. Build an adjacency list `adj: u -> (v, weight)`.
2. Run Dijkstra's algorithm using a min-heap initialized with `(0, k)`.
3. If any node remains unreachable ($\infty$), return `-1`.
4. Otherwise, the total network delay is $\max(\text{dist.values()})$.

```python
import heapq
from collections import defaultdict
from typing import List


def network_delay_time(times: List[List[int]], n: int, k: int) -> int:
    """Computes minimum time for all nodes to receive a signal using Dijkstra."""
    # O((V + E) log V) time for heap operations. O(V + E) space for adjacency list and heap.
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
            new_dist = curr_dist + weight
            if new_dist < dist[v]:
                dist[v] = new_dist
                heapq.heappush(pq, (new_dist, v))

    max_dist = max(dist.values())
    return max_dist if max_dist != float("inf") else -1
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
# Test 2: Flood Fill
# -------------------------------------------------------------
img = [
    [1, 1, 1],
    [1, 1, 0],
    [1, 0, 1]
]
filled = flood_fill(img, sr=1, sc=1, color=2)
assert filled == [
    [2, 2, 2],
    [2, 2, 0],
    [2, 0, 1]
]


# -------------------------------------------------------------
# Test 3: Max Area of Island
# -------------------------------------------------------------
island_grid = [
    [0, 0, 1, 0, 0],
    [1, 1, 1, 0, 0],
    [0, 1, 0, 0, 1]
]
assert max_area_of_island(island_grid) == 5

empty_grid = [
    [0, 0],
    [0, 0]
]
assert max_area_of_island(empty_grid) == 0


# -------------------------------------------------------------
# Test 4: Rotting Oranges
# -------------------------------------------------------------
oranges1 = [
    [2, 1, 1],
    [1, 1, 0],
    [0, 1, 1]
]
assert oranges_rotting(oranges1) == 4

oranges_blocked = [
    [2, 1, 1],
    [0, 1, 1],
    [1, 0, 1]
]
assert oranges_rotting(oranges_blocked) == -1


# -------------------------------------------------------------
# Test 5: Shortest Path in Binary Matrix
# -------------------------------------------------------------
bin_matrix1 = [
    [0, 1],
    [1, 0]
]
assert shortest_path_binary_matrix(bin_matrix1) == 2

bin_matrix2 = [
    [0, 0, 0],
    [1, 1, 0],
    [1, 1, 0]
]
assert shortest_path_binary_matrix(bin_matrix2) == 4

blocked_matrix = [
    [1, 0],
    [0, 0]
]
assert shortest_path_binary_matrix(blocked_matrix) == -1


# -------------------------------------------------------------
# Test 6: Number of Provinces
# -------------------------------------------------------------
provinces_mat1 = [
    [1, 1, 0],
    [1, 1, 0],
    [0, 0, 1]
]
assert find_circle_num(provinces_mat1) == 2

provinces_mat2 = [
    [1, 0, 0],
    [0, 1, 0],
    [0, 0, 1]
]
assert find_circle_num(provinces_mat2) == 3


# -------------------------------------------------------------
# Test 7: Clone Graph
# -------------------------------------------------------------
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []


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
# Test 8: Network Delay Time (Dijkstra)
# -------------------------------------------------------------
times = [[2, 1, 1], [2, 3, 1], [3, 4, 1]]
assert network_delay_time(times, n=4, k=2) == 2
assert network_delay_time([[1, 2, 1]], n=2, k=2) == -1  # Node 1 unreachable from 2

print("All Week 13 Graph practice problems passed successfully!")
```

---

## Key Takeaways

- **Grid Graph Problems:** Use in-place marking or coordinate visited sets to explore connected components and compute areas.
- **Flood Fill:** A direct DFS/BFS application for repainting connected components.
- **Multi-Source BFS:** Enqueue all starting sources at time 0 to model simultaneous expansion.
- **8-Directional BFS:** Explores both orthogonal and diagonal adjacencies for optimal clear path lengths.
- **Component Counting:** Iterate through nodes and trigger BFS/DFS whenever an unvisited vertex is encountered.
- **Graph Cloning:** Maintain a dictionary `cloned = {original: copy}` to ensure cycles are preserved without duplicating nodes.
- **Dijkstra:** Computes single-source shortest path latencies on non-negative weighted graphs in $O((V + E) \log V)$ time.
- In **Week 14 (Greedy Algorithms & Dynamic Programming)**, we culminate the course with algorithmic optimization techniques: greedy choice strategies and top-down memoization to bottom-up tabulation.
