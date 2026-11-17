# Two-Pointer Lab Practice Set

---

## Learning Objectives

By the end of this topic, you will be able to:

- Solve complex array and string interview challenges using the **Two-Pointer technique**.
- Apply the **Opposing Pointers** strategy to symmetry checks, sorted pair sums, and greedy boundary optimization.
- Apply the **Same-Direction (Slow & Fast)** pointer strategy to in-place array filtering, partitioning, and element deletion.
- Verify two-pointer solutions against comprehensive test suites containing edge cases, mixed casings, and empty data.
- Prove that two-pointer algorithms achieve optimal **$O(N)$ Time** and **$O(1)$ Auxiliary Space** performance.

---

## Overview

The Two-Pointer pattern is one of the most frequently tested algorithmic concepts in technical coding assessments. While the underlying idea—tracking two indices simultaneously—is straightforward, real interview challenges introduce intricate twists: skipping non-alphanumeric characters, managing boundary condition invariants, and making greedy pointer decisions.

This lesson serves as a hands-on lab practice set containing **7 classic, fully coded two-pointer problems** with detailed step-by-step logic, Python implementations, complexity breakdowns, and automated test assertions.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Two-Pointer Technique** | An algorithmic strategy that replaces nested loops with two coordinated indices. |
| **Greedy Pointer Movement** | Making an irrevocable pointer adjustment (e.g. moving the shorter vertical wall in Container With Most Water) based purely on local optimal information. |
| **In-Place Write-Index** | Using a slow pointer to record the position of valid elements while a fast pointer scans ahead. |
| **Punctuation Skipping** | Advancing pointers conditionally past non-alphanumeric characters without allocating a new string. |

---

## Problem 1: Valid Palindrome (Ignoring Punctuation & Case)

> **Problem:** Given a string `s`, return `True` if it is a palindrome, considering only alphanumeric characters and ignoring cases. Must run in **$O(1)$ Auxiliary Space** (no duplicate string filtering).

### Logic:
Place `left` at the start and `right` at the end. Use `.isalnum()` to skip spaces and punctuation on either side until both pointers point to alphanumeric characters. Compare lowercase characters.

```python
def is_valid_palindrome(s: str) -> bool:
    left = 0
    right = len(s) - 1
    
    while left < right:
        # Advance left if not alphanumeric
        while left < right and not s[left].isalnum():
            left += 1
        # Decrement right if not alphanumeric
        while left < right and not s[right].isalnum():
            right -= 1
            
        if s[left].lower() != s[right].lower():
            return False
            
        left += 1
        right -= 1
        
    return True

# Tests
assert is_valid_palindrome("A man, a plan, a canal: Panama") == True
assert is_valid_palindrome("race a car") == False
assert is_valid_palindrome(".,") == True
print("Problem 1: Valid Palindrome passed!")
```
* **Time Complexity:** $O(N)$
* **Auxiliary Space:** $O(1)$ (Direct in-place index traversal without creating new strings).

---

## Problem 2: Squares of a Sorted Array

> **Problem:** Given an integer array `nums` sorted in non-decreasing order, return an array of the **squares of each number**, also sorted in non-decreasing order. Must run in **$O(N)$ Time**.

### Logic:
Because the array can have negative numbers (e.g. `[-4, -1, 0, 3, 10]`), the largest squares are located at the extreme ends (either very negative numbers or very positive numbers). 
Use opposing pointers (`left = 0`, `right = n - 1`) and fill a result array of size $N$ from **back to front** ($pos = N - 1$).

```python
def sorted_squares(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [0] * n
    left = 0
    right = n - 1
    pos = n - 1  # Fill from largest to smallest
    
    while left <= right:
        left_sq = nums[left] * nums[left]
        right_sq = nums[right] * nums[right]
        
        if left_sq > right_sq:
            result[pos] = left_sq
            left += 1
        else:
            result[pos] = right_sq
            right -= 1
        pos -= 1
        
    return result

# Tests
assert sorted_squares([-4, -1, 0, 3, 10]) == [0, 1, 9, 16, 100]
assert sorted_squares([-7, -3, 2, 3, 11]) == [4, 9, 9, 49, 121]
print("Problem 2: Sorted Squares passed!")
```
* **Time Complexity:** $O(N)$ (Avoids $O(N \log N)$ sorting).
* **Auxiliary Space:** $O(N)$ (For the output array).

---

## Problem 3: Reverse Only Vowels of a String

> **Problem:** Given a string `s`, reverse only all the vowels in the string and return it. Vowels are `'a', 'e', 'i', 'o', 'u'` in both lower and upper case.

### Logic:
Convert string to a list of characters (since strings are immutable). Set `left` and `right` pointers. Skip consonants until both pointers land on vowels, swap them, and move both pointers inward.

```python
def reverse_vowels(s: str) -> str:
    vowels = set("aeiouAEIOU")
    chars = list(s)
    left = 0
    right = len(chars) - 1
    
    while left < right:
        while left < right and chars[left] not in vowels:
            left += 1
        while left < right and chars[right] not in vowels:
            right -= 1
            
        if left < right:
            chars[left], chars[right] = chars[right], chars[left]
            left += 1
            right -= 1
            
    return "".join(chars)

# Tests
assert reverse_vowels("hello") == "holle"
assert reverse_vowels("leetcode") == "leotcede"
assert reverse_vowels("xyz") == "xyz"
print("Problem 3: Reverse Vowels passed!")
```
* **Time Complexity:** $O(N)$
* **Auxiliary Space:** $O(N)$ (List conversion for mutable swapping).

---

## Problem 4: Container With Most Water

> **Problem:** You are given an integer array `height` of length $N$. There are $N$ vertical lines drawn. Find two lines that together with the x-axis form a container, such that the container contains the most water. Return the maximum area.

### Logic:
The area between two lines at `left` and `right` is:
$$\text{Area} = \min(\text{height}[left], \text{height}[right]) \times (right - left)$$
Start with maximum width (`left = 0`, `right = n - 1`). To find a larger area with smaller width, we must find taller vertical bars. Therefore, greedily move the pointer pointing to the **shorter line** inward!

```python
def max_area(height: list[int]) -> int:
    left = 0
    right = len(height) - 1
    max_water = 0
    
    while left < right:
        width = right - left
        h = min(height[left], height[right])
        current_water = width * h
        max_water = max(max_water, current_water)
        
        # Move the pointer of the shorter wall
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
            
    return max_water

# Tests
assert max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49
assert max_area([1, 1]) == 1
assert max_area([4, 3, 2, 1, 4]) == 16
print("Problem 4: Container With Most Water passed!")
```
* **Time Complexity:** $O(N)$ (Eliminates $O(N^2)$ brute-force pair comparisons).
* **Auxiliary Space:** $O(1)$.

---

## Problem 5: Two Sum II - Input Array Is Sorted

> **Problem:** Given a 1-indexed array of integers `numbers` sorted in non-decreasing order, find two numbers that sum to `target`.

```python
def two_sum_sorted(numbers: list[int], target: int) -> list[int]:
    left = 0
    right = len(numbers) - 1
    
    while left < right:
        total = numbers[left] + numbers[right]
        if total == target:
            return [left + 1, right + 1]
        elif total < target:
            left += 1
        else:
            right -= 1
            
    return []

# Tests
assert two_sum_sorted([2, 7, 11, 15], 9) == [1, 2]
assert two_sum_sorted([2, 3, 4], 6) == [1, 3]
assert two_sum_sorted([-1, 0], -1) == [1, 2]
print("Problem 5: Two Sum II passed!")
```
* **Time Complexity:** $O(N)$
* **Auxiliary Space:** $O(1)$.

---

## Problem 6: Move Zeroes to End In-Place

> **Problem:** Move all zeroes in an array to the end while maintaining the relative order of non-zero elements, strictly in-place.

```python
def move_zeroes(nums: list[int]) -> None:
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1

# Tests
sample = [0, 1, 0, 3, 12]
move_zeroes(sample)
assert sample == [1, 3, 12, 0, 0]

zeros_only = [0, 0, 0]
move_zeroes(zeros_only)
assert zeros_only == [0, 0, 0]
print("Problem 6: Move Zeroes passed!")
```
* **Time Complexity:** $O(N)$
* **Auxiliary Space:** $O(1)$.

---

## Problem 7: Remove Element In-Place

> **Problem:** Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in `nums` in-place. Return the number of elements not equal to `val`.

```python
def remove_element(nums: list[int], val: int) -> int:
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] != val:
            nums[slow] = nums[fast]
            slow += 1
    return slow

# Tests
nums1 = [3, 2, 2, 3]
k1 = remove_element(nums1, 3)
assert k1 == 2
assert nums1[:k1] == [2, 2]

nums2 = [0, 1, 2, 2, 3, 0, 4, 2]
k2 = remove_element(nums2, 2)
assert k2 == 5
assert nums2[:k2] == [0, 1, 3, 0, 4]
print("Problem 7: Remove Element passed!")
```
* **Time Complexity:** $O(N)$
* **Auxiliary Space:** $O(1)$.

---

## Common Mistakes Across the Practice Set

- **Moving Both Pointers Blindly in Container With Most Water:** Always move the pointer corresponding to the shorter wall; moving the taller wall can never increase the area.
- **Filling Squares from Front to Back:** Negative numbers squared can be larger than positive numbers. Opposing pointers must fill the result array from back ($N-1$) to front ($0$).
- **Allocating Filtered Strings in Palindrome Verification:** Interviewers expect $O(1)$ space; skip punctuation on the fly using `while not s[left].isalnum(): left += 1` rather than filtering into a new string.

---

## Key Takeaway

The Two-Pointer pattern handles a wide range of array and string challenges. Opposing pointers converge to solve symmetry, sorted pair targets, and optimal boundary selections. Same-direction pointers partition and filter sequences in-place. Across all variations, two-pointer techniques replace nested quadratic loops with linear $O(N)$ scans, conserving memory and ensuring scalable performance.

---

## References

- [LeetCode 125: Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
- [LeetCode 977: Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/)
- [LeetCode 11: Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
