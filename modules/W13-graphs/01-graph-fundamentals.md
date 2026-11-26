# Graph Fundamentals: Terminology, Classifications, and Properties

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define a **Graph** mathematically as an ordered pair $G = (V, E)$ consisting of a vertex set $V$ and an edge set $E$.
- Differentiate between primary graph classifications: **Directed vs. Undirected**, **Weighted vs. Unweighted**, **Cyclic vs. Acyclic**, and **Dense vs. Sparse**.
- Calculate quantitative graph metrics: **Degree**, **In-Degree**, **Out-Degree**, and prove the **Handshaking Lemma** ($\sum \text{deg}(v) = 2|E|$).
- Identify topological sub-structures: **Paths**, **Simple Paths**, **Cycles**, **Connected Components**, and **Strongly Connected Components (SCC)**.
- Contrast the relational constraints of **Linear Structures**, **Trees**, and **Graphs**.
- Model graphs in Python and verify structural invariants with unit assertions.

---

## Overview

In previous weeks, we progressed through increasingly sophisticated data structures:
- **Arrays & Linked Lists** (Weeks 3–5): Linear, $1 \to 1$ sequential relationships.
- **Stacks & Queues** (Week 6): Constrained linear entry and exit endpoints.
- **Trees & Binary Search Trees** (Week 11): Hierarchical, $1 \to \text{many}$ branching relationships with strict constraints (exactly one root, no cycles, exactly one path between any two nodes).

However, many of the most critical systems in modern engineering cannot be represented as strict hierarchies or linear chains:
- **Social Networks:** Friendships and follower graphs form arbitrary networks with mutual connections and dense clusters.
- **Transportation & Logistics:** Airline flight routes, railway tracks, and road systems feature two-way roads, one-way streets, toll costs, and physical distances.
- **The World Wide Web:** Web pages link to one another in an arbitrary web of directed URLs with millions of cycles.
- **Dependency Graphs:** Software build systems (e.g., Makefiles, package managers) track dependencies between libraries that must be resolved in topological order.

A **Graph** is the most general and expressive non-linear data structure in computer science. By dropping the hierarchical constraints of trees, graphs allow arbitrary relationships, multiple paths, loops, and disconnected clusters.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Graph $G = (V, E)$** | A non-linear data structure consisting of a set of vertices $V$ and a set of connecting edges $E$. |
| **Vertex (Node)** | A discrete entity or data container within a graph. |
| **Edge (Arc)** | A relationship or link connecting a pair of vertices. |
| **Directed Graph (Digraph)** | A graph where edges have a defined direction, represented as ordered pairs $(u, v)$. |
| **Undirected Graph** | A graph where edges are bidirectional, represented as unordered pairs $\{u, v\}$. |
| **Weighted Graph** | A graph where each edge carries a numerical weight or cost (e.g., distance, latency, capacity). |
| **Degree** | The number of edges incident to a vertex in an undirected graph. |
| **In-Degree / Out-Degree** | The number of incoming edges and outgoing edges incident to a vertex in a directed graph. |
| **Handshaking Lemma** | The theorem stating that the sum of degrees of all vertices in an undirected graph equals $2|E|$. |
| **Connected Component** | A maximal subgraph in an undirected graph where any two vertices are connected by a path. |

---

## 1. The Mathematical Definition of a Graph

Formally, a **Graph** $G$ is an ordered pair:
$$G = (V, E)$$
Where:
- $V$ is a non-empty set of **vertices** (also called **nodes**):
  $$V = \{v_1, v_2, \dots, v_n\}$$
  The size of the vertex set is denoted $|V|$ or $V$.
- $E$ is a set of **edges** (also called **arcs** or links) that connect pairs of vertices:
  $$E \subseteq V \times V$$
  The size of the edge set is denoted $|E|$ or $E$.

```text
Undirected Graph:                        Directed Graph (Digraph):
       [ 0 ]                                    [ 0 ]
      /     \                                  /     \
    /         \                              v         v
  [ 1 ] ---- [ 2 ]                         [ 1 ] ----> [ 2 ]
    |                                        |
  [ 3 ]                                      v
                                           [ 3 ]

V = {0, 1, 2, 3}                         V = {0, 1, 2, 3}
E = {(0,1), (0,2), (1,2), (1,3)}         E = {(0,1), (0,2), (1,2), (1,3)}
```

### The Architectural Spectrum: Lists vs. Trees vs. Graphs

| Structure | Predecessors / Parents | Successors / Children | Cycles Permitted? | Disconnections? |
|---|---|---|---|---|
| **Linked List** | At most 1 | At most 1 | No | No (single chain) |
| **Tree** | Exactly 1 (except Root = 0) | Arbitrary ($\le 2$ for binary) | **Strictly No** | **Strictly No** ($E = V - 1$) |
| **Graph** | Arbitrary | Arbitrary | **Yes** | **Yes** (multiple components) |

**Fundamental Insight:** A Tree is simply a restricted subset of a Graph: an undirected graph that is **connected and acyclic**.

---

## 2. Core Classifications of Graphs

### Classification 1: Directed vs. Undirected

1. **Undirected Graph:**
   - Edges have no orientation. An edge $\{u, v\}$ indicates a bidirectional relationship: you can travel freely from $u$ to $v$, and from $v$ to $u$.
   - Real-World Example: Facebook friendships (two users must mutually be friends).
   - Symmetry: If $(u, v) \in E$, then $(v, u) \in E$.

2. **Directed Graph (Digraph):**
   - Edges have direction. An edge $(u, v)$ points **from $u$ to $v$**:
     - $u$ is the **source** (initial vertex).
     - $v$ is the **target** (terminal vertex).
   - Real-World Example: Twitter/X followers, web page hyperlinks, currency exchange conversions.
   - Travel from $v$ to $u$ is only permitted if a distinct reverse edge $(v, u)$ exists.

---

### Classification 2: Weighted vs. Unweighted

1. **Unweighted Graph:**
   - All edges represent pure connectivity. Every edge has an identical uniform cost of $1$.
   - Shortest path is measured purely by the **minimum number of edges** traversed (solved via **BFS** in file 03).

2. **Weighted Graph:**
   - Every edge $(u, v)$ has an assigned numerical value $w(u, v) \in \mathbb{R}$ known as its **weight**, **cost**, or **distance**.
   - Real-World Example: GPS navigation systems (weights = travel time in minutes or physical distance in kilometers).
   - Shortest path is measured by the **minimum sum of edge weights** (solved via **Dijkstra's Algorithm** in file 07).

---

### Classification 3: Cyclic vs. Acyclic

1. **Cyclic Graph:**
   - Contains at least one **cycle**: a closed path $\langle v_0, v_1, \dots, v_k \rangle$ where $v_0 = v_k$ and $k \ge 3$ (for undirected) or $k \ge 1$ (for directed), with no repeated edges.
   - Algorithms must track visited vertices using a `visited` set to avoid infinite loops!

2. **Acyclic Graph:**
   - Contains zero cycles.
   - An undirected acyclic graph is a collection of trees (a **Forest**).
   - A **Directed Acyclic Graph (DAG)** is a directed graph with no directed cycles. DAGs model task scheduling, prerequisite flows, and git commit histories (covered in file 05: Topological Sort).

---

### Classification 4: Dense vs. Sparse Graphs

How many edges can a graph with $V$ vertices contain?

1. **Maximum Edges in an Undirected Graph:**
   Each vertex can connect to all other $V - 1$ vertices. Dividing by 2 because edges are bidirectional:
   $$|E|_{\text{max}} = \frac{|V|(|V| - 1)}{2} = \Theta(|V|^2)$$

2. **Maximum Edges in a Directed Graph:**
   Each vertex can have an outgoing edge to every other vertex:
   $$|E|_{\text{max}} = |V|(|V| - 1) = \Theta(|V|^2)$$

- **Dense Graph:** A graph where the number of edges approaches the maximum: $|E| \approx \Theta(|V|^2)$. (Best represented by an **Adjacency Matrix**).
- **Sparse Graph:** A graph where the number of edges is much smaller than $|V|^2$, typically $|E| \approx O(|V|)$. (Best represented by an **Adjacency List**).
- Most real-world graphs (the web, road networks, social networks) are **extremely sparse**. A person with 500 friends in a network of 1 billion users has edges to only $0.00005\%$ of the network!

---

## 3. Quantitative Metrics: Degree and the Handshaking Lemma

### Degree in Undirected Graphs
The **degree** of a vertex $v$, denoted $\text{deg}(v)$, is the number of edges incident to $v$.
- A vertex with $\text{deg}(v) = 0$ is an **isolated vertex**.
- A vertex with $\text{deg}(v) = 1$ is a **pendant / leaf vertex**.

### The Handshaking Lemma (First Theorem of Graph Theory)
In any undirected graph $G = (V, E)$, the sum of the degrees of all vertices is exactly twice the number of edges:
$$\sum_{v \in V} \text{deg}(v) = 2|E|$$

**Mathematical Proof:**
- Every edge $e = \{u, v\}$ connects exactly two endpoints: $u$ and $v$.
- When summing the degrees of all vertices, edge $e$ is counted exactly twice: once in $\text{deg}(u)$, and once in $\text{deg}(v)$.
- Therefore, the total sum of degrees must equal $2 \times |E|$.

**Important Corollary:** In any undirected graph, the number of vertices that have an **odd degree** must be **even**. (If there were an odd number of odd vertices, the sum of all degrees would be odd, contradicting $2|E|$).

---

### Degree in Directed Graphs
In a directed graph, edges have orientation, dividing degree into two independent metrics:
1. **In-Degree ($\text{deg}^-(v)$):** The number of edges pointing **into** vertex $v$.
2. **Out-Degree ($\text{deg}^+(v)$):** The number of edges pointing **out of** vertex $v$.
3. **Total Degree:** $\text{deg}(v) = \text{deg}^-(v) + \text{deg}^+(v)$.

**Directed Handshaking Invariant:**
Every directed edge $(u, v)$ leaves one vertex and enters another. Therefore:
$$\sum_{v \in V} \text{deg}^-(v) = \sum_{v \in V} \text{deg}^+(v) = |E|$$

---

## 4. Connectivity, Paths, and Components

```text
Connected Component 1:            Connected Component 2:
     [ A ] ---- [ B ]                    [ D ]
       \        /                          |
        \      /                         [ E ]
         [ C ]
```

### Paths and Cycles
- **Path:** An alternating sequence of vertices and edges $\langle v_0, e_1, v_1, e_2, \dots, v_k \rangle$ such that edge $e_i$ connects $v_{i-1}$ and $v_i$.
- **Simple Path:** A path where **no vertex is repeated**.
- **Cycle:** A path of length $\ge 3$ (in undirected graphs) where the starting and ending vertices are identical ($v_0 = v_k$), and all intermediate vertices are distinct.
- **Length of a Path:** The number of edges along the path (or the sum of edge weights in a weighted graph).

### Connectivity in Undirected Graphs
- Two vertices $u$ and $v$ are **connected** if there exists at least one path between them.
- An undirected graph is **Connected** if every pair of vertices in $V$ is connected by a path.
- If a graph is not connected, it partitions into disjoint **Connected Components**. A connected component is a maximal connected subgraph.

### Connectivity in Directed Graphs
In directed graphs, path existence is non-symmetric (a path from $u \to v$ does not imply a path from $v \to u$):
1. **Strongly Connected:** A directed graph is **Strongly Connected** if, for every pair of vertices $u$ and $v$, there exists a directed path from $u$ to $v$ **AND** a directed path from $v$ to $u$.
2. **Weakly Connected:** A directed graph is **Weakly Connected** if replacing all directed edges with undirected edges produces a connected undirected graph.

---

## 5. Python Modeling and Verification

Below is a Python representation modeling both undirected and directed graphs, computing quantitative metrics and verifying topological theorems:

```python
class GraphModel:
    """
    An explicit object-oriented model of a graph for analyzing
    topological properties, degrees, and connectivity theorems.
    """

    def __init__(self, is_directed=False):
        self.is_directed = is_directed
        self.vertices = set()
        self.edges = set()  # Stores tuples of (u, v) or frozenset({u, v})

    def add_vertex(self, v):
        self.vertices.add(v)

    def add_edge(self, u, v, weight=1):
        self.vertices.add(u)
        self.vertices.add(v)
        if self.is_directed:
            self.edges.add((u, v, weight))
        else:
            # Undirected: store canonical representation
            edge_rep = (min(u, v), max(u, v), weight)
            self.edges.add(edge_rep)

    def degree(self, v):
        """Returns degree of v in an undirected graph."""
        if self.is_directed:
            raise ValueError("Use in_degree() or out_degree() for directed graphs")
        count = 0
        for u1, u2, _ in self.edges:
            if u1 == v or u2 == v:
                count += 1
        return count

    def in_degree(self, v):
        """Returns in-degree of v in a directed graph."""
        if not self.is_directed:
            raise ValueError("in_degree is only defined for directed graphs")
        return sum(1 for src, tgt, _ in self.edges if tgt == v)

    def out_degree(self, v):
        """Returns out-degree of v in a directed graph."""
        if not self.is_directed:
            raise ValueError("out_degree is only defined for directed graphs")
        return sum(1 for src, tgt, _ in self.edges if src == v)
```

---

## 6. Comprehensive Verification and Edge Cases

Let us construct test graphs and mathematically verify the Handshaking Lemma, degree counts, and edge capacities:

```python
# -------------------------------------------------------------
# Test 1: Undirected Graph and Handshaking Lemma
# -------------------------------------------------------------
# Triangle with an attached tail:
#      0 ---- 1
#      |    / |
#      |   /  |
#      |  /   |
#      2 ---- 3
# Edges: (0,1), (0,2), (1,2), (1,3), (2,3) -> 5 edges
ug = GraphModel(is_directed=False)
ug.add_edge(0, 1)
ug.add_edge(0, 2)
ug.add_edge(1, 2)
ug.add_edge(1, 3)
ug.add_edge(2, 3)

assert len(ug.vertices) == 4
assert len(ug.edges) == 5

# Individual degrees:
# 0 is connected to 1, 2 -> degree 2
# 1 is connected to 0, 2, 3 -> degree 3
# 2 is connected to 0, 1, 3 -> degree 3
# 3 is connected to 1, 2 -> degree 2
assert ug.degree(0) == 2
assert ug.degree(1) == 3
assert ug.degree(2) == 3
assert ug.degree(3) == 2

# Verify Handshaking Lemma: sum(degrees) == 2 * |E|
degree_sum = sum(ug.degree(v) for v in ug.vertices)
total_edges = len(ug.edges)
assert degree_sum == 2 * total_edges  # 2 + 3 + 3 + 2 = 10 == 2 * 5!

# Verify Handshaking Corollary: Odd degree vertices count must be even
odd_vertices = [v for v in ug.vertices if ug.degree(v) % 2 != 0]
assert len(odd_vertices) % 2 == 0  # Vertices 1 and 2 are odd -> count is 2 (even!)


# -------------------------------------------------------------
# Test 2: Directed Graph (Digraph) Degree Invariant
# -------------------------------------------------------------
# Directed edges: 0->1, 0->2, 1->2, 2->3
dg = GraphModel(is_directed=True)
dg.add_edge(0, 1)
dg.add_edge(0, 2)
dg.add_edge(1, 2)
dg.add_edge(2, 3)

assert len(dg.vertices) == 4
assert len(dg.edges) == 4

# In-degrees:
assert dg.in_degree(0) == 0  # Source node
assert dg.in_degree(1) == 1
assert dg.in_degree(2) == 2
assert dg.in_degree(3) == 1  # Sink node

# Out-degrees:
assert dg.out_degree(0) == 2
assert dg.out_degree(1) == 1
assert dg.out_degree(2) == 1
assert dg.out_degree(3) == 0

# Verify Directed Handshaking: sum(in_deg) == sum(out_deg) == |E|
sum_in = sum(dg.in_degree(v) for v in dg.vertices)
sum_out = sum(dg.out_degree(v) for v in dg.vertices)
assert sum_in == 4
assert sum_out == 4
assert sum_in == sum_out == len(dg.edges)


# -------------------------------------------------------------
# Test 3: Disconnected Graph with Isolated Vertex
# -------------------------------------------------------------
disc = GraphModel(is_directed=False)
disc.add_vertex("isolated")
disc.add_edge("A", "B")

assert disc.degree("isolated") == 0
assert disc.degree("A") == 1
assert disc.degree("B") == 1
assert sum(disc.degree(v) for v in disc.vertices) == 2 * len(disc.edges)


# -------------------------------------------------------------
# Test 4: Maximum Edges Formula Verification
# -------------------------------------------------------------
# Complete Graph K_4 has V=4, E = 4*(3)/2 = 6 edges
k4 = GraphModel(is_directed=False)
nodes = [0, 1, 2, 3]
for i in range(len(nodes)):
    for j in range(i + 1, len(nodes)):
        k4.add_edge(nodes[i], nodes[j])

assert len(k4.edges) == 6
for v in k4.vertices:
    assert k4.degree(v) == 3  # Every vertex connects to all 3 other vertices

print("All Graph Fundamental properties and theorems verified successfully!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Conflating Undirected and Directed Edge Counts
When representing an undirected edge between `0` and `1`:
- In an adjacency list, `1` appears in `0`'s neighbor list, and `0` appears in `1`'s neighbor list.
- Beginners frequently count this as two distinct edges. It is **one physical edge** with two directed pointers representing bidirectional traversal.

### 2. Assuming Every Graph is Connected
In trees, every node is reachable from the root. In general graphs, vertices can belong to disjoint, isolated components. Any graph traversal algorithm (BFS, DFS) that starts at an arbitrary node will only visit vertices in that node's connected component! To process the entire graph, algorithms must iterate through all vertices in $V$, invoking traversal on any unvisited node.

### 3. Edge Case: Self-Loops and Parallel Edges
- A **Simple Graph** contains no self-loops (edges from $u \to u$) and no multi-edges (multiple edges connecting the same pair of vertices).
- Unless explicitly stated, introductory graph algorithms assume simple graphs. If a self-loop exists, it contributes 2 to the degree of that vertex in the Handshaking Lemma.

---

## Key Takeaways

- A **Graph** $G = (V, E)$ is the most general non-linear structure, modeling arbitrary interconnected relationships.
- **Undirected** edges are bidirectional unordered pairs; **Directed** edges are one-way ordered pairs $(u \to v)$.
- **Handshaking Lemma:** The sum of all vertex degrees in an undirected graph strictly equals $2|E|$.
- The number of vertices with odd degree in an undirected graph is always **even**.
- Maximum edge capacity is $\Theta(|V|^2)$. Real-world networks are predominantly **sparse** ($|E| \ll |V|^2$).
- In [02-representations.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/02-representations.md), we explore how to store graphs in memory using **Adjacency Lists** versus **Adjacency Matrices**, analyzing their time and space trade-offs.
