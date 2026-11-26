# Binary Trees: Types, Representations, and Properties

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define a **Binary Tree** and explain the structural significance of distinguished **left** and **right** child references.
- Differentiate between the five essential binary tree classifications: **Full**, **Complete**, **Perfect**, **Balanced**, and **Degenerate (Skewed)**.
- Apply mathematical capacity bounds: maximum nodes per level ($2^L$), maximum nodes for height $H$ ($2^{H+1} - 1$), and height bounds ($\lfloor \log_2 N \rfloor \le H \le N - 1$).
- Implement the two canonical storage representations: **Pointer-Based (`TreeNode`)** and **Array-Based (Implicit indices)**.
- Convert between pointer-based trees and array-based representations, and evaluate their memory trade-offs.

---

## Overview

In [01-tree-terminology.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/01-tree-terminology.md), we introduced general trees where a node can possess an arbitrary number of children. 

However, when we constrain every node to have **at most two children**, we obtain a **Binary Tree**. This constraint creates structural predictability: every child is distinctly designated as either a **left child** or a **right child**. Even if a node has only one child, distinguishing whether it is a left child or a right child produces mathematically distinct trees.

Binary trees form the structural foundation for many of the most important algorithms in computer science:
- **Binary Search Trees (BST)** (covered in file 05) enable average $O(\log N)$ search, insertion, and deletion.
- **Binary Heaps** (Week 12) implement high-performance priority queues using array-backed complete binary trees.
- **Expression Trees** evaluate algebraic and logical formulas in compilers.
- **Huffman Coding Trees** power lossless compression algorithms (ZIP, JPEG, MP3).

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
In a general tree, children are typically an unordered or ordered collection. In a binary tree, position is semantically significant:

```text
    Tree 1:          Tree 2:
      [ 1 ]           [ 1 ]
     /                     \
   [ 2 ]                  [ 2 ]
```

Tree 1 has a left child `2`. Tree 2 has a right child `2`. In general tree theory these might be considered isomorphic, but **in binary trees, Tree 1 and Tree 2 are distinct structures**.

---

## 2. The Five Key Classifications

Understanding the exact classification of a binary tree is critical because algorithm time complexity often depends directly on the tree's shape.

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

### Classification 1: Full (Strict / Proper) Binary Tree
A binary tree is **Full** if every node has **either 0 or 2 children**. No node has exactly 1 child.
- **Key Property:** In any non-empty full binary tree, the number of leaf nodes $L$ is always exactly one greater than the number of internal nodes $I$:
  $$L = I + 1$$
- **Use Case:** Expression parsing trees (operators are internal nodes with 2 operands; numbers/variables are leaves with 0 children).

### Classification 2: Complete Binary Tree
A binary tree is **Complete** if:
1. Every level from level 0 through level $H - 1$ is completely filled.
2. In the final level $H$, all nodes are filled **contiguously from left to right**, with no gaps.
- **Key Property:** Complete binary trees pack nodes tightly without wasted space. This allows them to be stored in flat sequential arrays without pointer overhead.
- **Use Case:** **Binary Heaps** and **Heapsort** (covered in Week 12).

### Classification 3: Perfect Binary Tree
A binary tree is **Perfect** if all internal nodes have exactly two children and all leaf nodes reside at the exact same depth level.
- **Key Property:** A perfect binary tree of height $H$ is both Full and Complete. It contains the absolute maximum possible number of nodes for that height:
  $$N = 2^{H+1} - 1$$
- For height $H = 2$: $N = 2^{2+1} - 1 = 7$ nodes.

### Classification 4: Balanced Binary Tree
A binary tree is **Balanced** if, for every node in the tree, the height difference between its left and right subtrees is at most 1 (and both subtrees are also balanced).
- **Key Property:** A balanced tree with $N$ nodes guarantees a logarithmic height of $O(\log N)$.
- **Use Case:** Self-balancing search trees (AVL trees, Red-Black trees) ensure worst-case $O(\log N)$ search time by maintaining balance invariants.

### Classification 5: Degenerate (Skewed) Binary Tree
A binary tree is **Degenerate** (or **Skewed**) if every internal node has only one child.
- If every node has only a right child, it is **Right-Skewed**.
- If every node has only a left child, it is **Left-Skewed**.
- **Performance Consequence:** A degenerate tree degenerates into a singly linked list. Its height is $H = N - 1$, causing tree traversal and search algorithms to degrade from $O(\log N)$ to $O(N)$ worst-case time.

---

## 3. Mathematical Bounds and Capacity Formulas

The geometric branching factor of 2 leads to predictable mathematical bounds:

### Formula 1: Maximum Nodes at Level $L$
At level $L$ (where root is level $0$), the maximum number of nodes is:
$$\text{Max Nodes at Level } L = 2^L$$
- Level 0: $2^0 = 1$ node (root)
- Level 1: $2^1 = 2$ nodes
- Level 2: $2^2 = 4$ nodes
- Level $L$: $2^L$ nodes

### Formula 2: Maximum Nodes for Tree of Height $H$
Summing the geometric series across all levels from $0$ to $H$:
$$N_{\text{max}} = \sum_{L=0}^{H} 2^L = 2^{H+1} - 1$$

| Height $H$ (edges) | Maximum Nodes $N$ |
|:---:|:---:|
| $0$ | $2^1 - 1 = 1$ |
| $1$ | $2^2 - 1 = 3$ |
| $2$ | $2^3 - 1 = 7$ |
| $3$ | $2^4 - 1 = 15$ |
| $H$ | $2^{H+1} - 1$ |

### Formula 3: Height Bounds for $N$ Nodes
Given $N$ nodes:
- **Best Case (Perfect/Complete):** Height is minimized when levels are fully packed:
  $$H_{\text{min}} = \lfloor \log_2 N \rfloor = \lceil \log_2(N + 1) \rceil - 1 \quad \implies \quad O(\log N)$$
- **Worst Case (Degenerate/Skewed):** Height is maximized when every node has 1 child:
  $$H_{\text{max}} = N - 1 \quad \implies \quad O(N)$$

```text
For N = 1,000,000 nodes:
- Balanced Height: ~ 20 operations
- Skewed Height:   1,000,000 operations
```
This comparison illustrates why maintaining tree balance is a central goal of tree algorithms.

---

## 4. Storage Representations: Pointers vs. Arrays

Binary trees are implemented using one of two distinct memory architectures:

### Strategy A: Pointer-Based Linked Representation
Each node is an independent heap-allocated object containing three attributes:
- `val`: The payload value.
- `left`: Pointer/reference to the left child node (or `None`).
- `right`: Pointer/reference to the right child node (or `None`).

```python
class BinaryTreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

- **Advantages:** Dynamically grows and shrinks without resizing; handles arbitrary tree shapes and sparse topologies cleanly.
- **Disadvantages:** Each node incurs pointer memory overhead (in Python, each node object plus reference pointers costs ~48+ bytes); nodes are scattered across memory, reducing CPU cache locality.

---

### Strategy B: Array-Based (Sequential) Implicit Representation
If a binary tree is **Complete**, we can store its nodes sequentially in a contiguous array without storing any explicit child or parent pointers!

The relationships are computed purely via integer index arithmetic (using 0-based indexing):

```text
Array indices:   [ 0,   1,   2,   3,   4,   5,   6 ]
Tree nodes:      [ A,   B,   C,   D,   E,   F,   G ]

                              [0: A]
                             /      \
                       [1: B]        [2: C]
                      /      \      /      \
                   [3: D]  [4: E] [5: F]  [6: G]
```

### The Index Arithmetic Rules (0-Indexed)
For any node at index $i$:
1. **Left Child Index:** $\text{left}(i) = 2i + 1$
2. **Right Child Index:** $\text{right}(i) = 2i + 2$
3. **Parent Index:** $\text{parent}(i) = \lfloor (i - 1) / 2 \rfloor \quad (\text{in Python: } (i - 1) // 2)$

For example, for node $C$ at index $i = 2$:
- Left child: $2(2) + 1 = 5$ (node $F$)
- Right child: $2(2) + 2 = 6$ (node $G$)
- Parent: $(2 - 1) // 2 = 0$ (node $A$)

### Pointer vs. Array Representation Comparison

| Feature | Pointer-Based Representation | Array-Based Representation |
|---|---|---|
| **Best Suited For** | General, irregular, or dynamic BSTs | **Complete** binary trees (Heaps) |
| **Pointers Required** | 2 pointers per node (`left`, `right`) | **Zero** explicit pointers |
| **Access Speed** | Pointer dereference | Instant $O(1)$ direct array index lookup |
| **Cache Locality** | Poor (nodes scattered in memory) | Excellent (contiguous memory buffer) |
| **Skewed Tree Memory** | $O(N)$ proportional to node count | Up to $O(2^N)$ sparse array with empty slots |

**Why arrays fail for sparse or skewed trees:** A right-skewed tree of height $H = 10$ with only 11 nodes would require an array size of $2^{11} - 1 = 2047$ slots, wasting over 99% of allocated space with `None` placeholders. Therefore, array representations are reserved for complete or near-complete trees.

---

## 5. Python Implementation and Verification

Below is a complete implementation featuring:
1. `BinaryTreeNode` class with tree inspection methods.
2. Classification checkers (`is_full`, `is_perfect`, `is_balanced`).
3. Serialization between pointer trees and array representations.

```python
class BinaryTreeNode:
    """Represents a node in a binary tree."""

    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

    def is_leaf(self):
        """Returns True if this node has no children."""
        return self.left is None and self.right is None

    def __repr__(self):
        return f"BinaryTreeNode({self.val})"


# =====================================================================
# Tree Structural Metrics
# =====================================================================

def get_height(root):
    """
    Computes the height of a binary tree (edges on longest downward path).
    Empty tree = -1; Leaf node = 0.
    """
    if root is None:
        return -1
    return 1 + max(get_height(root.left), get_height(root.right))


def count_nodes(root):
    """Computes total number of nodes in the binary tree."""
    if root is None:
        return 0
    return 1 + count_nodes(root.left) + count_nodes(root.right)


# =====================================================================
# Tree Classification Checkers
# =====================================================================

def is_full(root):
    """
    Returns True if every node has either 0 or 2 children.
    Time Complexity: O(N)
    Auxiliary Space: O(H) recursion stack
    """
    if root is None:
        return True
    # Leaf node has 0 children -> valid full node
    if root.left is None and root.right is None:
        return True
    # If both children exist, recursively check subtrees
    if root.left is not None and root.right is not None:
        return is_full(root.left) and is_full(root.right)
    # If exactly one child is None and the other is not -> not full
    return False


def is_perfect(root):
    """
    Returns True if the tree is perfect:
    All leaves are at the exact same depth and every internal node has 2 children.
    Equivalent to: Total Nodes == 2^(Height + 1) - 1.
    Time Complexity: O(N)
    """
    if root is None:
        return True
    h = get_height(root)
    n = count_nodes(root)
    return n == (2 ** (h + 1) - 1)


def is_balanced(root):
    """
    Returns (True, height) if the tree is height-balanced,
    where height difference of subtrees is <= 1 at every node.
    Returns (False, -1) otherwise.
    Time Complexity: O(N)
    """
    def check(node):
        if node is None:
            return True, -1
        left_bal, left_h = check(node.left)
        if not left_bal:
            return False, 0
        right_bal, right_h = check(node.right)
        if not right_bal:
            return False, 0

        balanced = abs(left_h - right_h) <= 1
        height = 1 + max(left_h, right_h)
        return balanced, height

    balanced, _ = check(root)
    return balanced


# =====================================================================
# Array Representation Conversion
# =====================================================================

def array_to_tree(arr, i=0):
    """
    Constructs a pointer-based binary tree from a 0-indexed level-order array.
    None represents missing/empty nodes.
    Time Complexity: O(N)
    """
    if i >= len(arr) or arr[i] is None:
        return None
    root = BinaryTreeNode(arr[i])
    root.left = array_to_tree(arr, 2 * i + 1)
    root.right = array_to_tree(arr, 2 * i + 2)
    return root


def tree_to_array(root):
    """
    Converts a complete/bounded binary tree to an array representation.
    Time Complexity: O(2^H) where H is tree height.
    """
    if root is None:
        return []
    h = get_height(root)
    max_slots = 2 ** (h + 1) - 1
    arr = [None] * max_slots

    def fill(node, i):
        if node is None or i >= max_slots:
            return
        arr[i] = node.val
        fill(node.left, 2 * i + 1)
        fill(node.right, 2 * i + 2)

    fill(root, 0)
    # Trim trailing None values for cleaner display
    while arr and arr[-1] is None:
        arr.pop()
    return arr
```

### Comprehensive Unit Assertions

```python
# -------------------------------------------------------------
# Test Case 1: Perfect Binary Tree
#           1
#         /   \
#        2     3
#       / \   / \
#      4   5 6   7
# -------------------------------------------------------------
perfect_tree = array_to_tree([1, 2, 3, 4, 5, 6, 7])
assert count_nodes(perfect_tree) == 7
assert get_height(perfect_tree) == 2
assert is_full(perfect_tree) is True
assert is_perfect(perfect_tree) is True
assert is_balanced(perfect_tree) is True
assert tree_to_array(perfect_tree) == [1, 2, 3, 4, 5, 6, 7]

# -------------------------------------------------------------
# Test Case 2: Full but NOT Perfect Tree
#           1
#         /   \
#        2     3
#       / \
#      4   5
# -------------------------------------------------------------
full_tree = BinaryTreeNode(1)
full_tree.left = BinaryTreeNode(2, BinaryTreeNode(4), BinaryTreeNode(5))
full_tree.right = BinaryTreeNode(3)

assert count_nodes(full_tree) == 5
assert is_full(full_tree) is True
assert is_perfect(full_tree) is False   # Leaves at depths 1 and 2
assert is_balanced(full_tree) is True   # abs(2 - 1) == 1 <= 1

# -------------------------------------------------------------
# Test Case 3: Complete Tree (Heap Shape)
#           1
#         /   \
#        2     3
#       / \   /
#      4   5 6
# -------------------------------------------------------------
complete_arr = [1, 2, 3, 4, 5, 6]
complete_tree = array_to_tree(complete_arr)
assert count_nodes(complete_tree) == 6
assert is_full(complete_tree) is False  # Node 3 has only 1 child (left child 6)
assert is_perfect(complete_tree) is False
assert is_balanced(complete_tree) is True
assert tree_to_array(complete_tree) == [1, 2, 3, 4, 5, 6]

# -------------------------------------------------------------
# Test Case 4: Degenerate (Right-Skewed) Tree
#      1 -> 2 -> 3
# -------------------------------------------------------------
skewed_tree = BinaryTreeNode(1)
skewed_tree.right = BinaryTreeNode(2)
skewed_tree.right.right = BinaryTreeNode(3)

assert count_nodes(skewed_tree) == 3
assert get_height(skewed_tree) == 2      # Height equals N - 1
assert is_full(skewed_tree) is False
assert is_perfect(skewed_tree) is False
assert is_balanced(skewed_tree) is False # Subtrees height difference > 1

# -------------------------------------------------------------
# Test Case 5: Empty and Single-Node Trees
# -------------------------------------------------------------
empty_tree = None
assert count_nodes(empty_tree) == 0
assert get_height(empty_tree) == -1
assert is_full(empty_tree) is True
assert is_perfect(empty_tree) is True
assert is_balanced(empty_tree) is True

single_node = BinaryTreeNode(42)
assert count_nodes(single_node) == 1
assert get_height(single_node) == 0
assert is_full(single_node) is True
assert is_perfect(single_node) is True
assert is_balanced(single_node) is True

# -------------------------------------------------------------
# Test Case 6: Array Index Arithmetic Verification
# -------------------------------------------------------------
# Verify parent/child formulas for index 2 (node C in a complete tree)
i = 2
left_idx = 2 * i + 1
right_idx = 2 * i + 2
parent_idx = (i - 1) // 2

assert left_idx == 5
assert right_idx == 6
assert parent_idx == 0

print("All binary tree classification and representation tests passed successfully!")
```

---

## 6. Common Pitfalls and Clarifications

### 1. Confusing "Full" and "Complete"
- A **Full tree** cares only about degree: every node has either 0 or 2 children. It can be completely unbalanced (e.g., a root with a leaf on the right and a deep cascade of 2-child nodes on the left).
- A **Complete tree** cares strictly about level packing: all levels are filled from left to right without gaps. It may have one node with exactly 1 child (the leftmost parent on the penultimate level).

### 2. Forgetting that Binary Trees Are Ordered
In general graph theory, children are an unordered set. In binary trees, `node.left` and `node.right` are distinct structural positions. Swapping a node's left child to become its right child creates a structurally different binary tree.

### 3. Relying on Array Storage for Arbitrary Binary Trees
Storing arbitrary or skewed binary trees in arrays causes exponential memory blowup ($2^H - 1$ slots). Use array storage only when the tree satisfies the **Complete Binary Tree** invariant (as in Binary Heaps).

---

## Key Takeaways

- A **Binary Tree** restricts every node to at most two children, distinctly labeled **left** and **right**.
- **Full**: Every node has 0 or 2 children ($L = I + 1$).
- **Complete**: All levels are filled from left to right with no gaps (optimal for array storage).
- **Perfect**: All internal nodes have 2 children and all leaves share the same depth ($N = 2^{H+1} - 1$).
- **Balanced**: Subtree height differences are $\le 1$ at every node, guaranteeing $H = O(\log N)$.
- **Skewed**: Degenerates into a linked list with worst-case height $H = N - 1$ ($O(N)$ operations).
- In [03-traversals.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/03-traversals.md), we systematically visit every node in a binary tree using recursive and iterative Depth-First (Pre, In, Post) and Breadth-First (Level-Order) traversals.
