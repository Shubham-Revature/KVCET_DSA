# Heap Problem Patterns: Heapsort, Top-K, and Multiway Merging

---

## Learning Objectives

By the end of this topic, you will be able to:

- Implement **In-Place Heapsort** in $O(N \log N)$ time and $O(1)$ auxiliary space, evaluating its trade-offs against Merge Sort and Quick Sort.
- Apply the **Min-Heap of Size $K$ Pattern** to find the Kth Largest Element and Top-$K$ Frequent Elements in optimal $O(N \log K)$ time.
- Implement the **Multiway Merge Pattern** (Merge $K$ Sorted Lists) in $O(N \log K)$ time and $O(K)$ space using a priority queue.
- Implement the **Two-Heaps Pattern** to compute running medians from an unbounded data stream in $O(\log N)$ insertion and $O(1)$ query time.
- Distinguish when to maintain a Min-Heap versus a Max-Heap when filtering extreme values.

---

## Overview

In [01-heaps.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/01-heaps.md) and [02-priority-queues.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/02-priority-queues.md), we analyzed binary heap mechanics and the Priority Queue ADT.

Beyond basic task scheduling, heaps serve as the core algorithmic engine for four classic computational patterns:
1. **In-Place Sorting (Heapsort):** Eliminating the $O(N)$ extra memory of Merge Sort while avoiding the $O(N^2)$ worst-case of Quick Sort.
2. **Top-$K$ Filtering:** Extracting the $K$ extreme elements from a dataset of $N$ items in $O(N \log K)$ time without paying the full $O(N \log N)$ cost of sorting.
3. **$K$-Way Merging:** Consolidating $K$ independent sorted streams into a single ordered stream with an active working memory of only $O(K)$.
4. **Two-Heaps Streaming:** Partitioning live data streams into dynamic lower and upper halves to calculate the median in instantaneous $O(1)$ time.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Heapsort** | A comparison-based sorting algorithm that builds a max-heap and repeatedly swaps the root with the end of the array ($O(N \log N)$ time, $O(1)$ space). |
| **Top-$K$ Pattern** | Maintaining a bounded heap of size $K$ to filter extreme elements in $O(N \log K)$ time. |
| **Kth Largest Element** | The element occupying index $N - k$ in sorted ascending order. |
| **Multiway Merge** | Merging $K$ sorted collections simultaneously using a min-heap of size $K$. |
| **Two-Heaps Pattern** | Using a Max-Heap for the smaller half and a Min-Heap for the larger half to track medians in $O(1)$ query time. |
| **Running Median** | The median of a dynamically growing dataset that continuously updates as new elements arrive. |

---

## 1. In-Place Heapsort

In [Week 9 (Sorting)](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W09-sorting/), we established that comparison-based sorting has a lower bound of $\Omega(N \log N)$. 
- **Merge Sort** achieves guaranteed $O(N \log N)$ time, but consumes **$O(N)$ auxiliary memory**.
- **Quick Sort** sorts in-place, but has an **$O(N^2)$ worst-case time** if pivot selection degrades.

**Heapsort** combines the best theoretical attributes of both: it achieves a **guaranteed $O(N \log N)$ worst-case runtime** while operating strictly **in-place with $O(1)$ auxiliary space**.

### The Two Phases of Heapsort

To sort an array in **ascending order**, Heapsort builds a **Max-Heap** (not a Min-Heap!):

```text
Initial Array: [ 4, 10, 3, 5, 1 ]

Phase 1: Build Max-Heap in-place via Bottom-Up Heapify: O(N)
Max-Heap:      [ 10, 5, 3, 4, 1 ]

Phase 2: Repeatedly Swap Root with End and Sift Down: O(N log N)
Step 1: Swap 10 with 1 -> [ 1, 5, 3, 4 | 10 ]  (10 is in its final sorted position!)
        Sift-down 1 over range [0..3] -> [ 5, 4, 3, 1 | 10 ]

Step 2: Swap 5 with 1 -> [ 1, 4, 3 | 5, 10 ]
        Sift-down 1 over range [0..2] -> [ 4, 1, 3 | 5, 10 ]

Step 3: Swap 4 with 3 -> [ 3, 1 | 4, 5, 10 ]
        Sift-down 3 over range [0..1] -> [ 3, 1 | 4, 5, 10 ]

Step 4: Swap 3 with 1 -> [ 1 | 3, 4, 5, 10 ]
Final Sorted Array: [ 1, 3, 4, 5, 10 ]
```

### Heapsort Implementation

```python
def heapsort(arr):
    """
    Sorts arr in ascending order in-place using Heapsort.
    Time Complexity: O(N log N) in all cases (best, average, worst).
    Auxiliary Space: O(1) - strictly in-place.
    """
    n = len(arr)

    def sift_down(arr, root_idx, heap_size):
        parent = root_idx
        while True:
            left = 2 * parent + 1
            right = 2 * parent + 2
            largest = parent

            if left < heap_size and arr[left] > arr[largest]:
                largest = left
            if right < heap_size and arr[right] > arr[largest]:
                largest = right

            if largest != parent:
                arr[parent], arr[largest] = arr[largest], arr[parent]
                parent = largest
            else:
                break

    # Phase 1: Build Max-Heap in-place in O(N) time
    for i in range((n // 2) - 1, -1, -1):
        sift_down(arr, i, n)

    # Phase 2: Extract elements from heap one by one in O(N log N) time
    for end_idx in range(n - 1, 0, -1):
        # Move current maximum (root at index 0) to end of active partition
        arr[0], arr[end_idx] = arr[end_idx], arr[0]
        # Restore max-heap invariant for the remaining unsorted elements [0 .. end_idx - 1]
        sift_down(arr, 0, end_idx)

    return arr
```

### Architectural Comparison: Heapsort vs. Quick Sort vs. Merge Sort

| Algorithm | Best Time | Average Time | Worst Time | Auxiliary Space | Stability |
|---|---|---|---|---|---|
| **Merge Sort** | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $O(N)$ | **Stable** |
| **Quick Sort** | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $\Theta(N^2)$ | $O(\log N)$ | Unstable |
| **Heapsort** | $\Theta(N \log N)$ | $\Theta(N \log N)$ | $\Theta(N \log N)$ | **$O(1)$** | Unstable |

**Why Heapsort is rarely used in standard language runtimes:** Despite its optimal $O(1)$ space and $O(N \log N)$ worst-case guarantee, Heapsort is slower in practice than Quick Sort and Timsort. Heapsort's pointer-hopping index arithmetic ($2i + 1$) jumps across powers of 2 in memory, resulting in poor CPU cache locality and frequent cache misses.

---

## 2. Pattern 1: The Top-$K$ / $K$th Extremum Pattern

A frequent interview and system challenge is finding the **$K$ largest** (or $K$ smallest) elements from an unsorted collection of $N$ items.

### The Counter-Intuitive Rule of Bounded Heaps
To find the **$K$ Largest** elements, you maintain a **Min-Heap of size $K$**:
- The root of the Min-Heap contains the **smallest of the $K$ largest elements seen so far** (the threshold).
- When a new element arrives:
  - If `new_elem > heap[0]`: It deserves a spot in the top-$K$. Pop the root and push the new element!
  - If `new_elem <= heap[0]`: It is too small to belong to the top-$K$; discard it immediately.

Conversely, to find the **$K$ Smallest** elements, you maintain a **Max-Heap of size $K$**.

```text
Finding Top-3 Largest from: [ 10, 2, 8, 15, 30, 7 ]
Maintain Min-Heap of size 3:
1. Insert 10 -> [ 10 ]
2. Insert 2  -> [ 2, 10 ]
3. Insert 8  -> [ 2, 10, 8 ] (Heap size reached K = 3)
4. Next is 15: 15 > min(2) -> Pop 2, Push 15 -> [ 8, 10, 15 ]
5. Next is 30: 30 > min(8) -> Pop 8, Push 30 -> [ 10, 30, 15 ]
6. Next is 7:   7 < min(10) -> Discard 7!
Final Heap: [ 10, 15, 30 ] -> 3 Largest Elements!
Root (10) is the 3rd Largest Element!
```

### Complexity Advantage
- Full Sort: $O(N \log N)$ time, $O(N)$ space.
- **Bounded Heap:** $O(N \log K)$ time, $O(K)$ space.
- When $K \ll N$ (e.g., finding the top $K = 100$ trending videos among $N = 50,000,000$ uploads), $O(N \log K)$ is essentially linear $O(N)$, whereas $O(N \log N)$ requires billions of operations!

```python
import heapq


def find_kth_largest(nums, k):
    """
    Finds the kth largest element in nums in O(N log k) time and O(k) space.
    """
    # Maintain a min-heap of size k
    min_heap = []

    for num in nums:
        if len(min_heap) < k:
            heapq.heappush(min_heap, num)
        elif num > min_heap[0]:
            heapq.heapreplace(min_heap, num)  # Pop root and push num in single O(log k) call

    return min_heap[0]  # The root is the kth largest element
```

---

## 3. Pattern 2: Top-$K$ Frequent Elements

Given an integer array `nums` and an integer `k`, return the $k$ most frequent elements.

### Algorithmic Strategy
1. **Pass 1:** Build a frequency table using a standard dictionary (Week 10) in $O(N)$ time.
2. **Pass 2:** Iterate through the unique items in the frequency map. Maintain a min-heap of size $K$ storing tuples: `(frequency, element)`.
3. If `len(heap) < k`, push `(freq, element)`.
4. If `freq > heap[0][0]`, pop the least frequent of the top-$K$ candidates and push the new tuple.

```python
import heapq


def top_k_frequent(nums, k):
    """
    Finds the k most frequent elements in nums.
    Time Complexity: O(N + U log k) where U is unique elements count (U <= N).
    Auxiliary Space: O(N + k) for frequency map and heap.
    """
    # Step 1: Frequency counting in O(N)
    counts = {}
    for num in nums:
        counts[num] = counts.get(num, 0) + 1

    # Step 2: Maintain min-heap of size k
    min_heap = []
    for num, freq in counts.items():
        if len(min_heap) < k:
            heapq.heappush(min_heap, (freq, num))
        elif freq > min_heap[0][0]:
            heapq.heapreplace(min_heap, (freq, num))

    # Extract elements from heap
    return [num for (freq, num) in min_heap]
```

---

## 4. Pattern 3: Multiway Merging ($K$ Sorted Lists)

You are given $K$ sorted arrays or linked lists, containing a total of $N$ elements across all lists. Merge them into a single sorted output list.

### Why Not Merge Pairwise?
Merging lists two-at-a-time (like Merge Sort) requires $O(N \log K)$ comparisons, but requires allocating intermediate lists.

### The Heap Approach: Optimal $O(N \log K)$ Time and $O(K)$ Space
1. Maintain a min-heap of size at most $K$.
2. Push the first element from each of the $K$ lists into the heap:
   $$\text{entry} = (\text{element\_value}, \text{list\_index}, \text{element\_index})$$
3. In each iteration:
   - Pop the minimum entry `(val, list_idx, elem_idx)` and append `val` to the result list.
   - If that list has a next element (`elem_idx + 1 < len(lists[list_idx])`), push that next element into the min-heap!
4. The heap size **never exceeds $K$**, guaranteeing that every insertion and extraction takes at most $O(\log K)$ time.

```python
import heapq


def merge_k_sorted_lists(lists):
    """
    Merges K sorted lists into one sorted list using a Min-Heap.
    Time Complexity: O(N log K) where N is total elements across all lists.
    Auxiliary Space: O(K) active heap memory.
    """
    min_heap = []
    result = []

    # Initialize heap with the first element of each non-empty list
    for list_idx, lst in enumerate(lists):
        if lst:
            # Tuple: (val, list_index, element_index)
            heapq.heappush(min_heap, (lst[0], list_idx, 0))

    while min_heap:
        val, list_idx, elem_idx = heapq.heappop(min_heap)
        result.append(val)

        # If the extracted element has a successor in its list, push it
        next_elem_idx = elem_idx + 1
        if next_elem_idx < len(lists[list_idx]):
            next_val = lists[list_idx][next_elem_idx]
            heapq.heappush(min_heap, (next_val, list_idx, next_elem_idx))

    return result
```

---

## 5. Pattern 4: The Two-Heaps Pattern (Continuous Running Median)

The median is the middle value in an ordered integer list. If the size of the list is odd, it is the exact middle element; if even, it is the average of the two middle elements.

Suppose numbers arrive continuously in an **unbounded live stream**. Design a data structure that supports:
- `add_num(num)`: Adds an integer to the data stream in $O(\log N)$ time.
- `find_median()`: Returns the median of all elements so far in **$O(1)$ instantaneous time**.

### Why Not Keep a Sorted List?
Inserting into a sorted list takes $O(N)$ time due to shifting elements. Over $N$ arrivals, this degrades to $O(N^2)$ time!

### The Two-Heaps Architecture
Divide the data stream into two equal halves:
- `max_heap` (Lower Half): Stores the smaller half of numbers. Root is the maximum of the lower half.
- `min_heap` (Upper Half): Stores the larger half of numbers. Root is the minimum of the upper half.

```text
Example numbers: [ 1, 2, 3, 4, 5, 6 ]

Lower Half (Max-Heap):          Upper Half (Min-Heap):
      [ 3 ]                           [ 4 ]
     /     \                         /     \
   [ 1 ]   [ 2 ]                   [ 5 ]   [ 6 ]

Max-Heap Root (3) <= Min-Heap Root (4)
Median = (3 + 4) / 2.0 = 3.5
```

### The Two Invariants:
1. **Order Invariant:** Every element in `max_heap` must be $\le$ every element in `min_heap`.
2. **Size Balance Invariant:** Either `len(max_heap) == len(min_heap)` (for even $N$), or `len(max_heap) == len(min_heap) + 1` (for odd $N$).

```python
import heapq


class MedianFinder:
    """
    Computes running median using the Two-Heaps Pattern.
    Time Complexity: O(log N) for add_num, O(1) for find_median.
    Auxiliary Space: O(N) to store incoming numbers.
    """

    def __init__(self):
        # max_heap stores the lower half (values negated for Python's min-heap)
        self.max_heap = []
        # min_heap stores the upper half
        self.min_heap = []

    def add_num(self, num: int) -> None:
        # Step 1: Add to max_heap (lower half)
        heapq.heappush(self.max_heap, -num)

        # Step 2: Ensure order invariant: max_heap root <= min_heap root
        if self.max_heap and self.min_heap and (-self.max_heap[0] > self.min_heap[0]):
            val = -heapq.heappop(self.max_heap)
            heapq.heappush(self.min_heap, val)

        # Step 3: Ensure size invariant: len(max_heap) >= len(min_heap)
        if len(self.max_heap) > len(self.min_heap) + 1:
            val = -heapq.heappop(self.max_heap)
            heapq.heappush(self.min_heap, val)
        elif len(self.min_heap) > len(self.max_heap):
            val = heapq.heappop(self.min_heap)
            heapq.heappush(self.max_heap, -val)

    def find_median(self) -> float:
        # If odd number of elements, median is root of max_heap
        if len(self.max_heap) > len(self.min_heap):
            return float(-self.max_heap[0])
        # If even, median is average of both roots
        return (-self.max_heap[0] + self.min_heap[0]) / 2.0
```

---

## 6. Comprehensive Verification and Edge Cases

```python
# -------------------------------------------------------------
# Test 1: In-Place Heapsort
# -------------------------------------------------------------
assert heapsort([4, 10, 3, 5, 1]) == [1, 3, 4, 5, 10]
assert heapsort([12, 11, 13, 5, 6, 7]) == [5, 6, 7, 11, 12, 13]
assert heapsort([]) == []
assert heapsort([42]) == [42]
assert heapsort([5, 5, 5, 1, 1, 9]) == [1, 1, 5, 5, 5, 9]
assert heapsort([10, 9, 8, 7, 6, 5]) == [5, 6, 7, 8, 9, 10]


# -------------------------------------------------------------
# Test 2: Kth Largest Element
# -------------------------------------------------------------
nums1 = [3, 2, 1, 5, 6, 4]
assert find_kth_largest(nums1, k=2) == 5

nums2 = [3, 2, 3, 1, 2, 4, 5, 5, 6]
assert find_kth_largest(nums2, k=4) == 4
assert find_kth_largest([99], k=1) == 99


# -------------------------------------------------------------
# Test 3: Top-K Frequent Elements
# -------------------------------------------------------------
frequent_nums = [1, 1, 1, 2, 2, 3]
top2 = top_k_frequent(frequent_nums, k=2)
assert set(top2) == {1, 2}

single_freq = [42]
assert top_k_frequent(single_freq, k=1) == [42]


# -------------------------------------------------------------
# Test 4: Merge K Sorted Lists
# -------------------------------------------------------------
lists = [
    [1, 4, 5],
    [1, 3, 4],
    [2, 6]
]
merged = merge_k_sorted_lists(lists)
assert merged == [1, 1, 2, 3, 4, 4, 5, 6]

# Edge case: contains empty sublists
lists_with_empty = [[], [1, 10], [], [2, 5], []]
assert merge_k_sorted_lists(lists_with_empty) == [1, 2, 5, 10]
assert merge_k_sorted_lists([]) == []


# -------------------------------------------------------------
# Test 5: Two-Heaps Running Median
# -------------------------------------------------------------
mf = MedianFinder()
mf.add_num(1)
assert mf.find_median() == 1.0

mf.add_num(2)
assert mf.find_median() == 1.5

mf.add_num(3)
assert mf.find_median() == 2.0

mf.add_num(4)
assert mf.find_median() == 2.5

mf.add_num(5)
assert mf.find_median() == 3.0

mf.add_num(6)
assert mf.find_median() == 3.5

print("All Heap Problem Patterns verified successfully!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Inverting the Heap Type for Top-$K$
- Asking for the **$K$ Largest** requires a **Min-Heap**. The smallest of the candidates sits at the root, allowing you to quickly discard incoming numbers that fail to beat the $K$th threshold.
- Asking for the **$K$ Smallest** requires a **Max-Heap**.

### 2. Disregarding Tie-Breaking in Multiway Merge
In `merge_k_sorted_lists`, tuples are `(val, list_idx, elem_idx)`. Because `list_idx` is distinct for every list ($0, 1, \dots, K - 1$), Python will never attempt to compare the payload objects even if `val` is identical across multiple lists, guaranteeing stability without `TypeError`.

### 3. Forgetting Zero-Based Indexing in In-Place Heapsort
When building a max-heap in-place, the last parent index in an array of length $N$ is:
$$\text{start\_index} = (N // 2) - 1$$
Starting at $N // 2$ skips the last parent node and silently corrupts the initial heapify pass.

---

## Key Takeaways

- **Heapsort:** Operates in-place with $O(1)$ auxiliary space and guaranteed $O(N \log N)$ worst-case time by building a max-heap and repeatedly moving root elements to the back.
- **Top-$K$ Pattern:** Min-heap of size $K$ extracts extreme values in optimal $O(N \log K)$ time and $O(K)$ space.
- **Multiway Merging:** Merges $K$ sorted streams in $O(N \log K)$ time using a min-heap bounded by $K$ elements.
- **Two-Heaps Pattern:** Divides live streaming data into a lower max-heap and an upper min-heap, enabling $O(1)$ median lookups with $O(\log N)$ updates.
- In [04-tries.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/04-tries.md), we shift from comparison-based priority heaps to character-based prefix trees (**Tries**), optimizing string retrieval and autocomplete systems.
