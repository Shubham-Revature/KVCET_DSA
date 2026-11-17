# Deques and Double-Ended Operations

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define a **Double-Ended Queue (Deque)** and explain how it differs from standard stacks and FIFO queues.
- Analyze the internal CPython architecture of `collections.deque` (doubly linked blocks) versus contiguous dynamic arrays (`list`).
- Evaluate the computational trade-offs between dynamic arrays and deques across index lookups and boundary mutations.
- Configure bounded circular buffers using the `maxlen` parameter of a deque.
- Implement bidirectional algorithms including palindrome verification and the advanced **Sliding Window Maximum** using monotonic candidate indices.
- Distinguish between FIFO queues, double-ended queues, and priority queues (with a forward look to Week 12).

---

## Overview

A standard Queue enforces strict FIFO (First-In, First-Out) fairness: items enter at the rear and exit from the front. A standard Stack enforces strict LIFO order at the top. 

However, many computational tasks require bidirectional flexibility—allowing elements to enter or leave from *either* side with equal efficiency. To address this need, computer science provides the **Double-Ended Queue (Deque)**. 

In this topic, we examine Python's high-performance `collections.deque`, contrast its internal pointer-based block architecture with contiguous dynamic arrays, and demonstrate how deques power both simple bidirectional tasks (such as palindrome checking) and sophisticated algorithms (such as finding the sliding window maximum in $O(N)$ linear time).

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Deque** | Double-Ended Queue; an abstract data type allowing $O(1)$ insertions and removals at both ends. |
| **`appendleft()` / `popleft()`** | Deque methods that insert or remove items at the front (left end) in $O(1)$ constant time. |
| **`append()` / `pop()`** | Deque methods that insert or remove items at the rear (right end) in $O(1)$ constant time. |
| **Doubly Linked Blocks** | The internal CPython implementation of `deque`, storing chunks of items linked via bidirectional pointers. |
| **Bounded Buffer (`maxlen`)** | A fixed-capacity deque that automatically discards items from the opposite end when new data arrives. |
| **Monotonic Deque** | A deque that stores indices such that the corresponding array values remain in strictly decreasing or increasing order. |
| **Priority Queue** | A queue where elements are retrieved based on urgency/priority score rather than arrival order (covered in detail in Week 12). |

---

## 1. The Deque (Double-Ended Queue)

**Deque** (pronounced *"deck"*) stands for **Double-Ended Queue**. 

Unlike a standard Queue (which restricts insertion to the back and removal to the front), a Deque allows you to **insert and remove from BOTH ends in instant $O(1)$ constant time**.

```text
               +-----------------------------------+
  appendleft() |                                   | append()
-------------> |   [Node] <---> [Node] <---> [Node]| <-------------
<------------- |                                   | ------------->
   popleft()   +-----------------------------------+   pop()
```

### Under the Hood: Doubly Linked Block Architecture

In Python, `collections.deque` is implemented in CPython as an optimized doubly linked list composed of fixed-size memory blocks (typically 64 elements per block node). 

This design choice creates a crucial contrast with standard Python dynamic arrays:
- **Python `list` (Dynamic Array):** Stored in contiguous memory cells. Appending to or popping from the right end is $O(1)$ amortized. However, inserting or removing at index 0 (`list.insert(0, val)` or `list.pop(0)`) forces Python to physically shift every remaining element over by one slot in RAM—a slow **$O(N)$ linear time** operation.
- **`collections.deque` (Doubly Linked Blocks):** Because memory blocks are linked via forward and backward pointers, adding or removing items from either end never shifts existing elements. Python simply updates pointer references in guaranteed **$O(1)$ time**.

### Core Methods and Capabilities

To use a `deque`, import it from Python's standard library `collections` module:

```python
from collections import deque

d = deque([10, 20, 30])

# Right-end operations (O(1))
d.append(40)          # deque([10, 20, 30, 40])
tail = d.pop()        # tail = 40, deque([10, 20, 30])

# Left-end operations (O(1))
d.appendleft(0)       # deque([0, 10, 20, 30])
head = d.popleft()    # head = 0, deque([10, 20, 30])
```

### Bounded Buffers with `maxlen`

You can initialize a deque with a fixed maximum capacity using the `maxlen` parameter:

```python
recent_logs = deque(maxlen=3)
recent_logs.append("Login")
recent_logs.append("Click")
recent_logs.append("Search")
# deque is now full: ["Login", "Click", "Search"]

recent_logs.append("Purchase")
# Automatically evicts "Login" from the left: ["Click", "Search", "Purchase"]
```

When a bounded deque reaches its capacity, appending a new element to one end automatically evicts an element from the opposite end in $O(1)$ time. This is ideal for fixed-size sliding buffers, circular activity logs, and real-time metrics collection.

### The Trade-Off: Lookups vs. Boundary Mutations

Because a `deque` uses doubly linked memory blocks rather than a single contiguous block of RAM, it introduces a standard computer science trade-off:

| Operation | Python `list` (Dynamic Array) | `collections.deque` (Doubly Linked Blocks) |
|---|---|---|
| **Append / Pop (Right End)** | $O(1)$ amortized | $O(1)$ |
| **Insert / Pop (Left End)** | $O(N)$ (forces element shifting) | $O(1)$ (pointer update) |
| **Middle Insertion / Deletion** | $O(N)$ (element shifting) | $O(N)$ (pointer traversal) |
| **Random Access Lookup (`seq[i]`)** | **$O(1)$** (instant address arithmetic) | **$O(N)$** (pointer traversal from nearest end) |
| **Memory Overhead** | Low (contiguous buffer) | Higher (node pointers & block overhead) |

**Rule of Thumb:**
- Use a **standard `list`** when you need fast random reads by index (`arr[i]`) or frequent array slicing.
- Use a **`deque`** when your primary workload involves adding or removing elements at either or both ends.

### Common Use Cases for a Deque
1. **Recent History & Undo Buffers:** Maintain the last $K$ user actions using `maxlen=K`.
2. **Palindrome Checking:** Verify sequence symmetry by popping simultaneously from both ends.
3. **Sliding Window Processing:** Maintain rolling windows or monotonic candidate indices for extreme-value queries.

---

## 2. Priority Queues: A Forward Look to Week 12

While standard queues enforce FIFO arrival order and deques provide bidirectional access, certain systems must serve tasks by **urgency or priority** rather than arrival time (such as emergency room triage or operating system process scheduling).

This functionality is provided by a **Priority Queue**, where the item with the highest priority is always extracted first. Priority Queues are optimally implemented using a tree structure known as a **Binary Heap** (backed by Python's `heapq` module), which performs insertions and removals in $O(\log N)$ logarithmic time.

> **Curriculum Pointer:** Priority Queues and Binary Heaps are covered in depth in **Week 12**. For this week, focus on mastering FIFO Queues and Double-Ended Queues (`collections.deque`).

---

## 3. Deque in Action

### Application 1: Palindrome Verification
A palindrome reads identical forwards and backwards. By placing characters into a `deque`, we can compare characters from both ends simultaneously in $O(1)$ time per check:

```python
from collections import deque

def is_palindrome(text: str) -> bool:
    """Check if text is a palindrome using a double-ended queue."""
    clean_chars = deque(ch.lower() for ch in text if ch.isalnum())
    
    while len(clean_chars) > 1:
        if clean_chars.popleft() != clean_chars.pop():
            return False
            
    return True

assert is_palindrome("Racecar") is True
assert is_palindrome("A man, a plan, a canal: Panama") is True
assert is_palindrome("Antigravity") is False
print("Palindrome checks passed successfully!")
```

### Application 2 (Advanced): Sliding Window Maximum
**Problem:** Given an array `nums` and a sliding window size `k`, find the maximum value in every window of size `k` as the window slides from left to right.

A brute-force scan takes $O(N \times k)$ time. Using a **monotonic deque of indices**, we can solve it in optimal **$O(N)$ linear time**:
- The deque stores **indices** of elements.
- We maintain the property that values corresponding to indices in the deque are in **strictly decreasing order** (`nums[deque[0]]` is always the window's maximum).
- Before adding index `i`, we pop indices from the back of the deque as long as their values are smaller than `nums[i]` (they can never be the maximum again).
- We discard indices from the front that fall outside the active window (`deque[0] <= i - k`).

```python
def max_sliding_window(nums: list[int], k: int) -> list[int]:
    """
    Finds maximum value in each sliding window of size k using a monotonic deque.
    Time Complexity: O(N) - each index is added and removed at most once.
    Space Complexity: O(k) - deque holds at most k indices.
    """
    if not nums or k == 0:
        return []

    d = deque()  # Stores candidate indices in decreasing value order
    output = []

    for i in range(len(nums)):
        # 1. Remove indices that are outside the current window
        if d and d[0] <= i - k:
            d.popleft()

        # 2. Maintain monotonic decreasing order:
        # Remove indices from rear whose values are <= current value
        while d and nums[d[-1]] <= nums[i]:
            d.pop()

        # 3. Add current index as a candidate
        d.append(i)

        # 4. Once the first window of size k is complete, record the maximum (at front)
        if i >= k - 1:
            output.append(nums[d[0]])

    return output


# Demonstration
arr = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
result = max_sliding_window(arr, k)
# Windows: [1, 3, -1] -> 3; [3, -1, -3] -> 3; [-1, -3, 5] -> 5; [-3, 5, 3] -> 5; [5, 3, 6] -> 6; [3, 6, 7] -> 7
assert result == [3, 3, 5, 5, 6, 7]
print("Sliding Window Maximum computed in O(N):", result)
```

---

## Common Mistakes

- **Using `list.pop(0)` or `list.insert(0, val)`:** Calling mutations at the front of a standard Python list is an $O(N)$ operation because all subsequent items must shift in contiguous memory. On large inputs, this creates severe performance slowdowns. Always use `collections.deque` when front insertions or deletions are required.
- **Randomly indexing into a `deque`:** Accessing elements in the middle of a `deque` (such as `d[5000]`) is slow because CPython must traverse node pointers from the nearest end in $O(N)$ time. If your algorithm requires fast random lookups by index, use a standard Python list.
- **Unintended eviction with `maxlen`:** If you specify `maxlen`, appending beyond capacity silently drops the opposite element. Ensure this circular buffer behavior is intended before setting `maxlen`.

---

## Key Takeaway

A **Deque (`collections.deque`)** is a doubly linked block data structure that provides bidirectional **$O(1)$ constant time** mutations at both ends (`append`, `appendleft`, `pop`, and `popleft`). While random index access in the middle takes $O(N)$ time, deques are the optimal choice for rolling history buffers, palindrome verification, and advanced monotonic sliding window problems.

---

## References

- [Python Documentation: collections.deque](https://docs.python.org/3/library/collections.html#collections.deque)
- [LeetCode 239: Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)
