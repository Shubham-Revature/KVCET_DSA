# Breadth-First Search: Traversals, Shortest Paths, and Connected Components

---

## Learning Objectives

By the end of this topic, you will be able to:

- Implement **Breadth-First Search (BFS)** on general graphs using a **FIFO Queue (`collections.deque`)** and a **`visited` tracking set**.
- Explain why graph BFS strictly requires an explicit `visited` set to prevent infinite loops, contrasting it with tree level-order traversal.
- Prove that BFS computes the **Shortest Path (minimum edge count)** in unweighted graphs from a source vertex to all reachable vertices.
- Reconstruct the optimal shortest path sequence between two vertices using a `parent` predecessor dictionary.
- Enumerate all **Connected Components** in an arbitrary undirected graph using outer-loop component scanning.
- Model 2D grids as implicit graphs with 4-directional neighbors, boundary checks, and visited marking.
- Implement **Bipartite Graph Verification (2-Coloring)** using BFS (Optional).
- Analyze the asymptotic time ($O(V + E)$) and space ($O(V)$) complexity of BFS on adjacency lists versus adjacency matrices.

---

## Overview

In [Week 11 (Trees)](../W11-trees-bst/03-traversals.md), we implemented Level-Order Traversal on binary trees. Because a tree is acyclic and each child has only one parent, we never had to worry about visiting the same node twice.

In general graphs, however, **cycles and multiple paths are common**. If vertex $A$ connects to $B$, and $B$ connects back to $A$, a naive queue will bounce endlessly between $A$ and $B$, crashing the program in an infinite loop.

To traverse general graphs safely, **Breadth-First Search (BFS)** pairs a FIFO queue with an explicit **`visited` set**. Starting at a source vertex, BFS explores the graph radially in concentric wavefronts:
- First, it visits all vertices at distance 1 (immediate neighbors).
- Next, it visits all vertices at distance 2 (neighbors of neighbors).
- Then, distance 3, and so on.

Because BFS expands outward level-by-level, the first time it reaches any vertex $v$, it is mathematically guaranteed to have arrived via the **shortest possible path in terms of edge count**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Breadth-First Search (BFS)** | A graph traversal algorithm that explores vertices in order of increasing distance from a source vertex. |
| **Concentric Wavefront** | The set of vertices situated at the exact same edge distance $d$ from the source. |
| **`visited` Set** | A hash set recording vertices that have already been discovered to prevent cycle re-traversal. |
| **Unweighted Shortest Path** | A path between two vertices containing the minimum possible number of edges. |
| **Parent (Predecessor) Map** | A dictionary recording the node that discovered each vertex, used to backtrack and reconstruct paths. |
| **Connected Component** | A maximal group of vertices in an undirected graph such that every pair of vertices is connected by a path. |
| **Bipartite Graph** | A graph whose vertices can be partitioned into two independent sets such that no two adjacent vertices share the same set. |

---

## 1. The Graph BFS Algorithm

To execute BFS on an unweighted graph:
1. Initialize a queue with the source vertex: `queue = deque([source])`.
2. Initialize a hash set with the source: `visited = {source}`.
3. While the queue is not empty:
   - Pop the front vertex $u$: `u = queue.popleft()`.
   - Process $u$ (e.g., record its value, update distances).
   - For each adjacent neighbor $v$ of $u$:
     - If $v$ is **not in `visited`**:
       - **Mark $v$ as visited immediately:** `visited.add(v)`.
       - Push $v$ into the queue: `queue.append(v)`.

```text
Sample Graph:
       [ 0 ] ------- [ 1 ]
       /   \         /
      /     \       /
   [ 2 ]     [ 3 ] /
     \        /
      \      /
       [ 4 ]

BFS Execution from Source 0:
Step 0: queue = [0], visited = {0}
Step 1: Pop 0. Neighbors of 0 are 1, 2, 3.
        Push 1, 2, 3 -> queue = [1, 2, 3], visited = {0, 1, 2, 3}
Step 2: Pop 1. Neighbors of 1 are 0 (visited), 3 (visited).
        No unvisited neighbors. queue = [2, 3]
Step 3: Pop 2. Neighbors of 2 are 0 (visited), 4 (unvisited!).
        Push 4 -> queue = [3, 4], visited = {0, 1, 2, 3, 4}
Step 4: Pop 3. Neighbors of 3 are 0 (visited), 1 (visited), 4 (visited).
Step 5: Pop 4. All neighbors visited.
Queue empty. Traversal Order: [0, 1, 2, 3, 4]
```

---

## 2. Complexity Analysis: Why $O(V + E)$?

When implemented on an **Adjacency List**, BFS runs in strictly linear time relative to graph size:

### Time Complexity: $O(V + E)$
1. **Vertex Work:** Every reachable vertex enters the queue **at most once** and is popped **at most once**. With $O(1)$ queue operations, the total vertex processing time is:
   $$O(V)$$
2. **Edge Work:** When a vertex $u$ is popped, we iterate through its adjacency list of neighbors. Across the entire traversal:
   - In an undirected graph, every edge $\{u, v\}$ is inspected exactly twice (once from $u$ and once from $v$): $\sum \text{deg}(u) = 2E$.
   - In a directed graph, every edge $(u, v)$ is inspected exactly once: $\sum \text{out-deg}(u) = E$.
   - Total edge inspection time is $O(E)$.
3. Combining both vertex and edge work yields:
   $$\text{Total Time} = \Theta(V + E)$$

### Auxiliary Space Complexity: $O(V)$
- The `visited` set stores at most $|V|$ vertices: $O(V)$.
- The `queue` holds at most the maximum width of the graph (at most $|V|$ vertices): $O(V)$.
- Total auxiliary space is strictly bounded by $O(V)$.

### The Adjacency Matrix Trap: $O(V^2)$
If BFS is executed on an **Adjacency Matrix**, finding the neighbors of vertex $u$ requires scanning an entire row of length $V$. Doing this for all $V$ vertices results in:
$$\text{Total Time on Matrix} = V \times O(V) = O(V^2)$$
For sparse graphs where $E \approx O(V)$, an adjacency matrix degrades BFS from $O(V)$ to $O(V^2)$! Always use an Adjacency List for BFS.

---

## 3. Shortest Path in Unweighted Graphs

Because BFS explores outward one edge at a time, it guarantees finding the **shortest path (minimum number of edges)** from a source vertex to any target vertex.

### Maintaining Distance and Predecessor Pointers
To compute distances and reconstruct the path:
1. Maintain a dictionary `dist` mapping each vertex to its shortest distance from `source`: `dist[source] = 0`.
2. When neighbor $v$ is discovered by $u$:
   $$\text{dist}[v] = \text{dist}[u] + 1$$
3. Maintain a dictionary `parent` mapping each vertex to the node that discovered it: `parent[v] = u`.
4. Once the target is reached, backtrack from `target` to `source` using `parent` pointers and reverse the resulting list.

```python
from collections import deque


def bfs_shortest_path(adj, source, target):
    """
    Finds the shortest path (minimum edges) from source to target in an unweighted graph.
    Returns (distance, path_list). If target is unreachable, returns (-1, []).
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    if source == target:
        return 0, [source]

    queue = deque([source])
    visited = {source}
    parent = {source: None}
    dist = {source: 0}

    while queue:
        u = queue.popleft()

        if u == target:
            # Reconstruct path by backtracking parent pointers
            path = []
            curr = target
            while curr is not None:
                path.append(curr)
                curr = parent[curr]
            path.reverse()
            return dist[target], path

        for v in adj.get(u, []):
            if v not in visited:
                visited.add(v)
                dist[v] = dist[u] + 1
                parent[v] = u
                queue.append(v)

    return -1, []  # Target is not reachable from source
```

---

## 4. Multi-Component Traversal (Disconnected Graphs)

If an undirected graph has multiple disconnected components, running BFS from a single vertex will **only visit vertices within that single component**:

```text
Component 1:            Component 2:         Component 3:
   0 ---- 1                  3 ---- 4             5 (isolated)
   |                         |
   2                         |
```

### The Outer-Loop Component Pattern
To process all vertices across the entire graph:
1. Maintain a global `visited` set.
2. Iterate through every vertex in the graph.
3. Whenever an unvisited vertex is encountered, it represents the entry point of a **new connected component**. Launch a BFS from that vertex, adding all its reachable neighbors to `visited`.

```python
def find_connected_components(adj, all_vertices):
    """
    Identifies all disconnected components in an undirected graph.
    Returns a list of lists, where each sublist contains vertices of one component.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    visited = set()
    components = []

    for v in all_vertices:
        if v not in visited:
            # New component discovered!
            component = []
            queue = deque([v])
            visited.add(v)

            while queue:
                u = queue.popleft()
                component.append(u)

                for neighbor in adj.get(u, []):
                    if neighbor not in visited:
                        visited.add(neighbor)
                        queue.append(neighbor)

            components.append(component)

    return components
```

---

## 5. Grid as an Implicit Graph

Many practical graph problems are presented not as explicit adjacency lists, but as **2D grids or matrices** (e.g., mazes, terrain maps, image pixels).

A 2D grid of size $R \times C$ can be modeled directly as an unweighted graph:
1. **Vertices:** Each cell coordinate $(r, c)$ is a vertex. The graph has $|V| = R \times C$ vertices.
2. **Edges:** Traversal moves between adjacent cells. In standard 4-directional movement:
   $$\text{Directions} = [(-1, 0), (1, 0), (0, -1), (0, 1)] \quad (\text{Up, Down, Left, Right})$$
3. **Boundary Check (Guard):** A neighbor $(nr, nc) = (r + dr, c + dc)$ is valid if:
   $$0 \le nr < R \quad \text{and} \quad 0 \le nc < C$$
4. **Marking Visited:** Cells can be marked as visited using:
   - A `visited = set()` of coordinate tuples `(r, c)`.
   - An auxiliary $R \times C$ boolean matrix.
   - In-place mutation (e.g., changing `'1'` to `'0'` if modifying the input is permitted).

### Grid Shortest Path Example (BFS)

```python
def bfs_grid_shortest_path(grid, start, target):
    """
    Finds shortest step count from start (r, c) to target (r, c) in a grid.
    0 represents open path, 1 represents obstacle.
    Returns minimum steps, or -1 if unreachable.
    Time Complexity: O(R * C)
    Auxiliary Space: O(R * C)
    """
    R, C = len(grid), len(grid[0])
    sr, sc = start
    tr, tc = target

    if grid[sr][sc] == 1 or grid[tr][tc] == 1:
        return -1
    if start == target:
        return 0

    queue = deque([(sr, sc, 0)])  # (row, col, distance)
    visited = {(sr, sc)}
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    while queue:
        r, c, dist = queue.popleft()
        if (r, c) == (tr, tc):
            return dist

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < R and 0 <= nc < C:
                if grid[nr][nc] == 0 and (nr, nc) not in visited:
                    visited.add((nr, nc))
                    queue.append((nr, nc, dist + 1))

    return -1
```

---

## 6. Bipartite Graph Verification (2-Coloring) (Optional)

A graph is **Bipartite** if its vertices can be partitioned into two sets $U$ and $V$ such that **every edge connects a vertex in $U$ to a vertex in $V$**. In other words, no two adjacent vertices belong to the same set.

```text
Bipartite Graph (Even Cycle C_4):          Non-Bipartite Graph (Odd Cycle C_3):
         Set Red (0)                                Set Red (0)
        [ 0 ] --- [ 2 ]                            [ 0 ]
          |         |                              /   \
          |         |                             /     \
        [ 1 ] --- [ 3 ]                        [ 1 ] --- [ 2 ]
         Set Blue (1)                       Set Blue(1)  Set Red/Blue? Conflict!
Every edge crosses between Red and Blue.    Edge (1, 2) connects nodes of conflicting colors!
```

### The Fundamental Theorem of Bipartite Graphs
A graph is bipartite **if and only if it contains zero odd-length cycles**.

### The BFS 2-Coloring Algorithm
We can determine if a graph is bipartite by attempting to color the vertices using two colors (`0` and `1`):
1. Color the source vertex with color `0`.
2. For each unvisited neighbor $v$ of $u$, assign $v$ the alternating color:
   $$\text{color}[v] = 1 - \text{color}[u]$$
3. If a neighbor $v$ is **already colored** and has the **same color as $u$**, we have detected an odd cycle! The graph is **NOT bipartite**.
4. If all vertices across all components are colored without conflicts, the graph is **bipartite**.

```python
def is_bipartite(adj, all_vertices):
    """
    Determines if a graph is bipartite using BFS 2-Coloring.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    color = {}  # Maps vertex -> 0 or 1

    for start_node in all_vertices:
        if start_node not in color:
            color[start_node] = 0
            queue = deque([start_node])

            while queue:
                u = queue.popleft()
                current_color = color[u]
                neighbor_color = 1 - current_color

                for v in adj.get(u, []):
                    if v not in color:
                        # Color neighbor with alternating color
                        color[v] = neighbor_color
                        queue.append(v)
                    elif color[v] == current_color:
                        # Conflict! Neighbor has same color as current node
                        return False

    return True
```

---

## 7. Comprehensive Verification and Edge Cases

```python
from collections import defaultdict, deque

# -------------------------------------------------------------
# Test 1: BFS Traversal and Unweighted Shortest Path
# -------------------------------------------------------------
# Graph:
#   0 --- 1 --- 3
#   |     |
#   2 --- 4 --- 5
graph = defaultdict(list)
edges = [(0, 1), (0, 2), (1, 3), (1, 4), (2, 4), (4, 5)]
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)

# Shortest path from 0 to 5:
# Path 1: 0 -> 1 -> 4 -> 5 (3 edges)
# Path 2: 0 -> 2 -> 4 -> 5 (3 edges)
dist, path = bfs_shortest_path(graph, source=0, target=5)
assert dist == 3
assert path in [[0, 1, 4, 5], [0, 2, 4, 5]]

# Shortest path to direct neighbor:
dist_1, path_1 = bfs_shortest_path(graph, 0, 1)
assert dist_1 == 1
assert path_1 == [0, 1]

# Shortest path to self:
dist_self, path_self = bfs_shortest_path(graph, 2, 2)
assert dist_self == 0
assert path_self == [2]


# -------------------------------------------------------------
# Test 2: Unreachable Target in Disconnected Graph
# -------------------------------------------------------------
graph[99] = []  # Isolated vertex
dist_unreach, path_unreach = bfs_shortest_path(graph, 0, 99)
assert dist_unreach == -1
assert path_unreach == []


# -------------------------------------------------------------
# Test 3: Connected Components Identification
# -------------------------------------------------------------
# Component 1: {0, 1, 2, 3, 4, 5}
# Component 2: {10, 11}
# Component 3: {99}
graph[10].append(11)
graph[11].append(10)

all_nodes = [0, 1, 2, 3, 4, 5, 10, 11, 99]
components = find_connected_components(graph, all_nodes)

assert len(components) == 3
comp_sets = [set(c) for c in components]
assert {0, 1, 2, 3, 4, 5} in comp_sets
assert {10, 11} in comp_sets
assert {99} in comp_sets


# -------------------------------------------------------------
# Test 4: Bipartite Verification
# -------------------------------------------------------------
# Case A: Even cycle (Square C_4: 0-1-2-3-0) -> Bipartite!
square = {
    0: [1, 3],
    1: [0, 2],
    2: [1, 3],
    3: [0, 2]
}
assert is_bipartite(square, [0, 1, 2, 3]) is True

# Case B: Odd cycle (Triangle C_3: 0-1-2-0) -> NOT Bipartite!
triangle = {
    0: [1, 2],
    1: [0, 2],
    2: [0, 1]
}
assert is_bipartite(triangle, [0, 1, 2]) is False

# Case C: Disconnected graph where one component has an odd cycle
mixed = {
    0: [1], 1: [0],          # Bipartite component
    2: [3, 4], 3: [2, 4], 4: [2, 3]  # Triangle component (odd cycle!)
}
assert is_bipartite(mixed, [0, 1, 2, 3, 4]) is False


# -------------------------------------------------------------
# Test 5: Grid BFS Shortest Path
# -------------------------------------------------------------
maze = [
    [0, 0, 0],
    [1, 1, 0],
    [0, 0, 0]
]
# Start at (0, 0), target at (2, 0). Path goes around obstacle: (0,0)->(0,1)->(0,2)->(1,2)->(2,2)->(2,1)->(2,0) = 6 steps
assert bfs_grid_shortest_path(maze, (0, 0), (2, 0)) == 6
assert bfs_grid_shortest_path(maze, (0, 0), (0, 0)) == 0

blocked_maze = [
    [0, 1],
    [1, 0]
]
assert bfs_grid_shortest_path(blocked_maze, (0, 0), (1, 1)) == -1

print("All Breadth-First Search algorithms and assertions verified successfully!")
```

---

## 8. Common Pitfalls and Clarifications

### 1. Marking Visited on Pop vs. on Push
A common performance mistake in graph BFS is marking a vertex as visited **when it is popped from the queue** rather than **when it is pushed into the queue**:

```python
# Common Bug: Marking visited upon pop
while queue:
    u = queue.popleft()
    visited.add(u)  # Too late!
    for v in adj[u]:
        if v not in visited:
            queue.append(v)
```

**Why this is problematic:** If a vertex $v$ has multiple incoming edges from neighbors that are currently queued, each neighbor inspects `visited`, finds $v$ absent, and appends another copy of $v$ to the queue. While total duplicates across the traversal are bounded by the number of edges $O(E)$ rather than exponential growth, it results in up to $O(E)$ redundant queue pushes, popping operations, and extra memory overhead.

**Rule:** Always add a vertex to `visited` **immediately before appending it to the queue**.

### 2. Using Python `list.pop(0)` Instead of `deque.popleft()`
As established in Week 3 and Week 6, calling `pop(0)` on a standard Python list takes $O(N)$ time because all subsequent elements must be shifted in memory. This degrades the entire BFS algorithm from optimal $O(V + E)$ to an inefficient $O(V^2 + E)$. Always use `collections.deque` for guaranteed $O(1)$ queue operations.

---

## Key Takeaways

- **Breadth-First Search (BFS)** explores graphs in radial, concentric wavefronts using a **FIFO Queue** (`collections.deque`).
- Graph BFS strictly requires a **`visited` set** to prevent infinite loops caused by cycles.
- Always add vertices to the `visited` set **upon pushing into the queue**, not upon popping.
- BFS guarantees finding the **Shortest Path** in unweighted graphs in strictly **$O(V + E)$ time**.
- An unweighted graph is **Bipartite** if and only if it contains **no odd-length cycles**, verifiable via BFS 2-coloring.
- In [04-depth-first-search.md](04-depth-first-search.md), we shift from breadth to depth, implementing **Depth-First Search (DFS)**, cycle detection across directed graphs, and recursive path exploration.
