# Practice: Trees and Binary Search Trees

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Solve classic binary tree and binary search tree interview problems with optimal time and space complexity.
- Implement **Lowest Common Ancestor (LCA)** in a BST leveraging search ordering to eliminate unnecessary subtree traversals.
- Extract the **Kth Smallest Element in a BST** using early-stopping In-order traversal.
- Construct level-by-level groupings via **Binary Tree Level Order Traversal** using `collections.deque`.
- Enumerate all valid paths in **Path Sum II** using backtracking on binary trees.
- Validate solutions with self-contained unit assertions covering edge cases (single nodes, skewed trees, and empty trees).

---

## Overview

This lab practice module provides tested Python implementations for seven canonical algorithmic problems across binary trees and binary search trees.

These problems test the practical application of the concepts covered in topics 01 through 05:
- Recursive divide-and-conquer decompositions.
- Order invariants in Binary Search Trees.
- Breadth-first level tracking with double-ended queues.
- Tree path tracking and backtracking state accumulation.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Lowest Common Ancestor (LCA)** | The deepest node in a tree that has both candidate nodes $p$ and $q$ as descendants. |
| **Kth Smallest in BST** | The element located at index $k - 1$ in the sorted In-order traversal of a BST. |
| **Level-Order Grouping** | Partitioning tree nodes into sublists corresponding to their exact depth level. |
| **Path Enumeration** | Backtracking through tree branches to collect all root-to-leaf paths meeting a constraint. |
| **Early Stopping** | Terminating a traversal immediately once the target condition or count is satisfied. |

---

## Shared Data Structure: BinaryTreeNode

All problems in this module use the standard binary tree node definition:

```python
class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

    def __repr__(self):
        return f"TreeNode({self.val})"
```

---

## Problem 1: Maximum Depth of Binary Tree

### Problem Statement
Given the `root` of a binary tree, return its maximum depth. The maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

**Examples:**
- `root = [3, 9, 20, None, None, 15, 7]` $\to$ Output: `3`
- `root = [1, None, 2]` $\to$ Output: `2`
- `root = []` $\to$ Output: `0`

### Algorithmic Strategy
1. **Base Case:** If `root is None`, depth is `0`.
2. **Recursive Step:** The depth of any node is $1 + \max(\text{depth}(\text{left}), \text{depth}(\text{right}))$.

```python
def max_depth(root: TreeNode) -> int:
    """
    Computes maximum depth of a binary tree.
    Time Complexity: O(N) - visits every node once.
    Auxiliary Space: O(H) - call stack where H is tree height.
    """
    if root is None:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

---

## Problem 2: Invert Binary Tree

### Problem Statement
Given the `root` of a binary tree, invert the tree (create its mirror reflection), and return its root.

**Examples:**
- Input: `[4, 2, 7, 1, 3, 6, 9]`
- Output: `[4, 7, 2, 9, 6, 3, 1]`

### Algorithmic Strategy
1. **Base Case:** If `root is None`, return `None`.
2. **Swap:** Swap `root.left` and `root.right`.
3. **Recurse:** Invert the left subtree and invert the right subtree.

```python
def invert_tree(root: TreeNode) -> TreeNode:
    """
    Inverts a binary tree in-place.
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return None

    # Swap left and right children
    root.left, root.right = root.right, root.left

    # Recurse on subtrees
    invert_tree(root.left)
    invert_tree(root.right)

    return root
```

---

## Problem 3: Validate Binary Search Tree

### Problem Statement
Given the `root` of a binary tree, determine if it is a valid Binary Search Tree (BST).

**Constraints:**
- The left subtree of a node contains only nodes with keys **strictly less than** the node's key.
- The right subtree of a node contains only nodes with keys **strictly greater than** the node's key.
- Both the left and right subtrees must also be binary search trees.

### Algorithmic Strategy
Maintain a valid bounding range `(low, high)` for each node:
- Root starts with `(-infinity, +infinity)`.
- Left child values must be in `(low, current.val)`.
- Right child values must be in `(current.val, high)`.

```python
def is_valid_bst(root: TreeNode) -> bool:
    """
    Validates BST invariant using interval bounding.
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    def validate(node, low, high):
        if node is None:
            return True
        if not (low < node.val < high):
            return False
        return validate(node.left, low, node.val) and validate(node.right, node.val, high)

    return validate(root, float("-inf"), float("inf"))
```

---

## Problem 4: Lowest Common Ancestor of a BST

### Problem Statement
Given a Binary Search Tree and two nodes $p$ and $q$, find their **Lowest Common Ancestor (LCA)**.
According to the definition of LCA: "The lowest common ancestor is defined between two nodes $p$ and $q$ as the lowest node in $T$ that has both $p$ and $q$ as descendants (where we allow a node to be a descendant of itself)."

```text
               [ 6 ]
             /       \
          [ 2 ]     [ 8 ]
         /     \   /     \
       [ 0 ]  [ 4 ][ 7 ] [ 9 ]
              /  \
            [ 3 ][ 5 ]

LCA of 2 and 8 is 6 (they split at 6).
LCA of 2 and 4 is 2 (2 is an ancestor of 4).
```

### Algorithmic Strategy
Take advantage of the **BST Invariant**:
1. If both $p$ and $q$ are strictly smaller than `root.val`, the LCA must reside in the **left subtree**.
2. If both $p$ and $q$ are strictly greater than `root.val`, the LCA must reside in the **right subtree**.
3. If $p$ and $q$ split (one is smaller and one is greater, or one equals `root.val`), then `root` is their Lowest Common Ancestor!

```python
def lowest_common_ancestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    """
    Finds Lowest Common Ancestor in a BST.
    Time Complexity: O(H) - visits at most one node per level.
    Auxiliary Space: O(1) - iterative traversal.
    """
    current = root

    while current is not None:
        if p.val < current.val and q.val < current.val:
            current = current.left
        elif p.val > current.val and q.val > current.val:
            current = current.right
        else:
            # We found the split point!
            return current

    return None
```

---

## Problem 5: Binary Tree Level Order Traversal

### Problem Statement
Given the `root` of a binary tree, return the level order traversal of its nodes' values as a list of lists (i.e., from left to right, level by level).

**Example:**
- `root = [3, 9, 20, None, None, 15, 7]`
- Output: `[[3], [9, 20], [15, 7]]`

### Algorithmic Strategy
1. Use `collections.deque` initialized with `[root]`.
2. In each iteration of the outer loop, record `level_size = len(queue)`.
3. Loop exactly `level_size` times to process all nodes belonging to the current level, adding their children to the queue for the next level.

```python
from collections import deque
from typing import List


def level_order(root: TreeNode) -> List[List[int]]:
    """
    Performs level-by-level BFS traversal.
    Time Complexity: O(N)
    Auxiliary Space: O(W) where W is maximum tree width.
    """
    if root is None:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)

        result.append(current_level)

    return result
```

---

## Problem 6: Kth Smallest Element in a BST

### Problem Statement
Given the `root` of a Binary Search Tree and an integer `k`, return the $k^{\text{th}}$ smallest value (1-indexed) in the tree.

**Examples:**
- `root = [3, 1, 4, None, 2], k = 1` $\to$ Output: `1`
- `root = [5, 3, 6, 2, 4, None, None, 1], k = 3` $\to$ Output: `3`

### Algorithmic Strategy
Recall that **In-order traversal ($L \to N \to R$)** of a BST visits nodes in strictly increasing sorted order.
Instead of traversing the entire tree, we perform an iterative In-order traversal and stop as soon as we have popped $k$ elements:

```python
def kth_smallest(root: TreeNode, k: int) -> int:
    """
    Finds the kth smallest element in a BST using iterative in-order traversal.
    Time Complexity: O(H + k) - stops immediately after finding k items.
    Auxiliary Space: O(H) - explicit stack.
    """
    stack = []
    current = root
    count = 0

    while current is not None or stack:
        # Move all the way to leftmost unvisited node
        while current is not None:
            stack.append(current)
            current = current.left

        current = stack.pop()
        count += 1

        if count == k:
            return current.val

        current = current.right

    raise ValueError("k is larger than the number of nodes in the tree")
```

---

## Problem 7: Path Sum II (Find All Root-to-Leaf Paths)

### Problem Statement
Given the `root` of a binary tree and an integer `target_sum`, return all **root-to-leaf paths** where the sum of the node values in the path equals `target_sum`. Each path must be returned as a list of node values.

### Algorithmic Strategy
We use **Backtracking with DFS**:
1. Keep a running `current_path` list.
2. At each node, append `node.val` to `current_path`.
3. If the node is a **leaf** and `node.val == remaining_sum`, append a copy of `current_path[:]` to `all_paths`.
4. Recurse down `node.left` and `node.right` with `remaining_sum - node.val`.
5. Backtrack: pop `node.val` from `current_path` before returning to the parent.

```python
def path_sum_all(root: TreeNode, target_sum: int) -> List[List[int]]:
    """
    Finds all root-to-leaf paths equaling target_sum using backtracking.
    Time Complexity: O(N * H) - copying valid path of length H takes O(H).
    Auxiliary Space: O(H) - recursion stack and current_path tracking.
    """
    all_paths = []

    def backtrack(node, remaining, current_path):
        if node is None:
            return

        current_path.append(node.val)

        # Check leaf condition
        if node.left is None and node.right is None and node.val == remaining:
            all_paths.append(list(current_path))  # Record a copy of the path

        # Recurse left and right
        backtrack(node.left, remaining - node.val, current_path)
        backtrack(node.right, remaining - node.val, current_path)

        # Backtrack: remove current node before returning up
        current_path.pop()

    backtrack(root, target_sum, [])
    return all_paths
```

---

## Comprehensive Unit Verification

```python
from collections import deque

class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


# -------------------------------------------------------------
# Test Problem 1: Maximum Depth
# -------------------------------------------------------------
#       3
#      / \
#     9  20
#        / \
#       15  7
tree1 = TreeNode(3, TreeNode(9), TreeNode(20, TreeNode(15), TreeNode(7)))
assert max_depth(tree1) == 3
assert max_depth(None) == 0
assert max_depth(TreeNode(1)) == 1


# -------------------------------------------------------------
# Test Problem 2: Invert Binary Tree
# -------------------------------------------------------------
#       4
#      / \
#     2   7
tree2 = TreeNode(4, TreeNode(2), TreeNode(7))
inv = invert_tree(tree2)
assert inv.val == 4
assert inv.left.val == 7
assert inv.right.val == 2
assert invert_tree(None) is None


# -------------------------------------------------------------
# Test Problem 3: Validate BST
# -------------------------------------------------------------
# Valid BST
valid_bst = TreeNode(5, TreeNode(1), TreeNode(4, TreeNode(3), TreeNode(6)))
# Wait: 5 -> right 4 is invalid because 4 < 5!
assert is_valid_bst(valid_bst) is False

true_bst = TreeNode(5, TreeNode(3, TreeNode(1), TreeNode(4)), TreeNode(8, TreeNode(7), TreeNode(9)))
assert is_valid_bst(true_bst) is True


# -------------------------------------------------------------
# Test Problem 4: Lowest Common Ancestor in BST
# -------------------------------------------------------------
#               6
#             /   \
#            2     8
#           / \   / \
#          0   4 7   9
n0 = TreeNode(0)
n4 = TreeNode(4)
n2 = TreeNode(2, n0, n4)
n7 = TreeNode(7)
n9 = TreeNode(9)
n8 = TreeNode(8, n7, n9)
bst_root = TreeNode(6, n2, n8)

# LCA of 2 and 8 is 6
assert lowest_common_ancestor(bst_root, n2, n8).val == 6
# LCA of 0 and 4 is 2
assert lowest_common_ancestor(bst_root, n0, n4).val == 2
# LCA of 7 and 9 is 8
assert lowest_common_ancestor(bst_root, n7, n9).val == 8


# -------------------------------------------------------------
# Test Problem 5: Level Order Traversal
# -------------------------------------------------------------
assert level_order(tree1) == [[3], [9, 20], [15, 7]]
assert level_order(None) == []
assert level_order(TreeNode(42)) == [[42]]


# -------------------------------------------------------------
# Test Problem 6: Kth Smallest Element in BST
# -------------------------------------------------------------
# true_bst values in-order: [1, 3, 4, 5, 7, 8, 9]
assert kth_smallest(true_bst, 1) == 1
assert kth_smallest(true_bst, 2) == 3
assert kth_smallest(true_bst, 3) == 4
assert kth_smallest(true_bst, 4) == 5
assert kth_smallest(true_bst, 7) == 9


# -------------------------------------------------------------
# Test Problem 7: Path Sum II (All Paths)
# -------------------------------------------------------------
#              5
#             / \
#            4   8
#           /   / \
#          11  13  4
#         /  \    / \
#        7    2  5   1
root_sum = TreeNode(5)
root_sum.left = TreeNode(4, TreeNode(11, TreeNode(7), TreeNode(2)))
root_sum.right = TreeNode(8, TreeNode(13), TreeNode(4, TreeNode(5), TreeNode(1)))

# Paths with target 22:
# 5 -> 4 -> 11 -> 2 (sum 22)
# 5 -> 8 -> 4 -> 5  (sum 22)
paths_22 = path_sum_all(root_sum, 22)
assert [5, 4, 11, 2] in paths_22
assert [5, 8, 4, 5] in paths_22
assert len(paths_22) == 2

assert path_sum_all(root_sum, 100) == []
assert path_sum_all(None, 0) == []

print("All Week 11 Tree and BST practice problems passed successfully!")
```

---

## Key Takeaways

- **Depth & Dimension Queries:** Solved with divide-and-conquer recursion ($1 + \max(\text{left}, \text{right})$).
- **BST Specialization:** LCA and Kth Smallest leverage the BST order invariant to eliminate unnecessary subtrees, improving runtime from $O(N)$ to $O(H)$.
- **BFS Level Tracking:** Recording `len(queue)` at the start of each while-loop iteration cleanly segments nodes into their respective depth arrays.
- **Path Enumeration:** Backtracking requires popping the current node after recursing down subtrees to restore the path state for adjacent branches.
- In **Week 12 (Heaps & Tries)**, we advance from Binary Trees to array-backed Complete Binary Trees (**Heaps**) and multi-way prefix trees (**Tries**).
