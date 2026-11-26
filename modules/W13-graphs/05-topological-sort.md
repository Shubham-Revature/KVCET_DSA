# Topological Sort: Directed Acyclic Graphs and Dependency Resolution

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define a **Directed Acyclic Graph (DAG)** and state the theorem establishing why topological orderings exist strictly on DAGs.
- Formulate the definition of a **Topological Sort**: a linear ordering of vertices such that for every directed edge $(u, v)$, vertex $u$ precedes vertex $v$.
- Implement **Kahn's Algorithm (BFS with In-Degrees)** in $O(V + E)$ time and utilize it to detect circular dependency deadlocks.
- Implement the **DFS Post-Order Reversal Algorithm** with three-color cycle detection.
- Apply topological sorting to real-world dependency resolution problems: build automation (Makefiles), package dependency managers (`pip`, `npm`), and task scheduling (Course Schedule).
- Validate whether a given sequence is a valid topological ordering.

---

## Overview

In [04-depth-first-search.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/04-depth-first-search.md), we analyzed directed cycles and the three-color algorithm.

In software engineering, whenever tasks, compilation targets, or software modules possess **precedence constraints** (e.g., "Task A must complete before Task B can begin", or "Library X depends on Library Y"), the system forms a directed graph:
- If that graph contains a directed cycle (Module A depends on Module B, and Module B depends on Module A), the system is deadlocked: neither module can be compiled first.
- If the graph contains **zero directed cycles**, it is a **Directed Acyclic Graph (DAG)**.

On any valid DAG, there is guaranteed to be at least one linear sequence in which all tasks can be executed without violating any prerequisites. Finding this sequence is known as **Topological Sorting**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **DAG** | Directed Acyclic Graph: a directed graph containing zero directed cycles. |
| **Topological Sort** | A linear ordering of vertices in a DAG such that for every directed edge $u \to v$, $u$ appears before $v$. |
| **In-Degree** | The number of incoming directed edges pointing into a vertex (representing prerequisite count). |
| **Source Vertex** | A vertex with an in-degree of 0 (no prerequisites; can execute immediately). |
| **Sink Vertex** | A vertex with an out-degree of 0 (no dependent successors). |
| **Kahn's Algorithm** | A queue-based BFS algorithm that repeatedly removes vertices with in-degree 0 to build a topological sort. |
| **Circular Dependency** | A cycle in a dependency graph that prevents any valid topological ordering (causing deadlocks). |

---

## 1. What is a Topological Sort?

Given a Directed Acyclic Graph $G = (V, E)$, a **Topological Sort** is a linear permutation of its vertices $\langle v_1, v_2, \dots, v_n \rangle$ such that:
$$\forall (u, v) \in E, \quad u \text{ appears before } v \text{ in the ordering}$$

```text
Prerequisite Graph:
       [ Math 101 ] --------> [ Math 201 ] --------> [ Algorithms ]
            |                      ^                      ^
            v                      |                      |
       [ CS 101 ] ------------> [ CS 201 ] ---------------+

One Valid Topological Sort:
[ Math 101, CS 101, Math 201, CS 201, Algorithms ]
Every course appears only AFTER all of its prerequisites have been completed!
```

### The Fundamental Existence Theorem
A directed graph possesses a topological sort **if and only if it is a Directed Acyclic Graph (DAG)**.

**Proof of Impossibility with Cycles:**
Suppose a graph contains a directed cycle: $v_1 \to v_2 \to \dots \to v_k \to v_1$.
In any linear ordering:
- $v_1 \to v_2$ requires $v_1 < v_2$.
- $v_2 \to v_3$ requires $v_2 < v_3$.
- ...
- $v_k \to v_1$ requires $v_k < v_1$.
This implies $v_1 < v_2 < \dots < v_k < v_1$, which asserts $v_1 < v_1$—an impossible logical contradiction. Therefore, **no cyclic graph can be topologically sorted**.

### Topological Sorts Are Not Necessarily Unique
A single DAG can yield multiple valid topological orderings. In the course graph above:
- `[Math 101, CS 101, Math 201, CS 201, Algorithms]` is valid.
- `[Math 101, Math 201, CS 101, CS 201, Algorithms]` is also valid!
A topological sort is unique **if and only if** the graph contains a directed path visiting all vertices (a Hamiltonian Path).

---

## 2. Algorithm 1: Kahn's Algorithm (BFS with In-Degrees)

Kahn's algorithm is an intuitive, queue-based BFS algorithm that constructs the topological order from the front (sources) to the back (sinks).

### The Core Intuition:
1. Any vertex with $\text{in-degree} == 0$ has **no prerequisites**. It can be executed immediately!
2. When a vertex $u$ is executed, we remove $u$ from the graph. This removes all outgoing edges $(u \to v)$, which decrements the in-degree of all dependent neighbors $v$.
3. Any neighbor $v$ whose in-degree drops to $0$ has had all of its prerequisites satisfied and is now ready for execution.

```text
Kahn's Algorithm Trace:
Graph: 0 -> 2, 1 -> 2, 2 -> 3
Initial In-degrees: {0: 0, 1: 0, 2: 2, 3: 1}

Step 1: Vertices with in-degree 0: [0, 1]. Enqueue [0, 1].
Step 2: Pop 0 -> Add to topo_order. Neighbors: 2.
        Decrement in-degree of 2: in_deg[2] = 2 - 1 = 1.
Step 3: Pop 1 -> Add to topo_order. Neighbors: 2.
        Decrement in-degree of 2: in_deg[2] = 1 - 1 = 0!
        in_deg[2] is now 0 -> Enqueue 2!
Step 4: Pop 2 -> Add to topo_order. Neighbors: 3.
        Decrement in-degree of 3: in_deg[3] = 1 - 1 = 0!
        Enqueue 3.
Step 5: Pop 3 -> Add to topo_order.
Queue empty. Result: [0, 1, 2, 3] (All 4 vertices processed!)
```

### Automatic Cycle Detection in Kahn's Algorithm
If the graph contains a directed cycle, the vertices participating in the cycle (and their downstream dependents) will **never have their in-degrees drop to 0**.
- Consequently, they will never be pushed into the queue.
- When the queue empties, if $\text{len}(\text{topo\_order}) < |V|$, **the graph contains a directed cycle!**

```python
from collections import defaultdict, deque


def kahn_topological_sort(adj, all_vertices):
    """
    Computes a topological sort using Kahn's In-Degree BFS algorithm.
    Returns the ordered list of vertices if valid, or [] if a cycle exists.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    # Step 1: Calculate in-degree for every vertex
    in_degree = {v: 0 for v in all_vertices}
    for u in all_vertices:
        for v in adj.get(u, []):
            in_degree[v] = in_degree.get(v, 0) + 1

    # Step 2: Enqueue all source vertices (in-degree == 0)
    queue = deque([v for v in all_vertices if in_degree[v] == 0])
    topo_order = []

    # Step 3: Process vertices level-by-level
    while queue:
        u = queue.popleft()
        topo_order.append(u)

        for v in adj.get(u, []):
            in_degree[v] -= 1
            if in_degree[v] == 0:
                queue.append(v)

    # Step 4: Cycle verification
    if len(topo_order) == len(all_vertices):
        return topo_order
    else:
        # Cycle detected! (Not all vertices could be processed)
        return []
```

---

## 3. Algorithm 2: DFS Post-Order Reversal (Tarjan's Approach)

The second method uses Depth-First Search.

### The Core Intuition:
When DFS traverses a DAG, it dives down paths until it reaches a node with no unvisited outgoing edges (a **sink node**).
- A sink node has **no outgoing prerequisites**; all tasks depending on it have already been resolved.
- Therefore, in topological order, the sink node must appear **after** all of its ancestors!
- By recording each vertex when it finishes its recursive exploration (post-order) and then reversing the resulting list, we obtain a valid topological sort.

### Integrating the Three-Color Cycle Detection
To detect cycles, we use the `WHITE` / `GRAY` / `BLACK` states from [04-depth-first-search.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/04-depth-first-search.md):
- If DFS encounters a `GRAY` neighbor, a directed cycle exists: abort and return `[]`.

```python
WHITE = 0  # Unvisited
GRAY = 1   # Active in current call stack
BLACK = 2  # Fully explored and finished


def dfs_topological_sort(adj, all_vertices):
    """
    Computes a topological sort using DFS Post-Order Reversal.
    Returns the ordered list of vertices, or [] if a cycle is detected.
    Time Complexity: O(V + E)
    Auxiliary Space: O(V)
    """
    color = {v: WHITE for v in all_vertices}
    post_order = []
    has_cycle = False

    def dfs(u):
        nonlocal has_cycle
        if has_cycle:
            return

        color[u] = GRAY  # Mark entering stack

        for v in adj.get(u, []):
            if color[v] == GRAY:
                # Cycle detected!
                has_cycle = True
                return
            elif color[v] == WHITE:
                dfs(v)

        color[u] = BLACK  # Mark finished
        post_order.append(u)

    for node in all_vertices:
        if color[node] == WHITE:
            dfs(node)
            if has_cycle:
                return []

    # Reverse post-order to get topological sort
    post_order.reverse()
    return post_order
```

---

## 4. Comparing Kahn's Algorithm vs. DFS Post-Order

| Attribute | Kahn's Algorithm (BFS) | DFS Post-Order Reversal |
|---|---|---|
| **Traversal Strategy** | Breadth-First Search (FIFO Queue) | Depth-First Search (Call Stack / Recursion) |
| **Generation Order** | Built forward (Sources $\to$ Sinks) | Built backward (Sinks $\to$ Sources), then reversed |
| **Cycle Detection** | Vertex count check: `len(order) == V` | Three-Color state check (`GRAY` back edge) |
| **Recursion Risk** | **None** (purely iterative queue) | Subject to call stack limits on deep chains |
| **Preferred For** | Production task queues, job scheduling | Compiler syntax trees, dependency analysis |

---

## 5. Real-World Case Study: Course Schedule II

Let us model the classic university course schedule problem:
- Given $N$ courses labeled $0$ to $N - 1$, and an array of prerequisite pairs `[course, prereq]`, where `prereq` must be taken **before** `course` (directed edge: $\text{prereq} \to \text{course}$).
- Return the ordering of courses you should take to finish all courses. If impossible due to circular dependencies, return an empty list `[]`.

```python
def find_course_order(num_courses: int, prerequisites: list) -> list:
    """
    Solves Course Schedule II using Kahn's Algorithm.
    prerequisites contains pairs [course, prereq] meaning prereq -> course.
    """
    adj = defaultdict(list)
    in_degree = {i: 0 for i in range(num_courses)}

    for course, prereq in prerequisites:
        adj[prereq].append(course)  # Directed edge: prereq -> course
        in_degree[course] += 1

    queue = deque([c for c in range(num_courses) if in_degree[c] == 0])
    course_order = []

    while queue:
        curr = queue.popleft()
        course_order.append(curr)

        for dependent_course in adj[curr]:
            in_degree[dependent_course] -= 1
            if in_degree[dependent_course] == 0:
                queue.append(dependent_course)

    if len(course_order) == num_courses:
        return course_order
    return []  # Circular dependency detected!
```

---

## 6. Comprehensive Verification and Edge Cases

Let us build test cases verifying both topological sort algorithms and an automated validation checker:

```python
from collections import defaultdict, deque


def is_valid_topological_sort(adj, all_vertices, order):
    """
    Automated validator: Verifies that every edge (u -> v) has u before v in order.
    """
    if len(order) != len(all_vertices) or set(order) != set(all_vertices):
        return False

    position = {node: idx for idx, node in enumerate(order)}
    for u in all_vertices:
        for v in adj.get(u, []):
            # u must appear before v in the topological order
            if position[u] >= position[v]:
                return False
    return True


# -------------------------------------------------------------
# Test 1: Standard Multi-Path DAG
# -------------------------------------------------------------
# 5 -> 2, 5 -> 0, 4 -> 0, 4 -> 1, 2 -> 3, 3 -> 1
dag_adj = {
    5: [2, 0],
    4: [0, 1],
    2: [3],
    3: [1],
    1: [],
    0: []
}
nodes = [0, 1, 2, 3, 4, 5]

kahn_res = kahn_topological_sort(dag_adj, nodes)
dfs_res = dfs_topological_sort(dag_adj, nodes)

# Both algorithms must produce valid topological orderings
assert is_valid_topological_sort(dag_adj, nodes, kahn_res) is True
assert is_valid_topological_sort(dag_adj, nodes, dfs_res) is True


# -------------------------------------------------------------
# Test 2: Graph with Directed Cycle (Deadlock)
# -------------------------------------------------------------
# 0 -> 1 -> 2 -> 0
cycle_adj = {
    0: [1],
    1: [2],
    2: [0]
}
assert kahn_topological_sort(cycle_adj, [0, 1, 2]) == []
assert dfs_topological_sort(cycle_adj, [0, 1, 2]) == []


# -------------------------------------------------------------
# Test 3: Course Schedule Prerequisite Resolution
# -------------------------------------------------------------
# 4 courses: 1 and 2 require 0; 3 requires 1 and 2
# Prerequisites: [1, 0], [2, 0], [3, 1], [3, 2]
prereqs = [[1, 0], [2, 0], [3, 1], [3, 2]]
order = find_course_order(4, prereqs)
assert order[0] == 0  # Course 0 must be taken first
assert order[-1] == 3 # Course 3 must be taken last
assert set(order[1:3]) == {1, 2}

# Circular Prerequisite: 0 requires 1, 1 requires 0
assert find_course_order(2, [[0, 1], [1, 0]]) == []


# -------------------------------------------------------------
# Test 4: Disconnected Components in DAG
# -------------------------------------------------------------
# Component A: 0 -> 1
# Component B: 2 -> 3
disc_dag = {0: [1], 1: [], 2: [3], 3: []}
disc_nodes = [0, 1, 2, 3]

disc_kahn = kahn_topological_sort(disc_dag, disc_nodes)
assert is_valid_topological_sort(disc_dag, disc_nodes, disc_kahn) is True


# -------------------------------------------------------------
# Test 5: Single Node and Empty Graph
# -------------------------------------------------------------
assert kahn_topological_sort({42: []}, [42]) == [42]
assert dfs_topological_sort({42: []}, [42]) == [42]
assert kahn_topological_sort({}, []) == []
assert dfs_topological_sort({}, []) == []

print("All Topological Sort algorithms and validators verified successfully!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Reversing Edge Direction in Problem Statements
Pay close attention to wording in dependency problems:
- "Task A depends on Task B" means **$B$ must happen before $A$** ($B \to A$).
- If you accidentally model this as $A \to B$, the topological order will execute dependencies in reverse!
- Always establish: Edge direction $(u \to v)$ means **"$u$ is a prerequisite for $v$"**.

### 2. Assuming Kahn's Algorithm Modifies the Original Graph
In production code, do not delete vertices from the input dictionary. Kahn's algorithm only modifies the `in_degree` integer mapping. This preserves the original graph structure while tracking simulated vertex removals.

---

## Key Takeaways

- **Topological Sorting** produces a linear task order for Directed Acyclic Graphs (DAGs) such that all prerequisites precede dependent tasks.
- A topological sort exists **if and only if** the graph contains **zero directed cycles**.
- **Kahn's Algorithm (BFS):** Processes sources ($\text{in-degree} == 0$) iteratively. Detects cycles if $\text{len}(\text{result}) < |V|$.
- **DFS Post-Order Reversal:** Explores to sinks, records finished nodes, and reverses. Detects cycles using the 3-color state machine.
- Both algorithms execute in strictly linear **$O(V + E)$ time** and **$O(V)$ space**.
- In [06-union-find.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W13-graphs/06-union-find.md), we explore the **Disjoint Set Union (Union-Find)** data structure, enabling near-constant time cycle detection and dynamic component connectivity.
