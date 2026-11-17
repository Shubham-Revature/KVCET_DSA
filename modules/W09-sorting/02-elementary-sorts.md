# Elementary Sorts

---

## Learning Objectives

By the end of this topic, you will be able to:

- Implement the three classic elementary sorting algorithms: **Bubble Sort**, **Selection Sort**, and **Insertion Sort**.
- Analyze the best, worst, and average-case time complexities of each elementary sort ($O(N^2)$ worst case).
- Explain why all three elementary sorts operate in-place with **$O(1)$ auxiliary space**.
- Differentiate between **stable** and **unstable** sorting algorithms.
- Explain why Insertion Sort is uniquely adaptive and achieves **$O(N)$ linear time** on nearly sorted data.

---

## Overview

Before modern divide-and-conquer sorting algorithms were developed, computer scientists created three intuitive sorting techniques: **Bubble Sort**, **Selection Sort**, and **Insertion Sort**.

Collectively known as the **Elementary Sorts**, each operates with worst-case **$O(N^2)$ quadratic time** and **$O(1)$ auxiliary space**. While quadratic time becomes slow on very large datasets ($N > 100,000$), on collections of a few thousand items they typically finish in well under a second. More importantly, understanding their mechanics provides essential intuition about data movement, stability, and adaptive performance.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Elementary Sorts** | The fundamental $O(N^2)$ sorting algorithms: Bubble Sort, Selection Sort, and Insertion Sort. |
| **Bubble Sort** | A sort that repeatedly steps through the list, compares adjacent items, and swaps them if out of order. |
| **Selection Sort** | A sort that repeatedly finds the minimum element from the unsorted section and swaps it into place. |
| **Insertion Sort** | A sort that iteratively builds a sorted prefix by inserting each new element into its proper position. |
| **Stability** | A property where identical keys retain their relative original order after sorting. |
| **Adaptive Algorithm** | An algorithm whose running time improves when the input is already partially or fully sorted. |

---

## 1. Bubble Sort: Floating the Maximum

**Bubble Sort** repeatedly walks through the array, compares adjacent elements, and swaps them if they are in the wrong order. With each complete pass, the largest remaining unsorted element moves ("bubbles up") to its final position at the right end.

```text
Pass 1: Array = [ 5,  1,  4,  2,  8 ]
Compare 5 & 1:   Swap  ──► [ 1,  5,  4,  2,  8 ]
Compare 5 & 4:   Swap  ──► [ 1,  4,  5,  2,  8 ]
Compare 5 & 2:   Swap  ──► [ 1,  4,  2,  5,  8 ]
Compare 5 & 8:   Keep  ──► [ 1,  4,  2,  5,  8 ]  (8 is locked in place)
```

### Early-Exit Optimization
If an entire pass completes with zero swaps, the array is already sorted. By tracking a `swapped` boolean flag, we achieve a best-case time of **$\Omega(N)$ Linear Time**:

```python
def bubble_sort(arr: list[int]) -> list[int]:
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(0, n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break
    return arr
```

- **Best Case:** $\Omega(N)$ (Already sorted).
- **Worst / Average Case:** $O(N^2)$.
- **Space:** $O(1)$ in-place.
- **Stability:** **Stable** (Does not swap equal adjacent items).

---

## 2. Selection Sort: Repeated Minimum Selection

**Selection Sort** divides the array into a sorted prefix on the left and an unsorted suffix on the right. In each pass, it finds the **minimum element** in the unsorted suffix and swaps it with the first unsorted position.

```text
Pass 1: [ 5,  1,  4,  2,  8 ]  ──► Minimum is 1 at index 1.
        Swap with index 0:
        [ 1 | 5,  4,  2,  8 ]   (1 is in place)

Pass 2: [ 1 | 5,  4,  2,  8 ]  ──► Minimum in suffix is 2 at index 3.
        Swap with index 1:
        [ 1,  2 | 4,  5,  8 ]   (1, 2 are in place)
```

```python
def selection_sort(arr: list[int]) -> list[int]:
    n = len(arr)
    for i in range(n):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr
```

### Characteristics
- **Minimal Memory Writes:** Makes at most $N - 1$ swaps across the entire sort. Useful when writing to memory is physically costly (e.g., flash memory).
- **Non-Adaptive:** Performs $\frac{N(N-1)}{2}$ comparisons regardless of input order ($\Theta(N^2)$ always).
- **Stability:** **Unstable** (Long-distance swaps can reorder equal keys).

---

## 3. Insertion Sort: The Card Sorter

Imagine sorting a hand of playing cards: you pick up one card at a time and slide it into its sorted position among the cards already in hand.

**Insertion Sort** maintains a sorted subarray on the left. For each new item, it shifts all larger sorted elements one slot to the right and inserts the item into the resulting gap:

```text
Hand:      [ 1,  4,  5 | 2,  8 ]    (Key is 2)
Shift 5:   [ 1,  4,  _ , 5,  8 ]
Shift 4:   [ 1,  _ , 4,  5,  8 ]
Insert 2:  [ 1,  2,  4,  5 | 8 ]
```

```python
def insertion_sort(arr: list[int]) -> list[int]:
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        # Shift elements greater than key to one position ahead
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr
```

### The Power of Adaptivity
- **Best Case:** **$\Omega(N)$ Linear Time** when the array is already sorted (the `while` loop condition `arr[j] > key` fails immediately on each step).
- **Nearly Sorted Data:** If each element is at most $k$ positions away from its sorted location, Insertion Sort runs in **$O(N \cdot k)$ time**, which is close to linear when $k$ is small.
- **Stability:** **Stable**.

---

## 4. Summary and Comparison

| Algorithm | Best Case | Average Case | Worst Case | Space | Stability | Practical Utility |
|---|---|---|---|---|---|---|
| **Bubble Sort** | $\Omega(N)$ | $O(N^2)$ | $O(N^2)$ | $O(1)$ | Stable | Educational / simple swap logic |
| **Selection Sort** | $\Theta(N^2)$ | $\Theta(N^2)$ | $\Theta(N^2)$ | $O(1)$ | Unstable | Minimizes total memory writes ($\le N$) |
| **Insertion Sort** | $\Omega(N)$ | $O(N^2)$ | $O(N^2)$ | $O(1)$ | Stable | Fast on small ($N \le 30$) and nearly sorted lists |

---

## Try it Yourself

**Scenario:** Verify that all three elementary sorting functions correctly sort identical arrays in-place.

```python
data1 = [64, 34, 25, 12, 22, 11, 90]
data2 = list(data1)
data3 = list(data1)

expected = [11, 12, 22, 25, 34, 64, 90]

assert bubble_sort(data1) == expected
assert selection_sort(data2) == expected
assert insertion_sort(data3) == expected

# Test adaptive behavior of insertion sort on already sorted data
sorted_list = [1, 2, 3, 4, 5]
assert insertion_sort(sorted_list) == [1, 2, 3, 4, 5]
print("All elementary sorts passed unit assertions!")
```
```text
All elementary sorts passed unit assertions!
```

---

## Common Mistakes

- **Assuming $O(N^2)$ Freezes for a Few Thousand Items:** While $O(N^2)$ algorithms scale poorly to hundreds of thousands of items, a few thousand elements sort in well under a second. Avoid hyperbole about small dataset performance.
- **Forgetting the Early-Exit Flag in Bubble Sort:** Without the `swapped` check, Bubble Sort will continue running all passes even when the array is already sorted, degrading best-case performance to $\Theta(N^2)$.
- **Assuming Selection Sort is Stable:** Swapping the minimum element across long distances can jump over identical values, disrupting their relative order.

---

## Key Takeaway

The **Elementary Sorts** ($O(N^2)$ worst-case time, $O(1)$ auxiliary space) represent the fundamental approaches to in-place reordering. While Bubble Sort and Selection Sort are primarily pedagogical, **Insertion Sort** is genuinely practical: its adaptive $\Omega(N)$ best-case behavior makes it exceptionally fast on small or nearly sorted collections.

---

## References

- [GeeksforGeeks: Bubble Sort](https://www.geeksforgeeks.org/bubble-sort/)
- [GeeksforGeeks: Selection Sort](https://www.geeksforgeeks.org/selection-sort/)
- [GeeksforGeeks: Insertion Sort](https://www.geeksforgeeks.org/insertion-sort/)
