# Binary Trees: Types, Representations, and Properties

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define a **Binary Tree** and explain the structural significance of distinguished **left** and **right** child references.
- Differentiate between the essential binary tree classifications: **Full**, **Complete**, **Perfect**, **Balanced**, and **Degenerate (Skewed)**.
- Apply the maximum nodes formula: at level $L$ ($2^L$) and for height $H$ ($2^{H+1} - 1$).
- Implement the two canonical storage representations: **Pointer-Based (`TreeNode`)** and **Array-Based (Implicit indices)**.
- Convert between pointer-based trees and array-based representations, and evaluate their memory trade-offs.

---

## Overview

In [01-tree-terminology.md](01-tree-terminology.md), we introduced general trees where a node can possess an arbitrary number of children. 

However, when we constrain every node to have **at most two children**, we obtain a **Binary Tree**. This constraint creates structural predictability: every child is distinctly designated as either a **left child** or a **right child**. Even if a node has only one child, distinguishing whether it is a left child or a right child produces mathematically distinct trees.

Binary trees form the structural foundation for many foundational algorithms in computer science:
- **Binary Search Trees (BST)** (covered in file 05) enable average $O(\log N)$ search, insertion, and deletion.
- **Binary Heaps** (Week 12) implement high-performance priority queues using array-backed complete binary trees.
- **Expression Trees** evaluate algebraic and logical formulas in compilers.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Binary Tree** | A hierarchical tree structure where every node has at most two children (left and right). |
| **Left / Right Subtree** | The binary tree rooted at a node's left or right child, respectively. |
| **Full Binary Tree** | A binary tree where every node has either strictly 0 or strictly 2 children. |
| **Complete Binary Tree** | A tree where all levels are fully filled except possibly the last, which is filled from left to right. |
| **Perfect Binary Tree** | A tree where all internal nodes have 2 children and all leaves reside at the exact same depth. |
| **Balanced Binary Tree** | A tree where the height difference between left and right subtrees of every node is at most 1 ($O(\log N)$ height). |
| **Degenerate (Skewed) Tree** | A tree where every internal node has only one child, reducing structural performance to a linked list ($O(N)$ height). |
| **Array Representation** | Storing a complete binary tree inside a sequential array using index arithmetic without explicit pointers. |

---

## 1. The Binary Tree Definition

A **Binary Tree** $T$ is either:
1. An **empty tree** ($\text{None}$), or
2. A tuple $(r, T_L, T_R)$ where $r$ is a root node, and $T_L$ and $T_R$ are disjoint binary trees called the **left subtree** and **right subtree** of $r$.

### Left Child vs. Right Child Distinction
In a general tree, children are an unordered collection. In a binary tree, position is semantically significant:

```text
    Tree 1:          Tree 2:
      [ 1 ]           [ 1 ]
     /                     \
   [ 2 ]                  [ 2 ]
```

Tree 1 has a left child `2`. Tree 2 has a right child `2`. In binary trees, Tree 1 and Tree 2 are distinct structures.

---

## 2. The Five Key Classifications

```text
1. Full Tree            2. Complete Tree         3. Perfect Tree
      ( 1 )                  ( 1 )                    ( 1 )
     /     \                /     \                  /     \
   ( 2 )   ( 3 )          ( 2 )   ( 3 )            ( 2 )   ( 3 )
          /     \        /     \                  /   \   /   \
        ( 4 )   ( 5 )  ( 4 )   ( 5 )            ( 4 ) ( 5 )( 6 ) ( 7 )

4. Degenerate (Skewed)  5. Balanced Tree
      ( 1 )                  ( 1 )
       \                    /     \
       ( 2 )              ( 2 )   ( 3 )
        \                /     \
        ( 3 )          ( 4 )   ( 5 )
```

1. **Full Binary Tree:** Every node has either 0 or 2 children ($L = I + 1$).
2. **Complete Binary Tree:** All levels are completely filled except possibly the last, which is filled from left to right without gaps. Used in **Binary Heaps** (Week 12).
3. **Perfect Binary Tree:** All internal nodes have 2 children and all leaves reside at the exact same depth level. Contains $N = 2^{H+1} - 1$ nodes.
4. **Balanced Binary Tree:** Subtree height difference is $\le 1$ at every node ($H = O(\log N)$). Self-balancing trees (such as AVL and Red-Black trees) fix height imbalances, but they are not covered in this course.
5. **Degenerate (Skewed) Binary Tree:** Every internal node has only one child ($H = N - 1$). Operations degrade to $O(N)$ as in a linked list.

---

## 3. Mathematical Bounds: The Maximum-Nodes Formulas

The geometric branching factor of 2 leads to simple capacity formulas:

### Formula 1: Maximum Nodes at Level $L$
At level $L$ (where root is level $0$), the maximum number of nodes is:
$$\text{Max Nodes at Level } L = 2^L$$

### Formula 2: Maximum Nodes for Tree of Height $H$
Summing the geometric series across levels from $0$ to $H$:
$$N_{\text{max}} = \sum_{L=0}^{H} 2^L = 2^{H+1} - 1$$

| Height $H$ (edges) | Maximum Nodes $N$ |
|:---:|:---:|
| $0$ | $2^1 - 1 = 1$ |
| $1$ | $2^2 - 1 = 3$ |
| $2$ | $2^3 - 1 = 7$ |
| $3$ | $2^4 - 1 = 15$ |
| $H$ | $2^{H+1} - 1$ |

---

## 4. Storage Representations: Pointers vs. Arrays

Binary trees are implemented using one of two memory architectures:

### Strategy A: Pointer-Based Linked Representation
Each node contains `val`, `left`, and `right` references:

```python
class BinaryTreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

    def is_leaf(self):
        return self.left is None and self.right is None
```

- **Best for:** General or irregular binary trees.
- **Trade-off:** Flexible dynamic growth, but incurs pointer overhead.

### Strategy B: Array-Based Implicit Representation
If a binary tree is **Complete**, its nodes can be stored sequentially in an array without explicit pointers:

```text
Array indices:   [ 0,   1,   2,   3,   4,   5,   6 ]
Tree nodes:      [ A,   B,   C,   D,   E,   F,   G ]

                              [0: A]
                             /      \
                       [1: B]        [2: C]
                      /      \      /      \
                   [3: D]  [4: E] [5: F]  [6: G]
```

**Index Arithmetic Rules (0-indexed):**
- $\text{left}(i) = 2i + 1$
- $\text{right}(i) = 2i + 2$
- $\text{parent}(i) = (i - 1) // 2$

For sparse or skewed trees, array representation wastes space ($O(2^H)$ empty slots); hence, it is reserved for complete trees (such as Heaps).

---

## 5. Python Implementation and Verification

```python
class BinaryTreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

    def is_leaf(self):
        return self.left is None and self.right is None


def get_height(root):
    """Computes tree height in edges. Empty tree: -1, leaf: 0."""
    if root is None:
        return -1
    return 1 + max(get_height(root.left), get_height(root.right))


def count_nodes(root):
    if root is None:
        return 0
    return 1 + count_nodes(root.left) + count_nodes(root.right)


def is_full(root):
    """Returns True if every node has either 0 or 2 children."""
    if root is None or root.is_leaf():
        return True
    if root.left is not None and root.right is not None:
        return is_full(root.left) and is_full(root.right)
    return False


def is_perfect(root):
    """Returns True if total nodes == 2^(height + 1) - 1."""
    if root is None:
        return True
    h = get_height(root)
    n = count_nodes(root)
    return n == (2 ** (h + 1) - 1)


def is_balanced(root):
    """Returns True if height difference between subtrees <= 1 at every node."""
    def check(node):
        if node is None:
            return True, -1
        l_bal, l_h = check(node.left)
        r_bal, r_h = check(node.right)
        if not l_bal or not r_bal:
            return False, 0
        return abs(l_h - r_h) <= 1, 1 + max(l_h, r_h)

    balanced, _ = check(root)
    return balanced


def array_to_tree(arr, i=0):
    """Constructs a tree from a 0-indexed complete tree array."""
    if i >= len(arr) or arr[i] is None:
        return None
    root = BinaryTreeNode(arr[i])
    root.left = array_to_tree(arr, 2 * i + 1)
    root.right = array_to_tree(arr, 2 * i + 2)
    return root
```

### Unit Assertions

```python
# Perfect tree: [1, 2, 3, 4, 5, 6, 7]
perfect = array_to_tree([1, 2, 3, 4, 5, 6, 7])
assert count_nodes(perfect) == 7
assert get_height(perfect) == 2
assert is_full(perfect) is True
assert is_perfect(perfect) is True
assert is_balanced(perfect) is True

# Complete but not full/perfect: [1, 2, 3, 4, 5, 6]
complete = array_to_tree([1, 2, 3, 4, 5, 6])
assert count_nodes(complete) == 6
assert is_full(complete) is False
assert is_perfect(complete) is False
assert is_balanced(complete) is True

# Degenerate (Skewed) Tree: 1 -> 2 -> 3
skewed = BinaryTreeNode(1, None, BinaryTreeNode(2, None, BinaryTreeNode(3)))
assert get_height(skewed) == 2
assert is_balanced(skewed) is False

# Array index arithmetic check
i = 2
assert 2 * i + 1 == 5      # left child
assert 2 * i + 2 == 6      # right child
assert (i - 1) // 2 == 0   # parent

print("All binary tree classification and representation tests passed successfully!")
```

---

## Common Pitfalls

1. **Confusing "Full" and "Complete":** A full tree requires degree 0 or 2 for all nodes. A complete tree requires compact left-to-right filling across all levels.
2. **Ordered Nature:** In binary trees, `node.left` and `node.right` are distinct structural positions, unlike general graphs.

---

## Summary and Next Steps

- A **Binary Tree** restricts each node to at most two children (left and right).
- Full ($L = I + 1$), Complete (compact left-to-right filling), and Perfect ($N = 2^{H+1} - 1$) describe canonical shapes.
- Complete binary trees map into flat arrays using index formulas: $2i + 1, 2i + 2, (i - 1) // 2$.
- In [03-traversals.md](03-traversals.md), we systematically visit every node using Pre-order, In-order, Post-order, and Level-order traversals.
