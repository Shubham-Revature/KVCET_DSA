# Merge Sort and Quick Sort

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain the **Divide and Conquer** algorithmic paradigm (Divide, Conquer, Combine).
- Implement **Merge Sort** and explain its guaranteed $O(N \log N)$ worst-case performance and stability.
- Implement **Quick Sort** with **Randomized Pivot Selection** to avoid $O(N^2)$ degradation and call stack exhaustion on sorted inputs.
- Compare Merge Sort and Quick Sort across time complexity, space overhead, in-place behavior, and cache locality.
- Apply a comprehensive test checklist (empty, single element, duplicates, sorted, reversed) for Assessment A3.
- Synthesize a practical "When to Use Which" decision guide for sorting algorithms.

---

## Overview

While the Elementary Sorts exhibit worst-case $O(N^2)$ quadratic performance, modern systems rely on two foundational divide-and-conquer algorithms: **Merge Sort** and **Quick Sort**.

Both algorithms achieve **$O(N \log N)$** time by dividing an array into subproblems. However, their internal approaches are opposites:
- **Merge Sort** divides easily and performs its primary work during the **Combine** (merge) step.
- **Quick Sort** performs its primary work during the **Divide** (partition) step and combines automatically.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Divide and Conquer** | An algorithmic paradigm that divides a problem into smaller subproblems, solves them recursively, and combines their results. |
| **Merge Sort** | A stable $O(N \log N)$ divide-and-conquer sort that splits arrays in half and zipper-merges sorted sublists. |
| **Quick Sort** | An in-place divide-and-conquer sort that partitions elements around a selected pivot element. |
| **Pivot** | A reference element chosen in Quick Sort around which smaller and larger elements are segregated. |
| **Partitioning** | The process of rearranging an array so all elements $\le$ pivot precede it and elements $>$ pivot follow it. |
| **Randomized Pivot** | Selecting a random element as pivot to prevent worst-case $O(N^2)$ performance on sorted or adversarial inputs. |

---

## 1. The Divide and Conquer Paradigm

Divide and Conquer solves a problem via three structured phases:
1. **Divide:** Split the problem into two or more independent subproblems (e.g. dividing an array in half).
2. **Conquer:** Solve the subproblems recursively until reaching trivial base cases (e.g. single-element lists).
3. **Combine:** Merge the subproblem solutions into the final result.

### Understanding the Complexities: $O(\log N)$ vs. $O(N)$ vs. $O(N \log N)$
- **Binary Search (Week 8):** In binary search, inspecting the midpoint allows us to *discard* half the search space without processing both halves ($T(N) = T(N/2) + O(1)$), achieving **$O(\log N)$ logarithmic time**.
- **Recursive Maximum:** Slicing an array to find its maximum value requires inspecting both halves ($T(N) = 2T(N/2) + O(1)$), taking **$O(N)$ linear time**.
- **Merge Sort:** Slicing in half requires recursively sorting *both* halves ($2T(N/2)$) and zipper-merging all $N$ elements across both halves ($O(N)$ work). With $\log_2 N$ levels of recursion and $O(N)$ work per level, total runtime is **$O(N \log N)$ linearithmic time**.

---

## 2. Merge Sort: Guaranteed Consistency and Stability

Merge Sort follows three steps:
1. **Divide:** Find the midpoint and split the array in half.
2. **Conquer:** Recursively sort each half until single-element base cases ($N \le 1$) are reached.
3. **Combine:** Zipper-merge the two sorted halves back together in $O(N)$ time.

```python
def merge_sort(arr: list[int]) -> list[int]:
    """
    Sorts arr using divide-and-conquer Merge Sort.
    Time Complexity: O(N log N) in all cases (Best, Average, Worst).
    Space Complexity: O(N) auxiliary array allocation.
    """
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return merge(left, right)


def merge(left: list[int], right: list[int]) -> list[int]:
    """Zipper-merges two sorted lists into one sorted list."""
    merged = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:  # <= preserves stability!
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1

    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged
```

### Characteristics
- **Guaranteed $O(N \log N)$:** Best, average, and worst-case performance are all identical. It never degrades on sorted or reversed data.
- **Stable:** Equal elements preserve their original relative order.
- **Memory Overhead ($O(N)$):** Standard array implementations require allocating new merge lists, consuming $O(N)$ auxiliary space.

---

## 3. Quick Sort: In-Place Partitioning

Quick Sort organizes elements around a chosen **pivot**:
1. **Partition:** Rearrange the array in-place so elements $\le$ pivot sit to its left and elements $>$ pivot sit to its right.
2. **Recurse:** Recursively sort the left and right partitions.

### The $O(N^2)$ Trap and Randomized Pivot Selection
If the last element is always chosen as pivot on an already-sorted array, each partition splits into sizes $0$ and $N - 1$. The recursion depth becomes $N$. In Python, calling fixed-pivot quick sort on a sorted list of 1,000 items crashes with `RecursionError: maximum recursion depth exceeded`!

To prevent this, we use a **Randomized Pivot**: randomly select an index between `low` and `high`, swap it with `arr[high]`, and proceed with standard partitioning:

```python
import random

def quick_sort(arr: list[int], low: int = 0, high: int = None) -> None:
    """
    In-place Quick Sort with randomized pivot selection.
    Time Complexity: O(N log N) average, O(N^2) worst case (extremely rare with random pivot).
    Space Complexity: O(log N) average call stack, O(N) worst case.
    """
    if high is None:
        high = len(arr) - 1

    if low < high:
        p_idx = randomized_partition(arr, low, high)
        quick_sort(arr, low, p_idx - 1)
        quick_sort(arr, p_idx + 1, high)


def randomized_partition(arr: list[int], low: int, high: int) -> int:
    """Selects a random pivot and partitions the array in-place."""
    pivot_idx = random.randint(low, high)
    arr[pivot_idx], arr[high] = arr[high], arr[pivot_idx]  # Swap random pivot to end
    return partition(arr, low, high)


def partition(arr: list[int], low: int, high: int) -> int:
    """Lomuto partition scheme."""
    pivot = arr[high]
    i = low - 1

    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

---

## 4. Comparing Merge Sort and Quick Sort

| Dimension | Merge Sort | Quick Sort |
|---|---|---|
| **Core Mechanism** | Heavy work during Combine (Merge) | Heavy work during Divide (Partition) |
| **Best / Average Time** | $\Theta(N \log N)$ | $\Theta(N \log N)$ |
| **Worst-Case Time** | **$O(N \log N)$** (Guaranteed) | **$O(N^2)$** (Unbalanced partitions) |
| **Auxiliary Space** | **$O(N)$** (Buffer allocation) | **$O(\log N)$** average call stack ($O(N)$ worst) |
| **In-Place?** | No (for array implementations) | **Yes** |
| **Stability** | **Stable** | **Unstable** |
| **Cache Locality** | Moderate (merging across buffers) | **High** (linear contiguous partitioning) |

---

## 5. Decision Framework: "When to Use Which"

When selecting a sorting algorithm in practical software development:

- **Small Data ($N \le 30$) or Nearly Sorted Data:** Use **Insertion Sort** ($O(N)$ adaptive best case, minimal constant factor).
- **Guaranteed Worst-Case Latency Required:** Use **Merge Sort** ($O(N \log N)$ guaranteed; critical in real-time or safety systems where $O(N^2)$ stalls cannot be tolerated).
- **Strict Memory Limits (In-Place Required):** Use **Quick Sort** (in-place mutation with $O(\log N)$ stack space).
- **Stability Required (Equal Keys Must Not Reorder):** Use **Merge Sort** or Python's built-in **Timsort**.
- **General Production Code in Python:** Use built-in **`list.sort()`** or **`sorted()`** (Timsort combines Merge Sort and Insertion Sort with highly optimized C routines).

---

## 6. Benchmarking Sorts in Python

Here is a practical benchmarking script that measures execution times across elementary sorts, Merge Sort, Quick Sort, and Python's built-in `sorted()` on random, sorted, and reversed inputs:

```python
import time
import random

def benchmark_sorting_algorithms(size: int = 1000):
    """Benchmarks sorting algorithms across random, sorted, and reversed datasets."""
    datasets = {
        "Random": [random.randint(0, 10000) for _ in range(size)],
        "Sorted": list(range(size)),
        "Reversed": list(range(size, 0, -1)),
    }

    print(f"\n--- Benchmarking N = {size} Elements ---")
    for name, data in datasets.items():
        print(f"\nDataset: {name}")

        # 1. Merge Sort
        t0 = time.perf_counter()
        _ = merge_sort(list(data))
        t1 = time.perf_counter()
        print(f"  Merge Sort:       {(t1 - t0)*1000:6.2f} ms")

        # 2. Quick Sort (Randomized Pivot)
        q_copy = list(data)
        t0 = time.perf_counter()
        quick_sort(q_copy)
        t1 = time.perf_counter()
        print(f"  Quick Sort (Rnd): {(t1 - t0)*1000:6.2f} ms")

        # 3. Python Built-in sorted() (Timsort in C)
        t0 = time.perf_counter()
        _ = sorted(data)
        t1 = time.perf_counter()
        print(f"  Python sorted():  {(t1 - t0)*1000:6.2f} ms")
```

---

## 7. Testing Checklist for Assessment A3

When implementing and submitting sorting algorithms for Assessment A3, your test suite must verify all of the following edge cases:

1. **Empty list:** `[]` $\to$ returns `[]`
2. **Single element:** `[42]` $\to$ returns `[42]`
3. **Duplicate elements:** `[5, 2, 8, 2, 5, 2]` $\to$ correctly sorted with duplicates preserved
4. **Already sorted list:** `[1, 2, 3, 4, 5]` $\to$ verifies adaptive and pivot-safe behavior
5. **Reversed list:** `[5, 4, 3, 2, 1]` $\to$ verifies worst-case partition safety
6. **Negative numbers:** `[-3, 10, -15, 0, 4]` $\to$ correctly ordered

```python
# Unit verification suite for Assessment A3
test_cases = [
    [],
    [42],
    [5, 2, 8, 2, 5, 2],
    [1, 2, 3, 4, 5],
    [5, 4, 3, 2, 1],
    [-3, 10, -15, 0, 4],
]

for case in test_cases:
    expected = sorted(case)
    # Test Merge Sort
    assert merge_sort(list(case)) == expected
    # Test Quick Sort
    q_test = list(case)
    quick_sort(q_test)
    assert q_test == expected

print("All Assessment A3 sorting test cases passed successfully!")
```
```text
All Assessment A3 sorting test cases passed successfully!
```

---

## Common Mistakes

- **Fixed-Pivot Quick Sort on Sorted Arrays:** Choosing `arr[high]` without randomization makes already-sorted data run in $O(N^2)$ time and raises `RecursionError` on large lists. Always use randomized pivot selection.
- **Breaking Merge Sort Stability:** Using `<` instead of `<=` when comparing `left[i]` and `right[j]` swaps equal values from different halves, breaking stability.
- **Slicing Arrays In-Place:** Writing `quick_sort(arr[:mid])` creates copies rather than mutating in-place. Always pass boundary indices `low` and `high`.

---

## Key Takeaway

**Merge Sort** provides guaranteed **$O(N \log N)$ time** and **stability** at the cost of **$O(N)$ auxiliary memory**. **Quick Sort** sorts **in-place** with **$O(\log N)$ average call stack space** and fast cache performance, provided **randomized pivot selection** is used to guard against $O(N^2)$ degradation.

---

## References

- [GeeksforGeeks: Merge Sort Algorithm](https://www.geeksforgeeks.org/merge-sort/)
- [GeeksforGeeks: Quick Sort Algorithm](https://www.geeksforgeeks.org/quick-sort-algorithm/)
