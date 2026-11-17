# Practice: Searching Algorithms

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Apply binary search logic to solve complex search variants for course assessments (Assessment A3) and technical interviews.
- Locate the **First and Last Occurrence** of an element and compute its frequency in $O(\log N)$ time.
- Implement **Search Insert Position** to determine sorted insertion points.
- Apply binary search to local properties by finding a **Peak Element** in $O(\log N)$ time.
- Analyze rotated sorted sequences to **Find the Minimum** and **Search a Target** in $O(\log N)$ time.

---

## Overview

This lab practice module provides tested Python implementations for the foundational searching problems required in the Week 8 curriculum and Assessment A3.

These exercises progress from boundary-finding variants (first/last occurrence and insertion indices) to structural searches over non-monotonic or shifted arrays (peak finding and rotated array searches).

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Boundary Pointers** | The indices `left` and `right` defining the active search space. |
| **Search Invariant** | A mathematical condition guaranteed to remain true on every iteration of binary search. |
| **Peak Element** | An element that is strictly greater than its immediate left and right neighbors. |
| **Inflection Point (Pivot)** | The boundary where a rotated array drops from the maximum value back to the minimum value. |

---

## Problem 1: Find First and Last Position of Element in Sorted Array

### Problem Statement
Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value. If `target` is not found, return `[-1, -1]`. You must write an algorithm with $O(\log N)$ runtime complexity.

**Examples:**
- `nums = [5, 7, 7, 8, 8, 10]`, `target = 8` $\to$ `[3, 4]`
- `nums = [5, 7, 7, 8, 8, 10]`, `target = 6` $\to$ `[-1, -1]`
- `nums = []`, `target = 0` $\to$ `[-1, -1]`

### Algorithmic Strategy
Execute two independent binary searches:
1. `find_bound(is_first=True)`: When `nums[mid] == target`, record `mid` and search left (`right = mid - 1`).
2. `find_bound(is_first=False)`: When `nums[mid] == target`, record `mid` and search right (`left = mid + 1`).

### Python Implementation

```python
def search_range(nums: list[int], target: int) -> list[int]:
    """
    Finds starting and ending positions of target in sorted nums.
    Time Complexity: O(log N)
    Space Complexity: O(1)
    """
    def find_bound(is_first: bool) -> int:
        left, right = 0, len(nums) - 1
        bound = -1

        while left <= right:
            mid = left + (right - left) // 2

            if nums[mid] == target:
                bound = mid
                if is_first:
                    right = mid - 1  # Look for earlier occurrence on left
                else:
                    left = mid + 1   # Look for later occurrence on right
            elif nums[mid] < target:
                left = mid + 1
            else:
                right = mid - 1

        return bound

    first_pos = find_bound(True)
    if first_pos == -1:
        return [-1, -1]
    last_pos = find_bound(False)

    return [first_pos, last_pos]


# Verification
assert search_range([5, 7, 7, 8, 8, 10], 8) == [3, 4]
assert search_range([5, 7, 7, 8, 8, 10], 6) == [-1, -1]
assert search_range([], 0) == [-1, -1]
assert search_range([1], 1) == [0, 0]
print("Problem 1 (search_range) passed all assertions!")
```

---

## Problem 2: Count Occurrences in a Sorted Array

### Problem Statement
Given a sorted array of integers `nums` and a target value `target`, count the number of times `target` appears in the array in $O(\log N)$ time.

### Algorithmic Strategy
Using the first and last position logic from Problem 1:
- If `first_pos == -1`, the target does not appear; count is `0`.
- Otherwise: $\text{count} = \text{last\_pos} - \text{first\_pos} + 1$.

```python
def count_occurrences(nums: list[int], target: int) -> int:
    """
    Counts total occurrences of target in sorted nums in O(log N) time.
    """
    first_idx, last_idx = search_range(nums, target)
    if first_idx == -1:
        return 0
    return last_idx - first_idx + 1


# Verification
assert count_occurrences([1, 2, 2, 2, 3, 4, 5], 2) == 3
assert count_occurrences([1, 1, 1, 1, 1], 1) == 5
assert count_occurrences([1, 2, 3, 4, 5], 9) == 0
print("Problem 2 (count_occurrences) passed all assertions!")
```

---

## Problem 3: Search Insert Position

### Problem Statement
Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

**Examples:**
- `nums = [1, 3, 5, 6]`, `target = 5` $\to$ `2`
- `nums = [1, 3, 5, 6]`, `target = 2` $\to$ `1`
- `nums = [1, 3, 5, 6]`, `target = 7` $\to$ `4`

```python
def search_insert(nums: list[int], target: int) -> int:
    """
    Returns index of target or insertion index in O(log N) time.
    """
    left = 0
    right = len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return left  # Invariant: left holds insertion index when loop terminates


# Verification
assert search_insert([1, 3, 5, 6], 5) == 2
assert search_insert([1, 3, 5, 6], 2) == 1
assert search_insert([1, 3, 5, 6], 7) == 4
assert search_insert([1, 3, 5, 6], 0) == 0
print("Problem 3 (search_insert) passed all assertions!")
```

---

## Problem 4: Find Peak Element

### Problem Statement
A peak element is an element that is strictly greater than its neighbors. Given an integer array `nums` where `nums[i] != nums[i + 1]`, find a peak element and return its index. You must write an algorithm that runs in $O(\log N)$ time.

**Example:**
- `nums = [1, 2, 3, 1]` $\to$ Output: `2` (`nums[2] = 3` is greater than 2 and 1).

### Algorithmic Strategy
Even though the array is not fully sorted, binary search works because of the slope:
- Compare `nums[mid]` with its neighbor `nums[mid + 1]`.
- If `nums[mid] < nums[mid + 1]`, we are on an upward slope. A peak is guaranteed to exist to the right; set `left = mid + 1`.
- If `nums[mid] > nums[mid + 1]`, we are on a downward slope. A peak exists at `mid` or to its left; set `right = mid`.

```python
def find_peak_element(nums: list[int]) -> int:
    """
    Finds a peak element in O(log N) time using slope analysis.
    """
    left = 0
    right = len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] < nums[mid + 1]:
            # Upward slope: peak must be to the right
            left = mid + 1
        else:
            # Downward slope: peak is at mid or to the left
            right = mid

    return left


# Verification
peak_idx1 = find_peak_element([1, 2, 3, 1])
assert peak_idx1 == 2

peak_idx2 = find_peak_element([1, 2, 1, 3, 5, 6, 4])
assert peak_idx2 in [1, 5]  # Index 1 (value 2) or Index 5 (value 6) are both valid peaks
print("Problem 4 (find_peak_element) passed all assertions!")
```

---

## Problem 5: Find Minimum in Rotated Sorted Array

### Problem Statement
Suppose an array of unique elements sorted in ascending order is rotated between 1 and $n$ times. Find the minimum element in $O(\log N)$ time.

**Example:**
- `nums = [3, 4, 5, 1, 2]` $\to$ Output: `1`

### Algorithmic Strategy
Compare `nums[mid]` with `nums[right]`:
- If `nums[mid] > nums[right]`: the pivot (minimum element) must be in the right half; set `left = mid + 1`.
- If `nums[mid] <= nums[right]`: the minimum element is at `mid` or to the left; set `right = mid`.

```python
def find_min_in_rotated(nums: list[int]) -> int:
    """
    Finds the minimum element in a rotated sorted array in O(log N) time.
    """
    left = 0
    right = len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            right = mid

    return nums[left]


# Verification
assert find_min_in_rotated([3, 4, 5, 1, 2]) == 1
assert find_min_in_rotated([4, 5, 6, 7, 0, 1, 2]) == 0
assert find_min_in_rotated([11, 13, 15, 17]) == 11
print("Problem 5 (find_min_in_rotated) passed all assertions!")
```

---

## Problem 6: Search in Rotated Sorted Array

### Problem Statement
Given an array `nums` sorted in ascending order and then rotated, and an integer `target`, return the index of `target` if it is in `nums`, or `-1` if it is not. Runs in $O(\log N)$ time.

```python
def search_rotated(nums: list[int], target: int) -> int:
    """
    Searches for target in a rotated sorted array in O(log N) time.
    """
    left = 0
    right = len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        # Check if left half is normally sorted
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # Otherwise, right half is normally sorted
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1


# Verification
assert search_rotated([4, 5, 6, 7, 0, 1, 2], 0) == 4
assert search_rotated([4, 5, 6, 7, 0, 1, 2], 3) == -1
assert search_rotated([1], 0) == -1
print("Problem 6 (search_rotated) passed all assertions!")
```

---

## Assessment A3 Checklist

Before concluding your Week 8 lab preparation, ensure you can:

- [ ] Explain why binary search requires sorted input and runs in $O(\log N)$ time.
- [ ] Implement iterative and recursive binary search cleanly from memory.
- [ ] Implement `search_range` to find first/last occurrences without linear scans.
- [ ] Calculate Search Insert Position and apply boundary checks for Floor and Ceiling.
- [ ] Implement slope-based binary search for `find_peak_element`.
- [ ] Search and find minimum elements in rotated sorted arrays.
- [ ] Formulate $O(N \log R)$ feasibility functions for "Binary Search on the Answer".

---

## References

- [LeetCode 34: Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)
- [LeetCode 35: Search Insert Position](https://leetcode.com/problems/search-insert-position/)
- [LeetCode 162: Find Peak Element](https://leetcode.com/problems/find-peak-element/)
- [LeetCode 153: Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
- [LeetCode 33: Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
