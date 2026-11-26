# Graph Representations: Matrices, Lists, and Memory Complexity

---

## Learning Objectives

By the end of this topic, you will be able to:

- Implement the three canonical graph storage representations in Python: **Adjacency Matrix**, **Adjacency List**, and **Edge List**.
- Compare the time and space complexity of fundamental graph operations: edge lookup (`has_edge`), neighbor iteration, and edge insertion/deletion.
- Explain why **Adjacency Lists ($O(V + E)$ space)** are the industry standard for sparse graphs, while **Adjacency Matrices ($O(V^2)$ space)** are reserved for dense graphs.
- Implement bidirectional conversion algorithms to transform between Adjacency Matrices and Adjacency Lists.
- Represent weighted and directed graphs across matrix and list representations.
- Avoid the shallow copy trap when allocating 2D adjacency grids in Python.

---

## Overview

In [01-graph-fundamentals.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/01-graph-fundamentals.md), we defined a Graph mathematically as an abstract set of vertices $V$ and connecting edges $E$.

To process a graph computationally, we must translate this mathematical definition into an efficient concrete memory layout. The choice of representation dictates the asymptotic runtime of all downstream graph algorithms:
- An algorithm that iterates over a node's neighbors runs in **$O(\text{deg}(u))$** time with an Adjacency List, but degrades to **$O(V)$** with an Adjacency Matrix.
- Storing a large sparse road network with 1 million cities takes **~88 Megabytes** in an Adjacency List, but requires **~4 Terabytes** in an Adjacency Matrix!

In this module, we examine the three canonical graph representations, evaluate their operational trade-offs, and implement conversion tools between them.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Adjacency Matrix** | A 2D array of size $|V| \times |V|$ where cell `M[u][v]` records the presence or weight of an edge from $u$ to $v$. |
| **Adjacency List** | A collection (array or dictionary) of size $|V|$ where each entry $u$ points to an iterable of its adjacent neighbors. |
| **Edge List** | A flat list of tuples `(u, v, weight)` enumerating all edges in the graph. |
| **Sparse Graph** | A graph where $|E| \ll |V|^2$ (e.g., $|E| \approx O(|V|)$), optimal for Adjacency Lists. |
| **Dense Graph** | A graph where $|E| \approx |V|^2$, optimal for Adjacency Matrices. |
| **Edge Lookup** | The operation of testing whether a direct edge connects vertex $u$ to vertex $v$. |
| **Neighbor Iteration** | Traversing all vertices $v$ directly adjacent to a given vertex $u$. |

---

## 1. Representation 1: The Adjacency Matrix

An **Adjacency Matrix** is a 2D square matrix $M$ of dimensions $|V| \times |V|$:
$$M[u][v] = \begin{cases} 
1 \text{ (or weight } w) & \text{if } (u, v) \in E \\ 
0 \text{ (or } \infty \text{ / None)} & \text{if } (u, v) \notin E 
\end{cases}$$

Consider the sample undirected graph with 4 vertices ($V = \{0, 1, 2, 3\}$):

```text
       0 ---- 1
       |    / |
       |   /  |
       |  /   |
       2 ---- 3

Adjacency Matrix M (4 x 4):
       v=0   v=1   v=2   v=3
u=0 [   0,    1,    1,    0   ]
u=1 [   1,    0,    1,    1   ]
u=2 [   1,    1,    0,    1   ]
u=3 [   0,    1,    1,    0   ]
```

### Key Structural Properties
1. **Symmetry in Undirected Graphs:** In any undirected graph without directed edges, the adjacency matrix is **symmetric along the main diagonal**:
   $$M[u][v] == M[v][u]$$
2. **Main Diagonal Zeroes:** In a simple graph (a graph without self-loops), the main diagonal consists entirely of zeroes ($M[i][i] == 0$).
3. **Directed Graphs:** In a directed graph, $M[u][v]$ represents an edge pointing **from $u$ to $v$**. The matrix is generally asymmetric.
4. **Weighted Graphs:** Instead of storing `1`, `M[u][v]` stores the edge weight $w(u, v)$. Non-existent edges are indicated using `float('inf')` or `None`.

### Python Allocation: The Shallow Copy Trap
Recall from [Week 3 (Arrays)](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W03-arrays/05-2d-arrays-and-matrices.md) that creating 2D matrices using multiplication copies references rather than allocating new lists:

```python
# BUG: Every row is an alias of the exact same list in memory!
# matrix = [[0] * V] * V 
# Modifying matrix[0][1] = 1 will modify column 1 in EVERY row!

# CORRECT: List comprehension allocates distinct inner lists:
matrix = [[0] * V for _ in range(V)]
```

---

## 2. Representation 2: The Adjacency List (Industry Standard)

An **Adjacency List** represents a graph as an array or dictionary of size $|V|$. For every vertex $u$, we store an iterable containing all of its adjacent neighbors.

```text
       0 ---- 1
       |    / |
       |   /  |
       |  /   |
       2 ---- 3

Adjacency List Representation:
Vertex 0 -> [ 1, 2 ]
Vertex 1 -> [ 0, 2, 3 ]
Vertex 2 -> [ 0, 1, 3 ]
Vertex 3 -> [ 1, 2 ]
```

### In Python: Dictionary of Lists or `defaultdict`
In Python, using a dictionary or `collections.defaultdict(list)` provides great flexibility: vertices do not have to be integers $0 \dots V-1$; they can be strings (e.g., city names, IP addresses) or custom objects:

```python
from collections import defaultdict

# Unweighted Graph
adj_list = defaultdict(list)
adj_list["Delhi"].append("Mumbai")
adj_list["Mumbai"].append("Delhi")

# Weighted Graph (stores tuples of (neighbor, weight))
weighted_adj = defaultdict(list)
weighted_adj["Delhi"].append(("Mumbai", 1400))
weighted_adj["Mumbai"].append(("Delhi", 1400))
```

### Using Hash Sets for $O(1)$ Edge Lookups
If your application requires both fast neighbor iteration AND instant edge existence checks, store neighbors inside a **set** instead of a list:
```python
adj_set = defaultdict(set)
adj_set[0].add(1)
# Checking has_edge(0, 1):
is_neighbor = 1 in adj_set[0]  # O(1) instantaneous lookup!
```

---

## 3. Representation 3: The Edge List

An **Edge List** represents a graph as a simple flat array of all edges:

```python
# Unweighted Edge List: tuples of (u, v)
edge_list = [(0, 1), (0, 2), (1, 2), (1, 3), (2, 3)]

# Weighted Edge List: tuples of (u, v, weight)
weighted_edges = [(0, 1, 5.0), (0, 2, 8.5), (1, 2, 9.0)]
```

- **Space Complexity:** Strictly $O(E)$ memory.
- **Primary Use Case:** Algorithms that process edges globally by weight, such as **Kruskal's Minimum Spanning Tree** and the **Bellman-Ford Algorithm**.
- **Limitation:** Extremely inefficient for local vertex queries. Answering `get_neighbors(u)` requires scanning the entire list of $E$ edges ($O(E)$ time).

---

## 4. Operational Complexity Comparison

The table below contrasts the time and space complexity of fundamental graph operations:

| Operation | Adjacency Matrix | Adjacency List (List) | Adjacency List (Set) | Edge List |
|---|---|---|---|---|
| **Space Complexity** | $\Theta(V^2)$ | **$\Theta(V + E)$** | **$\Theta(V + E)$** | **$\Theta(E)$** |
| **Check Edge `(u, v)`** | **$O(1)$** | $O(\text{deg}(u))$ | **$O(1)$** | $O(E)$ |
| **Iterate Neighbors of `u`** | $O(V)$ | **$O(\text{deg}(u))$** | **$O(\text{deg}(u))$** | $O(E)$ |
| **Add Edge `(u, v)`** | **$O(1)$** | **$O(1)$** | **$O(1)$** | **$O(1)$** |
| **Delete Edge `(u, v)`** | **$O(1)$** | $O(\text{deg}(u))$ | **$O(1)$** | $O(E)$ |
| **Add Vertex** | $O(V^2)$ (realloc matrix) | **$O(1)$** | **$O(1)$** | **$O(1)$** |

---

## 5. Real-World Memory Footprint: Why Matrices Fail on Sparse Networks

To understand why the **Adjacency List** is the universal standard in production software, consider modeling a realistic web graph or social network:
- Number of Vertices: $|V| = 1,000,000$ (1 million users).
- Average Connections: $\text{deg}(u) \approx 50$ friends per user.
- Total Edges: $|E| = 50 \times 10^6$ edges.

### 1. Memory Required by an Adjacency Matrix
An Adjacency Matrix requires a grid of $10^6 \times 10^6$ cells:
$$\text{Cells} = 10^{12} \text{ (One Trillion Cells)}$$
Even if each cell takes only 1 byte (a boolean flag):
$$\text{Memory} = 10^{12} \text{ bytes} \approx 1,000 \text{ Gigabytes} = 1 \text{ Terabyte of RAM!}$$
The system immediately crashes with an `OutOfMemoryError`. Furthermore, $99.995\%$ of those cells store empty `0`s!

### 2. Memory Required by an Adjacency List
An Adjacency List allocates memory only for edges that actually exist:
$$\text{Memory} \propto |V| + |E| = 10^6 + (50 \times 10^6) \approx 51 \times 10^6 \text{ entries}$$
Using 64-bit integer pointers:
$$\text{Memory} \approx 51 \times 10^6 \times 8 \text{ bytes} \approx 408 \text{ Megabytes!}$$
408 Megabytes easily fits into the memory of a consumer smartphone or standard server. **For any sparse graph ($|E| \ll |V|^2$), the Adjacency List is mandatory.**

---

## 6. Python Implementation and Bidirectional Conversion

Below is a complete implementation featuring:
1. `GraphMatrix` and `GraphAdjList` classes.
2. Conversion from Matrix to Adjacency List.
3. Conversion from Adjacency List to Matrix.

```python
from collections import defaultdict


class GraphAdjList:
    """Graph implemented via an Adjacency List."""

    def __init__(self, is_directed=False):
        self.is_directed = is_directed
        self.adj = defaultdict(list)

    def add_edge(self, u, v, weight=1):
        self.adj[u].append((v, weight))
        if not self.is_directed:
            self.adj[v].append((u, weight))

    def get_neighbors(self, u):
        """Returns list of (neighbor, weight) tuples."""
        return self.adj[u]

    def has_edge(self, u, v):
        """Checks if edge exists in O(deg(u)) time."""
        return any(neighbor == v for neighbor, _ in self.adj[u])


class GraphMatrix:
    """Graph implemented via an Adjacency Matrix."""

    def __init__(self, num_vertices, is_directed=False):
        self.V = num_vertices
        self.is_directed = is_directed
        # Correct 2D allocation avoiding shallow copy aliasing
        self.matrix = [[0] * num_vertices for _ in range(num_vertices)]

    def add_edge(self, u, v, weight=1):
        self.matrix[u][v] = weight
        if not self.is_directed:
            self.matrix[v][u] = weight

    def get_neighbors(self, u):
        """Returns list of (neighbor, weight) in O(V) time."""
        return [(v, self.matrix[u][v]) for v in range(self.V) if self.matrix[u][v] != 0]

    def has_edge(self, u, v):
        """Checks if edge exists in O(1) time."""
        return self.matrix[u][v] != 0


# =====================================================================
# Conversion Utilities
# =====================================================================

def matrix_to_adj_list(matrix, is_directed=False):
    """
    Converts an Adjacency Matrix to a GraphAdjList.
    Time Complexity: O(V^2)
    Space Complexity: O(V + E)
    """
    V = len(matrix)
    adj_graph = GraphAdjList(is_directed=is_directed)

    for u in range(V):
        # In undirected graphs, only iterate upper triangle to avoid duplicate edges
        start_v = 0 if is_directed else u
        for v in range(start_v, V):
            if matrix[u][v] != 0:
                adj_graph.add_edge(u, v, weight=matrix[u][v])

    return adj_graph


def adj_list_to_matrix(adj_graph, num_vertices):
    """
    Converts a GraphAdjList to a GraphMatrix.
    Time Complexity: O(V + E)
    Space Complexity: O(V^2)
    """
    matrix_graph = GraphMatrix(num_vertices, is_directed=adj_graph.is_directed)

    for u in range(num_vertices):
        for v, weight in adj_graph.get_neighbors(u):
            matrix_graph.matrix[u][v] = weight

    return matrix_graph
```

---

## 7. Comprehensive Verification and Edge Cases

```python
# -------------------------------------------------------------
# Test 1: Adjacency Matrix Operations
# -------------------------------------------------------------
# Undirected Graph with 4 vertices:
# Edges: (0,1, 10), (1,2, 20), (2,3, 30)
gm = GraphMatrix(num_vertices=4, is_directed=False)
gm.add_edge(0, 1, 10)
gm.add_edge(1, 2, 20)
gm.add_edge(2, 3, 30)

assert gm.has_edge(0, 1) is True
assert gm.has_edge(1, 0) is True  # Undirected symmetry
assert gm.has_edge(0, 3) is False

# Verify symmetry
for r in range(4):
    for c in range(4):
        assert gm.matrix[r][c] == gm.matrix[c][r]

# Verify neighbors
assert gm.get_neighbors(1) == [(0, 10), (2, 20)]


# -------------------------------------------------------------
# Test 2: Adjacency List Operations
# -------------------------------------------------------------
al = GraphAdjList(is_directed=False)
al.add_edge(0, 1, 10)
al.add_edge(1, 2, 20)
al.add_edge(2, 3, 30)

assert al.has_edge(0, 1) is True
assert al.has_edge(1, 0) is True
assert al.has_edge(0, 3) is False
assert set(al.get_neighbors(1)) == {(0, 10), (2, 20)}


# -------------------------------------------------------------
# Test 3: Bidirectional Conversion Accuracy
# -------------------------------------------------------------
# Convert Matrix to List
converted_list = matrix_to_adj_list(gm.matrix, is_directed=False)
assert converted_list.has_edge(0, 1) is True
assert converted_list.has_edge(1, 2) is True
assert converted_list.has_edge(2, 3) is True
assert converted_list.has_edge(0, 3) is False

# Convert List back to Matrix
converted_matrix = adj_list_to_matrix(converted_list, num_vertices=4)
assert converted_matrix.matrix == gm.matrix


# -------------------------------------------------------------
# Test 4: Directed Graph Representation
# -------------------------------------------------------------
# Directed edge 0 -> 1 (not 1 -> 0)
dir_gm = GraphMatrix(num_vertices=3, is_directed=True)
dir_gm.add_edge(0, 1, 5)

assert dir_gm.has_edge(0, 1) is True
assert dir_gm.has_edge(1, 0) is False  # One-way only!
assert dir_gm.matrix[0][1] == 5
assert dir_gm.matrix[1][0] == 0

dir_al = GraphAdjList(is_directed=True)
dir_al.add_edge(0, 1, 5)
assert dir_al.has_edge(0, 1) is True
assert dir_al.has_edge(1, 0) is False


# -------------------------------------------------------------
# Test 5: Isolated Vertices and Disconnected Components
# -------------------------------------------------------------
disc_gm = GraphMatrix(num_vertices=3, is_directed=False)
# Vertex 0 and 1 connected, vertex 2 isolated
disc_gm.add_edge(0, 1)
assert disc_gm.get_neighbors(2) == []
assert disc_gm.has_edge(2, 0) is False

print("All Graph Representation tests and conversions passed successfully!")
```

---

## 8. Common Pitfalls and Clarifications

### 1. Inverting Directed Graph Row/Column Semantics
By convention in computer science:
- `M[u][v]` means an edge pointing **from $u$ to $v$** ($u \to v$).
- Row $u$ represents outgoing edges from vertex $u$.
- Column $v$ represents incoming edges to vertex $v$.
- Swapping row and column transposes the directed graph!

### 2. Forgetting to Scale Space for Big Inputs
If a competitive programming problem specifies $V = 10^5$ vertices and $E = 2 \times 10^5$ edges, allocating an Adjacency Matrix (`[[0] * 100000 for _ in range(100000)]`) will trigger a **Memory Limit Exceeded (MLE)** verdict. Always check problem constraints: if $V > 5,000$, an Adjacency List is strictly required.

---

## Key Takeaways

- **Adjacency Matrix:** $O(V^2)$ space, $O(1)$ edge query, $O(V)$ neighbor scan. Optimal for **dense graphs** ($|E| \approx |V|^2$) or small vertex universes ($V \le 2,000$).
- **Adjacency List:** $O(V + E)$ space, $O(\text{deg}(u))$ neighbor scan. The **universal industry standard** for sparse graphs.
- **Edge List:** $O(E)$ space; ideal for global edge-processing algorithms (Kruskal's MST, Bellman-Ford).
- In [03-breadth-first-search.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/03-breadth-first-search.md), we build on adjacency lists to implement **Breadth-First Search (BFS)**, solving unweighted shortest path queries and connected component detection.
