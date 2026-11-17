# Binary Search Variants

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain why standard binary search does not guarantee which duplicate index is returned in arrays with repeated elements.
- Implement binary search variants to find the **First Occurrence** and **Last Occurrence** of an element in $O(\log N)$ time.
- Compute the frequency of an element in a sorted array in $O(\log N)$ time without linear scanning.
- Implement **Search Insert Position**, **Floor**, and **Ceiling** with defensive boundary checks.
- Adapt binary search to non-strictly monotonic data by implementing **Search in a Rotated Sorted Array** in $O(\log N)$ time.

---

## Overview

Standard Binary Search answers whether an element exists at some index. When duplicate elements are present, it returns whichever match it happens to encounter first at `mid`, without guaranteeing whether it is the first or last occurrence.

In practice, search queries often demand specific boundary guarantees: finding the earliest timestamp, locating the rightmost score, determining where a new item should be inserted, or finding the closest values (floor and ceiling). Furthermore, arrays that have been shifted (such as rotated sorted arrays) can also be searched in $O(\log N)$ by exploiting the fact that at least one half is always sorted.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **First Occurrence** | The smallest index containing the target value in a sorted array with duplicates. |
| **Last Occurrence** | The largest index containing the target value in a sorted array with duplicates. |
| **Search Insert Position** | The index where a missing target should be inserted to maintain sorted order (`left` pointer upon loop exit). |
| **Floor** | The largest element in the array that is less than or equal to the target ($\le \text{target}$). |
| **Ceiling** | The smallest element in the array that is greater than or equal to the target ($\ge \text{target}$). |
| **Rotated Sorted Array** | A sorted array shifted cyclically around a pivot point (e.g. `[4, 5, 6, 7, 0, 1, 2]`). |

---

## 1. The Duplicate Dilemma

Consider this sorted array containing multiple copies of `20`:

```text
Indices:  [  0,   1,   2,   3,   4,   5,   6  ]
Values:   [ 10,  20,  20,  20,  20,  30,  40  ]
                           ▲
                      Initial mid (Index 3)
```

If we run standard binary search for `20`, the initial midpoint is index `3`. The algorithm returns index 3 immediately. Notice that index 3 is neither the first occurrence (index 1) nor the last occurrence (index 4).

### The Linear Scan Trap
A common mistake is to find one match with binary search and then scan left and right with a `while` loop. If an array of $1,000,000$ items contains $900,000$ copies of the target, that linear scan takes $O(N)$ time, destroying the logarithmic advantage. We must locate boundary indices using pure $O(\log N)$ binary search.

---

## 2. First and Last Occurrences

### First Occurrence
When `arr[mid] == target`, record `mid` as a candidate, but continue searching the left half by setting `right = mid - 1`:

```python
def find_first_occurrence(arr: list[int], target: int) -> int:
    """Finds the lowest index containing target in O(log N) time."""
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            result = mid
            right = mid - 1    # Continue searching left
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result
```

### Last Occurrence
When `arr[mid] == target`, record `mid` as a candidate, but continue searching the right half by setting `left = mid + 1`:

```python
def find_last_occurrence(arr: list[int], target: int) -> int:
    """Finds the highest index containing target in O(log N) time."""
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            result = mid
            left = mid + 1     # Continue searching right
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result
```

### Counting Total Occurrences in $O(\log N)$
With first and last occurrences available:
$$\text{Total Count} = \text{last} - \text{first} + 1 \quad (\text{if found})$$

---

## 3. Search Insert Position, Floor, and Ceiling

When a target is absent, the binary search pointers cross (`left > right`). At termination:
- **`left`** indicates the exact **Search Insert Position** where the target belongs.
- **`arr[right]`** represents the **Floor** (largest element $\le$ target), provided `right >= 0`.
- **`arr[left]`** represents the **Ceiling** (smallest element $\ge$ target), provided `left < len(arr)`.

### Bounds Checking for Floor and Ceiling
In Python, if `target` is smaller than all elements, `right` ends at `-1`. Accessing `arr[-1]` wraps to the last element of the list, returning an incorrect answer! We must verify boundaries:

```python
def search_insert_position(arr: list[int], target: int) -> int:
    """Returns the index where target would be inserted in sorted order."""
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return left


def find_floor_and_ceiling(arr: list[int], target: int) -> tuple[int | None, int | None]:
    """
    Returns (floor, ceiling) for target in sorted arr.
    Floor: largest element <= target (or None).
    Ceiling: smallest element >= target (or None).
    Time Complexity: O(log N)
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            return arr[mid], arr[mid]
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    # Apply boundary checks to prevent Python negative index wrapping
    floor_val = arr[right] if right >= 0 else None
    ceil_val = arr[left] if left < len(arr) else None

    return floor_val, ceil_val
```

---

## 4. Search in a Rotated Sorted Array

A rotated sorted array is an array originally sorted in ascending order that has been rotated around some pivot:
$$\text{Original: } [0, 1, 2, 4, 5, 6, 7] \quad \longrightarrow \quad \text{Rotated: } [4, 5, 6, 7, 0, 1, 2]$$

Although the entire array is not sorted, any division at index `mid` splits the array into two halves where **at least one half is guaranteed to be normally sorted**.

### The Decision Strategy ($O(\log N)$)
1. Compute `mid`. If `arr[mid] == target`, return `mid`.
2. Check which half is normally sorted:
   - **Case A: Left half is sorted (`arr[left] <= arr[mid]`):**
     - If `arr[left] <= target < arr[mid]`, target lies in the left half: search left (`right = mid - 1`).
     - Otherwise, search right (`left = mid + 1`).
   - **Case B: Right half is sorted (`arr[mid] <= arr[right]`):**
     - If `arr[mid] < target <= arr[right]`, target lies in the right half: search right (`left = mid + 1`).
     - Otherwise, search left (`right = mid - 1`).

```python
def search_rotated_array(nums: list[int], target: int) -> int:
    """
    Searches for target in a rotated sorted array of unique elements.
    Time Complexity: O(log N)
    Space Complexity: O(1)
    """
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        # Check if left half is sorted
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1  # Target is within sorted left half
            else:
                left = mid + 1   # Target is in right half
        # Otherwise, right half must be sorted
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1   # Target is within sorted right half
            else:
                right = mid - 1  # Target is in left half

    return -1
```

---

## Try it Yourself

**Scenario:** Validate first occurrence, occurrences count, floor/ceiling bounds, and rotated array searching.

```python
# 1. Duplicates
scores = [10, 20, 20, 20, 20, 30, 40]
first = find_first_occurrence(scores, 20)
last = find_last_occurrence(scores, 20)
assert first == 1
assert last == 4
assert (last - first + 1) == 4

# 2. Insert, Floor, and Ceiling
vals = [10, 20, 30, 40, 50]
assert search_insert_position(vals, 25) == 2
assert find_floor_and_ceiling(vals, 25) == (20, 30)

# Edge case: Target smaller than all elements
assert find_floor_and_ceiling(vals, 5) == (None, 10)

# Edge case: Target larger than all elements
assert find_floor_and_ceiling(vals, 60) == (50, None)

# 3. Rotated Sorted Array
rotated = [4, 5, 6, 7, 0, 1, 2]
assert search_rotated_array(rotated, 0) == 4
assert search_rotated_array(rotated, 6) == 2
assert search_rotated_array(rotated, 3) == -1
print("All binary search variant assertions passed successfully!")
```
```text
All binary search variant assertions passed successfully!
```

---

## Common Mistakes

- **Forgetting Bounds Check on `arr[right]` for Floor:** If target is smaller than every item, `right = -1`. In Python, `arr[-1]` returns the last element instead of an underflow error. Always check `if right >= 0:`.
- **Using `<` instead of `<=` in Rotated Subarray Check:** When `left == mid` (e.g. 2 elements remaining), `nums[left] <= nums[mid]` must use `<=` to correctly classify the single-element left half as sorted.
- **Scanning Duplicates Linearly:** Never mix binary search with linear scanning for repeated elements; always use separate first-occurrence and last-occurrence binary search passes.

---

## Key Takeaway

Binary search variants adapt the core $O(\log N)$ halving strategy to complex queries:
- **First/Last Occurrence:** Continue searching beyond matches to locate extreme bounds.
- **Insert / Floor / Ceiling:** Use pointer termination positions with defensive bounds checks.
- **Rotated Sorted Arrays:** Identify which half is sorted to discard half the search space at every step.

---

## References

- [LeetCode 34: Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)
- [LeetCode 35: Search Insert Position](https://leetcode.com/problems/search-insert-position/)
- [LeetCode 33: Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
