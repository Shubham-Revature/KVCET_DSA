# Depth-First Search: Traversals, Cycle Detection, and Backtracking

---

## Learning Objectives

By the end of this topic, you will be able to:

- Implement **Depth-First Search (DFS)** on graphs using both **recursion** (call stack) and an **explicit stack** (iterative).
- Classify graph edges explored during DFS into **Tree Edges**, **Back Edges**, **Forward Edges**, and **Cross Edges**.
- Implement cycle detection in **Undirected Graphs** using the **Parent Pointer** technique.
- Implement cycle detection in **Directed Graphs** using the **Three-Color State Machine** (`WHITE`, `GRAY`, `BLACK`) to detect back edges.
- Enumerate simple paths between vertices using DFS **backtracking**.
- Analyze the asymptotic time ($O(V + E)$) and auxiliary space ($O(V)$) complexity of DFS across balanced and degenerate graphs.

---

## Overview

In [03-breadth-first-search.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/03-breadth-first-search.md), we explored Breadth-First Search (BFS), which expands outward radially in concentric level wavefronts.

In contrast, **Depth-First Search (DFS)** prioritizes going as deep as possible down a single branch before backtracking. Starting at a source vertex, DFS selects an unvisited neighbor and pursues that path until it reaches a dead end (a vertex with no unvisited neighbors). It then backtracks to the most recent branching point and explores alternative branches.

While BFS is optimal for finding the shortest path in unweighted graphs, DFS is the foundational engine for deep structural analysis:
- **Cycle Detection:** Identifying deadlocks in operating systems and circular imports in package managers.
- **Topological Sorting** (covered in file 05): Resolving build order in Directed Acyclic Graphs (DAGs).
- **Pathfinding & Maze Solving:** Exhaustively exploring paths via backtracking.
- **Connectivity:** Identifying connected components, bridges, and articulation points.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Depth-First Search (DFS)** | A graph traversal algorithm that explores as deeply as possible along each branch before backtracking. |
| **Backtracking** | Reverting state (un-marking or popping) when returning from a dead end to explore alternative branches. |
| **Tree Edge** | An edge $(u, v)$ that leads to an unvisited vertex during DFS traversal. |
| **Back Edge** | An edge $(u, v)$ pointing from a descendant back to an active ancestor in the DFS call stack, indicating a **cycle**. |
| **Three-Color Algorithm** | A directed cycle detection algorithm classifying vertices as `WHITE` (unvisited), `GRAY` (active in stack), or `BLACK` (finished). |
| **Parent Pointer** | Tracking the discovery vertex in undirected graphs to distinguish genuine cycles from simple bidirectional backtracking. |

---

## 1. The DFS Traversal Algorithm

DFS can be implemented cleanly using recursion (leveraging the system call stack):
1. Mark the current vertex $u$ as visited.
2. For each neighbor $v$ of $u$:
   - If $v$ has not been visited, recursively call `dfs(v)`.
3. When all neighbors of $u$ are visited, return (backtrack) to the caller.

```text
Sample Undirected Graph:
       [ 0 ] ------- [ 1 ]
       /   \           \
      /     \           \
   [ 2 ] --- [ 3 ]      [ 4 ]

DFS Execution from Source 0:
1. Visit 0 -> neighbors: [1, 2, 3]
2. Recurse to 1 -> neighbors: [0 (visited), 4]
3. Recurse to 4 -> neighbors: [1 (visited)] -> Dead end! Backtrack to 1 -> Backtrack to 0
4. From 0, recurse to 2 -> neighbors: [0 (visited), 3]
5. Recurse to 3 -> neighbors: [0 (visited), 2 (visited)] -> Dead end! Backtrack to 2 -> Backtrack to 0
6. All neighbors of 0 explored.
Traversal Order: [0, 1, 4, 2, 3]
```

### Iterative DFS Using an Explicit Stack
On deep graphs (such as long linear chains of 10,000 vertices), recursive DFS exceeds CPython's default call stack limit (~1,000 frames) and crashes with a `RecursionError`. We avoid this by using an **explicit heap-allocated LIFO stack**:

```python
def dfs_iterative(adj, start_vertex):
    """
    Iterative DFS using an explicit LIFO stack.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    visited = set()
    stack = [start_vertex]
    traversal = []

    while stack:
        u = stack.pop()
        if u not in visited:
            visited.add(u)
            traversal.append(u)

            # Push neighbors onto stack (reversed so leftmost neighbor is popped first)
            for neighbor in reversed(adj.get(u, [])):
                if neighbor not in visited:
                    stack.append(neighbor)

    return traversal
```

---

## 2. Edge Classification in DFS Trees

When DFS runs on a graph, the edges traversed to discover new vertices form a spanning tree called the **DFS Tree** (or DFS Forest if disconnected).

The remaining edges in the graph can be partitioned into four categories:

```text
1. Tree Edge:      (u -> v) where v was discovered for the first time.
2. Back Edge:      (u -> v) where v is an ancestor of u in the current DFS path.
3. Forward Edge:   (u -> v) in directed graphs, pointing to a descendant already finished.
4. Cross Edge:     (u -> v) in directed graphs, connecting two vertices with no ancestor relation.
```

**The Fundamental Cycle Theorem:**
A graph (directed or undirected) contains a cycle **if and only if its DFS traversal encounters at least one Back Edge**.

---

## 3. Cycle Detection in Undirected Graphs (Parent Pointer)

In an undirected graph, every edge $\{u, v\}$ exists bidirectionally.
When we are at vertex $u$ and inspect its neighbor $v$:
- If $v$ is already visited, does that mean we found a cycle?
- **Not necessarily!** If $v$ is the node we just came from ($v == \text{parent}$), it is simply the bidirectional reverse of the edge that brought us to $u$.
- However, if $v$ is already visited **AND $v \ne \text{parent}$**, we have discovered an alternative path back to an ancestor. This is a **Back Edge**, proving a cycle exists!

```text
Undirected Cycle Detection:
Case A: 0 --- 1 (Simple Edge)
From 0, go to 1 (parent of 1 is 0).
From 1, inspect neighbor 0. 0 is visited, but 0 == parent -> NOT A CYCLE!

Case B: 0 --- 1
        \    /
          2
From 0 -> 1 -> 2.
At node 2 (parent is 1), inspect neighbor 0.
0 is visited AND 0 != parent (parent is 1) -> CYCLE DETECTED!
```

```python
def has_cycle_undirected(adj, all_vertices):
    """
    Detects if an undirected graph contains a cycle using DFS with parent pointers.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    visited = set()

    def dfs(u, parent):
        visited.add(u)
        for v in adj.get(u, []):
            if v not in visited:
                if dfs(v, u):
                    return True
            elif v != parent:
                # v is already visited and is NOT the parent -> Back Edge -> Cycle!
                return True
        return False

    # Outer loop to handle disconnected components
    for node in all_vertices:
        if node not in visited:
            if dfs(node, parent=None):
                return True

    return False
```

---

## 4. Cycle Detection in Directed Graphs (The Three-Color Algorithm)

In directed graphs, the parent pointer method **fails completely**.
Consider the "diamond" directed graph below:

```text
        [ 0 ]
       /     \
      v       v
    [ 1 ]   [ 2 ]
      \       /
       v     v
        [ 3 ]
```
Is there a cycle? **No!** All paths flow downward toward 3.
However, vertex 3 is reachable from both 1 and 2. If we simply check `v in visited`, vertex 3 will be seen as "visited" from node 2, incorrectly reporting a cycle!

To detect cycles in directed graphs, we must distinguish between:
1. Nodes that are **currently active in the current recursion call stack** (ancestors).
2. Nodes that have been **completely explored and finished** in previous branches.

### The Three-Color State Machine
We assign each vertex one of three states:
- **`WHITE (0)`: Unvisited.** The vertex has not been discovered yet.
- **`GRAY (1)`: Visiting (Active in Call Stack).** The vertex has been entered, and its descendant subtrees are currently being explored.
- **`BLACK (2)`: Visited & Finished.** The vertex and all of its reachable descendants have been completely explored, and execution has backtracked past this vertex.

### The Detection Rule:
If during DFS from node $u$, we inspect an edge $(u, v)$ where **$v$ is `GRAY`**:
- Vertex $v$ is currently in the active recursion call stack.
- This means $u$ has a directed path back to its own ancestor!
- This is a **Back Edge**, proving a **Directed Cycle exists**.

```python
# Color Constants
WHITE = 0  # Unvisited
GRAY = 1   # Visiting (currently in recursion call stack)
BLACK = 2  # Finished (completely explored)


def has_cycle_directed(adj, all_vertices):
    """
    Detects cycles in a directed graph using the Three-Color (White/Gray/Black) algorithm.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    color = {v: WHITE for v in all_vertices}

    def dfs(u):
        color[u] = GRAY  # Mark active in current DFS path

        for v in adj.get(u, []):
            if color[v] == GRAY:
                # Back edge to active ancestor detected -> Cycle!
                return True
            if color[v] == WHITE:
                if dfs(v):
                    return True

        color[u] = BLACK  # Mark completely explored and finished
        return False

    for node in all_vertices:
        if color[node] == WHITE:
            if dfs(node):
                return True

    return False
```

---

## 5. Pathfinding via Backtracking

Suppose we need to find **all simple paths** between a `source` vertex and a `target` vertex.
Because we want to find multiple paths that may share vertices in different configurations, we must **backtrack**:
1. Mark the current vertex as visited in the `current_path`.
2. When returning from the recursive exploration of neighbors, **un-mark (remove)** the current vertex from `visited` so alternative paths can use it!

```python
def find_all_paths(adj, source, target):
    """
    Finds all simple paths between source and target using DFS Backtracking.
    Time Complexity: O(V * 2^V) worst-case on dense graphs.
    Auxiliary Space: O(V) for path and recursion stack.
    """
    all_paths = []

    def backtrack(u, current_path, visited):
        if u == target:
            all_paths.append(list(current_path))
            return

        for v in adj.get(u, []):
            if v not in visited:
                visited.add(v)
                current_path.append(v)

                backtrack(v, current_path, visited)

                # Backtrack: remove v to allow other paths to traverse it
                current_path.pop()
                visited.remove(v)

    backtrack(source, [source], {source})
    return all_paths
```

---

## 6. Comprehensive Verification and Edge Cases

```python
from collections import defaultdict

# -------------------------------------------------------------
# Test 1: Recursive vs. Iterative DFS Traversal
# -------------------------------------------------------------
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 4],
    3: [1],
    4: [2]
}
iter_order = dfs_iterative(graph, start_vertex=0)
assert len(iter_order) == 5
assert set(iter_order) == {0, 1, 2, 3, 4}


# -------------------------------------------------------------
# Test 2: Undirected Cycle Detection (Parent Pointer)
# -------------------------------------------------------------
# Graph A: Tree (Acyclic)
# 0 --- 1 --- 2
#       |
#       3
tree_graph = {
    0: [1],
    1: [0, 2, 3],
    2: [1],
    3: [1]
}
assert has_cycle_undirected(tree_graph, [0, 1, 2, 3]) is False

# Graph B: Contains Cycle (Triangle: 0-1-2-0)
cycle_graph = {
    0: [1, 2],
    1: [0, 2],
    2: [0, 1]
}
assert has_cycle_undirected(cycle_graph, [0, 1, 2]) is True


# -------------------------------------------------------------
# Test 3: Directed Cycle Detection (Three-Color Algorithm)
# -------------------------------------------------------------
# Graph C: Diamond DAG (Directed Acyclic Graph) - NO CYCLE!
# 0 -> 1 -> 3
# 0 -> 2 -> 3
dag = {
    0: [1, 2],
    1: [3],
    2: [3],
    3: []
}
assert has_cycle_directed(dag, [0, 1, 2, 3]) is False

# Graph D: Directed Cycle (0 -> 1 -> 2 -> 0)
dir_cycle = {
    0: [1],
    1: [2],
    2: [0]
}
assert has_cycle_directed(dir_cycle, [0, 1, 2]) is True

# Graph E: Disconnected graph where component 2 has a directed cycle
disconnected_dir = {
    0: [1], 1: [],           # Component 1: Acyclic
    2: [3], 3: [4], 4: [2]   # Component 2: Directed Cycle!
}
assert has_cycle_directed(disconnected_dir, [0, 1, 2, 3, 4]) is True


# -------------------------------------------------------------
# Test 4: Path Enumeration via Backtracking
# -------------------------------------------------------------
# Diamond graph: paths from 0 to 3
# Path 1: 0 -> 1 -> 3
# Path 2: 0 -> 2 -> 3
paths = find_all_paths(dag, source=0, target=3)
assert len(paths) == 2
assert [0, 1, 3] in paths
assert [0, 2, 3] in paths

# Unreachable path:
no_path_graph = {0: [1], 1: [], 2: []}
assert find_all_paths(no_path_graph, 0, 2) == []

print("All Depth-First Search algorithms and assertions verified successfully!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Using a Simple Boolean Visited Set for Directed Cycles
A common pitfall is attempting to detect directed cycles using a single boolean `visited` set. If a vertex is reachable via two different paths in a DAG (like the diamond graph above), a simple visited set will flag the shared node as a cycle, producing a false positive! You **must use the Three-Color state machine** (`WHITE`, `GRAY`, `BLACK`) to differentiate between active ancestors (`GRAY`) and finished subtrees (`BLACK`).

### 2. Forgetting the Parent Check in Undirected Cycles
In an undirected graph, when node $u$ inspects neighbor $v$, $v$ will always appear as "visited" if $v$ is the node that just called $u$. You must explicitly check `v != parent` before declaring a cycle.

### 3. Modifying Visited State without Backtracking
In pathfinding problems that require finding *all* paths, forgetting to remove the vertex from the `visited` set when returning (`visited.remove(u)`) will prevent subsequent alternative paths from exploring that node.

---

## Key Takeaways

- **Depth-First Search (DFS)** explores branches deeply before backtracking, using a LIFO stack or recursion in $O(V + E)$ time.
- A graph contains a cycle if and only if its DFS traversal encounters a **Back Edge**.
- **Undirected Cycle Detection:** Solved using DFS with a **Parent Pointer** (`visited and v != parent`).
- **Directed Cycle Detection:** Solved using the **Three-Color Algorithm** (`WHITE = unvisited`, `GRAY = active in call stack`, `BLACK = finished`). A directed cycle exists if an edge points to a `GRAY` vertex.
- **Path Enumeration:** Leverages DFS with **backtracking** (`visited.add()` on entry, `visited.remove()` on exit).
- In [05-topological-sort.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/05-topological-sort.md), we use these directed acyclic graph (DAG) properties to implement **Topological Sorting** (Kahn's BFS algorithm and DFS Post-order reversal).
