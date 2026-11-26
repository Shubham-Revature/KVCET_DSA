# Core Tree Computations: Depth, Diameter, Inversion, and Symmetry

---

## Learning Objectives

By the end of this topic, you will be able to:

- Apply divide-and-conquer recursion to compute fundamental tree metrics: **Maximum Depth**, **Minimum Depth**, and **Subtree Node Count**.
- Compute the **Diameter of a Binary Tree** in optimal $O(N)$ time by combining height calculation with global path tracking.
- Implement **Invert / Mirror Binary Tree** recursively and iteratively by swapping child references.
- Verify structural and value equivalence between trees (**Same Tree**) and test for reflectional symmetry (**Symmetric Tree**).
- Solve root-to-leaf **Path Sum** problems by propagating remaining targets down recursive branches.
- Analyze the time ($O(N)$) and auxiliary space ($O(H)$) complexity across balanced versus degenerate tree topologies.

---

## Overview

In [03-traversals.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/03-traversals.md), we explored how to visit every node in a binary tree systematically using Depth-First and Breadth-First search.

Once we can traverse a tree, we can solve complex structural queries. Binary trees possess **optimal substructure**: any query about a tree can be divided into identical subproblems on its left and right subtrees. A parent node collects the results from both subtrees, combines them with its own data, and returns the unified answer up the call stack.

In this module, we examine the core algorithmic computations asked across competitive programming and technical interviews: calculating tree dimensions, finding the longest path between any two nodes (Diameter), inverting tree structures, and verifying mirror symmetry.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Optimal Substructure** | A property where the optimal solution to a tree problem is constructed from optimal solutions to its left and right subtrees. |
| **Maximum Depth** | The number of nodes (or edges) along the longest path from the root node down to the farthest leaf node. |
| **Minimum Depth** | The number of nodes along the shortest path from the root node down to the nearest leaf node. |
| **Tree Diameter** | The length (number of edges) of the longest path between **any two nodes** in a tree, which may or may not pass through the root. |
| **Tree Inversion (Mirror)** | A transformation that swaps the left and right child pointers of every node in the tree. |
| **Symmetric Tree** | A tree that is a mirror reflection of itself around its central root node. |
| **Root-to-Leaf Path** | A sequence of nodes starting strictly at the root and terminating strictly at a leaf node (a node with zero children). |

---

## 1. The Divide-and-Conquer Paradigm on Trees

Every recursive tree computation follows a standard divide-and-conquer blueprint:

```python
def tree_divide_and_conquer(node):
    # Base Case: Empty subtree
    if node is None:
        return base_case_value

    # Divide: Solve subproblems on left and right subtrees
    left_result = tree_divide_and_conquer(node.left)
    right_result = tree_divide_and_conquer(node.right)

    # Conquer & Combine: Formulate answer for current node
    return combine(node.val, left_result, right_result)
```

Because each node processes its children before finalizing its own answer, tree computations predominantly follow a **Post-order traversal** ($L \to R \to N$) execution model.

---

## 2. Maximum and Minimum Depth

### Maximum Depth
The maximum depth is the number of nodes along the longest downward path from the root to any leaf:
- If `node is None`: depth is `0`.
- Otherwise: $\text{depth}(\text{node}) = 1 + \max(\text{depth}(\text{node.left}), \text{depth}(\text{node.right}))$.

```python
def max_depth(root):
    """
    Computes maximum depth (number of nodes from root to farthest leaf).
    Time: O(N)
    Space: O(H) recursion stack
    """
    if root is None:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

### Minimum Depth
The minimum depth is the number of nodes along the shortest path from the root down to the **nearest leaf node**.

**Common Pitfall:** You cannot simply write `1 + min(depth(left), depth(right))`!
Consider a skewed tree: `1 -> 2 -> None`. The left child has depth 1, and the right child is `None` (depth 0). A naive `min(1, 0)` yields depth 1 for the root, claiming `1` is a leaf. But `1` has a child! A leaf **must have both children as `None`**.

```python
def min_depth(root):
    """
    Computes minimum depth (number of nodes from root to nearest leaf).
    Time: O(N)
    Space: O(H)
    """
    if root is None:
        return 0

    # If left subtree is empty, search must proceed down the right subtree
    if root.left is None:
        return 1 + min_depth(root.right)

    # If right subtree is empty, search must proceed down the left subtree
    if root.right is None:
        return 1 + min_depth(root.left)

    # Both children exist: take the minimum of both paths
    return 1 + min(min_depth(root.left), min_depth(root.right))
```

---

## 3. The Diameter of a Binary Tree

The **Diameter** (or width) of a binary tree is defined as the **length of the longest path between any two nodes** in the tree. The length is measured by the number of edges along the path.

### Critical Insight: The Diameter Does Not Always Pass Through the Root
While the longest path often passes through the root (connecting the deepest leaf on the left with the deepest leaf on the right), it does not have to!

```text
                  [ 1 ] (root)
                 /     \
             [ 2 ]     [ 3 ]
            /     \
        [ 4 ]     [ 5 ]
       /             \
    [ 6 ]           [ 7 ]
    /                 \
  [ 8 ]               [ 9 ]

Path through Root: 8 -> 6 -> 4 -> 2 -> 1 -> 3 (length = 5 edges)
Longest Path:      8 -> 6 -> 4 -> 2 -> 5 -> 7 -> 9 (length = 6 edges!)
The diameter is 6 edges, located entirely within the left subtree!
```

### The Naive $O(N^2)$ Approach
For every node $u$, the longest path passing through $u$ is:
$$\text{Path Length through } u = \text{Height}(u.\text{left}) + \text{Height}(u.\text{right})$$
If we call a separate `height()` function for every node, each calculation takes $O(N)$ time. Calling this across all $N$ nodes results in an inefficient $O(N^2)$ algorithm.

### The Optimal $O(N)$ Approach: Height + Diameter in One Pass
We can compute the diameter in a **single post-order pass**. As the recursive function calculates the height of each subtree, it simultaneously computes the path length through that node and updates a global maximum tracker:

```python
def diameter_of_binary_tree(root):
    """
    Computes the diameter (longest path between any two nodes in edges).
    Time Complexity: O(N) - visits every node exactly once.
    Auxiliary Space: O(H) - recursion call stack.
    """
    max_diameter = 0

    def get_height(node):
        nonlocal max_diameter
        if node is None:
            return 0  # Node count convention: empty subtree has height 0

        left_height = get_height(node.left)
        right_height = get_height(node.right)

        # Path through current node (in edges) = left_height + right_height
        current_path = left_height + right_height

        # Update the overall maximum diameter seen so far
        if current_path > max_diameter:
            max_diameter = current_path

        # Return the height of this node to its parent
        return 1 + max(left_height, right_height)

    get_height(root)
    return max_diameter
```

---

## 4. Inverting (Mirroring) a Binary Tree

Inverting a binary tree requires swapping the left and right subtrees for every node in the tree:

```text
       Original Tree:                Inverted (Mirror) Tree:
            [ 4 ]                             [ 4 ]
          /       \                         /       \
      [ 2 ]       [ 7 ]                 [ 7 ]       [ 2 ]
     /     \     /     \               /     \     /     \
   [ 1 ]  [ 3 ] [ 6 ]  [ 9 ]         [ 9 ]  [ 6 ] [ 3 ]  [ 1 ]
```

### Recursive Inversion
At each node, we recursively invert the left subtree, invert the right subtree, and swap the two child pointers:

```python
def invert_tree_recursive(root):
    """
    Inverts a binary tree in-place recursively.
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return None

    # Swap the left and right children
    root.left, root.right = root.right, root.left

    # Recurse on children
    invert_tree_recursive(root.left)
    invert_tree_recursive(root.right)

    return root
```

### Iterative Inversion (BFS Queue)
To avoid recursion stack overflow on deep trees, we can use a queue (or stack) to visit each node iteratively and swap its children:

```python
from collections import deque


def invert_tree_iterative(root):
    """
    Inverts a binary tree iteratively using a BFS queue.
    Time Complexity: O(N)
    Auxiliary Space: O(W) where W is maximum tree width.
    """
    if root is None:
        return None

    queue = deque([root])
    while queue:
        node = queue.popleft()

        # Swap children
        node.left, node.right = node.right, node.left

        if node.left is not None:
            queue.append(node.left)
        if node.right is not None:
            queue.append(node.right)

    return root
```

---

## 5. Tree Comparisons: Structural Equivalence and Symmetry

### 1. Same Tree (Equivalence Check)
Two binary trees $p$ and $q$ are structurally and value-equivalent if:
1. Both are `None` (identical base case).
2. Neither is `None`, their node values are equal ($p.\text{val} == q.\text{val}$), and their corresponding left and right subtrees are identical.

```python
def is_same_tree(p, q):
    """
    Checks if two binary trees are structurally identical with equal values.
    Time Complexity: O(min(N, M))
    Auxiliary Space: O(min(H_p, H_q))
    """
    # Case 1: Both empty
    if p is None and q is None:
        return True
    # Case 2: One empty, one non-empty
    if p is None or q is None:
        return False
    # Case 3: Value mismatch
    if p.val != q.val:
        return False

    # Case 4: Values match, check subtrees
    return is_same_tree(p.left, q.left) and is_same_tree(p.right, q.right)
```

---

### 2. Symmetric Tree (Mirror Reflection Check)
A tree is **Symmetric** if it is a mirror image of itself around its center root node:

```text
       Symmetric:                       Asymmetric:
          [ 1 ]                            [ 1 ]
        /       \                        /       \
      [ 2 ]   [ 2 ]                    [ 2 ]   [ 2 ]
     /    \   /    \                     \       \
    [3]  [4] [4]  [3]                    [3]     [3]
```

To test symmetry, we compare two branches simultaneously using a two-pointer helper `is_mirror(t1, t2)`:
- `t1.val` must equal `t2.val`.
- `t1.left` (outer left) must mirror `t2.right` (outer right).
- `t1.right` (inner right) must mirror `t2.left` (inner left).

```python
def is_symmetric(root):
    """
    Checks if a tree is symmetric around its root center.
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return True

    def is_mirror(t1, t2):
        if t1 is None and t2 is None:
            return True
        if t1 is None or t2 is None:
            return False
        if t1.val != t2.val:
            return False

        # Outer children must match, and inner children must match
        return is_mirror(t1.left, t2.right) and is_mirror(t1.right, t2.left)

    return is_mirror(root.left, root.right)
```

---

## 6. Root-to-Leaf Path Sum

Given a binary tree and an integer `target_sum`, determine if the tree has a **root-to-leaf path** such that summing all values along the path equals `target_sum`.

### Algorithmic Strategy
1. If `root is None`: return `False` (an empty tree contains no paths).
2. Subtract `root.val` from `target_sum`.
3. Check if the current node is a **leaf** (`root.left is None and root.right is None`):
   - If it is a leaf, return `target_sum == 0`.
4. If not a leaf, recursively check left and right subtrees with the reduced target sum.

```python
def has_path_sum(root, target_sum):
    """
    Determines if a root-to-leaf path sums to target_sum.
    Time Complexity: O(N)
    Auxiliary Space: O(H)
    """
    if root is None:
        return False

    remaining_sum = target_sum - root.val

    # Check if we have reached a leaf node
    if root.left is None and root.right is None:
        return remaining_sum == 0

    # Recurse on left or right subtree
    return has_path_sum(root.left, remaining_sum) or has_path_sum(root.right, remaining_sum)
```

---

## 7. Comprehensive Verification and Edge Cases

Let us assemble test cases validating all core computations with explicit unit assertions:

```python
from collections import deque

class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


# -------------------------------------------------------------
# Test 1: Maximum and Minimum Depth
# -------------------------------------------------------------
# Balanced tree:
#       1
#     /   \
#    2     3
#   /
#  4
balanced = TreeNode(1, TreeNode(2, TreeNode(4)), TreeNode(3))
assert max_depth(balanced) == 3
assert min_depth(balanced) == 2  # Path 1 -> 3 is shortest root-to-leaf (2 nodes)

# Skewed tree (Right-Skewed): 1 -> 2 -> 3
skewed = TreeNode(1, None, TreeNode(2, None, TreeNode(3)))
assert max_depth(skewed) == 3
# Min depth is NOT 1 (root 1 is not a leaf!); it must be 3
assert min_depth(skewed) == 3


# -------------------------------------------------------------
# Test 2: Tree Diameter
# -------------------------------------------------------------
# Diameter through root:
#       1
#     /   \
#    2     3
#   / \
#  4   5
diam_tree = TreeNode(1)
diam_tree.left = TreeNode(2, TreeNode(4), TreeNode(5))
diam_tree.right = TreeNode(3)
# Path: 4 -> 2 -> 1 -> 3 (3 edges) or 5 -> 2 -> 1 -> 3 (3 edges)
assert diameter_of_binary_tree(diam_tree) == 3

# Diameter NOT passing through root:
#           1
#          /
#         2
#        / \
#       3   4
#      /     \
#     5       6
deep_tree = TreeNode(1)
deep_tree.left = TreeNode(2)
deep_tree.left.left = TreeNode(3, TreeNode(5))
deep_tree.left.right = TreeNode(4, None, TreeNode(6))
# Longest path: 5 -> 3 -> 2 -> 4 -> 6 (4 edges), root 1 is not on path!
assert diameter_of_binary_tree(deep_tree) == 4


# -------------------------------------------------------------
# Test 3: Tree Inversion (Mirroring)
# -------------------------------------------------------------
orig = TreeNode(4, TreeNode(2, TreeNode(1), TreeNode(3)), TreeNode(7, TreeNode(6), TreeNode(9)))
inverted = invert_tree_recursive(orig)
# Inverted tree root is 4, left child is 7 (with children 9, 6), right child is 2 (with children 3, 1)
assert inverted.val == 4
assert inverted.left.val == 7
assert inverted.right.val == 2
assert inverted.left.left.val == 9
assert inverted.left.right.val == 6
assert inverted.right.left.val == 3
assert inverted.right.right.val == 1


# -------------------------------------------------------------
# Test 4: Tree Equality (Same Tree)
# -------------------------------------------------------------
t1 = TreeNode(1, TreeNode(2), TreeNode(3))
t2 = TreeNode(1, TreeNode(2), TreeNode(3))
t3 = TreeNode(1, TreeNode(2), None)
assert is_same_tree(t1, t2) is True
assert is_same_tree(t1, t3) is False
assert is_same_tree(None, None) is True
assert is_same_tree(t1, None) is False


# -------------------------------------------------------------
# Test 5: Tree Symmetry
# -------------------------------------------------------------
# Symmetric tree:
#       1
#     /   \
#    2     2
#   / \   / \
#  3   4 4   3
sym_tree = TreeNode(1)
sym_tree.left = TreeNode(2, TreeNode(3), TreeNode(4))
sym_tree.right = TreeNode(2, TreeNode(4), TreeNode(3))
assert is_symmetric(sym_tree) is True

# Asymmetric tree:
#       1
#     /   \
#    2     2
#     \     \
#      3     3
asym_tree = TreeNode(1)
asym_tree.left = TreeNode(2, None, TreeNode(3))
asym_tree.right = TreeNode(2, None, TreeNode(3))
assert is_symmetric(asym_tree) is False
assert is_symmetric(None) is True


# -------------------------------------------------------------
# Test 6: Root-to-Leaf Path Sum
# -------------------------------------------------------------
#       5
#      / \
#     4   8
#    /   / \
#   11  13  4
#  /  \      \
# 7    2      1
path_tree = TreeNode(5)
path_tree.left = TreeNode(4, TreeNode(11, TreeNode(7), TreeNode(2)))
path_tree.right = TreeNode(8, TreeNode(13), TreeNode(4, None, TreeNode(1)))

# Paths:
# 5 + 4 + 11 + 7 = 27
# 5 + 4 + 11 + 2 = 22
# 5 + 8 + 13     = 26
# 5 + 8 + 4 + 1  = 18

assert has_path_sum(path_tree, 22) is True
assert has_path_sum(path_tree, 26) is True
assert has_path_sum(path_tree, 18) is True
assert has_path_sum(path_tree, 27) is True
assert has_path_sum(path_tree, 99) is False  # Non-existent sum
assert has_path_sum(path_tree, 5) is False   # 5 is root, not a leaf!
assert has_path_sum(None, 0) is False

print("All core tree computation tests and assertions passed successfully!")
```

---

## 8. Common Pitfalls and Clarifications

### 1. Counting Nodes vs. Counting Edges in Diameter
- LeetCode and modern competitive programming define Diameter as the number of **edges** on the longest path.
- Some classic textbooks define Diameter as the number of **nodes** on the longest path.
- Note the relation: $\text{Diameter}_{\text{nodes}} = \text{Diameter}_{\text{edges}} + 1$.
- In our implementation, `left_height + right_height` computes the path in **edges**.

### 2. The Minimum Depth Non-Leaf Bug
A common bug occurs when applying `min()` blindly. For a root with only one child, `min(depth(left), 0)` returns `0 + 1 = 1`, incorrectly treating the root as a leaf! Always check whether either child is `None` before applying `min()`.

### 3. Mutating the Tree During Inversion
The function `invert_tree_recursive` modifies the original tree in place. If callers require the original tree intact, a deep copy or clone must be created first via Pre-order serialization.

---

## Key Takeaways

- Most tree algorithms leverage **optimal substructure**: solving subproblems on left and right subtrees and combining them at the parent (Post-order DFS).
- **Diameter** is the longest path between any two nodes. Computing diameter in $O(N)$ time requires calculating heights bottom-up while maintaining a running maximum.
- **Tree Inversion** swaps left and right children at every node ($O(N)$ time, $O(H)$ space).
- **Symmetry Check** compares outer pairs (`t1.left`, `t2.right`) and inner pairs (`t1.right`, `t2.left`) simultaneously.
- **Path Sum** requires verifying that the target sum terminates **strictly at a leaf node** (both children are `None`).
- In [05-binary-search-tree.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/05-binary-search-tree.md), we introduce the **Binary Search Tree (BST)** invariant, enabling $O(\log N)$ search, insert, and delete operations.
