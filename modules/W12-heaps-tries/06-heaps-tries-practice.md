# Practice: Heaps, Priority Queues, and Tries

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Solve high-frequency technical interview problems using **Min-Heaps**, **Max-Heaps**, and **Tries**.
- Apply the **Min-Heap of Size $K$ Pattern** to find extreme values in $O(N \log K)$ time.
- Implement $K$-way stream consolidation (**Merge K Sorted Lists**) in $O(N \log K)$ time.
- Implement the **Two-Heaps Pattern** to extract continuous medians from streaming data in $O(1)$ query time.
- Schedule tasks with mandatory cooling delays (**Task Scheduler**) using max-heap frequencies.
- Implement complete **Prefix Trees** with wildcard matching and prefix replacement.
- Validate all solutions with self-contained unit assertions covering edge cases.

---

## Overview

This lab practice module provides tested Python implementations for seven canonical algorithmic problems across Heaps, Priority Queues, and Tries.

These problems test the direct application of:
- Bounded heap size invariants for extreme value extraction.
- Heap-backed priority queues for stream merging and task scheduling.
- Two-heap synchronization for dynamic order statistics.
- Trie prefix navigation and recursive wildcard backtracking.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Bounded Heap** | A heap restricted to at most $K$ elements, running operations in $O(\log K)$ time. |
| **Cooling Period** | The minimum number of intervals required between identical tasks in scheduling. |
| **Stream Median** | The central value of a dynamically growing dataset. |
| **Wildcard Query** | A pattern matching search where a token matches any arbitrary character. |
| **Prefix Stemming** | Truncating a word to its shortest recognizable root prefix. |

---

## Problem 1: Kth Largest Element in an Array

### Problem Statement
Given an integer array `nums` and an integer `k`, return the $k^{\text{th}}$ largest element in the array.
Note that it is the $k^{\text{th}}$ largest element in sorted order, not the $k^{\text{th}}$ distinct element.

**Examples:**
- `nums = [3, 2, 1, 5, 6, 4], k = 2` $\to$ Output: `5`
- `nums = [3, 2, 3, 1, 2, 4, 5, 5, 6], k = 4` $\to$ Output: `4`

### Algorithmic Strategy
Maintain a **Min-Heap of size $K$**:
- For each number in `nums`:
  - If heap size $< k$: push `num`.
  - Else if `num > heap[0]`: replace root with `num` using `heapreplace()`.
- The root of the Min-Heap contains the $k^{\text{th}}$ largest element.

```python
import heapq
from typing import List


def find_kth_largest(nums: List[int], k: int) -> int:
    """
    Finds the kth largest element using a min-heap of size k.
    Time Complexity: O(N log k)
    Auxiliary Space: O(k)
    """
    min_heap = []
    for num in nums:
        if len(min_heap) < k:
            heapq.heappush(min_heap, num)
        elif num > min_heap[0]:
            heapq.heapreplace(min_heap, num)
    return min_heap[0]
```

---

## Problem 2: Merge K Sorted Lists

### Problem Statement
You are given an array of $K$ linked-lists `lists`, each linked-list is sorted in ascending order.
Merge all the linked-lists into one sorted linked-list and return it.

### Node Definition
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

### Algorithmic Strategy
1. Use a min-heap storing tuples: `(node.val, list_index, node)`.
2. Push the head of each non-empty list into the heap.
3. While the heap is not empty:
   - Pop the smallest node.
   - Attach it to the merged list.
   - If the popped node has a `.next`, push `(node.next.val, list_index, node.next)` into the heap.
4. Using `list_index` as the second tuple element prevents Python from comparing `ListNode` objects if values are equal.

```python
import heapq
from typing import List, Optional


def merge_k_lists(lists: List[Optional[ListNode]]) -> Optional[ListNode]:
    """
    Merges K sorted linked lists using a min-heap.
    Time Complexity: O(N log K) where N is total nodes.
    Auxiliary Space: O(K) active heap size.
    """
    min_heap = []

    # Push initial heads of all non-empty lists
    for idx, node in enumerate(lists):
        if node is not None:
            # Tuple: (node_val, list_idx, node_ref)
            heapq.heappush(min_heap, (node.val, idx, node))

    dummy = ListNode(0)
    current = dummy

    while min_heap:
        val, idx, node = heapq.heappop(min_heap)
        current.next = node
        current = current.next

        if node.next is not None:
            heapq.heappush(min_heap, (node.next.val, idx, node.next))

    return dummy.next
```

---

## Problem 3: Find Median from Data Stream

### Problem Statement
Design a data structure that supports adding numbers from a continuous stream and finding the median in $O(1)$ time.

### Algorithmic Strategy: The Two-Heaps Pattern
- `max_heap` (lower half): stores the smaller half of numbers (negated values).
- `min_heap` (upper half): stores the larger half of numbers.
- Maintain balance: `len(max_heap) >= len(min_heap)` and difference $\le 1$.

```python
import heapq


class MedianFinder:
    """
    Tracks running medians using Two Heaps.
    Time Complexity: O(log N) for add_num, O(1) for find_median.
    Auxiliary Space: O(N).
    """

    def __init__(self):
        self.max_heap = []  # Stores lower half (negated)
        self.min_heap = []  # Stores upper half

    def add_num(self, num: int) -> None:
        heapq.heappush(self.max_heap, -num)

        # Enforce order: max_heap root <= min_heap root
        if self.max_heap and self.min_heap and (-self.max_heap[0] > self.min_heap[0]):
            val = -heapq.heappop(self.max_heap)
            heapq.heappush(self.min_heap, val)

        # Enforce size balance
        if len(self.max_heap) > len(self.min_heap) + 1:
            val = -heapq.heappop(self.max_heap)
            heapq.heappush(self.min_heap, val)
        elif len(self.min_heap) > len(self.max_heap):
            val = heapq.heappop(self.min_heap)
            heapq.heappush(self.max_heap, -val)

    def find_median(self) -> float:
        if len(self.max_heap) > len(self.min_heap):
            return float(-self.max_heap[0])
        return (-self.max_heap[0] + self.min_heap[0]) / 2.0
```

---

## Problem 4: Task Scheduler with Cooling Delay

### Problem Statement
Given a characters array `tasks`, representing tasks a CPU must execute, and a non-negative cooling interval `n`:
Each CPU interval can either execute a task or be idle. However, the same task must be separated by at least `n` intervals.
Return the **minimum number of intervals** required to finish all tasks.

**Example:**
- `tasks = ["A", "A", "A", "B", "B", "B"], n = 2` $\to$ Output: `8`
  Execution: `A -> B -> idle -> A -> B -> idle -> A -> B` (8 intervals).

### Algorithmic Strategy
Greedy choice with Max-Heap:
1. Always prioritize the task with the **highest remaining frequency**!
2. Use a max-heap of task frequencies and a queue tracking cooling tasks: `(frequency, available_time)`.
3. In each time unit:
   - Increment time.
   - If cooling tasks become available at `current_time`, re-push them into the max-heap.
   - Pop the highest frequency task from max-heap, decrement its frequency, and if $> 0$, put it in the cooling queue with `available_time = current_time + n`.

```python
import heapq
from collections import deque
from typing import List


def least_interval(tasks: List[str], n: int) -> int:
    """
    Calculates minimum intervals using a Max-Heap and Cooling Queue.
    Time Complexity: O(N) where N is the number of tasks.
    Auxiliary Space: O(1) - alphabet is bounded by 26 English letters.
    """
    counts = {}
    for t in tasks:
        counts[t] = counts.get(t, 0) + 1

    # Max-heap storing negated frequencies
    max_heap = [-cnt for cnt in counts.values()]
    heapq.heapify(max_heap)

    time = 0
    cooling_queue = deque()  # Tuples: (remaining_neg_cnt, available_at_time)

    while max_heap or cooling_queue:
        time += 1

        if max_heap:
            cnt = heapq.heappop(max_heap) + 1  # Process 1 unit (negated)
            if cnt < 0:
                cooling_queue.append((cnt, time + n))

        # Check if cooling task is ready to rejoin heap
        if cooling_queue and cooling_queue[0][1] == time:
            ready_cnt, _ = cooling_queue.popleft()
            heapq.heappush(max_heap, ready_cnt)

    return time
```

---

## Problem 5: Implement Trie (Prefix Tree)

### Problem Statement
Implement the `Trie` class with `insert`, `search`, and `starts_with`.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end_of_word = False


class Trie:
    """
    Standard Prefix Tree implementation.
    Time Complexity: O(L) for insert, search, starts_with.
    Auxiliary Space: O(N * L).
    """

    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        current = self.root
        for ch in word:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    def search(self, word: str) -> bool:
        current = self.root
        for ch in word:
            if ch not in current.children:
                return False
            current = current.children[ch]
        return current.is_end_of_word

    def starts_with(self, prefix: str) -> bool:
        current = self.root
        for ch in prefix:
            if ch not in current.children:
                return False
            current = current.children[ch]
        return True
```

---

## Problem 6: Design Add and Search Words Data Structure

### Problem Statement
Design a data structure that supports adding words and searching strings where `.` can match any letter.

```python
class WordDictionary:
    """
    Trie with wildcard backtracking support.
    """

    def __init__(self):
        self.root = TrieNode()

    def add_word(self, word: str) -> None:
        current = self.root
        for ch in word:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    def search(self, word: str) -> bool:
        def dfs(node, index):
            if index == len(word):
                return node.is_end_of_word

            ch = word[index]
            if ch == ".":
                for child in node.children.values():
                    if dfs(child, index + 1):
                        return True
                return False

            if ch in node.children:
                return dfs(node.children[ch], index + 1)
            return False

        return dfs(self.root, 0)
```

---

## Problem 7: Replace Words (Prefix Stemming)

### Problem Statement
Given a dictionary of roots and a sentence, replace each word with the shortest prefix root.

```python
def replace_words(dictionary: List[str], sentence: str) -> str:
    """
    Prefix stemming via Trie traversal.
    Time Complexity: O(D * L_root + W * L_word)
    """
    root = TrieNode()
    for prefix in dictionary:
        current = root
        for ch in prefix:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    def stem(word):
        current = root
        accum = []
        for ch in word:
            if ch not in current.children:
                return word
            current = current.children[ch]
            accum.append(ch)
            if current.is_end_of_word:
                return "".join(accum)
        return word

    return " ".join(stem(w) for w in sentence.split(" "))
```

---

## Comprehensive Unit Verification

```python
# -------------------------------------------------------------
# Test Problem 1: Kth Largest Element
# -------------------------------------------------------------
assert find_kth_largest([3, 2, 1, 5, 6, 4], 2) == 5
assert find_kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4) == 4
assert find_kth_largest([1], 1) == 1


# -------------------------------------------------------------
# Test Problem 2: Merge K Sorted Lists
# -------------------------------------------------------------
def to_linked_list(arr):
    dummy = ListNode(0)
    curr = dummy
    for x in arr:
        curr.next = ListNode(x)
        curr = curr.next
    return dummy.next

def to_array(head):
    res = []
    curr = head
    while curr:
        res.append(curr.val)
        curr = curr.next
    return res

l1 = to_linked_list([1, 4, 5])
l2 = to_linked_list([1, 3, 4])
l3 = to_linked_list([2, 6])
merged_head = merge_k_lists([l1, l2, l3])
assert to_array(merged_head) == [1, 1, 2, 3, 4, 4, 5, 6]
assert merge_k_lists([]) is None
assert merge_k_lists([None, None]) is None


# -------------------------------------------------------------
# Test Problem 3: MedianFinder
# -------------------------------------------------------------
mf = MedianFinder()
mf.add_num(1)
mf.add_num(2)
assert mf.find_median() == 1.5
mf.add_num(3)
assert mf.find_median() == 2.0


# -------------------------------------------------------------
# Test Problem 4: Task Scheduler
# -------------------------------------------------------------
assert least_interval(["A", "A", "A", "B", "B", "B"], 2) == 8
assert least_interval(["A", "A", "A", "B", "B", "B"], 0) == 6
assert least_interval(["A", "B", "C", "D"], 2) == 4


# -------------------------------------------------------------
# Test Problem 5: Trie Operations
# -------------------------------------------------------------
trie = Trie()
trie.insert("apple")
assert trie.search("apple") is True
assert trie.search("app") is False
assert trie.starts_with("app") is True
trie.insert("app")
assert trie.search("app") is True


# -------------------------------------------------------------
# Test Problem 6: WordDictionary Wildcards
# -------------------------------------------------------------
wd = WordDictionary()
wd.add_word("bad")
wd.add_word("dad")
wd.add_word("mad")
assert wd.search("pad") is False
assert wd.search("bad") is True
assert wd.search(".ad") is True
assert wd.search("b..") is True
assert wd.search("....") is False


# -------------------------------------------------------------
# Test Problem 7: Replace Words
# -------------------------------------------------------------
roots = ["cat", "bat", "rat"]
sent = "the cattle was rattled by the battery"
assert replace_words(roots, sent) == "the cat was rat by the bat"

print("All Week 12 Practice problems passed successfully!")
```

---

## Key Takeaways

- **Heaps for Extreme Values:** A Min-Heap of size $K$ filters the $K$ largest elements in $O(N \log K)$ time.
- **Multiway Merging:** Merges $K$ streams simultaneously in $O(N \log K)$ using tuple indexing to prevent comparison collisions.
- **Two Heaps for Medians:** Balances a lower Max-Heap with an upper Min-Heap for $O(1)$ dynamic median inspection.
- **Trie Efficiency:** Performs exact match and prefix queries in $O(L)$ time independent of dictionary size.
- **Wildcard Matching:** Solved via recursive backtracking across all matching child branches on dot `.` wildcards.
- In **Week 13 (Graphs)**, we advance from hierarchical trees to general interconnected networks, implementing **BFS**, **DFS**, **Topological Sort**, **Union-Find**, and **Dijkstra's Algorithm**.
