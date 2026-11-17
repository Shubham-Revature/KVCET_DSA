# Practice: Hash Tables and Hashing Algorithms

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Apply plain dictionary frequency counting and hash sets to solve classic technical interview problems.
- Implement **First Non-Repeating Character** in $O(N)$ time using two linear passes.
- Solve **Contains Duplicate** using hash sets for instant $O(1)$ membership filtering.
- Implement **Valid Anagram** and **Ransom Note** by tracking character inventory balances with dictionaries.
- Compute the **Intersection of Two Arrays** using set theory and frequency counting.
- Solve **Top K Frequent Elements** by sorting frequency distributions.

---

## Overview

This lab practice module provides tested Python implementations for six essential algorithmic problems based on hash tables and frequency tracking.

These problems test the direct application of hash tables to replace $O(N^2)$ brute-force comparisons with optimal $O(N)$ linear-time lookups across strings and integer collections.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Frequency Table** | A dictionary storing the count of occurrences for each unique element in a collection. |
| **Character Inventory** | A frequency map representing available letters that are consumed to form target words. |
| **Unique Intersection** | The distinct set of elements common to two collections ($A \cap B$). |
| **Top-K Selection** | Extracting the $K$ elements that exhibit the highest frequency counts. |

---

## Problem 1: First Non-Repeating Character

### Problem Statement
Given a string `s`, find the first non-repeating character in it and return its 0-based index. If no such character exists, return `-1`.

**Examples:**
- `s = "leetcode"` $\to$ Output: `0` (`'l'` is non-repeating)
- `s = "loveleetcode"` $\to$ Output: `2` (`'v'` is non-repeating)
- `s = "aabb"` $\to$ Output: `-1`

### Algorithmic Strategy
1. **Pass 1:** Build a character frequency map using `counts[ch] = counts.get(ch, 0) + 1`.
2. **Pass 2:** Iterate through `s` by index. The first character with `counts[ch] == 1` is our answer.

```python
def first_uniq_char(s: str) -> int:
    """
    Finds index of the first non-repeating character in s.
    Time Complexity: O(N) - two linear passes.
    Space Complexity: O(1) - at most 26 lowercase English letters in the map.
    """
    counts = {}
    for ch in s:
        counts[ch] = counts.get(ch, 0) + 1

    for idx, ch in enumerate(s):
        if counts[ch] == 1:
            return idx

    return -1


# Verification
assert first_uniq_char("leetcode") == 0
assert first_uniq_char("loveleetcode") == 2
assert first_uniq_char("aabb") == -1
print("Problem 1 (first_uniq_char) passed all assertions!")
```

---

## Problem 2: Contains Duplicate

### Problem Statement
Given an integer array `nums`, return `True` if any value appears at least twice in the array, and `False` if every element is distinct.

**Examples:**
- `nums = [1, 2, 3, 1]` $\to$ `True`
- `nums = [1, 2, 3, 4]` $\to$ `False`

### Algorithmic Strategy
Maintain a hash set `seen`. For each number, check if it already exists in `seen` in $O(1)$ time. If so, return `True` immediately (early exit).

```python
def contains_duplicate(nums: list[int]) -> bool:
    """
    Determines if nums contains duplicate values.
    Time Complexity: O(N)
    Space Complexity: O(N)
    """
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False


# Verification
assert contains_duplicate([1, 2, 3, 1]) is True
assert contains_duplicate([1, 2, 3, 4]) is False
assert contains_duplicate([]) is False
print("Problem 2 (contains_duplicate) passed all assertions!")
```

---

## Problem 3: Valid Anagram (Using a Dictionary)

### Problem Statement
Given two strings `s` and `t`, return `True` if `t` is an anagram of `s`, and `False` otherwise. An anagram is formed by rearranging the letters of another word using all original letters exactly once.

**Examples:**
- `s = "anagram"`, `t = "nagaram"` $\to$ `True`
- `s = "rat"`, `t = "car"` $\to$ `False`

### Algorithmic Strategy
1. If `len(s) != len(t)`, return `False`.
2. Count character frequencies of `s` in a dictionary using the manual `.get()` idiom.
3. Decrement counts using characters from `t`. If a character is absent or its count drops below 0, return `False`.

```python
def is_anagram(s: str, t: str) -> bool:
    """
    Validates if t is an anagram of s using a frequency dictionary.
    Time Complexity: O(N)
    Space Complexity: O(1) auxiliary space (at most 26 letters).
    """
    if len(s) != len(t):
        return False

    counts = {}
    for ch in s:
        counts[ch] = counts.get(ch, 0) + 1

    for ch in t:
        if ch not in counts or counts[ch] == 0:
            return False
        counts[ch] -= 1

    return True


# Verification
assert is_anagram("anagram", "nagaram") is True
assert is_anagram("rat", "car") is False
assert is_anagram("a", "ab") is False
print("Problem 3 (is_anagram) passed all assertions!")
```

---

## Problem 4: Ransom Note

### Problem Statement
Given two strings `ransomNote` and `magazine`, return `True` if `ransomNote` can be constructed by using the letters from `magazine`, and `False` otherwise. Each letter in `magazine` can only be used once in `ransomNote`.

**Examples:**
- `ransomNote = "a"`, `magazine = "b"` $\to$ `False`
- `ransomNote = "aa"`, `magazine = "ab"` $\to$ `False`
- `ransomNote = "aa"`, `magazine = "aab"` $\to$ `True`

### Algorithmic Strategy
Treat `magazine` as an available inventory of characters:
1. Build a frequency inventory of all characters in `magazine`.
2. For each character needed by `ransomNote`, check if available in `inventory` and decrement. If count is 0 or absent, return `False`.

```python
def can_construct_ransom_note(ransomNote: str, magazine: str) -> bool:
    """
    Determines if ransomNote can be formed from magazine letters.
    Time Complexity: O(N + M) where N = len(ransomNote), M = len(magazine).
    Space Complexity: O(1) (at most 26 characters).
    """
    inventory = {}
    for ch in magazine:
        inventory[ch] = inventory.get(ch, 0) + 1

    for ch in ransomNote:
        if inventory.get(ch, 0) <= 0:
            return False
        inventory[ch] -= 1

    return True


# Verification
assert can_construct_ransom_note("a", "b") is False
assert can_construct_ransom_note("aa", "ab") is False
assert can_construct_ransom_note("aa", "aab") is True
print("Problem 4 (ransom_note) passed all assertions!")
```

---

## Problem 5: Intersection of Two Arrays

### Problem Statement
Given two integer arrays `nums1` and `nums2`, return an array of their unique intersection. Each element in the result must be unique and the result may be returned in any order.

**Examples:**
- `nums1 = [1, 2, 2, 1]`, `nums2 = [2, 2]` $\to$ `[2]`
- `nums1 = [4, 9, 5]`, `nums2 = [9, 4, 9, 8, 4]` $\to$ `[9, 4]` (or `[4, 9]`)

### Algorithmic Strategy
Convert both arrays to sets and compute the set intersection (`set1 & set2`), running in $O(N + M)$ time.

```python
def intersection(nums1: list[int], nums2: list[int]) -> list[int]:
    """
    Finds the unique intersection of two arrays.
    Time Complexity: O(N + M)
    Space Complexity: O(N + M)
    """
    return list(set(nums1) & set(nums2))


# Verification
ans1 = intersection([1, 2, 2, 1], [2, 2])
assert ans1 == [2]

ans2 = intersection([4, 9, 5], [9, 4, 9, 8, 4])
assert set(ans2) == {4, 9}
print("Problem 5 (intersection) passed all assertions!")
```

---

## Problem 6: Top K Frequent Elements

### Problem Statement
Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

**Examples:**
- `nums = [1, 1, 1, 2, 2, 3]`, `k = 2` $\to$ `[1, 2]`
- `nums = [1]`, `k = 1` $\to$ `[1]`

### Algorithmic Strategy
1. Count the frequency of each number using a plain dictionary with `.get()`.
2. Extract the unique numbers and sort them descending by their frequency count.
3. Slice the first `k` numbers.

```python
def top_k_frequent(nums: list[int], k: int) -> list[int]:
    """
    Finds the k most frequent elements in nums by sorting counts.
    Time Complexity: O(N + U log U) where U is number of unique elements.
    Space Complexity: O(U) for frequency map and sorted keys.
    """
    counts = {}
    for num in nums:
        counts[num] = counts.get(num, 0) + 1

    # Sort unique keys by frequency descending
    sorted_candidates = sorted(counts.keys(), key=lambda x: counts[x], reverse=True)
    return sorted_candidates[:k]


# Verification
assert top_k_frequent([1, 1, 1, 2, 2, 3], 2) == [1, 2]
assert top_k_frequent([1], 1) == [1]
assert top_k_frequent([4, 4, 4, 6, 6, 7, 7, 7, 7], 1) == [7]
print("Problem 6 (top_k_frequent) passed all assertions!")
```

---

## Lab Exercise Checklist

Before concluding your Week 10 lab session, ensure you have:

- [ ] Implemented frequency counting with a plain dictionary using both `in` check and `.get(key, 0)`.
- [ ] Constructed a working `HashTable` from scratch supporting `__setitem__`, `__getitem__`, and resizing.
- [ ] Verified that only immutable types can serve as hash table keys.
- [ ] Solved Two-Sum in a single linear pass using the complement lookup pattern.
- [ ] Counted contiguous subarrays with negative values using Prefix Sum + Hash Map.
- [ ] Solved all 6 practice problems with passing unit assertions.

---

## References

- [LeetCode 387: First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/)
- [LeetCode 217: Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
- [LeetCode 242: Valid Anagram](https://leetcode.com/problems/valid-anagram/)
- [LeetCode 383: Ransom Note](https://leetcode.com/problems/ransom-note/)
- [LeetCode 349: Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/)
- [LeetCode 347: Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
