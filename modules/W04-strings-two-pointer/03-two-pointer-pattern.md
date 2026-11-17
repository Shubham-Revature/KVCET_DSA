# The Two-Pointer Pattern

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define the **Two-Pointer technique** as an algorithmic pattern that optimizes nested $O(N^2)$ brute-force searches down to linear $O(N)$ time.
- Implement the **Opposing Pointers** strategy where pointers converge inward from opposite ends of a collection.
- Understand that in opposing-pointer algorithms (like Two-Sum), **pointers do not always move simultaneously**; one pointer advances conditionally based on comparisons.
- Implement the **Two-Sum on a Sorted Array** algorithm in $O(N)$ time and $O(1)$ space.
- Implement the **Same-Direction (Slow & Fast)** strategy using the concrete **Move Zeroes** algorithm.
- Identify how same-direction pointers are used to filter arrays in-place and to detect **cycles** in linked data structures.

---

## Overview

When solving problems involving sequential collections (arrays, strings), beginners frequently rely on nested loops to compare pairs of elements, resulting in quadratic $O(N^2)$ execution times.

The **Two-Pointer Pattern** is an algorithmic technique designed to eliminate nested loops by coordinating two integer index variables across the data structure simultaneously. Depending on the problem, these pointers either converge toward each other from opposite ends or travel in the same direction at varying speeds.

In this lesson, we study the two primary two-pointer architectures—Opposing Pointers and Same-Direction Pointers—through concrete, fully implemented examples.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Two-Pointer Pattern** | An algorithmic technique using two index variables to traverse a sequence simultaneously in $O(N)$ time and $O(1)$ space. |
| **Opposing Pointers** | Pointers that start at opposite ends (`left = 0`, `right = n - 1`) and converge inward toward the center. |
| **Same-Direction Pointers** | Pointers that start at the beginning; a `fast` pointer scans ahead while a `slow` pointer tracks the write position. |
| **Two-Sum (Sorted)** | Finding two numbers in a sorted list that add up to a target sum using directional pointer decisions in $O(N)$ time. |
| **Cycle Detection** | Using slow and fast pointers to detect cycles in sequences or linked nodes without extra memory. |

---

## 1. What is a "Pointer" in Python?

In low-level systems programming languages like C, a pointer holds the physical hardware address of memory. 

In Python, however, **a pointer is simply an integer variable representing an array index**. 

Instead of letting a standard `for` loop dictate a single index (`i`), we explicitly declare two index variables (e.g. `left` and `right`) and control their movement based on problem-specific logic. Because both pointers together cross the array at most once, this strategy executes in **$O(N)$ Time** while requiring only **$O(1)$ Auxiliary Space**.

---

## 2. Strategy A: Opposing Pointers (Inward Convergence)

In this configuration, one pointer begins at the start (`left = 0`) and the other begins at the end (`right = len(arr) - 1`). They move toward each other until they meet.

### Do Both Pointers Always Move Simultaneously?
In simple symmetry checks (such as palindrome verification or in-place array reversal), both pointers advance inward on every step (`left += 1; right -= 1`).

However, in many core algorithmic problems, **only one pointer moves at a time** depending on the comparison outcome!

### Canonical Example: Two-Sum on a Sorted Array
> **Problem:** Given a 1-indexed array of integers `numbers` that is **already sorted in non-decreasing order**, find two numbers such that they add up to a specific `target` number. Return their indices.

If we check all pairs using a nested loop, it takes $O(N^2)$ time. But because the array is sorted, we can use opposing pointers:
* If `nums[left] + nums[right] == target`: We found the solution!
* If `nums[left] + nums[right] < target`: The sum is too small. To make it larger, we **increment `left`**.
* If `nums[left] + nums[right] > target`: The sum is too large. To make it smaller, we **decrement `right`**.

```python
def two_sum_sorted(numbers, target):
    left = 0
    right = len(numbers) - 1
    
    while left < right:
        current_sum = numbers[left] + numbers[right]
        
        if current_sum == target:
            # Return 1-based indices as commonly requested in interviews
            return [left + 1, right + 1]
        elif current_sum < target:
            left += 1    # Move only left pointer to increase sum
        else:
            right -= 1   # Move only right pointer to decrease sum
            
    return []

# Test
nums = [2, 7, 11, 15]
assert two_sum_sorted(nums, 9) == [1, 2]       # 2 + 7 = 9
assert two_sum_sorted([2, 3, 4], 6) == [1, 3]  # 2 + 4 = 6
assert two_sum_sorted([-1, 0], -1) == [1, 2]
print("Two-Sum on sorted array verified!")
```
```text
Two-Sum on sorted array verified!
```
* **Time Complexity:** $O(N)$ (Each step eliminates either the left or right candidate).
* **Auxiliary Space:** $O(1)$ (Only two integer variables allocated).

---

## 3. Strategy B: Same Direction (Slow and Fast Pointers)

In this configuration, both pointers start at the front of the array and move forward. 
* The **`fast` pointer** scouts ahead, inspecting every element in the array.
* The **`slow` pointer** trails behind, marking the boundary of the successfully processed data.

### Canonical Example: Move Zeroes to End
> **Problem:** Given an integer array `nums`, move all `0`s to the end of it while maintaining the relative order of the non-zero elements **in-place**.

```python
def move_zeroes(nums):
    slow = 0  # Position where the next non-zero element belongs
    
    # Fast pointer scans every element
    for fast in range(len(nums)):
        if nums[fast] != 0:
            # Swap non-zero element with slow pointer position
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1
            
    return nums

# Test
arr = [0, 1, 0, 3, 12]
move_zeroes(arr)
assert arr == [1, 3, 12, 0, 0]

all_zeroes = [0, 0, 0]
move_zeroes(all_zeroes)
assert all_zeroes == [0, 0, 0]

print("Move zeroes verified in-place!")
```
```text
Move zeroes verified in-place!
```
* **Time Complexity:** $O(N)$ (Single pass by `fast` pointer).
* **Auxiliary Space:** $O(1)$ (In-place swaps).

*(Note: In Week 5, we will see another application of same-direction pointers—Floyd's Tortoise and Hare algorithm—used to **detect cycles** in linked lists without extra memory).*

---

## Try it Yourself

**Scenario:** Implement a palindrome checker using opposing pointers that returns `True` if a string reads the same forwards and backwards, and `False` otherwise.

```python
def is_palindrome(text):
    left = 0
    right = len(text) - 1
    
    while left < right:
        if text[left] != text[right]:
            return False
        left += 1
        right -= 1
        
    return True

# Tests
assert is_palindrome("racecar") == True
assert is_palindrome("deified") == True
assert is_palindrome("python") == False
assert is_palindrome("") == True

print("Opposing pointer palindrome checker verified!")
```
```text
Opposing pointer palindrome checker verified!
```

---

## Common Mistakes

- **Incorrect Loop Condition (`<=` vs. `<`):** When reversing an array or checking palindromes, writing `while left <= right` causes the middle element of an odd-length array to unnecessarily swap with itself (`arr[mid], arr[mid] = arr[mid], arr[mid]`) before the loop terminates. Using `while left < right` cleanly avoids this redundant self-swap.
- **Forgetting Zero-Based Indexing:** Initializing the right pointer as `right = len(arr)` will cause an immediate `IndexError`. Always use `len(arr) - 1`.
- **Assuming Both Pointers Must Move Simultaneously:** In search algorithms like Two-Sum, only one pointer should advance per iteration based on whether the current evaluation is too small or too large.

---

## Key Takeaway

The Two-Pointer pattern eliminates nested $O(N^2)$ loops by coordinating two integer indices over an array or string. Opposing pointers converge inward and are ideal for sorted pair searches (Two-Sum) and symmetry validation (palindromes). Same-direction pointers (slow and fast) excel at in-place filtering (moving zeroes, removing duplicates) and will later be used to detect cycles in linked data structures—all operating in linear $O(N)$ time and constant $O(1)$ auxiliary space.

---

## References

- [LeetCode 167: Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
- [LeetCode 283: Move Zeroes](https://leetcode.com/problems/move-zeroes/)
- [GeeksforGeeks: Two Pointers Technique](https://www.geeksforgeeks.org/two-pointers-technique/)
