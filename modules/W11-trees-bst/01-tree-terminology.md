# Tree Terminology and Hierarchical Data Structures

---

## Learning Objectives

By the end of this topic, you will be able to:

- Contrast linear data structures (arrays, linked lists) with non-linear hierarchical structures (trees).
- Identify and define the structural components of a tree: **root**, **edge**, **parent**, **child**, **siblings**, **leaf**, and **internal nodes**.
- Calculate quantitative tree metrics: **node depth**, **node height**, **tree height**, **node degree**, and **tree degree**.
- Verify the fundamental topological property: any valid tree with $N$ vertices contains exactly $N - 1$ edges with no cycles.
- Implement an arbitrary-degree (N-ary) tree in Python and compute structural metrics using recursion.

---

## Overview

In previous weeks, we explored linear data structures:
- **Arrays and Lists** (Weeks 3 & 4) arrange elements contiguously in a sequential memory line.
- **Linked Lists** (Week 5) connect nodes linearly where each node points to at most one successor.
- **Stacks and Queues** (Week 6) restrict access to the ends of a linear sequence.

While linear structures excel for sequences, playlists, and transaction queues, many real-world relationships are inherently **hierarchical**. In a corporate organization, a manager supervises multiple employees, who in turn supervise teams. In an operating system, directories contain subdirectories and files. On the web, an HTML document is structured as nested parent and child DOM tags.

A **Tree** is a non-linear data structure that represents hierarchical relationships. Unlike linear structures where each element has at most one predecessor and one successor, a tree node can branch into multiple successors, enabling efficient hierarchical modeling, logarithmic searches, and divide-and-conquer problem solving.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Tree** | A non-linear, hierarchical collection of nodes connected by directed edges with no cycles. |
| **Root** | The single top-most node in a tree with no incoming edges (no parent). |
| **Edge** | A directed connection or reference linking a parent node to a child node. |
| **Leaf Node** | A terminal node that has zero children (degree = 0). |
| **Internal Node** | A non-leaf node that possesses at least one child. |
| **Subtree** | Any node in the tree along with all of its descendants. |
| **Depth** | The number of edges along the path from the root node down to a specific node. |
| **Height** | The number of edges on the longest downward path from a node to a leaf. |
| **Degree** | The number of immediate children belonging to a specific node. |

---

## 1. Linear vs. Hierarchical Structures

Why do we need trees when we already have arrays and linked lists?

| Attribute | Linear Structures (Array, Linked List) | Hierarchical Structure (Tree) |
|---|---|---|
| **Relationship** | 1-to-1 (sequential: predecessor $\to$ successor) | 1-to-Many (parent $\to$ multiple children) |
| **Traversal Path** | Single path from beginning to end | Multiple branching paths |
| **Natural Fit** | Queues, histories, sorted lists, caches | File systems, DOM trees, organizational charts |
| **Search Time** | $O(N)$ unsorted, $O(\log N)$ sorted array | $O(\log N)$ in balanced search trees, $O(N)$ skewed |
| **Insertion Time** | $O(1)$ at end or $O(N)$ shift/scan | $O(\log N)$ in balanced search trees |

Trees provide the conceptual and architectural foundation for high-performance searching (Binary Search Trees), priority management (Heaps), dictionary prefix lookups (Tries), and routing infrastructure (B-Trees in databases).

---

## 2. Anatomy of a Tree

Consider the hierarchical file directory below:

```text
                  [ / (root) ]
                 /            \
           [ etc ]           [ home ]
           /     \           /      \
      [ hosts ] [ nginx ] [ alice ] [ bob ]
                             |         |
                          [ code ]  [ notes ]
```

### Core Components

1. **Node:** A data container holding a payload value and references (pointers) to its child nodes.
2. **Root:** The distinguished entry node of the tree (`/`). Every non-empty tree has exactly one root.
3. **Parent:** A node that has direct links to one or more subordinate nodes. For example, `home` is the parent of `alice` and `bob`.
4. **Child:** A node directly subordinate to another node. `alice` is a child of `home`.
5. **Siblings:** Nodes that share the exact same parent node. `alice` and `bob` are siblings.
6. **Leaf (External / Terminal Node):** A node with no children. Here, `hosts`, `nginx`, `code`, and `notes` are leaves.
7. **Internal (Non-Terminal) Node:** A node with at least one child. Here, `/`, `etc`, `home`, `alice`, and `bob` are internal nodes.
8. **Subtree:** A portion of a tree that is itself a valid tree. The node `home` and its descendants form a subtree of the root `/`.
9. **Ancestor:** Any node along the upward path from a node to the root. Ancestors of `code` are `alice`, `home`, and `/`.
10. **Descendant:** Any node reachable by proceeding downward along child links. Descendants of `home` are `alice`, `bob`, `code`, and `notes`.

---

## 3. Positional and Quantitative Metrics

To analyze algorithms operating on trees, computer scientists measure the structural dimensions of nodes and trees.

```text
Level 0:                 [ A ]                 Depth = 0, Height = 2
                        /     \
Level 1:             [ B ]   [ C ]             Depth = 1, Height = 1 (B), 0 (C)
                    /     \
Level 2:         [ D ]   [ E ]                 Depth = 2, Height = 0
```

### Depth of a Node
The **depth** of a node $u$ is the length (number of edges) of the unique path from the root node to $u$:
- $\text{Depth}(\text{root}) = 0$
- $\text{Depth}(u) = \text{Depth}(\text{parent}(u)) + 1$
- In the diagram above:
  - $\text{Depth}(A) = 0$
  - $\text{Depth}(B) = 1$, $\text{Depth}(C) = 1$
  - $\text{Depth}(D) = 2$, $\text{Depth}(E) = 2$

### Height of a Node
The **height** of a node $u$ is the number of edges on the longest downward path from $u$ to any leaf node in its subtree:
- $\text{Height}(\text{leaf}) = 0$
- $\text{Height}(u) = 1 + \max(\{\text{Height}(v) \mid v \text{ is a child of } u\})$
- In the diagram above:
  - $\text{Height}(D) = 0$, $\text{Height}(E) = 0$, $\text{Height}(C) = 0$ (all are leaves)
  - $\text{Height}(B) = 1 + \max(0, 0) = 1$
  - $\text{Height}(A) = 1 + \max(\text{Height}(B), \text{Height}(C)) = 1 + \max(1, 0) = 2$

### Height of the Tree
The **height of a tree** is defined as the height of its root node (or equivalently, the maximum depth of any node in the tree):
$$\text{Height}(\text{Tree}) = \text{Height}(\text{Root}) = \max_{u \in \text{Tree}} \text{Depth}(u)$$

**Note on Conventions:** Some textbooks count nodes instead of edges (defining the height of a single-node tree as 1). In modern computer science, algorithms literature (including CLRS), and technical interviews, the edge-based definition is standard:
- An empty tree has height $-1$.
- A single-node tree (just the root) has height $0$.

### Depth vs. Height Comparison

| Characteristic | Depth | Height |
|---|---|---|
| **Measurement Direction** | Measures downward from the **Root** | Measures downward from the **Node to a Leaf** |
| **Reference Anchor** | Fixed at the top (Root has Depth = 0) | Fixed at the bottom (Leaves have Height = 0) |
| **Root Value** | Always $0$ | Equals the height of the entire tree |
| **Leaf Value** | Can vary (depends on distance from root) | Always $0$ |

### Degree
- **Degree of a Node:** The total number of immediate children that node has.
  - Node $A$ has degree 2 (children $B$ and $C$).
  - Node $C$ has degree 0 (it is a leaf).
- **Degree of a Tree:** The maximum degree among all nodes in the tree:
  $$\text{Degree}(\text{Tree}) = \max_{u \in \text{Tree}} \text{Degree}(u)$$
  A tree where every node has degree $\le 2$ is a **Binary Tree**.

---

## 4. Fundamental Mathematical Properties

Three mathematical properties govern all tree structures:

### Property 1: The Edge-to-Node Relation ($E = N - 1$)
Every non-empty tree with $N$ nodes has exactly $N - 1$ edges.

**Proof Sketch:** 
- Every node in a tree, except the root, has exactly one incoming edge connecting it to its parent.
- The root has 0 incoming edges.
- Therefore, summing the incoming edges for all $N$ nodes yields $0 + (N - 1) = N - 1$ edges.

### Property 2: Unique Paths
Between the root and any node $u$, there exists **exactly one simple path**. 
If two distinct paths existed between any two nodes, the graph would contain a cycle (a loop), violating the definition of a tree.

### Property 3: Connected and Acyclic
A tree is an undirected connected graph with no cycles. Removing any single edge disconnects the tree into two separate components (subtrees). Adding any new edge between two existing nodes creates exactly one cycle.

---

## 5. Implementing a General (N-ary) Tree in Python

Let us build a general tree node class in Python. Each node stores a `value` and a list of `children`:

```python
class TreeNode:
    """Represents a node in a general (N-ary) tree."""

    def __init__(self, value):
        self.value = value
        self.children = []

    def add_child(self, child_node):
        """Adds a child node to this node's children list."""
        if not isinstance(child_node, TreeNode):
            raise TypeError("Child must be an instance of TreeNode")
        self.children.append(child_node)
        return child_node

    def is_leaf(self):
        """Returns True if this node has no children."""
        return len(self.children) == 0

    def degree(self):
        """Returns the number of immediate children."""
        return len(self.children)

    def __repr__(self):
        return f"TreeNode({self.value!r})"
```

### Computing Tree Metrics with Recursion

Recall from Week 7 that trees are inherently recursive data structures: each child of a node is the root of its own subtree. We can compute size, leaves, and height using clean recursive functions:

```python
def count_nodes(root):
    """
    Computes the total number of nodes in the tree.
    Time Complexity: O(N) where N is the number of nodes.
    Auxiliary Space: O(H) where H is the height of the tree (recursion stack).
    """
    if root is None:
        return 0
    total = 1  # Count the current node
    for child in root.children:
        total += count_nodes(child)
    return total


def count_leaves(root):
    """
    Counts the number of leaf nodes (nodes with 0 children).
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return 0
    if root.is_leaf():
        return 1
    leaf_count = 0
    for child in root.children:
        leaf_count += count_leaves(child)
    return leaf_count


def tree_height(root):
    """
    Calculates the height of a tree (number of edges on longest path to a leaf).
    By convention:
      - None (empty tree): -1
      - Single node (leaf): 0
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return -1
    if root.is_leaf():
        return 0
    max_child_height = max(tree_height(child) for child in root.children)
    return 1 + max_child_height


def node_depth(root, target_value, current_depth=0):
    """
    Finds the depth of a node containing target_value.
    Returns the depth integer if found, or -1 if the target is not in the tree.
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return -1
    if root.value == target_value:
        return current_depth
    for child in root.children:
        found = node_depth(child, target_value, current_depth + 1)
        if found != -1:
            return found
    return -1


def tree_degree(root):
    """
    Finds the maximum degree among all nodes in the tree.
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return 0
    current_max = root.degree()
    for child in root.children:
        child_max = tree_degree(child)
        if child_max > current_max:
            current_max = child_max
    return current_max
```

### Verification and Edge Cases

Let us construct a tree and verify the metrics with explicit unit assertions:

```python
# Build the example tree:
#               "root"
#             /   |   \
#          "bin" "etc" "home"
#                       /   \
#                    "dev" "user"
#                            |
#                         "notes"

root = TreeNode("root")
bin_node = root.add_child(TreeNode("bin"))
etc_node = root.add_child(TreeNode("etc"))
home_node = root.add_child(TreeNode("home"))

dev_node = home_node.add_child(TreeNode("dev"))
user_node = home_node.add_child(TreeNode("user"))

notes_node = user_node.add_child(TreeNode("notes"))

# 1. Total Nodes verification
# Nodes: root, bin, etc, home, dev, user, notes -> 7 nodes
assert count_nodes(root) == 7

# 2. Fundamental Theorem: Edges = Nodes - 1
total_nodes = count_nodes(root)
total_edges = 6
assert total_edges == total_nodes - 1

# 3. Leaf Nodes verification
# Leaves: bin, etc, dev, notes -> 4 leaves
assert count_leaves(root) == 4

# 4. Tree Height verification
# Longest path: root -> home -> user -> notes (3 edges)
assert tree_height(root) == 3

# 5. Node Depths
assert node_depth(root, "root") == 0
assert node_depth(root, "etc") == 1
assert node_depth(root, "home") == 1
assert node_depth(root, "user") == 2
assert node_depth(root, "notes") == 3
assert node_depth(root, "non_existent") == -1

# 6. Degrees
assert root.degree() == 3         # children: bin, etc, home
assert home_node.degree() == 2     # children: dev, user
assert user_node.degree() == 1     # child: notes
assert notes_node.degree() == 0    # leaf
assert tree_degree(root) == 3

# Edge Case 1: Empty Tree
assert count_nodes(None) == 0
assert count_leaves(None) == 0
assert tree_height(None) == -1
assert node_depth(None, "anything") == -1

# Edge Case 2: Single Node Tree
single = TreeNode("solo")
assert count_nodes(single) == 1
assert count_leaves(single) == 1
assert tree_height(single) == 0
assert node_depth(single, "solo") == 0
assert single.degree() == 0
assert tree_degree(single) == 0

print("All tree terminology tests and assertions passed successfully!")
```

---

## 6. Common Pitfalls and Clarifications

### 1. Conflating Height and Depth
- **Depth** measures distance from the top (the Root). The root has depth 0, and depth increases as you move downward toward the leaves.
- **Height** measures distance from the bottom (Leaves). Every leaf has height 0, and height increases as you move upward toward the root.
- A node's depth plus its height is **not necessarily** equal to the tree height, unless that node lies on the longest path in the tree.

### 2. Forgetting the -1 Height Convention for Empty Trees
When implementing recursive algorithms:
- `tree_height(leaf) == 0`
- If we define `tree_height(None) == 0`, then a single node tree would calculate `1 + max(0, 0) = 1`, which contradicts the edge-count definition!
- Defining `tree_height(None) == -1` guarantees that `1 + max(-1, -1) = 0` for a single-node leaf, maintaining mathematical consistency.

### 3. Tree vs. Graph Distinction
Every tree is a graph, but not every graph is a tree. For an undirected graph to qualify as a tree, it must satisfy:
1. It is fully connected (every node is reachable from any other node).
2. It contains no cycles.
3. It has exactly $N - 1$ edges for $N$ vertices.

---

## Key Takeaways

- A **Tree** is an acyclic, connected, hierarchical data structure with one root and directed parent-to-child edges.
- Every non-empty tree with $N$ nodes has exactly **$N - 1$ edges**.
- **Depth** counts edges downward from the root ($0$ at the root). **Height** counts edges on the longest downward path to a leaf ($0$ at a leaf).
- The height of a tree is the height of its root node, or the maximum depth among all nodes.
- In [02-binary-trees.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/02-binary-trees.md), we constrain each node to at most two children, unlocking structured traversal orders and logarithmic search capabilities.
