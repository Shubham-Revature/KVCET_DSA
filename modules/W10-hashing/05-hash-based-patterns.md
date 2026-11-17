# Hash-Based Algorithmic Patterns

---

## Learning Objectives

By the end of this topic, you will be able to:

- Identify problem structures that can be optimized from $O(N^2)$ to $O(N)$ using hash-based lookups.
- Implement the **Complement Lookup Pattern** (e.g. Two-Sum) in a single linear pass.
- Combine **Prefix Sums** with hash frequency maps to solve contiguous subarray sum queries with negative values.
- Apply the **Hash Set Boundary Expansion** pattern to find the Longest Consecutive Sequence in $O(N)$ time.
- Implement **Canonical Key Grouping** to solve string isomorphism and anagram categorization problems.

---

## Overview

In practical software engineering and technical interviews, you rarely build hash tables from scratch. Instead, the challenge lies in **algorithmic pattern recognition**: knowing when an apparently quadratic ($O(N^2)$) or cubic ($O(N^3)$) brute-force search can be reduced to an optimal **$O(N)$ linear time** algorithm through hash lookups.

In this lesson, we study four foundational hash-based patterns:
1. **Complement Lookup** (Two-Sum)
2. **Prefix Sum + Hash Map** (Subarray Sums with negative values)
3. **Hash Set Boundary Expansion** (Longest Consecutive Sequence)
4. **Canonical Key Grouping** (Isomorphic Strings and Anagrams)

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Complement Lookup** | Storing visited elements in a hash map to check whether `(target - current)` was seen previously in $O(1)$ time. |
| **Prefix Sum Map** | A hash map storing the frequencies of cumulative running sums to find contiguous target subarrays in $O(N)$ time. |
| **Sequence Leader** | In set boundary expansion, an element $X$ where $X - 1$ is absent from the set, marking the start of a consecutive chain. |
| **Canonical Key** | A standardized representation (e.g. sorted characters or character frequency tuples) used to group equivalent items. |

---

## 1. Pattern 1: The Complement Lookup (Two-Sum)

**Problem:** Given an array of integers and a `target`, return indices of two numbers that add up to `target`.

### Strategy ($O(N)$ Time, $O(N)$ Space)
Instead of searching forward through the rest of the array using nested loops ($O(N^2)$), we store previously visited elements in a dictionary `seen`. For every element $X$, we check if `target - X` already exists in `seen`:

```python
def two_sum(nums: list[int], target: int) -> tuple[int, int] | None:
    """
    Finds two indices whose values sum to target in O(N) time.
    """
    seen = {}  # Maps number value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return (seen[complement], i)
        seen[num] = i
    return None


assert two_sum([2, 7, 11, 15], 9) == (0, 1)
assert two_sum([3, 2, 4], 6) == (1, 2)
```

---

## 2. Pattern 2: Prefix Sum + Hash Map (Subarray Sums)

**Problem:** Given an array `nums` (which may contain negative numbers) and integer $k$, find the total number of continuous subarrays that sum to $k$.

### Why Sliding Window Fails
When an array contains negative numbers, expanding or shrinking a sliding window does not change the running sum monotonically. Sliding window cannot be used.

### The Prefix Sum Identity
A prefix sum $P[j]$ is the cumulative sum from index 0 to $j$. The sum of subarray `nums[i...j]` is:
$$\text{Sum}(i, j) = P[j] - P[i - 1] = k \implies P[i - 1] = P[j] - k$$

We maintain a hash map of prefix sum frequencies. If `current_sum - k` has appeared $C$ times in the past, exactly $C$ valid subarrays ending at the current index sum to $k$:

```python
def subarray_sum(nums: list[int], k: int) -> int:
    """
    Counts subarrays summing to k in O(N) time using prefix sum frequencies.
    """
    # Base case: a prefix sum of 0 has occurred once before any elements are added
    prefix_counts = {0: 1}
    current_sum = 0
    total_subarrays = 0

    for num in nums:
        current_sum += num

        # If (current_sum - k) was observed previously, add its frequency
        if (current_sum - k) in prefix_counts:
            total_subarrays += prefix_counts[current_sum - k]

        prefix_counts[current_sum] = prefix_counts.get(current_sum, 0) + 1

    return total_subarrays


assert subarray_sum([1, 1, 1], 2) == 2
assert subarray_sum([1, 2, 3, -2, 2], 3) == 3
```

---

## 3. Pattern 3: Hash Set Boundary Expansion

**Problem:** Given an unsorted array of integers, find the length of the longest consecutive elements sequence in **$O(N)$ linear time** (e.g. `[100, 4, 200, 1, 3, 2]` has longest sequence `[1, 2, 3, 4]`, length 4).

### Strategy ($O(N)$)
1. Insert all numbers into a `set` for $O(1)$ lookups.
2. Only start counting from **sequence leaders**: a number $X$ is a leader if $X - 1$ is **not** in the set.
3. If $X - 1$ exists, skip $X$ (it will be counted as part of an earlier leader's chain).
4. If $X$ is a leader, count forward ($X + 1, X + 2, \dots$) until the streak ends.

Each number is visited at most twice, ensuring strict **$O(N)$ runtime**:

```python
def longest_consecutive(nums: list[int]) -> int:
    """Finds length of longest consecutive elements sequence in O(N) time."""
    num_set = set(nums)
    longest_streak = 0

    for num in num_set:
        # Check if num is the beginning of a sequence
        if (num - 1) not in num_set:
            current = num
            current_streak = 1

            while (current + 1) in num_set:
                current += 1
                current_streak += 1

            longest_streak = max(longest_streak, current_streak)

    return longest_streak


assert longest_consecutive([100, 4, 200, 1, 3, 2]) == 4
assert longest_consecutive([0, 3, 7, 2, 5, 8, 4, 6, 0, 1]) == 9
assert longest_consecutive([]) == 0
```

---

## 4. Pattern 4: Canonical Key Grouping (Isomorphic Strings)

**Problem:** Two strings `s` and `t` are isomorphic if the characters in `s` can be replaced to produce `t` under a strict one-to-one (bijective) mapping:
- `"egg"` and `"add"` $\to$ True (`e -> a`, `g -> d`)
- `"foo"` and `"bar"` $\to$ False (`o` cannot map to both `a` and `r`)
- `"badc"` and `"baba"` $\to$ False (`d` and `b` cannot both map to `a`)

### Two-Way Mapping Strategy ($O(N)$)

```python
def is_isomorphic(s: str, t: str) -> bool:
    """Validates one-to-one character mapping between s and t."""
    if len(s) != len(t):
        return False

    s_to_t = {}
    t_to_s = {}

    for c1, c2 in zip(s, t):
        if (c1 in s_to_t and s_to_t[c1] != c2) or (c2 in t_to_s and t_to_s[c2] != c1):
            return False
        s_to_t[c1] = c2
        t_to_s[c2] = c1

    return True


assert is_isomorphic("egg", "add") is True
assert is_isomorphic("foo", "bar") is False
assert is_isomorphic("paper", "title") is True
assert is_isomorphic("badc", "baba") is False
print("All hash-based pattern tests passed successfully!")
```
```text
All hash-based pattern tests passed successfully!
```

---

## Common Mistakes

- **Forgetting the Base Case `{0: 1}` in Prefix Sums:** In `subarray_sum`, omitting `{0: 1}` fails to count valid subarrays that start at index 0.
- **Scanning Every Element in Longest Consecutive Sequence:** If you run the inner `while` loop on every number without the `(num - 1) not in num_set` leader check, the algorithm degrades to $O(N^2)$ on sorted inputs.
- **Using a Single Map for Isomorphism:** Storing only `s -> t` fails when multiple characters in `s` map to the same character in `t` (e.g. `"badc"` and `"baba"`). Always enforce bidirectionality.

---

## Key Takeaway

Hash tables transform slow nested scans into efficient **$O(N)$ linear-time** algorithms:
- **Complement Lookup** resolves pair searches in one pass.
- **Prefix Sum Maps** count contiguous target sums even in the presence of negative numbers.
- **Set Boundary Expansion** identifies contiguous sequence lengths in $O(N)$ by searching only from sequence leaders.
- **Two-Way Hash Maps** verify one-to-one transformations cleanly.

---

## References

- [LeetCode 1: Two Sum](https://leetcode.com/problems/two-sum/)
- [LeetCode 560: Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)
- [LeetCode 128: Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
- [LeetCode 205: Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)
