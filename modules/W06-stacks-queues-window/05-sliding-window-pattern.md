# The Sliding Window Pattern

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain the computational logic of the **Sliding Window Pattern** for processing contiguous sub-sequences.
- Contrast brute-force recalculation ($O(N \times k)$) with sliding window incremental updates ($O(N)$).
- Implement a **Fixed Sliding Window** algorithm by maintaining state through single additions and subtractions.
- Implement a **Dynamic Sliding Window** algorithm (e.g., Smallest Subarray with Sum $\ge$ Target) using expanding and contracting two-pointer bounds.
- Identify preconditions: explain why dynamic window contracting requires non-negative values and compare sliding windows with **Prefix Sums** (Week 3).

---

## Overview

In Week 4, you mastered the Two-Pointer technique. Now, we expand your algorithmic toolkit with the **Sliding Window Pattern**.

The sliding window pattern is designed to turn slow nested loops into efficient **$O(N)$ linear time** algorithms when analyzing **contiguous subarrays** or **substrings**. Instead of recomputing results for overlapping slices from scratch, we slide a continuous "window" across the data, updating our running state in $O(1)$ constant time per step.

While the phrase "contiguous subarray" is a strong indicator for sliding window, remember from Week 3 that **Prefix Sums** also solve contiguous subarray problems. In this lesson, we learn how to select and implement both fixed-size and dynamic-size sliding windows.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Contiguous Subarray** | An unbroken, continuous slice of adjacent elements within an array. |
| **Sliding Window** | An algorithmic technique that maintains a running subset of elements between two boundary pointers. |
| **Fixed Window** | A window with a predetermined, constant size ($k$) that shifts across the array one element at a time. |
| **Dynamic Window** | A variable-sized window that expands to include new elements or contracts to satisfy a constraint. |
| **Monotonic Window Property** | The requirement that expanding the window always moves the aggregate value in one direction (e.g., adding non-negative numbers only increases the sum). |

---

## 1. What is a Sliding Window?

Imagine you have an array of $N$ numbers, and you need to find the maximum sum among all consecutive subarrays of size $k = 3$.

```text
Array:  [ 2,  1,  5,  1,  3,  2 ]
          └──┬──┘
          Window 1: 2 + 1 + 5 = 8
              └──┬──┘
              Window 2: 1 + 5 + 1 = 7
                  └──┬──┘
                  Window 3: 5 + 1 + 3 = 9  <-- Maximum
                      └──┬──┘
                      Window 4: 1 + 3 + 2 = 6
```

### The Brute-Force Approach ($O(N \times k)$)
In a brute-force approach, you visit each starting index and iterate through the next $k$ elements to sum them up. For an array of size $N$, there are $N - k + 1$ windows, each taking $k$ additions. The total time complexity is **$O(N \times k)$**. If $k$ is large (for instance, $k \approx \frac{N}{2}$), this degrades toward $O(N^2)$ quadratic time.

### The Sliding Window Approach ($O(N)$)
Notice that Window 1 (`[2, 1, 5]`) and Window 2 (`[1, 5, 1]`) share the elements `1` and `5`. Re-adding them from scratch is redundant!

Instead, think of a physical picture frame sliding one position to the right:
- Exactly one element **exits** the left boundary (`arr[i - k]`). We **subtract** it from our running sum.
- Exactly one element **enters** the right boundary (`arr[i]`). We **add** it to our running sum.

$$\text{current\_sum} = \text{current\_sum} + \text{incoming} - \text{outgoing}$$

Because each slide requires only one addition and one subtraction, moving the window takes **$O(1)$ constant time**, bringing total runtime down to **$O(N)$**.

---

## 2. Fixed vs. Dynamic Windows

### Fixed Window
The problem explicitly dictates the size of the window ($k$):
- The window length never changes ($k$ elements).
- You compute the sum of the first $k$ elements to initialize the window.
- You slide the window from index $k$ to $N - 1$, updating state in $O(1)$ per step.

### Dynamic Window
The problem asks you to *find* the optimal size of a subarray meeting a condition (e.g., "Find the minimum length subarray with sum $\ge$ target"):
- The window expands its right edge (`right`) to consume more elements until the condition is met.
- Once the condition is met (or exceeded), the window contracts its left edge (`left`) to minimize size while preserving the condition.

### Crucial Constraint: Non-Negative Values
Dynamic window expansion and contraction relies on **monotonicity**:
- Expanding `right` must monotonically increase the sum.
- Contracting `left` must monotonically decrease the sum.

> **Important Precondition:** The dynamic sliding window sum strategy **only works when all numbers are non-negative ($nums[i] \ge 0$)**. If negative numbers are present, adding an element might decrease the sum, and shrinking might increase it, breaking the two-pointer decision rule. For arrays containing negative numbers, we use **Prefix Sums with Hash Maps** (covered in Week 10).

### Sliding Window vs. Prefix Sums
Do not assume that every contiguous subarray problem requires a sliding window:
- **Use Prefix Sums (Week 3):** When you need to answer multiple range sum queries $O(1)$, or when dealing with negative values and exact target sums ($nums[i]$ can be negative).
- **Use Sliding Window:** When optimizing continuous bounds on non-negative data or finding minimum/maximum window sizes dynamically in $O(1)$ auxiliary space.

---

## 3. Worked Example 1: Fixed Window (Max Sum Subarray of Size $K$)

**Problem:** Given an array of integers and an integer $k$, find the maximum sum of any contiguous subarray of size $k$.

```python
def max_subarray_sum(arr: list[int], k: int) -> int:
    """
    Finds the maximum sum of any contiguous subarray of size k.
    Time Complexity: O(N)
    Space Complexity: O(1)
    """
    if len(arr) < k or k <= 0:
        return 0

    # 1. Build the first window manually
    current_sum = sum(arr[:k])
    max_sum = current_sum

    # 2. Slide the window from index k to the end of the array
    for i in range(k, len(arr)):
        # Subtract the element exiting on the left, add the element entering on the right
        current_sum = current_sum + arr[i] - arr[i - k]
        max_sum = max(max_sum, current_sum)

    return max_sum


# Test cases
assert max_subarray_sum([2, 1, 5, 1, 3, 2], 3) == 9   # [5, 1, 3] = 9
assert max_subarray_sum([1, 2, 3, 4, 5], 2) == 9       # [4, 5] = 9
assert max_subarray_sum([4, 2, 1, 7, 8, 1], 3) == 16  # [1, 7, 8] = 16
print("Fixed sliding window verified successfully!")
```

---

## 4. Worked Example 2: Dynamic Window (Smallest Subarray with Sum $\ge$ Target)

**Problem:** Given an array of positive integers `nums` and a positive integer `target`, return the minimal length of a contiguous subarray whose sum is greater than or equal to `target`. If no such subarray exists, return `0`.

### Dynamic Window Strategy
1. Initialize `left = 0`, `current_sum = 0`, and `min_len = infinity`.
2. Iterate `right` from `0` to `len(nums) - 1`, adding `nums[right]` to `current_sum`.
3. While `current_sum >= target`:
   - Update `min_len = min(min_len, right - left + 1)`.
   - Shrink the window from the left: subtract `nums[left]` and advance `left += 1`.
4. Return `min_len` if found, else `0`.

### Python Implementation

```python
def min_sub_array_len(target: int, nums: list[int]) -> int:
    """
    Finds the minimum length of a contiguous subarray with sum >= target.
    Precondition: All elements in nums are non-negative.
    Time Complexity: O(N) - both left and right advance at most N times.
    Space Complexity: O(1)
    """
    n = len(nums)
    left = 0
    current_sum = 0
    min_len = float('inf')

    for right in range(n):
        # Expand window by adding current right element
        current_sum += nums[right]

        # Contract window from the left as long as the condition holds
        while current_sum >= target:
            current_window_size = right - left + 1
            min_len = min(min_len, current_window_size)
            
            # Shrink from the left
            current_sum -= nums[left]
            left += 1

    return min_len if min_len != float('inf') else 0


# Test cases
assert min_sub_array_len(7, [2, 3, 1, 2, 4, 3]) == 2  # Subarray [4, 3] has sum 7 and len 2
assert min_sub_array_len(4, [1, 4, 4]) == 1            # Subarray [4] has len 1
assert min_sub_array_len(11, [1, 1, 1, 1, 1]) == 0     # Cannot reach 11
assert min_sub_array_len(15, [1, 2, 3, 4, 5]) == 5     # Entire array sum is 15
print("Dynamic window (min-window-style) passed all tests!")
```

### Amortized Analysis of Dynamic Window
Even though there is a `while` loop inside the `for` loop, the algorithm is strictly **$O(N)$**:
- The `right` pointer increments $N$ times.
- The `left` pointer increments at most $N$ times over the entire execution.
- Therefore, the inner loop executes at most $N$ times across all iterations combined, giving an optimal $O(2N) = O(N)$ time complexity.

---

## Common Mistakes

- **Recalculating with `sum(arr[left:right])`:** Slicing and calling `sum()` inside your loop creates a hidden $O(k)$ step on every iteration, destroying the optimization and resulting in $O(N \times k)$ or $O(N^2)$ runtime. Always update the running sum with arithmetic (`+ incoming - outgoing`).
- **Forgetting the Non-Negative Requirement for Dynamic Windows:** Attempting to shrink a dynamic window on arrays with negative numbers fails because subtracting a negative number increases the sum. Verify whether negative numbers exist; if they do, use prefix sums or dynamic programming.
- **Off-by-One in Window Size:** The number of elements between indices `left` and `right` inclusive is `right - left + 1`, not `right - left`.
- **Assuming Every Contiguous Subarray Problem is Sliding Window:** Remember that Prefix Sums (Week 3) and Kadane's Algorithm are alternate patterns that also operate on contiguous subarrays. Choose the pattern that fits the constraints.

---

## Key Takeaway

The **Sliding Window Pattern** optimizes contiguous slice processing from $O(N \times k)$ to **$O(N)$ linear time** by maintaining running state through incremental additions and subtractions. 
- Use **Fixed Windows** when the slice size $k$ is given.
- Use **Dynamic Windows** when searching for optimal lengths under constraints, ensuring that values are **non-negative** so that expansion and contraction behave monotonically.

---

## References

- [GeeksforGeeks: Window Sliding Technique](https://www.geeksforgeeks.org/window-sliding-technique/)
- [LeetCode 209: Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)
- [LeetCode 643: Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/)
