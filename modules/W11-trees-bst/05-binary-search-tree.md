# Binary Search Trees: Invariants, Operations, and Complexity

---

## Learning Objectives

By the end of this topic, you will be able to:

- Formulate and enforce the **Binary Search Tree (BST) Invariant** across all subtrees.
- Prove why an **In-order traversal** of a valid BST always produces keys in strictly ascending sorted order.
- Implement **Search** and **Insertion** in a BST using both recursion and iteration.
- Master the **3 Cases of Deletion** in a BST, specifically using the **In-order Successor** to resolve two-child node deletions.
- Implement the bounding interval `(min_val, max_val)` algorithm to **Validate a BST**, identifying why local child checks fail.
- Analyze the time and space complexity of BST operations, contrasting $O(\log N)$ average performance with $O(N)$ degenerate skewed performance.

---

## Overview

Throughout earlier modules, we encountered an algorithmic trade-off between search and modification:
- **Unsorted Arrays / Linked Lists:** Inserting a new item takes $O(1)$ time, but searching requires an exhaustive $O(N)$ linear scan.
- **Sorted Arrays:** Searching takes $O(\log N)$ time via Binary Search (Week 8), but inserting or deleting takes $O(N)$ time because elements must be shifted in memory.

Can we design a dynamic data structure that achieves **both fast $O(\log N)$ searching AND fast $O(\log N)$ insertion and deletion**?

The **Binary Search Tree (BST)** achieves this by imposing an ordering rule on a binary tree. By organizing nodes so that smaller elements branch to the left and larger elements branch to the right, a BST combines the logarithmic search efficiency of a sorted array with the dynamic pointer-based flexibility of a linked list.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Binary Search Tree (BST)** | A binary tree where every node satisfies the global BST ordering invariant. |
| **BST Invariant** | For every node $u$: all keys in $\text{LeftSubtree}(u) < u.\text{key}$, and all keys in $\text{RightSubtree}(u) > u.\text{key}$. |
| **In-order Successor** | The node with the smallest key strictly greater than a given node (the leftmost node of the right subtree). |
| **In-order Predecessor** | The node with the largest key strictly smaller than a given node (the rightmost node of the left subtree). |
| **Bounding Interval** | The valid open range $(low, high)$ of allowable keys for a subtree during BST validation. |
| **Degenerate BST** | A BST whose nodes form a single linear chain of height $N - 1$, occurring when keys are inserted in pre-sorted order. |

---

## 1. The BST Ordering Invariant

A binary tree is a **Binary Search Tree** if and only if, for **every** node $u$:
1. Every key in the left subtree of $u$ is strictly less than the key of $u$:
   $$\forall x \in \text{LeftSubtree}(u), \quad x.\text{key} < u.\text{key}$$
2. Every key in the right subtree of $u$ is strictly greater than the key of $u$:
   $$\forall y \in \text{RightSubtree}(u), \quad y.\text{key} > u.\text{key}$$
3. Both the left and right subtrees must themselves be valid binary search trees.

```text
       Valid BST:                           Invalid BST:
          [ 8 ]                                 [ 10 ]
        /       \                             /        \
      [ 3 ]     [ 10 ]                      [ 5 ]      [ 15 ]
     /     \         \                                 /    \
   [ 1 ]   [ 6 ]     [ 14 ]                         [ 6 ]   [ 20 ]
          /     \                                     ^
        [ 4 ]   [ 7 ]                INVALID: 6 is in the right subtree
                                     of 10, but 6 < 10!
```

### The In-order Traversal Guarantee
A direct mathematical consequence of the BST invariant is that an **In-order traversal ($L \to N \to R$)** visits keys in **strictly increasing (sorted) order**:
- Subtree smaller than root ($L$) $\to$ Root ($N$) $\to$ Subtree larger than root ($R$).
- Performing in-order traversal on the valid BST above produces:
  `[1, 3, 4, 6, 7, 8, 10, 14]` (strictly sorted!).

---

## 2. Searching in a BST

Searching in a BST mirrors the logic of Binary Search on a sorted array:
1. Compare the target value with the current node's value.
2. If `target == current.val`: Target found! Return the node.
3. If `target < current.val`: Target must reside in the **left subtree**. Eliminate the entire right subtree.
4. If `target > current.val`: Target must reside in the **right subtree**. Eliminate the entire left subtree.
5. If `current is None`: Target does not exist in the tree. Return `None`.

```text
Searching for 4 in Valid BST:
Step 1: Compare 4 with root 8  ->  4 < 8   ->  Go Left to 3
Step 2: Compare 4 with node 3  ->  4 > 3   ->  Go Right to 6
Step 3: Compare 4 with node 6  ->  4 < 6   ->  Go Left to 4
Step 4: Compare 4 with node 4  ->  4 == 4  ->  FOUND!
Number of comparisons: 4 (instead of 8 in linear search)
```

### Implementation: Recursive vs. Iterative Search

```python
class BSTNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def search_recursive(root, target):
    """
    Searches for target in BST recursively.
    Time Complexity: O(H) where H is tree height.
    Auxiliary Space: O(H) call stack.
    """
    if root is None or root.val == target:
        return root
    if target < root.val:
        return search_recursive(root.left, target)
    return search_recursive(root.right, target)


def search_iterative(root, target):
    """
    Searches for target in BST iteratively.
    Time Complexity: O(H)
    Auxiliary Space: O(1) - optimal space efficiency!
    """
    current = root
    while current is not None:
        if current.val == target:
            return current
        elif target < current.val:
            current = current.left
        else:
            current = current.right
    return None
```

---

## 3. Inserting into a BST

In a standard BST, **insertion always occurs at a leaf position**:
1. Trace downward from the root comparing the new value against existing nodes.
2. If the new value is less than current, move left; if greater, move right.
3. When you reach `None`, create the new `BSTNode` and attach it as the child of the last visited parent node.
4. If the value already exists, duplicate handling depends on system policy (ignore, increment frequency counter, or insert into right subtree). By standard convention, unique keys are assumed.

```python
def insert_recursive(root, val):
    """
    Inserts val into BST recursively, returning the updated root.
    Time Complexity: O(H)
    Auxiliary Space: O(H)
    """
    if root is None:
        return BSTNode(val)

    if val < root.val:
        root.left = insert_recursive(root.left, val)
    elif val > root.val:
        root.right = insert_recursive(root.right, val)
    # If val == root.val, value already exists; do nothing

    return root


def insert_iterative(root, val):
    """
    Inserts val into BST iteratively.
    Time Complexity: O(H)
    Auxiliary Space: O(1)
    """
    if root is None:
        return BSTNode(val)

    parent = None
    current = root

    while current is not None:
        parent = current
        if val < current.val:
            current = current.left
        elif val > current.val:
            current = current.right
        else:
            return root  # Value already exists

    # Attach new node to the parent
    if val < parent.val:
        parent.left = BSTNode(val)
    else:
        parent.right = BSTNode(val)

    return root
```

---

## 4. Deleting from a BST (The 3 Cases)

Deleting a node from a BST is the most sophisticated operation because the BST ordering invariant must be preserved after removal.

Finding the node to delete takes $O(H)$ time. Once found, deletion splits into three structural cases:

```text
Case 1: Leaf (0 children)     Case 2: One child            Case 3: Two children
         ( 5 )                         ( 5 )                        ( 5 )
        /     \                       /     \                      /     \
      ( 2 )   ( 8 )                 ( 2 )   ( 8 )                ( 2 )   ( 8 )
             Delete 8                        Delete 2                    Delete 5
         ( 5 )                         ( 5 )                  Replace with In-order
        /                             /     \                 Successor (min of right)
      ( 2 )                         ( 3 )   ( 8 )                   ( 8 )
                                                                   /
                                                                 ( 2 )
```

### Case 1: Node has Zero Children (Leaf Node)
- Simply detach the node from its parent by returning `None` to the parent.

### Case 2: Node has Exactly One Child
- Bypass the node: link the parent directly to the node's only child (similar to deleting a node in a linked list).

### Case 3: Node has Two Children
A node with two children cannot simply be deleted without orphaning subtrees. We must replace the node's value with a value that maintains the BST invariant:
1. Find the **In-order Successor** (the smallest key in the node's **right subtree**). Alternatively, one can use the **In-order Predecessor** (largest key in left subtree).
2. Copy the successor's value into the target node.
3. Recursively delete the successor node from the right subtree. Because the successor is the minimum node in the right subtree, it is guaranteed to have **at most one child (a right child)**, reducing its deletion to Case 1 or Case 2!

```python
def find_min(node):
    """Finds the node with the minimum value in a subtree (leftmost node)."""
    current = node
    while current.left is not None:
        current = current.left
    return current


def delete_node(root, key):
    """
    Deletes key from BST while preserving BST invariants.
    Time Complexity: O(H)
    Auxiliary Space: O(H) recursion stack
    """
    if root is None:
        return None

    # Step 1: Locate the target node
    if key < root.val:
        root.left = delete_node(root.left, key)
    elif key > root.val:
        root.right = delete_node(root.right, key)
    else:
        # Step 2: Target found! Handle the 3 cases:

        # Case 1 & 2: Zero children or One child
        if root.left is None:
            return root.right
        elif root.right is None:
            return root.left

        # Case 3: Two children
        # Find In-order Successor (minimum in right subtree)
        successor = find_min(root.right)

        # Copy successor's value into this node
        root.val = successor.val

        # Delete the successor node from right subtree
        root.right = delete_node(root.right, successor.val)

    return root
```

---

## 5. Validating a Binary Search Tree

Given a binary tree, how do you verify whether it satisfies the BST invariant?

### The Local Child Trap
A common misconception is to check whether each node satisfies local ordering:
```python
# INCORRECT / BUGGY LOGIC:
if node.left and node.left.val >= node.val: return False
if node.right and node.right.val <= node.val: return False
```
This local check fails completely on the following tree:
```text
          [ 10 ]
        /        \
      [ 5 ]      [ 15 ]
                /      \
             [ 6 ]     [ 20 ]
```
Locally, $6 < 15$ and $15 < 20$. However, $6$ is located in the **right subtree of 10**! Because $6 < 10$, the tree violates the global BST invariant.

### The Correct Algorithm: Bounding Range $(low, high)$
Every node must fall within an open range of valid values $(low, high)$:
- The root begins with bounds $(-\infty, +\infty)$.
- When moving to the left child, the upper bound tightens: $(low, \text{node.val})$.
- When moving to the right child, the lower bound tightens: $(\text{node.val}, high)$.

```python
def is_valid_bst(root):
    """
    Validates whether a binary tree satisfies the BST invariant.
    Time Complexity: O(N) - visits every node once.
    Auxiliary Space: O(H) - recursion stack.
    """
    def validate(node, low, high):
        if node is None:
            return True

        # Check current node against allowed bounding interval
        if not (low < node.val < high):
            return False

        # Recurse left: upper bound becomes current node value
        # Recurse right: lower bound becomes current node value
        return validate(node.left, low, node.val) and validate(node.right, node.val, high)

    return validate(root, float("-inf"), float("inf"))
```

---

## 6. Finding In-order Successor and Predecessor

Finding the next element in sorted order is a frequent operation in database query engines:

```python
def inorder_successor(root, target_val):
    """
    Finds the node with the smallest value strictly greater than target_val.
    Time Complexity: O(H)
    Auxiliary Space: O(1)
    """
    successor = None
    current = root

    while current is not None:
        if target_val < current.val:
            successor = current   # Candidate successor found; search left for closer one
            current = current.left
        else:
            current = current.right

    return successor


def inorder_predecessor(root, target_val):
    """
    Finds the node with the largest value strictly less than target_val.
    Time Complexity: O(H)
    Auxiliary Space: O(1)
    """
    predecessor = None
    current = root

    while current is not None:
        if target_val > current.val:
            predecessor = current  # Candidate predecessor found; search right for closer one
            current = current.right
        else:
            current = current.left

    return predecessor
```

---

## 7. Time and Space Complexity Analysis

The runtime of all BST operations is proportional to the **tree height $H$**:

| Operation | Best Case (Balanced) | Average Case (Random Keys) | Worst Case (Degenerate / Skewed) |
|---|---|---|---|
| **Search** | $\Theta(1)$ (found at root) | $\Theta(\log N)$ | $\Theta(N)$ |
| **Insert** | $\Theta(\log N)$ | $\Theta(\log N)$ | $\Theta(N)$ |
| **Delete** | $\Theta(\log N)$ | $\Theta(\log N)$ | $\Theta(N)$ |
| **Min / Max** | $\Theta(\log N)$ | $\Theta(\log N)$ | $\Theta(N)$ |
| **In-order Traversal** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(N)$ |

### The Degeneration Risk
When keys are inserted in **sorted order** (e.g., `1, 2, 3, 4, 5, 6`), each new node attaches as the right child of the previous node:
```text
[ 1 ]
   \
   [ 2 ]
      \
      [ 3 ]
         \
         [ 4 ]  --> Degenerates into a Linked List! Height = N - 1
```
In this skewed state, search time degrades from $O(\log N)$ to $O(N)$, eliminating the performance advantage over a standard linked list!

**Solution:** In advanced computer science, self-balancing binary search trees (such as **AVL Trees** and **Red-Black Trees**) execute tree rotations during insertion and deletion to enforce a balanced height $H \le 2 \log_2 N$, guaranteeing worst-case $O(\log N)$ operations.

---

## 8. Comprehensive Python Implementation and Verification

```python
class BSTNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def inorder_traversal(root):
    """Extracts in-order values from BST."""
    res = []
    def dfs(node):
        if not node:
            return
        dfs(node.left)
        res.append(node.val)
        dfs(node.right)
    dfs(root)
    return res


# -------------------------------------------------------------
# Test 1: Construction, Insertion, and In-order Sorted Property
# -------------------------------------------------------------
# Insert keys: [8, 3, 10, 1, 6, 14, 4, 7]
keys = [8, 3, 10, 1, 6, 14, 4, 7]
bst = None
for k in keys:
    bst = insert_recursive(bst, k)

# In-order traversal MUST be strictly ascending:
assert inorder_traversal(bst) == [1, 3, 4, 6, 7, 8, 10, 14]
assert is_valid_bst(bst) is True


# -------------------------------------------------------------
# Test 2: Search (Recursive and Iterative)
# -------------------------------------------------------------
assert search_recursive(bst, 6).val == 6
assert search_iterative(bst, 6).val == 6
assert search_recursive(bst, 14).val == 14
assert search_iterative(bst, 14).val == 14
assert search_recursive(bst, 99) is None
assert search_iterative(bst, 99) is None


# -------------------------------------------------------------
# Test 3: Min, Max, Successor, Predecessor
# -------------------------------------------------------------
assert find_min(bst).val == 1
assert inorder_successor(bst, 6).val == 7
assert inorder_successor(bst, 7).val == 8
assert inorder_successor(bst, 14) is None  # Largest element has no successor

assert inorder_predecessor(bst, 6).val == 4
assert inorder_predecessor(bst, 8).val == 7
assert inorder_predecessor(bst, 1) is None  # Smallest element has no predecessor


# -------------------------------------------------------------
# Test 4: Deletion (All 3 Cases)
# -------------------------------------------------------------
# Case 1: Delete Leaf Node (key = 4)
bst = delete_node(bst, 4)
assert inorder_traversal(bst) == [1, 3, 6, 7, 8, 10, 14]
assert is_valid_bst(bst) is True

# Case 2: Delete Node with 1 Child (key = 14 has no left child, but might have right)
# Let's insert 13 to make 14 have a left child:
bst = insert_recursive(bst, 13)
# 10 -> right 14 -> left 13. Deleting 14 bypasses 14 and links 10 to 13.
bst = delete_node(bst, 14)
assert inorder_traversal(bst) == [1, 3, 6, 7, 8, 10, 13]
assert is_valid_bst(bst) is True

# Case 3: Delete Node with 2 Children (key = 3 has left=1, right=6)
bst = delete_node(bst, 3)
assert inorder_traversal(bst) == [1, 6, 7, 8, 10, 13]
assert is_valid_bst(bst) is True

# Delete Root Node (key = 8, has 2 children: left=6, right=10)
bst = delete_node(bst, 8)
assert inorder_traversal(bst) == [1, 6, 7, 10, 13]
assert is_valid_bst(bst) is True


# -------------------------------------------------------------
# Test 5: Validate BST - Detecting Subtree Violations
# -------------------------------------------------------------
# Construct Invalid Tree:
#          10
#        /    \
#       5      15
#             /  \
#            6    20   <-- 6 violates BST invariant (6 < 10)
invalid_tree = BSTNode(10)
invalid_tree.left = BSTNode(5)
invalid_tree.right = BSTNode(15, BSTNode(6), BSTNode(20))
assert is_valid_bst(invalid_tree) is False


# -------------------------------------------------------------
# Test 6: Empty and Single-Node Trees
# -------------------------------------------------------------
assert is_valid_bst(None) is True
assert search_iterative(None, 42) is None
assert delete_node(None, 42) is None

single = BSTNode(50)
assert is_valid_bst(single) is True
assert search_iterative(single, 50).val == 50
single_after_del = delete_node(single, 50)
assert single_after_del is None

print("All Binary Search Tree operations and assertions verified successfully!")
```

---

## 9. Common Pitfalls and Clarifications

### 1. The Duplicate Keys Ambiguity
Standard BST theory assumes strictly distinct keys. If duplicate values are allowed, you must define whether duplicates go strictly left ($x \le \text{node}$) or strictly right ($x \ge \text{node}$), and maintain this consistency in search, insert, and delete.

### 2. Forgetting to Re-link Subtrees in Deletion
When deleting a node recursively, remember to assign the returned node back to the parent:
```python
# CORRECT:
root.left = delete_node(root.left, key)

# BUG: delete_node(root.left, key) without assignment fails to detach the deleted child!
```

### 3. Modifying Successor vs. Detaching Successor
In Case 3 deletion, after copying `successor.val` into `root.val`, you must delete the successor from `root.right`:
```python
root.right = delete_node(root.right, successor.val)
```
Do not simply set `root.right = None`; that would drop the entire right subtree!

---

## Key Takeaways

- A **Binary Search Tree (BST)** enforces the invariant: $\text{LeftSubtree} < \text{Node} < \text{RightSubtree}$.
- An **In-order traversal** of a BST always returns keys in **strictly ascending order**.
- **Search** and **Insert** take $O(H)$ time by pruning half the remaining tree at each comparison.
- **Deletion** resolves across 3 structural cases: leaf (detach), 1 child (bypass), and 2 children (replace with in-order successor and delete successor).
- **Validation** requires propagating an open bounding interval $(low, high)$ downward to catch non-local violations.
- In [06-trees-bst-practice.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/06-trees-bst-practice.md), we synthesize these concepts across a curated problem set of classic interview challenges.
