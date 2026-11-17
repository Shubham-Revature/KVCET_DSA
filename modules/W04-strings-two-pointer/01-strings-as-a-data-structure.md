# Strings as a Data Structure

---

## Learning Objectives

By the end of this topic, you will be able to:

- Treat strings as formal data structures consisting of contiguous character arrays in memory.
- Contrast the **immutability** of Python strings with the mutability of Python lists.
- Explain the performance implications of string concatenation (`+=`) and why CPython's in-place optimization cannot be guaranteed across platforms or contexts.
- Accumulate characters into a list and use **`"".join()`** as the reliable, portable $O(N)$ string-building pattern.
- Identify the time complexity of common Python string methods: **`split`**, **`replace`**, **`find`**, and **`strip`** ($O(N)$).

---

## Overview

Text manipulation is an everyday programming activity. However, in technical interviews and algorithmic system design, strings are treated as formal data structures with specific memory constraints.

In Python, strings share many characteristics with arrays: they occupy contiguous memory and support instantaneous $O(1)$ index lookups. But unlike arrays and lists, Python strings are strictly **immutable**. 

In this lesson, we examine how immutability shapes string operations, analyze the hidden costs of string concatenation and built-in methods, and establish the list accumulator and `"".join()` pattern as an essential software engineering habit.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **String** | An immutable, contiguous sequence of characters in memory. |
| **Immutability** | An architectural constraint where an object's internal state cannot be modified after creation. |
| **String Concatenation** | Joining two strings together end-to-end using the `+` operator. |
| **`"".join()`** | A built-in string method that merges an iterable of character strings into a single string in linear $O(N)$ time. |
| **Linear String Methods** | Methods such as `.split()`, `.replace()`, `.find()`, and `.strip()` that scan the entire string, running in $O(N)$ time. |

---

## 1. Strings as Character Arrays

Under the hood, a string is a contiguous block of memory holding characters. Because of this contiguous layout, strings share key array properties:

* **$O(1)$ Direct Indexing:** Reading any character takes constant time: `char = text[42]`.
* **$O(N)$ Iteration:** Looping through a string visits each character sequentially in $O(N)$ time: `for char in text:`.
* **$O(k)$ Slicing:** Extracting a substring `text[a:b]` allocates a new string of length $k = b - a$ in memory, running in $O(k)$ time and space.

---

## 2. The Core Constraint: Immutability

The fundamental difference between a Python `list` and a Python `str` is **Immutability**:
* A Python list is **mutable** (changeable in place): `nums[0] = 99` alters the memory slot directly.
* A Python string is **immutable** (permanent): once created, individual characters cannot be reassigned.

```python
name = "Hello"
# name[0] = "J"  # Raises TypeError: 'str' object does not support item assignment
```

If you wish to alter a character in a string, you cannot modify it in place. You must construct a brand new string.

---

## 3. String Concatenation: Why `join()` is the Standard Habit

When you write `name += " World"`, Python conceptually allocates a new block of memory, copies the old characters into it, appends the new characters, and discards the old string. This copying process takes $O(N)$ time.

```python
# Slow / Unsafe: Relies on non-guaranteed compiler optimizations
def build_string_concatenation(n):
    result = ""
    for i in range(n):
        result += "a"  # Potentially reallocates and copies repeatedly
    return result

# Better: Guaranteed O(N) across all Python runtimes
def build_string_join(n):
    chars = []
    for i in range(n):
        chars.append("a")  # Fast amortized O(1) append
    return "".join(chars)   # Single O(N) allocation and copy
```

### Why `+=` Sometimes Seems Fast in CPython
Students frequently test `result += "a"` in modern CPython and notice that it runs quickly for $N = 100,000$. This occurs because CPython contains an internal optimization: if the string has no other references pointing to it, the interpreter attempts an in-place buffer resize.

However, **this optimization is fragile and non-guaranteed**. If another reference to the string exists anywhere in memory, or if the code runs under PyPy, Jython, or older CPython versions, the optimization silently fails and runtime degrades to $O(N^2)$! 

In production and technical interviews, accumulating characters in a list and calling `"".join()` is the established, portable, and guaranteed $O(N)$ best practice.

---

## 4. Complexity of Common Built-in String Methods

In Semester 1 (Week 7), you learned how to manipulate text using Python's built-in string methods. As an algorithm designer, you must understand the computational cost of each method:

| Method | Syntax | Time Complexity | Auxiliary Space | Behavior Under the Hood |
|---|---|:---:|:---:|---|
| **Split** | `s.split(sep)` | **$O(N)$** | **$O(N)$** | Scans all $N$ characters to find delimiters and creates a new list of substrings. |
| **Replace** | `s.replace(old, new)` | **$O(N)$** | **$O(N)$** | Scans $N$ characters, replaces occurrences, and constructs a new string in memory. |
| **Find** | `s.find(sub)` | **$O(N)$** | **$O(1)$** | Performs a substring search across the string until a match is found or end is reached. |
| **Strip** | `s.strip()` | **$O(N)$** | **$O(N)$** | Scans from both ends to drop whitespace and returns a newly allocated substring. |
| **Case Conversion** | `s.lower()` / `s.upper()` | **$O(N)$** | **$O(N)$** | Allocates a new string with each character converted. |

---

## Try it Yourself

**Scenario:** Implement a function `remove_vowels(text)` that strips all vowels from an input string, ignoring casing, and returns the resulting string.

```python
def remove_vowels(text):
    vowels = {"a", "e", "i", "o", "u"}
    result_chars = []
    
    for char in text:
        if char.lower() not in vowels:
            result_chars.append(char)
            
    return "".join(result_chars)

# Tests
assert remove_vowels("algorithmic thinking") == "lgrthmc thnkng"
assert remove_vowels("AEIOU") == ""
assert remove_vowels("Python") == "Pythn"

print("Vowel removal verified successfully!")
```
```text
Vowel removal verified successfully!
```

---

## Common Mistakes

- **Attempting In-Place Mutation:** Writing `text[i] = char` will immediately raise a `TypeError`. If you need in-place array swaps, convert the string to a list first: `chars = list(text)`.
- **Assuming String Methods are $O(1)$:** Calling `s.strip()` or `s.replace()` takes linear $O(N)$ time. Calling them inside a loop will create an $O(N^2)$ bottleneck.
- **Relying on CPython Concatenation Hacks:** Relying on `+=` optimization inside loops is dangerous because shared references disable the optimization without warning.

---

## Key Takeaway

Strings are contiguous character sequences supporting instant $O(1)$ indexing, while looping over them takes linear $O(N)$ time. Because Python strings are immutable, modification operations (`replace`, `strip`, `lower`) construct new strings in $O(N)$ memory. To build strings dynamically inside loops, accumulate characters in a list and invoke `"".join()` as a guaranteed, portable $O(N)$ best practice.

---

## References

- [Python Documentation: Common String Operations](https://docs.python.org/3/library/stdtypes.html#string-methods)
- [Fluent Python: String Immutability and Memory Layout](https://www.oreilly.com/library/view/fluent-python/9781491946237/)
