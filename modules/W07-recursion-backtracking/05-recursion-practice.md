# Practice: Recursion and Backtracking

---

## Learning Objectives

By the end of this practice module, you will be able to:

- Formulate mathematically rigorous recursive algorithms for arithmetic and string manipulation.
- Implement logarithmic-time binary exponentiation (`power(x, n)`) in $O(\log N)$ time.
- Trace recursive accumulators and coordinate pointers for digit summation, string reversal, and palindrome checks.
- Construct combinatorial backtracking trees to solve the **Combination Sum** problem with element reuse.
- Justify the time and auxiliary space complexities of each algorithm in alignment with course assessment standards.

---

## Overview

This lab practice module provides complete, tested Python implementations for five classic algorithmic problems that form the core of the Week 7 curriculum:

1. **`power(x, n)`:** Logarithmic binary exponentiation.
2. **`sum_of_digits(n)`:** Recursive integer decomposition.
3. **`reverse_string(s)`:** Recursive string reconstruction.
4. **`is_palindrome(s)`:** Two-pointer recursive boundary comparison.
5. **`combination_sum(candidates, target)`:** Backtracking with unconstrained element reuse.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Binary Exponentiation** | Computing $x^n$ by halving $n$ at each step, achieving $O(\log n)$ runtime instead of linear $O(n)$. |
| **Digit Decomposition** | Extracting base-10 digits using modulo (`n % 10`) and integer division (`n // 10`). |
| **Recursive Palindrome** | Verifying symmetry by recursively matching opposite endpoints from outside in. |
| **Combination Sum** | Finding all unique multiset selections of numbers that sum to a target value. |
| **Branch Pruning** | Halting recursive search early when partial candidate sums exceed the target. |

---

## Problem 1: `power(x, n)` (Binary Exponentiation)

### Problem Statement
Implement `pow(x, n)`, which calculates $x$ raised to the power $n$ ($x^n$). Must handle negative exponents ($x^{-n} = \frac{1}{x^n}$) and run in $O(\log n)$ logarithmic time.

### Algorithmic Strategy
Multiplying $x$ in a loop $n$ times takes $O(n)$ linear time. We can optimize this using the mathematical identity:
- If $n$ is even: $x^n = (x^2)^{n/2} = (x^{n/2})^2$
- If $n$ is odd: $x^n = x \times x^{n - 1}$
- If $n = 0$: $x^0 = 1$ (Base Case)
- If $n < 0$: $x^n = \frac{1}{x^{-n}}$

Each recursive call divides $n$ by 2, yielding **$O(\log n)$** time complexity.

### Python Implementation

```python
def my_pow(x: float, n: int) -> float:
    """
    Computes x^n using logarithmic binary exponentiation.
    Time Complexity: O(log n)
    Space Complexity: O(log n) call stack frames.
    """
    # Handle negative powers
    if n < 0:
        return 1.0 / my_pow(x, -n)

    # Base Case
    if n == 0:
        return 1.0

    # Recursive Case: Divide power in half
    half = my_pow(x, n // 2)

    if n % 2 == 0:
        return half * half
    else:
        return half * half * x


# Verification
assert my_pow(2.0, 10) == 1024.0
assert my_pow(2.1, 3) == 9.261000000000001
assert my_pow(2.0, -2) == 0.25
assert my_pow(5.0, 0) == 1.0
print("Problem 1 (power) passed all unit assertions!")
```

---

## Problem 2: Sum of Digits

### Problem Statement
Given a non-negative integer `n`, return the sum of its digits using pure recursion without converting the integer to a string.

**Examples:**
- `1234` $\to 1 + 2 + 3 + 4 = 10$
- `9` $\to 9$
- `0` $\to 0$

### Algorithmic Strategy
- **Base Case:** If $n < 10$, it is a single digit; return $n$.
- **Recursive Case:** Extract the last digit using `n % 10`, and add it to the recursive sum of the remaining digits (`sum_of_digits(n // 10)`).

### Python Implementation

```python
def sum_of_digits(n: int) -> int:
    """
    Computes sum of digits of non-negative integer n recursively.
    Time Complexity: O(log10 n) - number of digits.
    Space Complexity: O(log10 n) call stack frames.
    """
    if n < 0:
        n = -n  # Guard against negative inputs

    # Base Case: Single digit
    if n < 10:
        return n

    # Recursive Case
    return (n % 10) + sum_of_digits(n // 10)


# Verification
assert sum_of_digits(1234) == 10
assert sum_of_digits(9) == 9
assert sum_of_digits(0) == 0
assert sum_of_digits(9999) == 36
print("Problem 2 (sum_of_digits) passed all unit assertions!")
```

---

## Problem 3: Reverse a String Recursively

### Problem Statement
Given a string `s`, reverse it using recursion without built-in slicing shortcuts (`s[::-1]`) or iterative loops.

**Example:**
- Input: `s = "hello"` $\to$ Output: `"olleh"`

### Algorithmic Strategy
- **Base Case:** If `len(s) <= 1`, the string is already reversed; return `s`.
- **Recursive Case:** Take the first character `s[0]`, reverse the remainder of the string `s[1:]`, and place `s[0]` at the very end: `reverse_string(s[1:]) + s[0]`.

### Python Implementation

```python
def reverse_string_recursive(s: str) -> str:
    """
    Reverses string s using recursion.
    Time Complexity: O(N^2) due to string slicing and concatenation in Python.
    Space Complexity: O(N) call stack frames.
    """
    # Base Case
    if len(s) <= 1:
        return s

    # Recursive Case
    return reverse_string_recursive(s[1:]) + s[0]


# Verification
assert reverse_string_recursive("hello") == "olleh"
assert reverse_string_recursive("a") == "a"
assert reverse_string_recursive("") == ""
assert reverse_string_recursive("recursion") == "noisrucer"
print("Problem 3 (reverse_string_recursive) passed all unit assertions!")
```

---

## Problem 4: Recursive Palindrome Check

### Problem Statement
Determine if a string is a palindrome using recursion by inspecting symmetric boundary characters.

**Example:**
- `"racecar"` $\to `True`$
- `"algorithmic"` $\to `False`$

### Algorithmic Strategy
Rather than copying or reversing the string, we pass boundary pointers `left` and `right`:
- **Base Case:** If `left >= right`, all symmetric pairs matched; return `True`.
- **Mismatch Check:** If `s[left] != s[right]`, symmetry is violated; return `False`.
- **Recursive Step:** Advance inward: `is_palindrome_helper(s, left + 1, right - 1)`.

### Python Implementation

```python
def is_palindrome_recursive(s: str) -> bool:
    """
    Validates if string s is a palindrome using boundary-pointer recursion.
    Time Complexity: O(N)
    Space Complexity: O(N) call stack frames.
    """
    clean_chars = [ch.lower() for ch in s if ch.isalnum()]

    def helper(left: int, right: int) -> bool:
        # Base Case: Pointers met or crossed
        if left >= right:
            return True
        # Check current boundary match
        if clean_chars[left] != clean_chars[right]:
            return False
        # Recurse inward
        return helper(left + 1, right - 1)

    return helper(0, len(clean_chars) - 1)


# Verification
assert is_palindrome_recursive("racecar") is True
assert is_palindrome_recursive("A man, a plan, a canal: Panama") is True
assert is_palindrome_recursive("hello") is False
assert is_palindrome_recursive("") is True
print("Problem 4 (is_palindrome_recursive) passed all unit assertions!")
```

---

## Problem 5: Combination Sum (Backtracking)

### Problem Statement
Given an array of distinct integers `candidates` and a target integer `target`, return all unique combinations of `candidates` where the chosen numbers sum to `target`. 

The same number may be chosen from `candidates` an **unlimited number of times**. Two combinations are unique if the frequency of at least one of the chosen numbers is different.

**Example:**
- Input: `candidates = [2, 3, 6, 7]`, `target = 7`
- Output: `[[2, 2, 3], [7]]`

### Algorithmic Strategy
1. Sort `candidates` to allow early pruning.
2. In the recursive helper `backtrack(start_idx, current_path, remaining_target)`:
   - **Base Case 1:** `remaining_target == 0` $\to$ valid combination found! Append `list(current_path)` to `results`.
   - **Base Case 2:** `remaining_target < 0` $\to$ exceeded target; prune branch.
   - **Loop:** Iterate `i` from `start_idx` to `len(candidates) - 1`:
     - If `candidates[i] > remaining_target`, break early (prune remaining siblings because the array is sorted).
     - **Choose:** Add `candidates[i]` to `current_path`.
     - **Explore:** Recurse with `start_idx = i` (not `i + 1`, because elements may be reused).
     - **Un-choose:** Remove `candidates[i]` via `.pop()`.

### Python Implementation

```python
def combination_sum(candidates: list[int], target: int) -> list[list[int]]:
    """
    Finds all unique combinations summing to target with element reuse allowed.
    Time Complexity: O(N^(T/M)) where T is target and M is min candidate.
    Space Complexity: O(T/M) for recursion stack.
    """
    candidates.sort()  # Sort to enable early loop pruning
    results = []

    def backtrack(start: int, current_path: list[int], remaining: int):
        if remaining == 0:
            results.append(list(current_path))
            return

        for i in range(start, len(candidates)):
            # Prune branch: if current candidate exceeds remaining, later ones will too
            if candidates[i] > remaining:
                break

            # 1. CHOOSE
            current_path.append(candidates[i])

            # 2. EXPLORE (stay at index i to allow element reuse)
            backtrack(i, current_path, remaining - candidates[i])

            # 3. UN-CHOOSE (Backtrack)
            current_path.pop()

    backtrack(0, [], target)
    return results


# Verification
combos_1 = combination_sum([2, 3, 6, 7], 7)
assert combos_1 == [[2, 2, 3], [7]]

combos_2 = combination_sum([2, 3, 5], 8)
assert combos_2 == [[2, 2, 2, 2], [2, 3, 3], [3, 5]]

combos_3 = combination_sum([2], 1)
assert combos_3 == []
print("Problem 5 (combination_sum) passed all unit assertions!")
```

---

## Lab Exercise Checklist

Before concluding your Week 7 lab session, ensure you have:

- [ ] Traced how Python manages the `Call Stack` for linear recursion.
- [ ] Measured why unmemoised tree recursion exhibits $O(2^N)$ exponential growth.
- [ ] Implemented top-down memoisation both manually and via `functools.lru_cache`.
- [ ] Implemented the 3-step backtracking cycle (**Choose**, **Explore**, **Un-choose**) on Subsets and Permutations.
- [ ] Verified that permutation tracking uses booleans/indices to correctly handle repeated characters.
- [ ] Solved 4-Queens on a 4x4 board with $O(1)$ diagonal constraint sets.
- [ ] Completed the 5 practice problems with verified assertions.

---

## References

- [LeetCode 50: Pow(x, n)](https://leetcode.com/problems/powx-n/)
- [LeetCode 39: Combination Sum](https://leetcode.com/problems/combination-sum/)
- [LeetCode 125: Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
