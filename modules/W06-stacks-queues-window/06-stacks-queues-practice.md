# Practice: Stacks, Queues, and Sliding Window

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Apply stacks to solve complex bracket validation and string sanitization variants.
- Implement the **Minimum Removals to Make Valid Parentheses** problem by tracking unmatched indices on a stack.
- Solve **Dynamic Sliding Window** problems using frequency maps and two-pointer boundary contraction.
- Solve **Fixed Sliding Window** problems by maintaining running aggregates in $O(1)$ per step.
- Justify time and space complexities for each solution in alignment with assessment standards.

---

## Overview

This lab practice module provides fully coded, tested implementations for key technical interview problems covering stacks, queues, and the sliding window pattern.

We focus on two major areas emphasized in the course lab requirements:
1. **Bracket Variants:** Moving beyond simple True/False validation to reconstruct valid strings by identifying and removing invalid delimiters.
2. **Sliding Window Problems:** Both fixed-window and dynamic-window problems that require maintaining rolling frequency tables and boundary pointers.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Index-Tracking Stack** | A stack that stores the index of an element rather than its value, enabling precise modification or removal later. |
| **Two-Pass String Reconstruction** | An algorithm that first identifies indices to exclude, then constructs the final string in a second linear pass. |
| **Frequency Window** | A sliding window that tracks occurrences of characters using a hash map or array while adjusting window bounds. |
| **Unmatched Delimiter** | An opening or closing bracket that has no corresponding valid partner. |

---

## Problem 1: Minimum Removals to Make Valid Parentheses

### Problem Statement
Given a string `s` containing `'('`, `')'`, and lowercase English letters, remove the minimum number of parentheses so that the resulting string is valid. Return any valid resulting string.

A parentheses string is valid if and only if:
1. It is the empty string, or contains only lowercase letters, or
2. It can be written as `AB` (concatenation of `A` and `B`), where `A` and `B` are valid strings, or
3. It can be written as `(A)`, where `A` is a valid string.

**Examples:**
- Input: `s = "lee(t(c)o)de)"` $\to$ Output: `"lee(t(c)o)de"` (remove the trailing `)`)
- Input: `s = "a)b(c)d"` $\to$ Output: `"ab(c)d"` (remove index 1)
- Input: `s = "))(("` $\to$ Output: `""` (remove all brackets)

### Algorithmic Strategy
A simple boolean check is not enough because we must know *which specific brackets* to remove:
1. Maintain an `unmatched_indices` set and an index `stack = []`.
2. Iterate through string with index `i` and character `ch`:
   - If `ch == '('`: push index `i` onto the stack.
   - If `ch == ')'`:
     - If the stack is not empty, pop the matching `(` index.
     - If the stack is empty, this `)` is invalid; add index `i` to `unmatched_indices`.
   - If `ch` is a letter: ignore it.
3. After the loop, any open bracket indices still remaining on `stack` were never closed; add them to `unmatched_indices`.
4. Build the final string by joining all characters whose indices are not in `unmatched_indices`.

### Python Implementation

```python
def min_remove_to_make_valid(s: str) -> str:
    """
    Removes the minimum number of parentheses to make the string valid.
    Time Complexity: O(N) - two linear passes.
    Space Complexity: O(N) - stack and removal set hold at most N indices.
    """
    stack = []  # Stores indices of unmatched '('
    to_remove = set()  # Stores indices of all brackets to be removed

    # Pass 1: Identify unmatched '(' and ')' indices
    for i, ch in enumerate(s):
        if ch == "(":
            stack.append(i)
        elif ch == ")":
            if stack:
                stack.pop()  # Matched with the most recent open bracket
            else:
                to_remove.add(i)  # Unmatched closing bracket

    # Any open brackets left on stack have no closing partner
    to_remove.update(stack)

    # Pass 2: Reconstruct valid string
    result = [ch for i, ch in enumerate(s) if i not in to_remove]
    return "".join(result)


# Tests
assert min_remove_to_make_valid("lee(t(c)o)de)") == "lee(t(c)o)de"
assert min_remove_to_make_valid("a)b(c)d") == "ab(c)d"
assert min_remove_to_make_valid("))((") == ""
assert min_remove_to_make_valid("(a(b(c)d)") in ["a(b(c)d)", "(ab(c)d)"]
print("Problem 1 (Minimum Removals) passed successfully!")
```

---

## Problem 2: Longest Substring Without Repeating Characters

### Problem Statement
Given a string `s`, find the length of the longest contiguous substring that contains no duplicate characters.

**Examples:**
- Input: `s = "abcabcbb"` $\to$ Output: `3` (substring `"abc"`)
- Input: `s = "bbbbb"` $\to$ Output: `1` (substring `"b"`)
- Input: `s = "pwwkew"` $\to$ Output: `3` (substring `"wke"`)

### Algorithmic Strategy (Dynamic Sliding Window)
1. Use two pointers `left` and `right` defining the current substring window `s[left:right + 1]`.
2. Use a dictionary `last_seen` mapping each character to its most recently observed index.
3. As `right` advances:
   - If `s[right]` is already in `last_seen` and its recorded position is $\ge `left`$, a duplicate exists within the active window.
   - Advance `left = last_seen[s[right]] + 1` to exclude the duplicate.
   - Update `last_seen[s[right]] = right`.
   - Update `max_len = max(max_len, right - left + 1)`.
4. Return `max_len`.

### Python Implementation

```python
def length_of_longest_substring(s: str) -> int:
    """
    Finds the length of the longest substring without duplicate characters.
    Time Complexity: O(N) - each character is visited at most twice.
    Space Complexity: O(min(N, Sigma)) where Sigma is the alphabet size.
    """
    last_seen = {}
    left = 0
    max_len = 0

    for right, ch in enumerate(s):
        # If character is duplicate within the current window, move left past its previous occurrence
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1
            
        last_seen[ch] = right
        max_len = max(max_len, right - left + 1)

    return max_len


# Tests
assert length_of_longest_substring("abcabcbb") == 3
assert length_of_longest_substring("bbbbb") == 1
assert length_of_longest_substring("pwwkew") == 3
assert length_of_longest_substring("") == 0
assert length_of_longest_substring("au") == 2
print("Problem 2 (Longest Substring Without Repeats) passed successfully!")
```

---

## Problem 3: Maximum Number of Vowels in a Substring of Given Length

### Problem Statement
Given a string `s` and an integer `k`, return the maximum number of vowel letters (`'a'`, `'e'`, `'i'`, `'o'`, `'u'`) in any contiguous substring of `s` with length `k`.

**Examples:**
- Input: `s = "abciiidef"`, `k = 3` $\to$ Output: `3` (substring `"iii"`)
- Input: `s = "aeiou"`, `k = 2` $\to$ Output: `2` (any 2-letter substring)
- Input: `s = "rhythms"`, `k = 4` $\to$ Output: `0`

### Algorithmic Strategy (Fixed Sliding Window)
1. Define a set of vowels: `vowels = {'a', 'e', 'i', 'o', 'u'}`.
2. Initialize the first window of size `k`: count the number of vowels in `s[:k]`.
3. Slide the window from index `k` to the end of `s`:
   - If the new character entering on the right (`s[i]`) is a vowel, increment count by 1.
   - If the old character exiting on the left (`s[i - k]`) was a vowel, decrement count by 1.
   - Update `max_vowels = max(max_vowels, current_vowels)`.
   - If `max_vowels == k`, we can terminate early because a window cannot contain more than `k` vowels.
4. Return `max_vowels`.

### Python Implementation

```python
def max_vowels(s: str, k: int) -> int:
    """
    Finds the maximum number of vowels in any substring of length k.
    Time Complexity: O(N)
    Space Complexity: O(1)
    """
    vowels = {"a", "e", "i", "o", "u"}
    
    # 1. Count vowels in initial window of size k
    current_vowels = sum(1 for ch in s[:k] if ch in vowels)
    max_vowels_count = current_vowels

    # 2. Slide the window
    for i in range(k, len(s)):
        if s[i] in vowels:
            current_vowels += 1
        if s[i - k] in vowels:
            current_vowels -= 1
            
        if current_vowels > max_vowels_count:
            max_vowels_count = current_vowels
            
        if max_vowels_count == k:
            return k  # Early termination: cannot exceed window size k

    return max_vowels_count


# Tests
assert max_vowels("abciiidef", 3) == 3
assert max_vowels("aeiou", 2) == 2
assert max_vowels("rhythms", 4) == 0
assert max_vowels("leetcode", 3) == 2
print("Problem 3 (Max Vowels in Window) passed successfully!")
```

---

## Problem 4: Minimum Size Subarray Sum

### Problem Statement
Given an array of positive integers `nums` and a positive integer `target`, return the minimal length of a contiguous subarray whose sum is greater than or equal to `target`. If there is no such subarray, return `0`.

**Examples:**
- Input: `target = 7`, `nums = [2, 3, 1, 2, 4, 3]` $\to$ Output: `2` (subarray `[4, 3]`)
- Input: `target = 4`, `nums = [1, 4, 4]` $\to$ Output: `1`
- Input: `target = 11`, `nums = [1, 1, 1, 1, 1]` $\to$ Output: `0`

### Algorithmic Strategy (Dynamic Sliding Window)
1. Initialize `left = 0`, `current_sum = 0`, and `min_length = infinity`.
2. Expand the window by advancing `right` across the array and accumulating `current_sum += nums[right]`.
3. Whenever `current_sum >= target`, contract the window from the left:
   - Record `min_length = min(min_length, right - left + 1)`.
   - Subtract `nums[left]` from `current_sum`.
   - Advance `left += 1`.
4. Return `min_length` if updated, else `0`.

### Python Implementation

```python
def min_subarray_len(target: int, nums: list[int]) -> int:
    """
    Finds the minimal length of a contiguous subarray whose sum >= target.
    Precondition: nums contains strictly positive integers.
    Time Complexity: O(N)
    Space Complexity: O(1)
    """
    left = 0
    current_sum = 0
    min_length = float("inf")

    for right in range(len(nums)):
        current_sum += nums[right]

        while current_sum >= target:
            min_length = min(min_length, right - left + 1)
            current_sum -= nums[left]
            left += 1

    return min_length if min_length != float("inf") else 0


# Tests
assert min_subarray_len(7, [2, 3, 1, 2, 4, 3]) == 2
assert min_subarray_len(4, [1, 4, 4]) == 1
assert min_subarray_len(11, [1, 1, 1, 1, 1]) == 0
assert min_subarray_len(100, [100]) == 1
print("Problem 4 (Min Size Subarray Sum) passed successfully!")
```

---

## Lab Exercise Checklist

Before concluding your Week 6 lab session, ensure you have:

- [ ] Implemented the `Stack` class on a Python list with `push`, `pop`, `peek`, and `is_empty`.
- [ ] Implemented the `LinkedQueue` class using a singly linked list with `head` and `tail` pointers.
- [ ] Verified that `is_valid(s)` skips non-bracket characters and handles expressions like `"(a + b)"`.
- [ ] Traced and tested `next_greater_element` using a monotonic stack.
- [ ] Solved `min_remove_to_make_valid` using index-tracking on a stack.
- [ ] Solved both fixed and dynamic sliding window problems in verified $O(N)$ runtime.

---

## References

- [LeetCode 1249: Minimum Remove to Make Valid Parentheses](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)
- [LeetCode 3: Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
- [LeetCode 1456: Maximum Number of Vowels in a Substring of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)
- [LeetCode 209: Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)
