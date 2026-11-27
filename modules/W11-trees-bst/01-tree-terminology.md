# Tree Terminology and Hierarchical Data Structures

---

## Learning Objectives

By the end of this topic, you will be able to:

- Contrast linear data structures (arrays, linked lists) with non-linear hierarchical structures (trees).
- Identify and define the structural components of a tree: **root**, **edge**, **parent**, **child**, **siblings**, **leaf**, and **internal nodes**.
- Calculate quantitative tree metrics: **node depth**, **node height**, **tree height**, **node degree**, and **tree degree**.
- Verify the fundamental relation: any valid non-empty tree with $N$ nodes contains exactly $N - 1$ edges.
- Implement a basic tree node structure in Python and compute structural metrics recursively.

---

## Overview

In previous weeks, we explored linear data structures:
- **Arrays and Lists** (Weeks 3 & 4) arrange elements contiguously in a sequential memory line.
- **Linked Lists** (Week 5) connect nodes linearly where each node points to at most one successor.
- **Stacks and Queues** (Week 6) restrict access to the ends of a linear sequence.

While linear structures excel for sequential data, many real-world relationships are inherently **hierarchical**. In a corporate organization, a manager supervises employees, who in turn supervise teams. In an operating system, directories contain subdirectories and files. On the web, an HTML document is structured as nested parent and child DOM tags.

A **Tree** is a non-linear data structure that represents hierarchical relationships. Unlike linear structures where each element has at most one predecessor and one successor, a tree node can branch into multiple successors, enabling efficient hierarchical modeling, logarithmic searches, and divide-and-conquer problem solving.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Tree** | A non-linear, hierarchical collection of nodes connected by directed parent-to-child edges without cycles. |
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

Trees provide the conceptual and architectural foundation for high-performance searching (Binary Search Trees), priority management (Heaps), and dictionary prefix lookups (Tries).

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

1. **Node:** A data container holding a value and references (pointers) to its child nodes.
2. **Root:** The distinguished entry node of the tree (`/`). Every non-empty tree has exactly one root.
3. **Parent:** A node that has direct links to subordinate nodes. For example, `home` is the parent of `alice` and `bob`.
4. **Child:** A node directly subordinate to another node. `alice` is a child of `home`.
5. **Siblings:** Nodes that share the same parent node. `alice` and `bob` are siblings.
6. **Leaf (Terminal Node):** A node with no children. Here, `hosts`, `nginx`, `code`, and `notes` are leaves.
7. **Internal Node:** A node with at least one child. Here, `/`, `etc`, `home`, `alice`, and `bob` are internal nodes.
8. **Subtree:** A portion of a tree that is itself a valid tree. The node `home` and its descendants form a subtree of the root `/`.
9. **Ancestor:** Any node along the upward path from a node to the root.
10. **Descendant:** Any node reachable by proceeding downward along child links.

---

## 3. Positional and Quantitative Metrics

```text
Level 0:                 [ A ]                 Depth = 0, Height = 2
                        /     \
Level 1:             [ B ]   [ C ]             Depth = 1, Height = 1 (B), 0 (C)
                    /     \
Level 2:         [ D ]   [ E ]                 Depth = 2, Height = 0
```

### Depth of a Node
The **depth** of a node $u$ is the number of edges from the root node to $u$:
- $\text{Depth}(\text{root}) = 0$
- $\text{Depth}(u) = \text{Depth}(\text{parent}(u)) + 1$

### Height of a Node
The **height** of a node $u$ is the number of edges on the longest downward path from $u$ to a leaf:
- $\text{Height}(\text{leaf}) = 0$
- $\text{Height}(u) = 1 + \max(\{\text{Height}(v) \mid v \text{ is a child of } u\})$

### Height of the Tree
The **height of a tree** is the height of its root node:
$$\text{Height}(\text{Tree}) = \text{Height}(\text{Root}) = \max_{u \in \text{Tree}} \text{Depth}(u)$$
- An empty tree has height $-1$.
- A single-node tree (just the root) has height $0$.

### Degree
- **Degree of a Node:** The number of immediate children of that node.
- **Degree of a Tree:** The maximum degree among all nodes in the tree. A tree where every node has degree $\le 2$ is a **Binary Tree**.

---

## 4. Fundamental Properties

1. **The Edge-to-Node Relation ($E = N - 1$):** Every non-empty tree with $N$ nodes has exactly $N - 1$ edges. Every node except the root has exactly one incoming edge from its parent.
2. **Unique Paths:** Between the root and any node $u$, there exists exactly one path.

*(Note: The formal graph-theoretic formulation of trees as connected acyclic graphs is covered in Week 13).*

---

## 5. Python Implementation: Basic Tree Representation

A concise tree node class and recursive metrics computation:

```python
class TreeNode:
    """Represents a node in a general tree."""

    def __init__(self, value):
        self.value = value
        self.children = []

    def add_child(self, child_node):
        self.children.append(child_node)
        return child_node

    def is_leaf(self):
        return len(self.children) == 0


def count_nodes(root):
    """Counts total nodes. O(N) time, O(H) space."""
    if root is None:
        return 0
    return 1 + sum(count_nodes(child) for child in root.children)


def count_leaves(root):
    """Counts leaf nodes. O(N) time, O(H) space."""
    if root is None:
        return 0
    if root.is_leaf():
        return 1
    return sum(count_leaves(child) for child in root.children)


def tree_height(root):
    """Computes tree height in edges. Empty tree: -1, single node: 0. O(N) time, O(H) space."""
    if root is None:
        return -1
    if root.is_leaf():
        return 0
    return 1 + max(tree_height(child) for child in root.children)
```

### Verification and Tests

```python
# Build example tree
root = TreeNode("root")
bin_node = root.add_child(TreeNode("bin"))
home_node = root.add_child(TreeNode("home"))
user_node = home_node.add_child(TreeNode("user"))

# Tests
assert count_nodes(root) == 4
assert count_nodes(root) - 1 == 3  # E = N - 1 relation
assert count_leaves(root) == 2     # "bin" and "user"
assert tree_height(root) == 2      # root -> home -> user (2 edges)

# Edge Cases
assert count_nodes(None) == 0
assert tree_height(None) == -1
assert tree_height(TreeNode("solo")) == 0
print("Tree terminology tests passed successfully!")
```

---

## 6. Common Pitfalls

1. **Conflating Height and Depth:** Depth measures downward from the root ($0$ at the root). Height measures upward from the leaves ($0$ at a leaf).
2. **Forgetting the -1 Convention for Empty Trees:** Defining an empty tree's height as $-1$ ensures that a single-node tree calculates $1 + \max(-1, -1) = 0$ edges, which matches the edge-count definition.

---

## Summary and Next Steps

- A **Tree** is an acyclic, hierarchical data structure with one root and parent-to-child edges.
- Every non-empty tree with $N$ nodes has exactly **$N - 1$ edges**.
- **Depth** counts edges downward from the root ($0$ at the root). **Height** counts edges on the longest downward path to a leaf ($0$ at a leaf).
- In [02-binary-trees.md](02-binary-trees.md), we constrain each node to at most two children, unlocking structured traversal orders and logarithmic search capabilities.
