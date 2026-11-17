# Binary Search

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain the mechanics and mathematical foundation of **Binary Search** ($O(\log N)$).
- State the essential prerequisite for binary search: **monotonically sorted order**.
- Implement standard binary search both **iteratively** ($O(1)$ space) and **recursively** ($O(\log N)$ stack space).
- Calculate the midpoint safely to avoid 32-bit integer overflow in language-agnostic code.
- Analyze the logarithmic time complexity through successive halving of the search space.

---

## Overview

In the previous lesson, we saw that Linear Search checks elements one by one in $O(N)$ time. When dealing with large datasets containing millions or billions of records, a linear scan requires excessive processing time.

When data is **sorted**, we can discard half of the remaining search space with every single comparison. This divide-and-conquer strategy is known as **Binary Search**. In this topic, we examine how binary search maintains boundary pointers, evaluate its logarithmic efficiency, and compare its iterative and recursive implementations.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Binary Search** | A search algorithm that finds a target in a sorted array by repeatedly dividing the search interval in half. |
| **Search Space** | The range of candidate indices between `left` and `right` inclusive (`[left, right]`). |
| **Midpoint (`mid`)** | The index at the center of the current search interval: `left + (right - left) // 2`. |
| **$O(\log N)$ Time** | Logarithmic time complexity, where the number of operations scales with the number of times $N$ can be divided by 2. |
| **Integer Overflow** | An overflow error in fixed-width arithmetic languages when calculating `(left + right)` exceeds standard 32-bit capacity. |

---

## 1. The Core Intuition: The Number Guessing Game

Imagine guessing a secret number between 1 and 100:
- You guess **50**.
- The reply is: *"Too low!"*

Because the numbers are in sorted order, knowing that 50 is too low allows you to immediately discard all numbers from 1 through 50. 

Next, you guess the midpoint of the remaining range (51 to 100), which is **75**:
- The reply is: *"Too high!"*

Now you eliminate numbers 75 through 100. In just two queries, you have narrowed 100 possibilities down to 24 (numbers 51 through 74).

---

## 2. The Strict Prerequisite: Sorted Order

Binary Search requires that the collection be sorted in monotonic order.

If an array is unsorted, there is no consistent relationship between an element's value and its index. Discarding half of an unsorted array would discard uninspected values that might contain the target. If the data is unsorted and you only perform a single search, use Linear Search.

---

## 3. How the Algorithm Works

Binary Search maintains a search interval between two pointers: `left` and `right`. In each step, it inspects the element at the midpoint (`mid`):

```text
Target: 70
Sorted Array:  [ 10,  20,  30,  40,  50,  60,  70,  80,  90 ]
                  ▲                       ▲                   ▲
                 left                    mid                right
               (Index 0)               (Index 4)          (Index 8)

Step 1: arr[mid] is 50. Since 50 < 70, target must be in the right half.
        Discard left half: left = mid + 1 (Index 5).

               [ 10,  20,  30,  40,  50,  60,  70,  80,  90 ]
                                           ▲        ▲        ▲
                                          left     mid     right
                                        (Index 5) (Idx 6) (Idx 8)

Step 2: mid = (5 + 8) // 2 = 6.
        arr[mid] is 70. Target found at index 6!
```

### The Three Comparison Rules
1. **`arr[mid] == target`:** Match found; return `mid`.
2. **`arr[mid] < target`:** Target is larger; search the right half:
   $$\text{left} = \text{mid} + 1$$
3. **`arr[mid] > target`:** Target is smaller; search the left half:
   $$\text{right} = \text{mid} - 1$$

The loop continues while `left <= right`. If `left > right`, the interval is empty and the target is absent.

---

## 4. Midpoint Calculation and Overflow Safety

In Python, computing the midpoint is commonly written as:

```python
mid = (left + right) // 2
```

In languages with fixed-width integers (such as C, C++, and Java), if `left` and `right` are both large 32-bit integers, `left + right` can exceed $2^{31} - 1$, causing an overflow. To write portable, robust code, use:

$$\text{mid} = \text{left} + \frac{\text{right} - \text{left}}{2}$$

In Python, integers have arbitrary precision and do not overflow, but using `mid = left + (right - left) // 2` is a recognized best practice.

---

## 5. Efficiency of $O(\log N)$ Time

Because Binary Search divides the search space in half at each step, an array of size $N$ takes at most $\lceil \log_2(N) \rceil + 1$ comparisons:

| Array Size ($N$) | Linear Search (Worst Case) | Binary Search (Worst Case) |
|---|---|---|
| **16** | 16 comparisons | **5** comparisons |
| **1,024** | 1,024 comparisons | **11** comparisons |
| **1,000,000** | 1,000,000 comparisons | **21** comparisons |
| **1,000,000,000** | 1,000,000,000 comparisons | **31** comparisons |

---

## 6. Iterative and Recursive Implementations

Binary search can be implemented either iteratively or recursively.

### Implementation A: Iterative Binary Search (Recommended)
The iterative version uses a simple loop and runs in **$O(1)$ Auxiliary Space**:

```python
def binary_search_iterative(arr: list[int], target: int) -> int:
    """
    Searches for target in sorted arr iteratively.
    Time Complexity: O(log N)
    Space Complexity: O(1)
    """
    left = 0
    right = len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

### Implementation B: Recursive Binary Search
The recursive version passes updated `left` and `right` pointers, taking **$O(\log N)$ Auxiliary Stack Space**:

```python
def binary_search_recursive(arr: list[int], target: int, left: int = None, right: int = None) -> int:
    """
    Searches for target in sorted arr recursively.
    Time Complexity: O(log N)
    Space Complexity: O(log N) due to recursive call stack.
    """
    if left is None:
        left = 0
    if right is None:
        right = len(arr) - 1

    # Base Case: search space exhausted
    if left > right:
        return -1

    mid = left + (right - left) // 2

    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, right)
    else:
        return binary_search_recursive(arr, target, left, mid - 1)
```

---

## Try it Yourself

**Scenario:** Verify that both iterative and recursive binary search implementations correctly find target elements in a sorted list.

```python
data = [12, 24, 35, 47, 59, 68, 73, 85, 91]

# 1. Target present in middle
assert binary_search_iterative(data, 59) == 4
assert binary_search_recursive(data, 59) == 4

# 2. Target at left boundary
assert binary_search_iterative(data, 12) == 0
assert binary_search_recursive(data, 12) == 0

# 3. Target at right boundary
assert binary_search_iterative(data, 91) == 8
assert binary_search_recursive(data, 91) == 8

# 4. Target absent
assert binary_search_iterative(data, 50) == -1
assert binary_search_recursive(data, 50) == -1
print("All binary search tests passed successfully!")
```
```text
All binary search tests passed successfully!
```

---

## Common Mistakes

- **Incorrect Loop Condition (`left < right` instead of `left <= right`):** Using `<` causes the algorithm to terminate prematurely when the search space narrows to a single element (`left == right`), missing matches at that final index.
- **Forgetting to Exclude `mid` (`left = mid` instead of `left = mid + 1`):** Failing to add or subtract 1 when updating pointers leads to infinite loops when `left` and `right` are adjacent.
- **Applying to Unsorted Data:** Binary search produces invalid results when run on unsorted arrays. Ensure the collection is sorted before searching.

---

## Key Takeaway

**Binary Search** finds target values in sorted arrays in **$O(\log N)$ Time** by halving the search space on each comparison. The iterative version runs in **$O(1)$ Space** and is preferred in production, while the recursive version runs in **$O(\log N)$ Space** by passing boundary pointers `left` and `right`.

---

## References

- [GeeksforGeeks: Binary Search](https://www.geeksforgeeks.org/binary-search/)
- [Python Documentation: bisect module](https://docs.python.org/3/library/bisect.html)
