# Binary Heaps: Structure, Invariants, and Heapify

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define a **Binary Heap** and explain its dual constraints: the **Shape Property** (Complete Binary Tree) and the **Heap-Order Property** (Min-Heap vs. Max-Heap).
- Implement the implicit **Array-Based Representation** for heaps using 0-indexed arithmetic: `parent = (i - 1) // 2`, `left = 2 * i + 1`, and `right = 2 * i + 2`.
- Implement the two fundamental restoration primitives: **`sift_up`** and **`sift_down`** in $O(\log N)$ time.
- Execute primary dynamic operations: **`peek`** ($O(1)$), **`insert` / `push`** ($O(\log N)$), and **`extract` / `pop`** ($O(\log N)$).
- Prove why bottom-up **`heapify` (Build Heap)** runs in strictly **$O(N)$ linear time**, contrasting it with repeated insertion ($O(N \log N)$).
- Distinguish the operational trade-offs between Binary Search Trees (fully ordered) and Binary Heaps (partially ordered).

---

## Overview

In [Week 11 (Trees & BST)](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W11-trees-bst/), we studied Binary Search Trees. In a BST, keys are organized with total left-to-right ordering, enabling logarithmic search for any arbitrary value. However, maintaining this total order requires complex pointer structures and balancing rebalancing routines (such as rotations in AVL or Red-Black trees).

In many mission-critical systems, we do not need to search for arbitrary values. Instead, we only need instant access to the **extreme value**:
- In operating system schedulers, the CPU must always execute the thread with the highest priority.
- In network packet routers, packets with emergency quality-of-service flags must be processed first.
- In shortest-path algorithms (such as **Dijkstra's Algorithm** in Week 13), the algorithm must repeatedly inspect the unvisited node with the smallest cumulative distance.

A **Binary Heap** is an efficient data structure designed specifically for this purpose. Stored compactly inside a standard contiguous array without explicit pointers, a binary heap provides $O(1)$ lookup of the minimum (or maximum) value, along with guaranteed $O(\log N)$ insertion and deletion.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Binary Heap** | A complete binary tree satisfying the heap-order property, typically stored in a sequential array. |
| **Shape Property** | The structural invariant that the binary tree must be a Complete Binary Tree (all levels packed left-to-right). |
| **Heap-Order Property** | The relational invariant where every parent is $\le$ its children (Min-Heap) or $\ge$ its children (Max-Heap). |
| **Min-Heap** | A heap where the root stores the absolute minimum element in the collection. |
| **Max-Heap** | A heap where the root stores the absolute maximum element in the collection. |
| **Sift-Up (Bubble-Up)** | Restoring heap order by swapping a newly inserted element upward with its parent. |
| **Sift-Down (Bubble-Down)** | Restoring heap order by swapping an element downward with its smaller (or larger) child. |
| **Heapify (Build Heap)** | An optimal $O(N)$ bottom-up algorithm converting an arbitrary array into a valid binary heap. |

---

## 1. The Dual Invariants of a Binary Heap

A data structure is a valid **Binary Heap** if and only if it satisfies two simultaneous invariants:

```text
               Min-Heap                              Max-Heap
                [ 2 ]                                 [ 90 ]
              /       \                             /        \
           [ 5 ]     [ 4 ]                       [ 70 ]     [ 80 ]
          /     \   /                           /     \     /
        [ 8 ]  [ 6 ][ 7 ]                     [ 40 ] [ 30 ][ 60 ]
   Root = Minimum Element (2)             Root = Maximum Element (90)
```

### Invariant 1: The Shape Property (Complete Binary Tree)
A binary heap must be a **Complete Binary Tree**:
1. All levels from level 0 through $H - 1$ are completely filled.
2. The final level $H$ has its nodes packed contiguously from **left to right**, with zero gaps.

**Significance:** Because there are no gaps, a complete binary tree can be stored sequentially in an array without storing any left, right, or parent pointers.

### Invariant 2: The Heap-Order Property
- **Min-Heap Property:** For every node $u$ other than the root:
  $$\text{key}(\text{parent}(u)) \le \text{key}(u)$$
  The smallest element in the entire heap always resides at the root.
- **Max-Heap Property:** For every node $u$ other than the root:
  $$\text{key}(\text{parent}(u)) \ge \text{key}(u)$$
  The largest element in the entire heap always resides at the root.

### Critical Distinction: Heap vs. Binary Search Tree (BST)

| Feature | Binary Search Tree (BST) | Binary Heap |
|---|---|---|
| **Ordering** | Total horizontal order: $\text{Left} < \text{Node} < \text{Right}$ | Partial vertical order: $\text{Parent} \le \text{Children}$ |
| **Left vs. Right** | Left child is strictly smaller than right child | **No relationship** between siblings or cousins |
| **Extreme Value** | $O(\log N)$ (or $O(N)$ if skewed) | **$O(1)$ guaranteed** (sits at root index 0) |
| **Arbitrary Search** | $O(\log N)$ average | **$O(N)$ linear scan** (no left/right ordering) |
| **Memory Storage** | Pointer-based linked nodes (`left`, `right`) | Flat contiguous array with **zero pointers** |
| **Height Guarantee** | $O(\log N)$ only if balanced; $O(N)$ if skewed | **Guaranteed $\lfloor \log_2 N \rfloor$** via completeness |

---

## 2. Array-Based Implicit Storage

Because a heap is a complete binary tree, we map it directly to a flat, 0-indexed Python list:

```text
Tree View:
                              [0: 2]
                             /      \
                       [1: 5]        [2: 4]
                      /      \      /      \
                   [3: 8]  [4: 6] [5: 7]  [6: 10]

Array View:
Index:   0    1    2    3    4    5    6
Value: [ 2,   5,   4,   8,   6,   7,  10 ]
```

### The Index Formulas (0-Indexed)
For any node situated at index $i$:
1. **Left Child Index:**
   $$\text{left}(i) = 2i + 1$$
2. **Right Child Index:**
   $$\text{right}(i) = 2i + 2$$
3. **Parent Index:**
   $$\text{parent}(i) = \lfloor (i - 1) / 2 \rfloor = (i - 1) // 2$$

**Verification:**
- Node `4` sits at index $i = 2$:
  - Left child: $2(2) + 1 = 5$ (value `7`)
  - Right child: $2(2) + 2 = 6$ (value `10`)
  - Parent: $(2 - 1) // 2 = 0$ (value `2`)
- This index arithmetic eliminates pointer memory overhead and leverages CPU cache locality.

---

## 3. Core Operations and Restoration Primitives

Dynamic insertion and extraction temporarily violate the heap-order property. We restore order using two symmetric primitives: **`sift_up`** and **`sift_down`**.

### 1. `peek()`: Inspecting the Extremum
- Simply read the element at index 0: `return heap[0]`.
- **Time Complexity:** $O(1)$.

---

### 2. `insert(val)` / `push(val)`: Adding an Element
To maintain the Complete Binary Tree shape property, new elements must be added at the next available array slot:
1. Append `val` to the end of the array (`heap.append(val)`).
2. The shape property is preserved, but the heap-order property may be violated (the new value might be smaller than its parent).
3. Restore heap order using **`sift_up`**:
   - Compare the node with its parent.
   - If `node < parent`, swap them!
   - Repeat upward until reaching the root or until `node >= parent`.

```text
Inserting 1 into Min-Heap [2, 5, 4, 8, 6, 7]:
Step 1: Append 1 at index 6 -> [2, 5, 4, 8, 6, 7, 1]
        Parent of index 6 is (6-1)//2 = 2 (value 4).
        1 < 4 -> Swap! -> [2, 5, 1, 8, 6, 7, 4]

Step 2: 1 is now at index 2.
        Parent of index 2 is (2-1)//2 = 0 (value 2).
        1 < 2 -> Swap! -> [1, 5, 2, 8, 6, 7, 4]

Step 3: 1 is now at root (index 0). Sift-up terminates!
Path length <= Height of Tree = O(log N)
```

---

### 3. `extract_min()` / `pop()`: Removing the Extremum
The minimum element resides at `heap[0]`. We cannot simply remove `heap[0]`, as doing so would displace all elements and break the tree shape.
1. Copy the **last element** of the array into `heap[0]`, and pop the last element off the array (`heap.pop()`).
2. The shape property is preserved, but `heap[0]` is now likely much larger than its children, violating the heap-order property.
3. Restore heap order using **`sift_down`**:
   - Compare the current node with **both of its children**.
   - Identify the **smaller child** (in a Min-Heap).
   - If the current node is greater than the smaller child, swap with the smaller child!
   - Repeat downward until the node is smaller than both children or it becomes a leaf.

```text
Extracting Min from [1, 5, 2, 8, 6, 7, 4]:
Step 1: Record min_val = 1.
        Move last element (4) to root and truncate:
        Heap becomes: [4, 5, 2, 8, 6, 7]

Step 2: Sift-down from index 0 (val 4):
        Children of index 0: left = index 1 (5), right = index 2 (2).
        Smaller child is 2 (index 2).
        Since 4 > 2 -> Swap with index 2!
        Heap becomes: [2, 5, 4, 8, 6, 7]

Step 3: Index 2 now holds 4.
        Children of index 2: left = index 5 (7), right = index 6 (None).
        Smaller child is 7.
        Since 4 < 7 -> Heap invariant holds! Sift-down terminates!
Time Complexity: O(log N)
```

---

## 4. Building a Heap: $O(N)$ Heapify vs. $O(N \log N)$ Insertions

Suppose we are given an arbitrary list of $N$ unsorted integers. How should we convert it into a valid binary heap?

### Approach A: Repeated Insertion ($O(N \log N)$)
Start with an empty heap and call `insert()` $N$ times:
$$\sum_{i=1}^N \log i = \log(N!) = \Theta(N \log N)$$

### Approach B: Bottom-Up `heapify` ($\Theta(N)$ Linear Time)
We can do substantially better by building the heap **bottom-up**:
1. Copy the raw list directly into the heap array. The Shape Property is automatically satisfied!
2. Observe that **all leaf nodes are already valid 1-node heaps**.
   - In any complete binary tree of $N$ nodes, exactly $\lceil N/2 \rceil$ nodes are leaves!
   - Specifically, nodes from index $\lfloor N/2 \rfloor$ to $N - 1$ have zero children.
3. Therefore, we do not need to sift leaves. We only need to sift internal nodes!
4. Iterate backwards from the last internal node index $\lfloor N/2 \rfloor - 1$ down to root index $0$, calling **`sift_down`** on each node.

```python
def heapify(arr):
    n = len(arr)
    # Start at the last parent node and work backwards to root 0
    for i in range((n // 2) - 1, -1, -1):
        sift_down(arr, i, n)
```

### Mathematical Proof of $O(N)$ Heapify
Why is bottom-up `heapify` $O(N)$ while repeated insertion is $O(N \log N)$?
- In repeated insertion, most nodes sit near the bottom of the tree, and each must sift **up** through almost the entire height ($O(\log N)$).
- In bottom-up `heapify`, nodes near the bottom sift **down** a very short distance:
  - $\frac{N}{2}$ leaves sift down $0$ levels.
  - $\frac{N}{4}$ nodes sift down at most $1$ level.
  - $\frac{N}{8}$ nodes sift down at most $2$ levels.
  - In general, at height $h$ from the bottom, there are at most $\lceil N / 2^{h+1} \rceil$ nodes, each doing at most $h$ operations.

Summing total work across all levels:
$$\text{Total Work} = \sum_{h=0}^{\lfloor \log_2 N \rfloor} \frac{N}{2^{h+1}} \cdot h = \frac{N}{2} \sum_{h=0}^{\infty} \frac{h}{2^h}$$
The infinite series $\sum_{h=0}^{\infty} \frac{h}{2^h}$ converges to exactly $2$:
$$\text{Total Work} = \frac{N}{2} \times 2 = N = \Theta(N)$$
Thus, **building a heap from an arbitrary array takes strictly linear $\Theta(N)$ time**.

---

## 5. Complete Python Implementation: `MinHeap`

Below is an implementation of a `MinHeap` class from scratch:

```python
class MinHeap:
    """
    An array-based Min-Heap implementation from scratch.
    Maintains the invariant that parent <= children at every node.
    """

    def __init__(self, elements=None):
        self.heap = []
        if elements:
            self.heap = list(elements)
            self._heapify()

    def __len__(self):
        return len(self.heap)

    def is_empty(self):
        return len(self.heap) == 0

    def peek(self):
        """Returns the minimum element without removing it. Time: O(1)."""
        if self.is_empty():
            raise IndexError("peek from empty heap")
        return self.heap[0]

    def push(self, val):
        """Inserts val into the heap. Time: O(log N)."""
        self.heap.append(val)
        self._sift_up(len(self.heap) - 1)

    def pop(self):
        """Removes and returns the minimum element. Time: O(log N)."""
        if self.is_empty():
            raise IndexError("pop from empty heap")

        min_val = self.heap[0]
        last_val = self.heap.pop()

        if not self.is_empty():
            self.heap[0] = last_val
            self._sift_down(0)

        return min_val

    def _sift_up(self, index):
        """Restores heap order by moving element upward toward root."""
        child_idx = index
        while child_idx > 0:
            parent_idx = (child_idx - 1) // 2
            if self.heap[child_idx] < self.heap[parent_idx]:
                # Swap child with parent
                self.heap[child_idx], self.heap[parent_idx] = self.heap[parent_idx], self.heap[child_idx]
                child_idx = parent_idx
            else:
                break

    def _sift_down(self, index):
        """Restores heap order by moving element downward toward leaves."""
        n = len(self.heap)
        parent_idx = index

        while True:
            left_child = 2 * parent_idx + 1
            right_child = 2 * parent_idx + 2
            smallest = parent_idx

            # Check if left child is smaller than current smallest
            if left_child < n and self.heap[left_child] < self.heap[smallest]:
                smallest = left_child

            # Check if right child is smaller than current smallest
            if right_child < n and self.heap[right_child] < self.heap[smallest]:
                smallest = right_child

            # If the parent is smaller than both children, invariant holds
            if smallest != parent_idx:
                self.heap[parent_idx], self.heap[smallest] = self.heap[smallest], self.heap[parent_idx]
                parent_idx = smallest
            else:
                break

    def _heapify(self):
        """Converts raw list into a valid Min-Heap in O(N) linear time."""
        n = len(self.heap)
        # Start at the last parent node and sift down to root 0
        for i in range((n // 2) - 1, -1, -1):
            self._sift_down(i)
```

---

## 6. Max-Heap Implementation via Key Negation

A **Max-Heap** maintains $\text{parent} \ge \text{children}$. Rather than rewriting the entire logic, a common pattern in Python is storing values with their signs inverted (`-val`), or implementing an explicit comparator:

```python
class MaxHeap:
    """An array-based Max-Heap implementation."""

    def __init__(self, elements=None):
        self._min_heap = MinHeap()
        if elements:
            for x in elements:
                self._min_heap.push(-x)

    def __len__(self):
        return len(self._min_heap)

    def is_empty(self):
        return self._min_heap.is_empty()

    def peek(self):
        """Returns the maximum element in O(1) time."""
        return -self._min_heap.peek()

    def push(self, val):
        """Inserts val into max-heap in O(log N) time."""
        self._min_heap.push(-val)

    def pop(self):
        """Removes and returns maximum element in O(log N) time."""
        return -self._min_heap.pop()
```

---

## 7. Comprehensive Unit Assertions

```python
# -------------------------------------------------------------
# Test 1: MinHeap Push, Peek, and Pop
# -------------------------------------------------------------
h = MinHeap()
assert h.is_empty() is True
assert len(h) == 0

# Insert elements: [5, 3, 8, 1, 2]
h.push(5)
assert h.peek() == 5
h.push(3)
assert h.peek() == 3
h.push(8)
assert h.peek() == 3
h.push(1)
assert h.peek() == 1
h.push(2)
assert h.peek() == 1
assert len(h) == 5

# Repeated extraction must produce strictly ascending sorted values:
extracted = []
while not h.is_empty():
    extracted.append(h.pop())

assert extracted == [1, 2, 3, 5, 8]
assert h.is_empty() is True


# -------------------------------------------------------------
# Test 2: O(N) Bottom-Up Heapify
# -------------------------------------------------------------
raw_numbers = [64, 34, 25, 12, 22, 11, 90]
heapified = MinHeap(raw_numbers)
assert len(heapified) == 7
assert heapified.peek() == 11  # Minimum element must sit at root

# Verify complete sorted extraction
sorted_res = []
while not heapified.is_empty():
    sorted_res.append(heapified.pop())

assert sorted_res == [11, 12, 22, 25, 34, 64, 90]


# -------------------------------------------------------------
# Test 3: MaxHeap Verification
# -------------------------------------------------------------
max_h = MaxHeap([10, 50, 20, 100, 30])
assert len(max_h) == 5
assert max_h.peek() == 100

max_sorted = []
while not max_h.is_empty():
    max_sorted.append(max_h.pop())

# MaxHeap extraction must produce strictly descending order:
assert max_sorted == [100, 50, 30, 20, 10]


# -------------------------------------------------------------
# Test 4: Edge Cases (Single Element, Duplicates, Exceptions)
# -------------------------------------------------------------
solo = MinHeap([42])
assert len(solo) == 1
assert solo.peek() == 42
assert solo.pop() == 42
assert solo.is_empty() is True

# Test empty error handling
empty_h = MinHeap()
try:
    empty_h.pop()
    assert False, "Should have raised IndexError"
except IndexError:
    pass

try:
    empty_h.peek()
    assert False, "Should have raised IndexError"
except IndexError:
    pass

# Duplicate elements
dup_heap = MinHeap([5, 5, 5, 2, 2, 8])
dup_res = []
while not dup_heap.is_empty():
    dup_res.append(dup_heap.pop())
assert dup_res == [2, 2, 5, 5, 5, 8]

print("All Binary Heap tests and assertions passed successfully!")
```

---

## 8. Common Pitfalls and Clarifications

### 1. Assuming a Heap Array is Sorted
Printing `heap.heap` displays the underlying array:
```python
h = MinHeap([5, 1, 8, 3, 2])
print(h.heap)  # Output: [1, 2, 8, 5, 3]
```
Notice that `[1, 2, 8, 5, 3]` is **not a sorted array**! The heap invariant only enforces parent-child ordering along vertical branches. Only the root (`index 0`) is guaranteed to be the global minimum. To obtain sorted output, you must repeatedly call `pop()`.

### 2. Searching for Arbitrary Keys Takes $O(N)$
Because there is no horizontal ordering between left and right subtrees, finding an arbitrary key $x$ inside a binary heap requires an exhaustive linear scan through the entire array ($O(N)$ time). If your application requires fast key lookups alongside priority tracking, use a hash-indexed heap (an Indexed Priority Queue) or a BST.

### 3. Sifting the Wrong Child in `sift_down`
In a Min-Heap, you must identify which of the two children is **smaller**, and swap with that child. Swapping with the larger child violates the heap invariant for the other branch:
```python
# CORRECT:
# Find smallest of (parent, left_child, right_child)
# Swap parent with smallest

# BUG: Swapping with left_child without checking right_child breaks heap order!
```

---

## Key Takeaways

- A **Binary Heap** is a Complete Binary Tree enforcing the Heap-Order Property ($\text{Parent} \le \text{Children}$ for Min-Heap).
- Stored implicitly in a flat array: $\text{left} = 2i + 1$, $\text{right} = 2i + 2$, $\text{parent} = (i - 1) // 2$.
- **`peek()`** runs in $O(1)$ time; **`push()`** and **`pop()`** run in $O(\log N)$ time via `_sift_up` and `_sift_down`.
- Bottom-up **`heapify`** builds a heap from an arbitrary array in **strictly linear $O(N)$ time**.
- In [02-priority-queues.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/02-priority-queues.md), we transition from raw heaps to the **Priority Queue Abstract Data Type**, exploring Python's built-in `heapq` module and real-world task scheduling.
