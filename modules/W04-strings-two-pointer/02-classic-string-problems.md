# Classic String Problems

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain how computers encode characters as integers using **ASCII / Unicode** standards.
- Use Python's built-in **`ord()`** and **`chr()`** functions to convert between characters and numerical character codes.
- Use the character offset expression **`ord(char) - ord('a')`** to map lowercase English letters directly to indices $0$ through $25$.
- Implement palindrome verification manually and handle common edge cases (casing and whitespace).
- Analyze the trade-offs of checking anagrams via sorting ($O(N \log N)$) versus using a **26-slot frequency count list** ($O(N)$ time, $O(1)$ auxiliary space).

---

## Overview

String manipulation is one of the most heavily tested areas in coding interviews. Before diving into advanced two-pointer patterns, every engineer must master the foundational trio of string problems: **String Reversal**, **Palindrome Checking**, and **Anagram Verification**.

In this lesson, we demystify character encoding via `ord()` and `chr()`, and explore how understanding ASCII codes allows us to optimize anagram detection from $O(N \log N)$ sorting down to linear $O(N)$ time using a fixed 26-slot frequency array without needing complex data structures.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **ASCII** | American Standard Code for Information Interchange; a numeric encoding standard assigning integers (0–127) to text characters. |
| **`ord()`** | A built-in Python function that takes a single character and returns its numerical ASCII / Unicode code point. |
| **`chr()`** | A built-in Python function that takes an integer code point and returns its corresponding string character. |
| **Palindrome** | A string that reads identically forwards and backwards (e.g. `"racecar"`, `"level"`). |
| **Anagram** | A word formed by rearranging the letters of another word using each original letter exactly once (e.g. `"silent"` and `"listen"`). |
| **Frequency Array** | A fixed-size array (e.g., 26 slots for English letters) used to count character occurrences in $O(1)$ auxiliary space. |

---

## 1. Character Encoding: ASCII, `ord()`, and `chr()`

Computers cannot store letters physically in memory—they only store binary bits ($0$s and $1$s). Every character you see on a screen corresponds to an internationally standardized integer code.

Python provides two built-in functions to interact with these character codes:
* **`ord(char)`:** Converts a character string of length 1 into its integer code.
* **`chr(code)`:** Converts an integer code back into its character string.

```python
# Uppercase letters (A-Z): 65 through 90
print(ord("A"))  # 65
print(ord("Z"))  # 90

# Lowercase letters (a-z): 97 through 122
print(ord("a"))  # 97
print(ord("z"))  # 122

# Converting integers back to characters:
print(chr(65))   # "A"
print(chr(97))   # "a"
```

### The 26-Slot Indexing Trick: `ord(char) - ord('a')`
Notice that lowercase letters run sequentially from $97$ to $122$. By subtracting `ord('a')` ($97$) from any lowercase character's code, we map every English letter to a unique integer from $0$ to $25$:

$$\text{Index} = \text{ord}(char) - \text{ord}(\text{'a'})$$

* `'a'`: $97 - 97 = 0$
* `'b'`: $98 - 97 = 1$
* `'c'`: $99 - 97 = 2$
* $\dots$
* `'z'`: $122 - 97 = 25$

This formula allows us to use a simple 26-slot fixed list as an instant frequency counter!

---

## 2. Palindrome Verification

A **Palindrome** is a sequence that reads the same forwards and backwards.

### Method 1: Slicing ($O(N)$ Time, $O(N)$ Space)
```python
def is_palindrome_slice(s: str) -> bool:
    return s == s[::-1]
```
While concise, `s[::-1]` allocates a duplicate reversed string in memory, consuming $O(N)$ auxiliary space.

### Method 2: Case-Insensitive with Whitespace Cleaning
Real interview problems often include mixed casing and spaces (e.g. `"A man a plan a canal Panama"`):

```python
def is_palindrome_cleaned(s: str) -> bool:
    # Filter to only alphanumeric characters in lowercase
    cleaned = [c.lower() for c in s if c.isalnum()]
    return cleaned == cleaned[::-1]

assert is_palindrome_cleaned("A man, a plan, a canal: Panama") == True
assert is_palindrome_cleaned("race a car") == False
```

---

## 3. Anagrams: The Sorting Approach — $O(N \log N)$

An **Anagram** is formed by rearranging the letters of another word. Two words are anagrams if and only if they contain the exact same characters with the exact same frequencies.

The most intuitive approach is sorting both strings. If they are anagrams, their sorted sequences will be identical:

```python
def is_anagram_sorting(s1: str, s2: str) -> bool:
    if len(s1) != len(s2):
        return False
    return sorted(s1) == sorted(s2)
```
* **Time Complexity:** $O(N \log N)$ due to Python's Timsort.
* **Auxiliary Space:** $O(N)$ (Allocates new sorted lists of characters).

---

## 4. Anagrams Optimized: The 26-Slot Frequency Array — $O(N)$ Time, $O(1)$ Space

Can we check anagrams faster than $O(N \log N)$ without using extra libraries? **Yes!**

Using our `ord(char) - ord('a')` formula, we can maintain an array of 26 integer counters:

1. Increment the count for each character in `s1`.
2. Decrement the count for each character in `s2`.
3. If both strings are anagrams, every single slot in the 26-element array must end at exactly `0`.

```python
def is_anagram_count(s1: str, s2: str) -> bool:
    if len(s1) != len(s2):
        return False
        
    counts = [0] * 26  # Fixed 26-slot list for 'a' through 'z'
    
    for i in range(len(s1)):
        # Increment for character in s1
        counts[ord(s1[i]) - ord('a')] += 1
        # Decrement for character in s2
        counts[ord(s2[i]) - ord('a')] -= 1
        
    # If all counts returned to 0, they are anagrams
    for c in counts:
        if c != 0:
            return False
            
    return True

# Tests
assert is_anagram_count("listen", "silent") == True
assert is_anagram_count("anagram", "nagaram") == True
assert is_anagram_count("rat", "car") == False
print("26-slot anagram check verified!")
```
```text
26-slot anagram check verified!
```

### Complexity Analysis:
* **Time Complexity:** **$O(N)$**. We make a single pass through the strings of length $N$, followed by checking 26 numbers. Total operations: $N + 26 = O(N)$.
* **Auxiliary Space Complexity:** **$O(1)$**. The frequency array size is strictly fixed at 26 elements, regardless of whether $N = 10$ or $N = 10,000,000$.

*(Note: In Week 10, when we explore Hash Maps, we will see how dictionaries generalize this frequency counting technique to arbitrary Unicode and multilingual text).*

---

## Try it Yourself

**Scenario:** Implement a function `frequency_of_characters(s)` that takes a lowercase string and returns a dictionary showing the frequency of every letter present, using a 26-slot count array.

```python
def frequency_of_characters(s):
    counts = [0] * 26
    for char in s:
        counts[ord(char) - ord('a')] += 1
        
    # Reconstruct characters that appeared
    result = {}
    for i in range(26):
        if counts[i] > 0:
            result[chr(ord('a') + i)] = counts[i]
            
    return result

assert frequency_of_characters("banana") == {"a": 3, "b": 1, "n": 2}
print("Character frequencies calculated successfully!")
```
```text
Character frequencies calculated successfully!
```

---

## Common Mistakes

- **Assuming Case-Insensitivity Automatically:** In ASCII, `'A'` ($65$) and `'a'` ($97$) are completely distinct numbers. Forgetting to normalize casing with `.lower()` will cause comparison failures.
- **Sorting When Frequency Array Suffices:** Sorting strings for anagram checks costs $O(N \log N)$. When constraints indicate lowercase English letters, a 26-slot frequency array achieves linear $O(N)$ runtime in $O(1)$ space.
- **Forgetting Length Sanity Check:** In anagram checks, always check `if len(s1) != len(s2): return False` on line 1. Comparing two strings of different lengths immediately fails without doing any character counting.

---

## Key Takeaway

Characters are numerical values assigned via ASCII and Unicode standards. The functions `ord()` and `chr()` enable bidirectional conversion between text characters and integers. Using the offset `ord(c) - ord('a')`, we can map English letters to a 26-slot array, enabling linear $O(N)$ anagram verification with $O(1)$ auxiliary space without needing sorting ($O(N \log N)$).

---

## References

- [Python Documentation: ord()](https://docs.python.org/3/library/functions.html#ord)
- [Python Documentation: chr()](https://docs.python.org/3/library/functions.html#chr)
- [LeetCode 242: Valid Anagram](https://leetcode.com/problems/valid-anagram/)
