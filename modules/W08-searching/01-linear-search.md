# Linear Search

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain the mechanics of **Linear Search** (sequential search) across linear collections.
- Implement linear search in Python with early-exit termination.
- Analyze best-case ($\Omega(1)$), worst-case ($O(N)$), and average-case ($\Theta(N)$) time complexities and $O(1)$ space complexity.
- Identify scenarios where linear search is the optimal choice (unsorted data, small datasets, one-time queries, linked lists).
- Recognize the hidden $O(N)$ computational cost of Python built-in operations like `in`, `list.index()`, and `list.count()`.

---

## Overview

Before data can be transformed, sorted, or analyzed, computer systems must answer a fundamental question: **"Does this element exist in the collection, and if so, at what position?"**

The baseline technique for locating an element is **Linear Search** (also called Sequential Search). It operates without requiring the data to be ordered, inspects elements sequentially from left to right, and provides the reference point against which all optimized search algorithms are compared.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Linear Search** | An algorithm that finds a target by examining each element in sequence from beginning to end until a match is found. |
| **Sequential Search** | An alternate name for Linear Search. |
| **Early Exit** | Halting iteration immediately when a target is found to avoid unnecessary comparisons. |
| **Search Space** | The set of elements currently being examined to find the target. |
| **Worst-Case Cost** | Inspecting every element ($N$ comparisons) when the target is at the end or absent. |

---

## 1. How Linear Search Works

Linear search inspects every item sequentially from index `0` to index `N - 1`:

```text
Target: 42
Array:  [ 15,   8,  42,  90,   3 ]
           │    │    │
Step 1:   15 ≠ 42 (Advance right)
Step 2:         8 ≠ 42 (Advance right)
Step 3:             42 == 42  ==> Match found at Index 2! (Stop search)
```

### The Early-Exit Principle
The moment the algorithm encounters a match, it returns the index immediately. Continuing to scan subsequent elements wastes operations. Returning on the first match ensures the algorithm runs in average-case $\Theta(N/2)$ rather than always doing $N$ steps.

---

## 2. Complexity Analysis

| Case | Scenario | Time Complexity | Explanation |
|---|---|---|---|
| **Best Case** | Target is at index `0` | **$\Omega(1)$ Constant Time** | The very first element matches. |
| **Worst Case** | Target is at index `N - 1` or absent | **$O(N)$ Linear Time** | All $N$ elements must be examined. |
| **Average Case** | Target is at an arbitrary index | **$\Theta(N)$ Linear Time** | Requires approximately $N / 2$ checks on average, which is $\Theta(N)$. |
| **Auxiliary Space** | Iterative traversal | **$O(1)$ Constant Space** | Requires only a loop counter; no auxiliary memory allocated. |

---

## 3. When is Linear Search the Right Choice?

Although algorithms like Binary Search achieve $O(\log N)$ time, Linear Search remains the practical and optimal choice under several conditions:

1. **Unsorted Data:** Binary Search strictly requires sorted input. If an array is unsorted, linear search is the only direct option.
2. **One-Time Searches:** Sorting an unsorted array takes $O(N \log N)$ time. If you only search the array once, performing a single $O(N)$ linear search is much faster than sorting first ($O(N) < O(N \log N) + O(\log N)$).
3. **Small Datasets:** For tiny lists (e.g. $N \le 50$), linear search is fast and hardware cache-friendly. The algorithmic overhead of more complex structures yields no practical benefit.
4. **Linked Lists:** Linked lists do not support $O(1)$ random indexing. You cannot jump to the middle node in constant time, making sequential scanning the natural traversal pattern.

---

## 4. Under the Hood: Python's Built-In Searches

Python provides built-in keywords and methods for searching lists:

```python
fruits = ["apple", "banana", "cherry", "date"]

# 1. Membership test
"cherry" in fruits        # Returns True

# 2. Finding index
fruits.index("cherry")    # Returns 2

# 3. Counting occurrences
fruits.count("cherry")    # Returns 1
```

### Note on Built-in Complexity
Statements like `"cherry" in fruits` or `fruits.index("cherry")` are written on a single line, but in CPython both execute an underlying **$O(N)$ linear search**. Do not assume built-in list methods are $O(1)$ simply because they are syntactically concise.

---

## Try it Yourself

**Scenario:** Implement a linear search function that returns the 0-based index of a transaction ID in an unsorted audit log, or `-1` if the target is absent.

```python
def linear_search(transactions: list[int], target: int) -> int:
    """
    Finds target in transactions using linear search.
    Time Complexity: O(N) worst case, O(1) best case.
    Space Complexity: O(1).
    """
    for index, item in enumerate(transactions):
        if item == target:
            return index  # Early exit on match
    return -1


# Test Log
audit_log = [1042, 9081, 4421, 3105, 8812, 5500]

assert linear_search(audit_log, 3105) == 3
assert linear_search(audit_log, 1042) == 0    # Best case: first element
assert linear_search(audit_log, 9999) == -1   # Target absent
print("All linear search assertions passed successfully!")
```
```text
All linear search assertions passed successfully!
```

---

## Common Mistakes

- **Assuming `item in list` is $O(1)$:** Using `in` inside a loop over a list (e.g. `for x in A: if x in B:`) creates a nested $O(N^2)$ bottleneck because `x in B` executes a full linear scan every iteration. Use a `set` or `dict` for $O(1)$ average-case membership queries.
- **Sorting Before a Single Query:** Sorting an array just to use binary search for one lookup takes $O(N \log N)$ total work. Use linear search ($O(N)$) for one-off lookups.
- **Missing Early Termination:** Always return or break the instant a match is confirmed to preserve average-case performance.

---

## Key Takeaway

**Linear Search** checks every element sequentially until the target is found or the collection is exhausted. It runs in **$O(1)$ Best Case** and **$O(N)$ Worst/Average Case** time with **$O(1)$ Auxiliary Space**. Because it requires no pre-sorting, it is the standard tool for unsorted lists, small datasets, and one-off search queries.

---

## References

- [GeeksforGeeks: Linear Search](https://www.geeksforgeeks.org/linear-search/)
- [Python Documentation: Common Sequence Operations](https://docs.python.org/3/library/stdtypes.html#common-sequence-operations)
