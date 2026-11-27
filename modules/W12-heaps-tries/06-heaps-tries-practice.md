# Practice: Heaps, Priority Queues, and Tries

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Solve classic technical interview challenges using **Min-Heaps**, **Max-Heaps**, and **Tries**.
- Simulate reduction games using max-heaps (**Last Stone Weight**).
- Maintain bounded heaps of size $K$ to solve geometry and frequency problems (**K Closest Points to Origin**, **Top K Frequent Words**, **Sort Characters By Frequency**).
- Schedule tasks with mandatory cooling delays (**Task Scheduler**) using max-heap frequencies and a cooldown queue.
- Build prefix trees to identify vocabulary properties (**Longest Word in Dictionary**).
- Implement interactive autocomplete queries (**Search Suggestions System**).
- Merge $K$ sorted streams with $O(K)$ space.
- State written time and auxiliary space complexity under every algorithmic solution.

---

## Overview

This lab practice module provides tested Python implementations for eight canonical platform problems on Heaps, Priority Queues, and Tries:
1. **Last Stone Weight**
2. **K Closest Points to Origin**
3. **Top K Frequent Words**
4. **Sort Characters By Frequency**
5. **Task Scheduler**
6. **Longest Word in Dictionary**
7. **Search Suggestions System**
8. **Merge K Sorted Arrays**

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Bounded Heap** | A heap restricted to at most $K$ elements, bounding push/pop operations to $O(\log K)$ time. |
| **Max-Heap Simulation** | Inverting values (e.g., `-weight`) to use Python's built-in `heapq` as a max-heap. |
| **Cooling Period** | The minimum number of intervals required between identical task executions. |
| **Multiway Merge** | Consolidating $K$ sorted input sequences into a single sorted output stream using a heap of size $K$. |
| **Search Suggestions** | Returning the top lexicographical matching words for every typed character prefix. |

---

## Problem 1: Last Stone Weight

### Problem Statement
You are given an array of integers `stones` where `stones[i]` is the weight of the $i^{\text{th}}$ stone. On each turn, we choose the **heaviest two stones** $x$ and $y$ (with $x \le y$). If $x == y$, both stones are destroyed. If $x \ne y$, stone $x$ is destroyed, and stone $y$ has new weight $y - x$. Repeat until at most one stone remains. Return the weight of the last remaining stone, or `0` if no stones remain.

```python
import heapq
from typing import List


def last_stone_weight(stones: List[int]) -> int:
    """Simulates stone smashing using a max-heap (via negated values)."""
    # O(N log N) time, heapifies in O(N) and does at most N pops. O(N) space for max-heap list.
    max_heap = [-s for s in stones]
    heapq.heapify(max_heap)

    while len(max_heap) > 1:
        y = -heapq.heappop(max_heap)
        x = -heapq.heappop(max_heap)
        if y > x:
            heapq.heappush(max_heap, -(y - x))

    return -max_heap[0] if max_heap else 0
```

---

## Problem 2: K Closest Points to Origin

### Problem Statement
Given an array of points where `points[i] = [x, y]` represents a point on the X-Y plane and an integer `k`, return the `k` closest points to the origin `(0, 0)`. The distance is the Euclidean distance $\sqrt{x^2 + y^2}$.

```python
def k_closest(points: List[List[int]], k: int) -> List[List[int]]:
    """Finds the k closest points using a max-heap of size k."""
    # O(N log k) time, maintains heap of size k across N points. O(k) space for heap.
    max_heap = []

    for x, y in points:
        dist_sq = -(x * x + y * y)  # Negate for max-heap
        if len(max_heap) < k:
            heapq.heappush(max_heap, (dist_sq, [x, y]))
        elif dist_sq > max_heap[0][0]:
            heapq.heapreplace(max_heap, (dist_sq, [x, y]))

    return [pt for _, pt in max_heap]
```

---

## Problem 3: Top K Frequent Words

### Problem Statement
Given an array of strings `words` and an integer `k`, return the `k` most frequent strings. Return the answer sorted by frequency from highest to lowest. Words with the same frequency must be sorted in **lexicographical order**.

```python
from collections import Counter


class Element:
    """Wrapper to handle max frequency and min alphabetical tie-breaking."""
    def __init__(self, count, word):
        self.count = count
        self.word = word

    def __lt__(self, other):
        if self.count == other.count:
            return self.word > other.word  # Inverted for min-heap of size k
        return self.count < other.count


def top_k_frequent_words(words: List[str], k: int) -> List[str]:
    """Finds top k frequent words with lexicographical tie-breaking."""
    # O(N log k) time, counts frequencies and maintains heap of size k. O(N) space for hash map and heap.
    counts = Counter(words)
    min_heap = []

    for word, count in counts.items():
        elem = Element(count, word)
        if len(min_heap) < k:
            heapq.heappush(min_heap, elem)
        elif elem > min_heap[0]:
            heapq.heapreplace(min_heap, elem)

    result = []
    while min_heap:
        result.append(heapq.heappop(min_heap).word)
    return result[::-1]
```

---

## Problem 4: Sort Characters By Frequency

### Problem Statement
Given a string `s`, sort it in decreasing order based on the frequency of the characters.

```python
def frequency_sort(s: str) -> str:
    """Sorts characters by decreasing frequency using a max-heap."""
    # O(N + U log U) time where U is unique characters (<= 62). O(U) space for heap and counts.
    counts = Counter(s)
    max_heap = [(-freq, char) for char, freq in counts.items()]
    heapq.heapify(max_heap)

    result = []
    while max_heap:
        neg_freq, char = heapq.heappop(max_heap)
        result.append(char * (-neg_freq))

    return "".join(result)
```

---

## Problem 5: Task Scheduler

### Problem Statement
Given a characters array `tasks`, representing CPU tasks, and an integer `n` (cooling intervals between identical tasks), return the minimum number of CPU intervals required to complete all tasks.

```python
from collections import deque


def least_interval(tasks: List[str], n: int) -> int:
    """Calculates minimum CPU intervals with cooling delays using max-heap and queue."""
    # O(N) time, max-heap operates on at most 26 unique task letters. O(1) space for 26 letters.
    counts = Counter(tasks)
    max_heap = [-count for count in counts.values()]
    heapq.heapify(max_heap)

    time = 0
    cooldown = deque()  # stores tuples: (remaining_neg_count, available_at_time)

    while max_heap or cooldown:
        time += 1
        if max_heap:
            cnt = heapq.heappop(max_heap) + 1  # Process one instance
            if cnt != 0:
                cooldown.append((cnt, time + n))

        if cooldown and cooldown[0][1] == time:
            ready_cnt, _ = cooldown.popleft()
            heapq.heappush(max_heap, ready_cnt)

    return time
```

---

## Problem 6: Longest Word in Dictionary

### Problem Statement
Given an array of strings `words`, return the longest word in `words` that can be built one character at a time by other words in `words`. If there is more than one possible answer, return the longest word with the smallest lexicographical order.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None


def longest_word_in_dict(words: List[str]) -> str:
    """Finds longest buildable word using Trie prefix verification."""
    # O(W) time where W is total characters across all words. O(W) space for Trie nodes.
    root = TrieNode()
    for word in words:
        curr = root
        for ch in word:
            if ch not in curr.children:
                curr.children[ch] = TrieNode()
            curr = curr.children[ch]
        curr.word = word

    longest = ""
    # DFS: only traverse through nodes that are complete words
    stack = [root]
    while stack:
        node = stack.pop()
        for ch in sorted(node.children.keys(), reverse=True):
            child = node.children[ch]
            if child.word is not None:
                if len(child.word) > len(longest) or (len(child.word) == len(longest) and child.word < longest):
                    longest = child.word
                stack.append(child)

    return longest
```

---

## Problem 7: Search Suggestions System

### Problem Statement
Given an array of strings `products` and a string `search_word`. After each character of `search_word` is typed, return at most three product names with common prefix sorted lexicographically.

```python
def suggested_products(products: List[str], search_word: str) -> List[List[str]]:
    """Returns top 3 lexicographical suggestions per prefix."""
    # O(N log N + L * K) time by sorting products and prefix scanning. O(N) space for product list.
    products.sort()
    result = []
    prefix = ""

    for ch in search_word:
        prefix += ch
        matches = []
        for p in products:
            if p.startswith(prefix):
                matches.append(p)
                if len(matches) == 3:
                    break
        result.append(matches)

    return result
```

---

## Problem 8: Merge K Sorted Arrays

### Problem Statement
You are given $K$ sorted arrays of integers. Merge all arrays into a single sorted array.

```python
def merge_k_arrays(arrays: List[List[int]]) -> List[int]:
    """Merges K sorted arrays using a min-heap."""
    # O(N log K) time where N is total elements across K arrays. O(K) space for heap.
    min_heap = []
    for arr_idx, arr in enumerate(arrays):
        if arr:
            heapq.heappush(min_heap, (arr[0], arr_idx, 0))

    result = []
    while min_heap:
        val, arr_idx, elem_idx = heapq.heappop(min_heap)
        result.append(val)
        next_idx = elem_idx + 1
        if next_idx < len(arrays[arr_idx]):
            heapq.heappush(min_heap, (arrays[arr_idx][next_idx], arr_idx, next_idx))

    return result
```

---

## Comprehensive Unit Verification

```python
# -------------------------------------------------------------
# Test 1: Last Stone Weight
# -------------------------------------------------------------
assert last_stone_weight([2, 7, 4, 1, 8, 1]) == 1
assert last_stone_weight([1]) == 1
assert last_stone_weight([2, 2]) == 0


# -------------------------------------------------------------
# Test 2: K Closest Points to Origin
# -------------------------------------------------------------
pts = [[1, 3], [-2, 2]]
res = k_closest(pts, 1)
assert res == [[-2, 2]]

pts2 = [[3, 3], [5, -1], [-2, 4]]
res2 = k_closest(pts2, 2)
assert sorted(res2) == sorted([[3, 3], [-2, 4]])


# -------------------------------------------------------------
# Test 3: Top K Frequent Words
# -------------------------------------------------------------
w1 = ["i", "love", "leetcode", "i", "love", "coding"]
assert top_k_frequent_words(w1, 2) == ["i", "love"]

w2 = ["the", "day", "is", "sunny", "the", "the", "the", "sunny", "is", "is"]
assert top_k_frequent_words(w2, 4) == ["the", "is", "sunny", "day"]


# -------------------------------------------------------------
# Test 4: Sort Characters By Frequency
# -------------------------------------------------------------
assert frequency_sort("tree") in ["eert", "eetr"]
assert frequency_sort("cccaaa") in ["cccaaa", "aaaccc"]
assert frequency_sort("Aabb") in ["bbAa", "bbaA"]


# -------------------------------------------------------------
# Test 5: Task Scheduler
# -------------------------------------------------------------
assert least_interval(["A", "A", "A", "B", "B", "B"], 2) == 8
assert least_interval(["A", "A", "A", "B", "B", "B"], 0) == 6


# -------------------------------------------------------------
# Test 6: Longest Word in Dictionary
# -------------------------------------------------------------
words1 = ["w", "wo", "wor", "worl", "world"]
assert longest_word_in_dict(words1) == "world"

words2 = ["a", "banana", "app", "appl", "ap", "apply", "apple"]
assert longest_word_in_dict(words2) == "apple"


# -------------------------------------------------------------
# Test 7: Search Suggestions System
# -------------------------------------------------------------
prods = ["mobile", "mouse", "moneypot", "monitor", "mousepad"]
sugs = suggested_products(prods, "mouse")
assert sugs[0] == ["mobile", "moneypot", "monitor"]
assert sugs[1] == ["mobile", "moneypot", "monitor"]
assert sugs[2] == ["mouse", "mousepad"]
assert sugs[3] == ["mouse", "mousepad"]
assert sugs[4] == ["mouse", "mousepad"]


# -------------------------------------------------------------
# Test 8: Merge K Sorted Arrays
# -------------------------------------------------------------
k_arrs = [[1, 4, 5], [1, 3, 4], [2, 6]]
assert merge_k_arrays(k_arrs) == [1, 1, 2, 3, 4, 4, 5, 6]
assert merge_k_arrays([[], [1]]) == [1]
assert merge_k_arrays([]) == []

print("All Week 12 Heap and Trie practice problems passed successfully!")
```

---

## Key Takeaways

- **Heap Simulation:** Use negation (`-x`) with Python's min-heap `heapq` for max-heap behaviors.
- **Top-K Bounded Heaps:** Min-heaps of size $K$ keep the largest elements, while max-heaps of size $K$ keep the smallest elements.
- **Cooldown Coordination:** Combine a max-heap with a FIFO waiting queue for interval-delayed scheduling.
- **Trie Search Suggestions:** Lexicographically sorted prefix matches enable fast typing-ahead in search interfaces.
- In **Week 13 (Graphs)**, we generalize tree structures to arbitrary non-linear networks with cycles, directed edges, and shortest-path algorithms.
