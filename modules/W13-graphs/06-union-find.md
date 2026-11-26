# Disjoint Set Union (Union-Find): Near-Constant Connectivity and Cycle Detection

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define the **Disjoint Set Union (DSU) / Union-Find Abstract Data Type** and implement its core operations: **`find`** and **`union`**.
- Explain why a naive tree-based disjoint set degrades to $O(N)$ worst-case time on skewed inputs.
- Implement the two essential optimization techniques:
  - **Union by Rank / Size:** Preventing tree height growth by attaching shallower trees under deeper trees ($O(\log N)$ bound).
  - **Path Compression:** Flattening trees during traversal so all examined nodes point directly to the root.
- Analyze the **Inverse Ackermann Function $\alpha(N)$** and explain why combining both optimizations yields an amortized operational runtime of **$O(\alpha(N)) \approx O(1)$**.
- Apply Union-Find to solve classic graph problems: **Dynamic Connectivity**, **Cycle Detection in Undirected Graphs (Redundant Connection)**, and **Connected Component Counting**.

---

## Overview

In [03-breadth-first-search.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/03-breadth-first-search.md), we learned how to test whether two vertices are connected using BFS or DFS in $O(V + E)$ time.

However, consider a dynamic scenario where edges are added **one by one over time**, and between additions, we must repeatedly answer connectivity queries:
- *Query:* "Are computer A and computer B currently able to communicate?"
- *Update:* "Add a network cable connecting computer C and computer D."

If we re-ran BFS or DFS for every connectivity check, $Q$ queries across a network with $V$ vertices and $E$ edges would take $O(Q \times (V + E))$ time. For $Q = 100,000$ queries on a graph with $10,000$ nodes, this takes billions of operations!

The **Disjoint Set Union (Union-Find)** data structure solves dynamic connectivity and cycle detection in **nearly constant amortized time: $O(\alpha(N))$** per operation.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Disjoint Set Union (DSU)** | A data structure that maintains a collection of non-overlapping sets of elements. |
| **Representative (Root)** | The unique leader element chosen to identify a specific disjoint set. |
| **`find(x)`** | Returns the representative (root) of the set containing element $x$. |
| **`union(x, y)`** | Merges the set containing $x$ with the set containing $y$. |
| **Path Compression** | Flattening the tree structure during `find(x)` by making all traversed nodes point directly to the root. |
| **Union by Rank** | Merging trees by always attaching the root of the shallower tree under the root of the deeper tree. |
| **Inverse Ackermann $\alpha(N)$** | An extremely slow-growing mathematical function that remains $\le 4$ for all physically realizable inputs. |
| **Redundant Edge** | An edge whose endpoints already belong to the same connected component, forming an undirected cycle. |

---

## 1. The Disjoint Set ADT

A **Disjoint Set** data structure maintains a partition of $N$ elements into non-overlapping sets:
- Each set is represented as a **tree**, where each node points upward to its `parent`.
- Each set has a unique **representative** (or root node), which is its own parent: `parent[root] == root`.
- Two elements $x$ and $y$ belong to the same set **if and only if** `find(x) == find(y)`.

```text
Set 1 (Root = 0):              Set 2 (Root = 3):
      [ 0 ] (parent[0] = 0)          [ 3 ] (parent[3] = 3)
     /     \                               \
   [ 1 ]   [ 2 ]                           [ 4 ]
```

### Core Operations
1. `make_set(x)`: Creates a new set containing only element $x$ with `parent[x] = x`.
2. `find(x)`: Follows parent pointers upward to locate the representative root of the set containing $x$.
3. `union(x, y)`: Finds the root of $x$ and the root of $y$. If they differ, links one root to point to the other root.

---

## 2. The Naive Implementation and Why It Fails ($O(N)$)

In a naive implementation:
- `find(x)` iteratively follows `parent[x]` until `x == parent[x]`.
- `union(x, y)` simply sets `parent[find(x)] = find(y)`.

### The Skewed Chain Trap:
If we call `union(0, 1)`, then `union(1, 2)`, then `union(2, 3)`:
```text
[ 0 ] <- [ 1 ] <- [ 2 ] <- [ 3 ] <- [ 4 ]
```
The tree degenerates into a **singly linked list of height $N - 1$**!
Calling `find(4)` requires traversing all $N$ nodes, taking $O(N)$ worst-case time.
To prevent this degradation, computer scientists introduced two complementary optimizations: **Union by Rank** and **Path Compression**.

---

## 3. Optimization 1: Union by Rank / Size ($O(\log N)$)

Instead of arbitrarily choosing which root becomes the parent during `union(x, y)`, we track the **depth** of each tree:
- Each root maintains an integer `rank[i]`, representing an upper bound on its tree height.
- Initially, every single-element tree has `rank[i] = 0`.
- During `union(x, y)`:
  - If `rank[root_x] < rank[root_y]`: Attach `root_x` under `root_y`. The overall height does not increase!
  - If `rank[root_x] > rank[root_y]`: Attach `root_y` under `root_x`.
  - If `rank[root_x] == rank[root_y]`: Choose one as parent (say `root_x`), and increment its rank by 1: `rank[root_x] += 1`.

```text
Union by Rank:
Tree 1 (Rank 1):        Tree 2 (Rank 0):        Combined (Rank 1):
      [ 0 ]                   [ 3 ]                   [ 0 ]
     /     \                                         /  |  \
   [ 1 ]   [ 2 ]                                   [1] [2] [3]
Attaching shallower Tree 2 under deeper Tree 1 avoids increasing tree height!
```

**Theorem:** Union by Rank guarantees that the height of any tree with $N$ nodes is strictly bounded by:
$$H \le \lfloor \log_2 N \rfloor \implies O(\log N) \text{ time for find and union}$$

---

## 4. Optimization 2: Path Compression ($O(\alpha(N))$)

While Union by Rank prevents tree height from growing fast, **Path Compression** actively flattens the tree during every single `find` operation.

When executing `find(x)`, as the recursion unwinds back from the root, we update every visited node along the path to point **directly to the root**:

```text
Before Path Compression:                 After find(4):
          [ 0 ] (root)                         [ 0 ] (root)
            |                                 /  |  \   \
          [ 1 ]                             [1] [2] [3] [4]
            |
          [ 2 ]                          All nodes now point directly
            |                            to root! Future find() operations
          [ 3 ]                          take instantaneous O(1) time!
            |
          [ 4 ]
```

### Path Compression Implementation
With recursion, path compression is implemented in a single elegant line:

```python
def find(self, x):
    if self.parent[x] != x:
        # Re-assign parent pointer directly to the set representative
        self.parent[x] = self.find(self.parent[x])
    return self.parent[x]
```

---

## 5. The Inverse Ackermann Function $\alpha(N)$

When both **Union by Rank** and **Path Compression** are combined, the amortized time complexity per operation is:
$$\Theta(\alpha(N))$$
Where $\alpha(N)$ is the **Inverse Ackermann Function**.

### How Fast Does Ackermann Grow?
The Ackermann function $A(m, n)$ is one of the fastest-growing mathematical functions in computer science:
- $A(1, 1) = 3$
- $A(2, 2) = 7$
- $A(3, 3) = 61$
- $A(4, 2) = 2^{65536} - 3 \approx 10^{19729}$ (a number with nearly 20,000 decimal digits!)

### How Slow Does $\alpha(N)$ Grow?
The inverse function $\alpha(N)$ is the value $k$ such that $A(k, k) \ge N$:
- For $N = 4$: $\alpha(N) = 1$
- For $N = 61$: $\alpha(N) = 2$
- For $N = 10^{19729}$: $\alpha(N) \le 4$

Because the total number of atoms in the observable universe is estimated at approximately $10^{80}$, in any physical computer system:
$$\alpha(N) \le 4$$
For all practical computational purposes, **$\alpha(N)$ is a constant $\le 4$**.
Every `find` and `union` operation executes in **effectively instantaneous $O(1)$ amortized time**.

---

## 6. Graph Applications of Union-Find

### 1. Cycle Detection in Undirected Graphs (Redundant Connection)
Given a list of edges forming an undirected graph:
1. Initialize a Union-Find instance with all vertices.
2. For each edge $\{u, v\}$:
   - Find the roots of $u$ and $v$: `root_u = find(u)` and `root_v = find(v)`.
   - **If `root_u == root_v`:** $u$ and $v$ are **already connected** by an existing path! Adding this edge creates a cycle. This edge is the **redundant edge**!
   - **If `root_u != root_v`:** Merge the sets: `union(u, v)`.

---

### 2. Counting Connected Components in $O(1)$ Time
By initializing an integer `num_components = V`:
- Every time `union(u, v)` successfully merges two distinct components (`root_u != root_v`), decrement the counter:
  $$\text{num\_components} -= 1$$
- If `root_u == root_v`, the edge connects vertices within the same component, so the count is unchanged.
- The total number of connected components is available at any instant in $O(1)$ time!

---

## 7. Complete Python Implementation: `UnionFind`

Below is an implementation of a `UnionFind` class:

```python
class UnionFind:
    """
    Disjoint Set Union (Union-Find) with Path Compression and Union by Rank.
    Supports near-constant amortized O(alpha(N)) operations.
    """

    def __init__(self, size):
        self.num_components = size
        # parent[i] initially points to itself (each element is its own root)
        self.parent = list(range(size))
        # rank[i] tracks the approximate tree height (starts at 0)
        self.rank = [0] * size

    def find(self, x: int) -> int:
        """
        Finds the representative root of x with Path Compression.
        Time Complexity: Amortized O(alpha(N)) ~= O(1).
        """
        if self.parent[x] != x:
            # Path Compression: make parent point directly to representative root
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """
        Unions the sets containing x and y using Union by Rank.
        Returns True if a merge occurred, False if x and y were already in the same set.
        Time Complexity: Amortized O(alpha(N)) ~= O(1).
        """
        root_x = self.find(x)
        root_y = self.find(y)

        # Elements are already in the exact same set
        if root_x == root_y:
            return False

        # Union by Rank: attach shallower tree under deeper tree
        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        self.num_components -= 1
        return True

    def connected(self, x: int, y: int) -> bool:
        """Checks if x and y belong to the same component in O(alpha(N)) time."""
        return self.find(x) == self.find(y)
```

---

## 8. Comprehensive Verification and Edge Cases

```python
# -------------------------------------------------------------
# Test 1: Basic Union and Find Operations
# -------------------------------------------------------------
uf = UnionFind(size=5)
assert uf.num_components == 5

# Initially, all elements are in their own disjoint sets
for i in range(5):
    assert uf.find(i) == i

# Union(0, 1) and Union(2, 3)
assert uf.union(0, 1) is True
assert uf.union(2, 3) is True
assert uf.num_components == 3

# Check connectivity
assert uf.connected(0, 1) is True
assert uf.connected(2, 3) is True
assert uf.connected(0, 2) is False

# Union(1, 2) connects set {0, 1} with set {2, 3}
assert uf.union(1, 2) is True
assert uf.num_components == 2
assert uf.connected(0, 3) is True  # Transitive connectivity!

# Duplicate union returns False
assert uf.union(0, 3) is False
assert uf.num_components == 2


# -------------------------------------------------------------
# Test 2: Cycle Detection in Undirected Graph (Redundant Connection)
# -------------------------------------------------------------
# Edges: [[1,2], [1,3], [2,3]] (1-indexed graph)
# Edge [2, 3] creates a cycle!
def find_redundant_connection(edges):
    n = len(edges)
    dsu = UnionFind(size=n + 1)
    for u, v in edges:
        if not dsu.union(u, v):
            return [u, v]
    return []

assert find_redundant_connection([[1, 2], [1, 3], [2, 3]]) == [2, 3]

# Complex graph: [[1,2], [2,3], [3,4], [1,4], [1,5]] -> redundant is [1, 4]
assert find_redundant_connection([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]]) == [1, 4]


# -------------------------------------------------------------
# Test 3: Path Compression Verification
# -------------------------------------------------------------
# Verify that find() flattens the tree pointers
test_dsu = UnionFind(10)
# Manually construct a deep chain: 0 <- 1 <- 2 <- 3 <- 4
test_dsu.parent = [0, 0, 1, 2, 3, 5, 6, 7, 8, 9]
assert test_dsu.parent[4] == 3

# Calling find(4) must compress the path
root = test_dsu.find(4)
assert root == 0
assert test_dsu.parent[4] == 0  # 4 now points directly to root!
assert test_dsu.parent[3] == 0  # 3 now points directly to root!
assert test_dsu.parent[2] == 0  # 2 now points directly to root!


# -------------------------------------------------------------
# Test 4: Single Node and Disconnected Graphs
# -------------------------------------------------------------
solo = UnionFind(1)
assert solo.num_components == 1
assert solo.find(0) == 0
assert solo.union(0, 0) is False

print("All Union-Find algorithms and applications verified successfully!")
```

---

## 9. Common Pitfalls and Clarifications

### 1. Linking Children Instead of Roots in `union`
A common bug is writing `parent[x] = y` instead of updating the set representatives:
```python
# SEVERE BUG:
self.parent[x] = y  # Only links node x, leaving x's entire subtree behind!

# CORRECT:
root_x = self.find(x)
root_y = self.find(y)
self.parent[root_x] = root_y  # Links the entire set representative!
```

### 2. Union-Find Cannot Be Used for Directed Graph Cycles
Union-Find assumes edges are symmetric and bidirectional. If edge $0 \to 1$ and edge $0 \to 2$ are added, Union-Find places $\{0, 1, 2\}$ into the same set. If an edge $1 \to 2$ is subsequently inspected, Union-Find will report `find(1) == find(2)` and falsely declare a cycle, even though $0 \to 1 \to 2$ and $0 \to 2$ is an acyclic diamond DAG! For directed cycle detection, always use the **Three-Color Algorithm** (file 04) or **Kahn's Algorithm** (file 05).

---

## Key Takeaways

- **Union-Find (DSU)** maintains dynamic partitions of disjoint sets, supporting `find` and `union`.
- **Union by Rank:** Attaches shallower trees under deeper trees, guaranteeing $H \le O(\log N)$.
- **Path Compression:** Flattens trees during `find`, updating nodes to point directly to the root.
- Combining both optimizations achieves an amortized operational time of **$O(\alpha(N)) \approx O(1)$**, effectively constant for all physical datasets.
- Ideal for **Dynamic Connectivity**, **Undirected Cycle Detection**, and **Kruskal's Minimum Spanning Tree**.
- In [07-shortest-paths.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/07-shortest-paths.md), we explore single-source shortest paths on **weighted graphs**, implementing **Dijkstra's Algorithm** via min-heaps.
