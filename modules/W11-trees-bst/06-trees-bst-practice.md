# Practice: Trees and Binary Search Trees

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Solve classic binary tree and binary search tree interview problems with optimal time and space complexity.
- Count nodes and verify structural equivalence across binary trees.
- Validate BST invariants and extract the **Kth Smallest Element** via early-stopping In-order traversal.
- Find the **Lowest Common Ancestor (LCA)** in a BST leveraging order properties in $O(H)$ time.
- Group nodes level-by-level using Breadth-First Search (`collections.deque`).
- Construct a height-balanced BST from a sorted array using divide-and-conquer in $O(N)$ time.
- State written time and auxiliary space complexity under every algorithmic solution.

---

## Overview

This lab practice module provides tested Python implementations for eight canonical platform problems on binary trees and binary search trees:
1. **Count Nodes**
2. **Same Tree**
3. **Validate Binary Search Tree**
4. **Lowest Common Ancestor of a BST**
5. **Binary Tree Level Order Traversal**
6. **Kth Smallest Element in a BST**
7. **Path Sum II (Find All Root-to-Leaf Paths)**
8. **Convert Sorted Array to Binary Search Tree**

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Lowest Common Ancestor (LCA)** | The deepest node in a tree that has both candidate nodes $p$ and $q$ as descendants. |
| **Kth Smallest in BST** | The element located at index $k - 1$ in the sorted In-order traversal of a BST. |
| **Level-Order Grouping** | Partitioning tree nodes into sublists corresponding to their exact depth level. |
| **Path Enumeration** | Backtracking through tree branches to collect all root-to-leaf paths meeting a constraint. |
| **Early Stopping** | Terminating a traversal immediately once the target condition or count is satisfied. |
| **Height-Balanced BST** | A BST where left and right subtrees of every node differ in height by at most 1. |

---

## Shared Data Structure: TreeNode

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

## Problem 1: Count Nodes in Binary Tree

### Problem Statement
Given the `root` of a binary tree, return the total number of nodes in the tree.

```python
def count_nodes(root: TreeNode) -> int:
    """Computes total number of nodes in a binary tree."""
    # O(N) time, visits each node once. O(H) space for recursion call stack.
    if root is None:
        return 0
    return 1 + count_nodes(root.left) + count_nodes(root.right)
```

---

## Problem 2: Same Tree (Equivalence Check)

### Problem Statement
Given the roots of two binary trees `p` and `q`, write a function to check if they are structurally identical and have the same values.

```python
def is_same_tree(p: TreeNode, q: TreeNode) -> bool:
    """Checks whether two binary trees are identical in structure and values."""
    # O(N) time, visits each node pair once. O(H) space for recursion call stack.
    if p is None and q is None:
        return True
    if p is None or q is None or p.val != q.val:
        return False
    return is_same_tree(p.left, q.left) and is_same_tree(p.right, q.right)
```

---

## Problem 3: Validate Binary Search Tree

### Problem Statement
Given the `root` of a binary tree, determine if it is a valid Binary Search Tree (BST).

```python
def is_valid_bst(root: TreeNode) -> bool:
    """Validates BST invariant using interval bounding."""
    # O(N) time, visits each node once. O(H) space for recursion stack.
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
Given a BST and two nodes $p$ and $q$, find their Lowest Common Ancestor (LCA).

```python
def lowest_common_ancestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    """Finds Lowest Common Ancestor in a BST."""
    # O(H) time, visits at most one node per level. O(1) space for iterative traversal.
    current = root
    while current is not None:
        if p.val < current.val and q.val < current.val:
            current = current.left
        elif p.val > current.val and q.val > current.val:
            current = current.right
        else:
            return current
    return None
```

---

## Problem 5: Binary Tree Level Order Traversal

### Problem Statement
Given the `root` of a binary tree, return the level-order traversal of its nodes' values as a list of lists.

```python
from collections import deque
from typing import List


def level_order(root: TreeNode) -> List[List[int]]:
    """Performs level-by-level BFS traversal."""
    # O(N) time, processes each node once. O(W) space for queue where W is maximum level width.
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
Given the `root` of a BST and an integer `k`, return the $k^{\text{th}}$ smallest value (1-indexed) in the tree.

```python
def kth_smallest(root: TreeNode, k: int) -> int:
    """Finds kth smallest element using early-stopping in-order traversal."""
    # O(H + k) time, stops immediately after visiting k elements. O(H) space for explicit stack.
    stack = []
    current = root
    count = 0

    while current is not None or stack:
        while current is not None:
            stack.append(current)
            current = current.left

        current = stack.pop()
        count += 1
        if count == k:
            return current.val

        current = current.right

    raise ValueError("k exceeds the number of nodes in the BST")
```

---

## Problem 7: Path Sum II (Find All Root-to-Leaf Paths)

### Problem Statement
Given the `root` of a binary tree and an integer `target_sum`, return all root-to-leaf paths where the sum of node values equals `target_sum`.

```python
def path_sum_all(root: TreeNode, target_sum: int) -> List[List[int]]:
    """Finds all root-to-leaf paths equaling target_sum using backtracking."""
    # O(N * H) time, copying paths of length H. O(H) space for recursion stack and path list.
    all_paths = []

    def backtrack(node, remaining, current_path):
        if node is None:
            return

        current_path.append(node.val)
        if node.left is None and node.right is None and node.val == remaining:
            all_paths.append(list(current_path))

        backtrack(node.left, remaining - node.val, current_path)
        backtrack(node.right, remaining - node.val, current_path)
        current_path.pop()

    backtrack(root, target_sum, [])
    return all_paths
```

---

## Problem 8: Convert Sorted Array to Balanced Binary Search Tree

### Problem Statement
Given an integer array `nums` sorted in strictly ascending order, convert it to a **height-balanced binary search tree**.

```python
def sorted_array_to_bst(nums: List[int]) -> TreeNode:
    """Builds a height-balanced BST from a sorted array."""
    # O(N) time, visits each element once to build node. O(log N) space for balanced recursion stack.
    def build(left, right):
        if left > right:
            return None
        mid = (left + right) // 2
        node = TreeNode(nums[mid])
        node.left = build(left, mid - 1)
        node.right = build(mid + 1, right)
        return node

    return build(0, len(nums) - 1)
```

---

## Comprehensive Unit Verification

```python
from collections import deque
from typing import List

class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


# -------------------------------------------------------------
# Test Problem 1: Count Nodes
# -------------------------------------------------------------
t1 = TreeNode(1, TreeNode(2), TreeNode(3, TreeNode(4), TreeNode(5)))
assert count_nodes(t1) == 5
assert count_nodes(None) == 0
assert count_nodes(TreeNode(10)) == 1


# -------------------------------------------------------------
# Test Problem 2: Same Tree
# -------------------------------------------------------------
tree_a = TreeNode(1, TreeNode(2), TreeNode(3))
tree_b = TreeNode(1, TreeNode(2), TreeNode(3))
tree_c = TreeNode(1, TreeNode(2), None)
assert is_same_tree(tree_a, tree_b) is True
assert is_same_tree(tree_a, tree_c) is False
assert is_same_tree(None, None) is True


# -------------------------------------------------------------
# Test Problem 3: Validate BST
# -------------------------------------------------------------
invalid_bst = TreeNode(5, TreeNode(1), TreeNode(4, TreeNode(3), TreeNode(6)))
assert is_valid_bst(invalid_bst) is False

true_bst = TreeNode(5, TreeNode(3, TreeNode(1), TreeNode(4)), TreeNode(8, TreeNode(7), TreeNode(9)))
assert is_valid_bst(true_bst) is True


# -------------------------------------------------------------
# Test Problem 4: Lowest Common Ancestor in BST
# -------------------------------------------------------------
n0 = TreeNode(0)
n4 = TreeNode(4)
n2 = TreeNode(2, n0, n4)
n7 = TreeNode(7)
n9 = TreeNode(9)
n8 = TreeNode(8, n7, n9)
bst_root = TreeNode(6, n2, n8)

assert lowest_common_ancestor(bst_root, n2, n8).val == 6
assert lowest_common_ancestor(bst_root, n0, n4).val == 2
assert lowest_common_ancestor(bst_root, n7, n9).val == 8


# -------------------------------------------------------------
# Test Problem 5: Level Order Traversal
# -------------------------------------------------------------
assert level_order(t1) == [[1], [2, 3], [4, 5]]
assert level_order(None) == []


# -------------------------------------------------------------
# Test Problem 6: Kth Smallest Element in BST
# -------------------------------------------------------------
assert kth_smallest(true_bst, 1) == 1
assert kth_smallest(true_bst, 2) == 3
assert kth_smallest(true_bst, 3) == 4
assert kth_smallest(true_bst, 4) == 5
assert kth_smallest(true_bst, 7) == 9


# -------------------------------------------------------------
# Test Problem 7: Path Sum II (All Paths)
# -------------------------------------------------------------
root_sum = TreeNode(5)
root_sum.left = TreeNode(4, TreeNode(11, TreeNode(7), TreeNode(2)))
root_sum.right = TreeNode(8, TreeNode(13), TreeNode(4, TreeNode(5), TreeNode(1)))

paths_22 = path_sum_all(root_sum, 22)
assert [5, 4, 11, 2] in paths_22
assert [5, 8, 4, 5] in paths_22
assert len(paths_22) == 2


# -------------------------------------------------------------
# Test Problem 8: Sorted Array to BST
# -------------------------------------------------------------
nums = [-10, -3, 0, 5, 9]
converted_bst = sorted_array_to_bst(nums)
assert is_valid_bst(converted_bst) is True
# In-order traversal of converted BST must equal original sorted array
inorder_vals = []
def get_inorder(node):
    if node:
        get_inorder(node.left)
        inorder_vals.append(node.val)
        get_inorder(node.right)
get_inorder(converted_bst)
assert inorder_vals == nums

print("All Week 11 Tree and BST practice problems passed successfully!")
```

---

## Key Takeaways

- **Tree Node Counting:** Divide-and-conquer aggregation ($1 + \text{left} + \text{right}$).
- **Tree Equivalence:** Structural and value equivalence checked simultaneously across child pairs.
- **BST Specialization:** LCA, Kth Smallest, and Validation leverage the order invariant to achieve $O(H)$ search and verification.
- **Balanced Construction:** Divide-and-conquer on a sorted array picks the median element as the subtree root, ensuring $H = O(\log N)$.
- In **Week 12 (Heaps & Tries)**, we advance from Binary Trees to array-backed Complete Binary Trees (**Heaps**) and multi-way prefix trees (**Tries**).
