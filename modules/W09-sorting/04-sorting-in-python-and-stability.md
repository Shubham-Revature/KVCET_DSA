# Sorting in Python and Stability

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define **Stability** in sorting algorithms and explain why it is essential when ordering multi-attribute records.
- Classify sorting algorithms as either stable (Insertion, Merge, Timsort) or unstable (Selection, Quick, Heap).
- Explain the mechanics of Python's built-in **Timsort** as an adaptive hybrid of Merge Sort and Insertion Sort.
- Contrast in-place mutation with `list.sort()` versus creating a new collection with `sorted()`.
- Clarify space complexity: understand why Timsort can use up to $O(N)$ temporary memory during merging.
- Apply custom key functions (`key=lambda x: ...`) and tuple sorting patterns in Python.

---

## Overview

In previous lessons, we examined the mechanics of Elementary Sorts ($O(N^2)$) and Divide-and-Conquer Sorts ($O(N \log N)$). 

When writing production software in Python, you rarely implement sorting algorithms from scratch. Instead, you rely on Python's built-in sorting engine: **Timsort**. 

In this topic, we examine what makes Timsort adaptive, analyze the concept of **Stability** across sorting algorithms, and explore how to use `list.sort()` and `sorted()` with custom keys and multi-attribute data.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Stability** | A property of a sorting algorithm where elements with equal keys preserve their original relative order. |
| **Timsort** | Python's standard sorting algorithm; an adaptive hybrid of Merge Sort and Insertion Sort. |
| **Run** | A contiguous sub-sequence of elements that is already strictly ascending or descending. |
| **`list.sort()`** | An in-place method that mutates the original list and returns `None`. |
| **`sorted()`** | A built-in function that takes any iterable and returns a brand-new sorted list. |
| **Key Function** | A one-argument function passed to `sort()` or `sorted()` specifying the extraction rule for comparison keys. |

---

## 1. What is Stability in Sorting?

A sorting algorithm is **Stable** if it guarantees that elements with equal comparison keys maintain their original relative order in the sorted output.

```text
Original List of Students (Already sorted alphabetically by Name):
[ ("Alice", 85),  ("Bob", 92),  ("Charlie", 85),  ("David", 92) ]

Sort by Score (Ascending):

Stable Sort Output:
[ ("Alice", 85),  ("Charlie", 85),  ("Bob", 92),  ("David", 92) ]
      ▲                 ▲              ▲             ▲
    Alice came before Charlie       Bob came before David  ==> Relative order preserved!

Unstable Sort Output (Possible):
[ ("Charlie", 85),  ("Alice", 85),  ("David", 92),  ("Bob", 92) ]
      ▲                 ▲              ▲             ▲
    Charlie jumped before Alice     David jumped before Bob ==> Order disrupted!
```

### Why Stability Matters in Software Engineering
In real-world applications, data objects possess multiple fields (e.g. users with names, ages, signup dates, and cities). When you sort a table by `Age`, and then by `City`:
- If the sort is **Stable**, people living in the same city remain ordered by their age.
- If the sort is **Unstable**, sorting by `City` scrambles the previously sorted age ordering.

### Classification of Common Sorting Algorithms

| Stable Algorithms | Unstable Algorithms |
|---|---|
| **Insertion Sort** | **Selection Sort** (long-distance swaps jump over equals) |
| **Bubble Sort** | **Quick Sort** (partitioning swaps can swap equal keys) |
| **Merge Sort** (using `<=` in merge) | **Heap Sort** (heap restructuring alters relative order) |
| **Timsort** (Python's engine) | |

---

## 2. Python's Sorting Engine: Timsort

Invented by Tim Peters in 2002 for CPython, **Timsort** is the default sorting algorithm in Python, Java (for objects), Android, and the V8 JavaScript engine.

### How Timsort Works
Real-world data is rarely completely random. Collections frequently contain pre-existing sorted segments ("runs")—for instance, log timestamps or appended user lists. Timsort is an **adaptive hybrid** designed to capitalize on these patterns:

1. **Identify Natural Runs:** Timsort scans the data sequentially to detect chunks that are already sorted (ascending or descending).
2. **Extend Short Runs with Insertion Sort:** If a run is shorter than a minimum threshold (typically 32 or 64 elements, called `minrun`), Timsort extends it using **Insertion Sort** because Insertion Sort is fast on small datasets.
3. **Merge Runs with Merge Sort:** Timsort pushes runs onto an internal stack and merges them using an optimized, balanced **Merge Sort** strategy.

### Time and Space Complexity
- **Best-Case Time:** **$\Omega(N)$ Linear Time** when the input is already sorted.
- **Average & Worst-Case Time:** **$O(N \log N)$**.
- **Memory Overhead:** While `list.sort()` mutates the list buffer in-place, Timsort can allocate up to **$O(N)$ temporary auxiliary memory** during the merge phase to hold active runs. `sorted()` always allocates a new list of size $N$ in addition to merge buffers.

---

## 3. `list.sort()` vs. `sorted()`

Python provides two distinct ways to invoke Timsort:

| Feature | `list.sort()` | `sorted(iterable)` |
|---|---|---|
| **Syntax** | `my_list.sort()` | `new_list = sorted(my_iterable)` |
| **Return Value** | Returns `None` (mutates in-place) | Returns a brand-new list |
| **Input Type** | Works **only** on lists | Works on **any** iterable (tuples, sets, dicts, strings) |
| **Memory** | Reuses list buffer (up to $O(N)$ merge buffers) | Allocates a new $O(N)$ list |

### Using Key Functions and Multi-Attribute Sorting

The `key` parameter takes a function that extracts a comparison key from each element:

```python
# Sort strings by length
words = ["banana", "pie", "apple", "fig"]
sorted_words = sorted(words, key=len)
assert sorted_words == ["pie", "fig", "apple", "banana"]

# Multi-attribute sorting using tuples
students = [
    {"name": "Alice", "score": 85, "age": 20},
    {"name": "Bob", "score": 92, "age": 22},
    {"name": "Charlie", "score": 85, "age": 19},
]

# Sort primarily by score (descending), secondarily by age (ascending)
students.sort(key=lambda s: (-s["score"], s["age"]))
assert [s["name"] for s in students] == ["Bob", "Charlie", "Alice"]
```

---

## 4. Optional Note: Selection Without Full Sorting (Quickselect)

If an application only needs the single $k$-th smallest element (e.g. the median or the 10th lowest score), sorting the entire collection in $O(N \log N)$ does more work than necessary.

An algorithm called **Quickselect** adapts Quick Sort's partitioning:
- It picks a pivot and partitions the array.
- Instead of recursing into *both* halves, it only recurses into the single partition containing the $k$-th index.
- **Complexity:** Quickselect runs in **$O(N)$ average time**, but like Quick Sort, can degrade to **$O(N^2)$ worst-case time** if unbalanced pivots are chosen. Alternatively, a min-heap or max-heap of size $k$ provides order statistics in guaranteed **$O(N \log k)$ time**.

---

## Try it Yourself

**Scenario:** Verify stability and multi-key sorting using Python's built-in sort.

```python
records = [
    ("Charlie", "Engineering"),
    ("Alice", "Sales"),
    ("Bob", "Engineering"),
    ("David", "Sales"),
]

# Step 1: Sort by name
records.sort(key=lambda r: r[0])

# Step 2: Sort by department (Stability guarantees names remain alphabetical within dept)
records.sort(key=lambda r: r[1])

expected = [
    ("Bob", "Engineering"),
    ("Charlie", "Engineering"),
    ("Alice", "Sales"),
    ("David", "Sales"),
]

assert records == expected
print("Stability test passed successfully!")
```
```text
Stability test passed successfully!
```

---

## Common Mistakes

- **Assigning `my_list = my_list.sort()`:** Because `list.sort()` mutates in-place, it returns `None`. Assigning the result overwrites your list with `None`.
- **Assuming `list.sort()` Uses $O(1)$ Memory Under All Conditions:** While it sorts in-place, Timsort can use up to $O(N)$ temporary space to merge runs.
- **Forgetting Stability on Multi-Stage Sorts:** When sorting multi-attribute tables across several user interactions, using an unstable sorting algorithm will scramble earlier selections.

---

## Key Takeaway

**Stability** ensures that equal keys preserve their original relative order, enabling multi-stage and multi-attribute sorting. Python's **Timsort** engine combines Merge Sort and Insertion Sort to deliver stable, adaptive performance running in **$\Omega(N)$ Best Case** and **$O(N \log N)$ Worst Case** time.

---

## References

- [Python Documentation: Sorting HOW TO](https://docs.python.org/3/howto/sorting.html)
- [Tim Peters: Original Timsort Description](https://bugs.python.org/file4451/timsort.txt)
