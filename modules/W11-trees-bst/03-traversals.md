# Binary Tree Traversals: Depth-First and Breadth-First Search

---

## Learning Objectives

By the end of this topic, you will be able to:

- Differentiate between **Depth-First Search (DFS)** and **Breadth-First Search (BFS)** traversal strategies on binary trees.
- Trace and execute the three canonical DFS orderings: **Pre-order ($N \to L \to R$)**, **In-order ($L \to N \to R$)**, and **Post-order ($L \to R \to N$)**.
- Implement all three DFS traversals using both **recursion** (call stack) and **iteration** (explicit stack to avoid `RecursionError`).
- Implement Breadth-First **Level-Order Traversal** using `collections.deque`, including grouping nodes by level.
- Analyze the time ($O(N)$) and space ($O(H)$ vs. $O(W)$) trade-offs across balanced, complete, and skewed trees.
- Select the appropriate traversal strategy based on problem requirements (serialization, sorted extraction, bottom-up deletion, or level-by-level processing).

---

## Overview

In linear data structures like arrays and linked lists, iterating through data is straightforward: you begin at the first element and step forward sequentially until reaching the end.

In a non-linear binary tree, however, every node offers branching choices: you can go left, go right, or backtrack to a parent. To visit and process every node in a tree systematically, computer science defines **traversal algorithms**. A traversal is a procedure that visits every node in a tree structure **exactly once**.

Tree traversals fall into two major paradigms:
1. **Depth-First Search (DFS):** Explores as deeply as possible along each branch before backtracking. DFS is subdivided by when the current node is processed relative to its subtrees: **Pre-order**, **In-order**, and **Post-order**.
2. **Breadth-First Search (BFS):** Explores the tree level-by-level horizontally, visiting all nodes at depth $d$ before proceeding to depth $d + 1$. In trees, BFS is known as **Level-Order Traversal**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Traversal** | An algorithmic process that visits every node in a data structure exactly once. |
| **Depth-First Search (DFS)** | A traversal strategy that prioritizes going deep down branches before backtracking. |
| **Pre-order Traversal** | DFS ordering: Process **Current Node**, then traverse **Left Subtree**, then **Right Subtree** ($N \to L \to R$). |
| **In-order Traversal** | DFS ordering: Traverse **Left Subtree**, process **Current Node**, then traverse **Right Subtree** ($L \to N \to R$). |
| **Post-order Traversal** | DFS ordering: Traverse **Left Subtree**, traverse **Right Subtree**, then process **Current Node** ($L \to R \to N$). |
| **Level-Order Traversal (BFS)** | Traversal that visits nodes horizontally, level-by-level from top to bottom and left to right. |
| **Call Stack** | Internal interpreter stack used by recursion; limited to ~1,000 frames by default in CPython. |
| **Explicit Stack** | A heap-allocated Python list used to implement iterative DFS without recursion depth limits. |

---

## 1. The Traversal Landscape

Consider the reference binary tree below:

```text
                 [ 1 ]
                /     \
            [ 2 ]     [ 3 ]
           /     \         \
       [ 4 ]     [ 5 ]     [ 6 ]
```

Depending on the traversal algorithm chosen, the sequence of visited nodes differs completely:

| Traversal Type | Strategy | Visit Order for Sample Tree | Primary Real-World Application |
|---|---|---|---|
| **Pre-order** | Node $\to$ Left $\to$ Right | `[1, 2, 4, 5, 3, 6]` | Tree cloning, serialization, prefix notation |
| **In-order** | Left $\to$ Node $\to$ Right | `[4, 2, 5, 1, 3, 6]` | Sorted values in Binary Search Trees (BST) |
| **Post-order** | Left $\to$ Right $\to$ Node | `[4, 5, 2, 6, 3, 1]` | Deleting tree (bottom-up), directory size calculation |
| **Level-Order** | Level-by-level (top to bottom) | `[1, 2, 3, 4, 5, 6]` | Shortest path, printing tree hierarchy, grouping by depth |

---

## 2. Depth-First Traversals: The Three Orders

DFS traversals are defined by where the **Node ($N$)** is processed relative to its **Left child ($L$)** and **Right child ($R$)**:

```text
       Pre-order:            In-order:            Post-order:
     (1) Visit Node        (1) Go Left           (1) Go Left
     (2) Go Left           (2) Visit Node        (2) Go Right
     (3) Go Right          (3) Go Right          (3) Visit Node
```

### 1. Pre-order Traversal ($N \to L \to R$)
You process the parent node **before** inspecting any of its descendants.
- **Trace on Sample Tree:**
  - Visit `1`
  - Recurse Left to `2` $\to$ Visit `2`
  - Recurse Left to `4` $\to$ Visit `4` (leaf, backtrack to `2`)
  - Recurse Right to `5` $\to$ Visit `5` (leaf, backtrack to `1`)
  - Recurse Right to `3` $\to$ Visit `3`
  - Recurse Right to `6` $\to$ Visit `6`
  - Result: `[1, 2, 4, 5, 3, 6]`
- **Why it matters:** Because parents are processed before children, Pre-order is ideal for **serializing or cloning** a tree structure. Replaying a pre-order stream reconstructs the exact original tree.

### 2. In-order Traversal ($L \to N \to R$)
You completely process the left subtree before visiting the node itself, then process the right subtree.
- **Trace on Sample Tree:**
  - Go left from `1` to `2`, go left from `2` to `4`
  - Visit `4`
  - Backtrack to `2` $\to$ Visit `2`
  - Move to right child `5` $\to$ Visit `5`
  - Backtrack to root `1` $\to$ Visit `1`
  - Move to right child `3` (left is empty) $\to$ Visit `3`
  - Move to right child `6` $\to$ Visit `6`
  - Result: `[4, 2, 5, 1, 3, 6]`
- **Why it matters:** On a **Binary Search Tree (BST)**, in-order traversal visits values in **strictly non-decreasing (sorted) order**. This is the fundamental mechanism used to extract sorted arrays from BSTs.

### 3. Post-order Traversal ($L \to R \to N$)
You process both children before visiting the parent node.
- **Trace on Sample Tree:**
  - Traverse left to `4` $\to$ Visit `4`
  - Traverse right to `5` $\to$ Visit `5`
  - Both children of `2` done $\to$ Visit `2`
  - Traverse right subtree of `1`: go to `3`, traverse right to `6` $\to$ Visit `6`
  - Both children of `3` done $\to$ Visit `3`
  - Both children of `1` done $\to$ Visit `1`
  - Result: `[4, 5, 2, 6, 3, 1]`
- **Why it matters:** In post-order, a parent node is processed only after all sub-problems below it are resolved. This is essential for **bottom-up algorithms**:
  - Calculating directory sizes (you must sum subfolder sizes before computing parent folder size).
  - Memory deallocation / garbage collection (free child nodes before freeing parent).
  - Evaluating expression trees (evaluate operands before applying operators).

---

## 3. Recursive Implementations of DFS

Because binary trees are recursively defined ($T = (\text{root}, T_L, T_R)$), recursive traversals require only a few lines of Python:

```python
class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def preorder_recursive(root):
    """Pre-order: Node -> Left -> Right"""
    result = []

    def traverse(node):
        if node is None:
            return
        result.append(node.val)      # 1. Process Node
        traverse(node.left)          # 2. Recurse Left
        traverse(node.right)         # 3. Recurse Right

    traverse(root)
    return result


def inorder_recursive(root):
    """In-order: Left -> Node -> Right"""
    result = []

    def traverse(node):
        if node is None:
            return
        traverse(node.left)          # 1. Recurse Left
        result.append(node.val)      # 2. Process Node
        traverse(node.right)         # 3. Recurse Right

    traverse(root)
    return result


def postorder_recursive(root):
    """Post-order: Left -> Right -> Node"""
    result = []

    def traverse(node):
        if node is None:
            return
        traverse(node.left)          # 1. Recurse Left
        traverse(node.right)         # 2. Recurse Right
        result.append(node.val)      # 3. Process Node

    traverse(root)
    return result
```

### Complexity Analysis of Recursive DFS
- **Time Complexity:** $\Theta(N)$ in all cases (best, average, worst). Every node in the tree is reached, checked, and appended exactly once.
- **Auxiliary Space Complexity:** $\Theta(H)$ where $H$ is the height of the tree. The memory cost is determined by the maximum depth of the call stack:
  - **Balanced Tree:** $H = O(\log N)$. For $N = 1,000,000$, call stack uses only ~20 frames.
  - **Skewed Tree:** $H = O(N)$. For $N = 10,000$, call stack requires 10,000 frames.

---

## 4. Iterative DFS: Eliminating Recursion Limits

As established in Week 2 and Week 7, CPython enforces a default recursion limit of approximately **1,000 frames**. If a tree is deeply unbalanced or skewed, recursive traversal triggers a `RecursionError`:

```text
RecursionError: maximum recursion depth exceeded in comparison
```

To build production-grade systems capable of processing trees of arbitrary depth, we convert recursive DFS to **iterative DFS using an explicit heap-allocated stack**.

### 1. Iterative Pre-order Traversal
To process $N \to L \to R$, we push the root to a stack. In each step:
1. Pop the top node and record its value.
2. Push its **right child first**, then its **left child**. Because a stack is Last-In, First-Out (LIFO), pushing right before left ensures the left child is popped and processed next!

```python
def preorder_iterative(root):
    """
    Iterative Pre-order using an explicit LIFO stack.
    Time: O(N)
    Space: O(H) where H is tree height.
    """
    if root is None:
        return []

    result = []
    stack = [root]

    while stack:
        node = stack.pop()
        result.append(node.val)

        # Push right FIRST so left child is popped and processed FIRST
        if node.right is not None:
            stack.append(node.right)
        if node.left is not None:
            stack.append(node.left)

    return result
```

---

### 2. Iterative In-order Traversal
In-order requires reaching the leftmost node before processing anything.
1. Maintain a pointer `current = root`.
2. Push `current` onto the stack and move `current = current.left` until hitting `None`.
3. Pop from the stack, record the node's value, and pivot to its right subtree: `current = popped_node.right`.
4. Repeat until both `stack` is empty and `current` is `None`.

```python
def inorder_iterative(root):
    """
    Iterative In-order using an explicit stack and a pointer.
    Time: O(N)
    Space: O(H)
    """
    result = []
    stack = []
    current = root

    while current is not None or stack:
        # Step 1: Reach the leftmost node of the current subtree
        while current is not None:
            stack.append(current)
            current = current.left

        # Step 2: Current is now None; pop the topmost parent
        current = stack.pop()
        result.append(current.val)

        # Step 3: Shift focus to the right subtree
        current = current.right

    return result
```

---

### 3. Iterative Post-order Traversal
Post-order ($L \to R \to N$) is the most challenging iterative traversal because a node must only be processed *after* returning from both its left and right subtrees.

An elegant implementation utilizes the mathematical symmetry with Pre-order:
- Standard Pre-order visits: $\text{Node} \to \text{Left} \to \text{Right}$.
- If we alter Pre-order to visit $\text{Node} \to \text{Right} \to \text{Left}$, reversing the resulting list yields:
  $$\text{Reverse}(\text{Node} \to \text{Right} \to \text{Left}) = \text{Left} \to \text{Right} \to \text{Node} \quad (\text{Exact Post-order!})$$

```python
def postorder_iterative(root):
    """
    Iterative Post-order via modified Pre-order and reversal.
    Time: O(N)
    Space: O(H)
    """
    if root is None:
        return []

    traversal = []
    stack = [root]

    while stack:
        node = stack.pop()
        traversal.append(node.val)

        # Push left child FIRST so right child is popped and processed next
        if node.left is not None:
            stack.append(node.left)
        if node.right is not None:
            stack.append(node.right)

    # Reverse the (Node -> Right -> Left) sequence to get (Left -> Right -> Node)
    traversal.reverse()
    return traversal
```

---

## 5. Breadth-First Search: Level-Order Traversal

While DFS plunges downward along branches, **Breadth-First Search (BFS)** scans horizontally, visiting all nodes at level 0, then all nodes at level 1, then all nodes at level 2.

### Queue-Based Level-Order Traversal
BFS cannot be implemented with a stack; it strictly requires a **First-In, First-Out (FIFO) Queue**. In Python, we use `collections.deque` for guaranteed $O(1)$ amortized `append()` and `popleft()`.

```python
from collections import deque


def level_order_flat(root):
    """
    Returns a flat list of node values in BFS level-order.
    Time: O(N)
    Space: O(W) where W is maximum tree width.
    """
    if root is None:
        return []

    result = []
    queue = deque([root])

    while queue:
        node = queue.popleft()
        result.append(node.val)

        if node.left is not None:
            queue.append(node.left)
        if node.right is not None:
            queue.append(node.right)

    return result


def level_order_grouped(root):
    """
    Returns a list of lists, where each inner list contains
    all node values at that specific depth level: [[level 0], [level 1], ...]
    Time: O(N)
    Space: O(W)
    """
    if root is None:
        return []

    levels = []
    queue = deque([root])

    while queue:
        level_size = len(queue)  # Snapshot number of nodes at current level
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)

        levels.append(current_level)

    return levels
```

### Space Complexity: DFS vs. BFS Comparison

The space requirements of DFS and BFS differ fundamentally based on tree topology:

| Tree Topology | DFS Space (Stack $\propto$ Height $H$) | BFS Space (Queue $\propto$ Width $W$) | Preferred Traversal for Space |
|---|---|---|---|
| **Perfect / Balanced Tree** | $O(\log N)$ (shallow stack) | $O(N)$ (half the nodes sit on bottom level) | **DFS** is dramatically more memory-efficient |
| **Degenerate / Skewed Tree** | $O(N)$ (stack holds entire tree) | $O(1)$ (queue holds at most 1 node) | **BFS** is dramatically more memory-efficient |

```text
For a Perfect Binary Tree of N = 1,048,575 nodes (Height = 19):
- DFS Stack Space:  At most 20 node frames (~O(log N))
- BFS Queue Space:  Holds 524,288 leaf nodes simultaneously (~O(N))!
```

---

## 6. Comprehensive Verification and Edge Cases

Let us assemble the reference tree and verify all seven traversal implementations with unit assertions:

```python
from collections import deque

class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

# Construct the reference tree:
#                 1
#               /   \
#              2     3
#             / \     \
#            4   5     6

tree = TreeNode(1)
tree.left = TreeNode(2, TreeNode(4), TreeNode(5))
tree.right = TreeNode(3, None, TreeNode(6))

# Expected sequences
expected_preorder = [1, 2, 4, 5, 3, 6]
expected_inorder = [4, 2, 5, 1, 3, 6]
expected_postorder = [4, 5, 2, 6, 3, 1]
expected_bfs_flat = [1, 2, 3, 4, 5, 6]
expected_bfs_grouped = [[1], [2, 3], [4, 5, 6]]

# 1. Test Pre-order (Recursive vs. Iterative)
assert preorder_recursive(tree) == expected_preorder
assert preorder_iterative(tree) == expected_preorder

# 2. Test In-order (Recursive vs. Iterative)
assert inorder_recursive(tree) == expected_inorder
assert inorder_iterative(tree) == expected_inorder

# 3. Test Post-order (Recursive vs. Iterative)
assert postorder_recursive(tree) == expected_postorder
assert postorder_iterative(tree) == expected_postorder

# 4. Test BFS Level-order
assert level_order_flat(tree) == expected_bfs_flat
assert level_order_grouped(tree) == expected_bfs_grouped

# -------------------------------------------------------------
# Edge Case 1: Empty Tree (root = None)
# -------------------------------------------------------------
assert preorder_recursive(None) == []
assert preorder_iterative(None) == []
assert inorder_recursive(None) == []
assert inorder_iterative(None) == []
assert postorder_recursive(None) == []
assert postorder_iterative(None) == []
assert level_order_flat(None) == []
assert level_order_grouped(None) == []

# -------------------------------------------------------------
# Edge Case 2: Single Node Tree
# -------------------------------------------------------------
solo = TreeNode(99)
assert preorder_recursive(solo) == [99]
assert preorder_iterative(solo) == [99]
assert inorder_recursive(solo) == [99]
assert inorder_iterative(solo) == [99]
assert postorder_recursive(solo) == [99]
assert postorder_iterative(solo) == [99]
assert level_order_flat(solo) == [99]
assert level_order_grouped(solo) == [[99]]

# -------------------------------------------------------------
# Edge Case 3: Fully Left-Skewed Tree (3 -> 2 -> 1)
# -------------------------------------------------------------
skewed_left = TreeNode(3, TreeNode(2, TreeNode(1)))
assert preorder_iterative(skewed_left) == [3, 2, 1]
assert inorder_iterative(skewed_left) == [1, 2, 3]
assert postorder_iterative(skewed_left) == [1, 2, 3]
assert level_order_flat(skewed_left) == [3, 2, 1]

print("All recursive, iterative, and level-order traversal tests passed!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Inverting Push Order in Iterative Pre-order
In iterative Pre-order, you must push `node.right` **before** `node.left` onto the stack:
```python
# CORRECT:
stack.append(node.right)
stack.append(node.left)

# BUG: If you push left first, right will pop first, producing N -> R -> L!
```

### 2. Using Python `list` as a Queue in BFS
Never write `node = queue.pop(0)` on a standard Python list. In Week 3 and Week 6, we demonstrated that `pop(0)` shifts all remaining $N - 1$ references in memory, running in $O(N)$ time and degrading overall BFS time to $O(N^2)$! Always use `collections.deque.popleft()`, which runs in guaranteed $O(1)$ time.

### 3. Assuming In-order Traversal is Always Sorted
In-order traversal produces sorted output **if and only if** the tree satisfies the **Binary Search Tree (BST)** property. For an arbitrary, unsorted binary tree, in-order output is merely the sequence of nodes projected onto a horizontal line.

---

## Key Takeaways

- **DFS** dives deep into branches using a **Stack** (call stack or explicit list); **BFS** sweeps across horizontal levels using a **FIFO Queue** (`collections.deque`).
- **Pre-order ($N \to L \to R$):** Processes parent before children; ideal for tree duplication and serialization.
- **In-order ($L \to N \to R$):** Yields sorted order on Binary Search Trees.
- **Post-order ($L \to R \to N$):** Processes children before parent; ideal for bottom-up aggregations and memory cleanup.
- **Level-order (BFS):** Processes nodes level-by-level; ideal for breadth exploration and finding shortest paths in unweighted trees.
- In [04-core-tree-computations.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/04-core-tree-computations.md), we apply these traversal techniques to compute structural properties: maximum depth, tree diameter, subtree sums, and tree symmetry.
