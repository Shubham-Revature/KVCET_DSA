# The Problem-Solving Framework

---

## Learning Objectives

By the end of this topic, you will be able to:

- Apply a structured 4-step framework (Understand, Plan, Execute, Test) to solve any coding challenge.
- Deconstruct problem descriptions into explicit inputs, outputs, and edge cases.
- Use the **Spec-First discipline** to plan your logic in plain English before writing code.
- Write robust test cases covering the happy path, empty inputs, and varied casing.
- Uphold the Golden Rule of Engineering: never submit code you cannot explain line by line.

---

## Overview

When faced with a new programming challenge, the most common beginner instinct is to jump straight into Python and start typing code immediately. This almost always leads to getting stuck, producing messy spaghetti code, and failing hidden tests.

Professional software engineers spend the majority of their mental energy **understanding the requirements** and **planning the logical sequence**. When your plan is rock solid, writing the code becomes a fast, straightforward translation of logic into Python syntax.

In this lesson, we introduce a reliable, repeatable 4-step problem-solving framework adapted from George Pólya's renowned methodology *How to Solve It* and refined for computer science.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Problem-Solving Framework** | A systematic 4-step methodology: Understand, Plan, Execute, and Test. |
| **Spec-First Discipline** | Writing the solution's step-by-step logic in plain English before writing code. |
| **Happy Path** | The standard, anticipated input scenario where valid, typical data is provided. |
| **Edge Case** | Boundary or unusual inputs (e.g., empty string `""`, zero, negative numbers) that test code resilience. |
| **The Golden Rule** | Never submit code you cannot explain line by line. |

---

## 1. The 4-Step Framework

```text
┌─────────────────┐      ┌───────────────┐      ┌─────────────────┐      ┌──────────────┐
│  1. UNDERSTAND  │ ───► │    2. PLAN    │ ───► │   3. EXECUTE    │ ───► │   4. TEST    │
│ Inputs & Edges  │      │  Spec-First   │      │   Write Code    │      │ Happy & Edge │
└─────────────────┘      └───────────────┘      └─────────────────┘      └──────────────┘
```

### Step 1: Understand the Problem
Before touching the keyboard, read the problem prompt at least twice and explicitly answer:
* **What are the inputs?** What data types are provided (integer, string, list)?
* **What is the expected output?** Does the problem ask to return a value, mutate in place, or print?
* **What are the edge cases?** What happens if the input is empty? What if numbers are negative or zero?

### Step 2: Plan (The Spec-First Discipline)
Describe the algorithm in plain English before typing Python code. 
* Break the problem down into numbered sequential actions.
* Focus purely on the **logic** and step sequence without worrying about Python syntax rules.
* Start with a clear brute-force plan. If you can explain it clearly in English, you can code it.

### Step 3: Execute (Write Code)
Translate your English plan into Python syntax. Because your logic is already planned out, this phase is just choosing the appropriate language constructs (loops, conditions, variables).

> **The Golden Rule:** Never submit code you cannot explain line by line.
> If you copy code or write a line without knowing precisely what each expression does and what it costs in memory or time, you do not truly own the solution.

### Step 4: Test (Test-Your-Solution Discipline)
Never assume your code works simply because it executed without a syntax error.
* Test against standard **happy path** samples.
* Intentionally test against tricky **edge cases** to ensure your code does not crash on empty inputs or extreme values.

---

## 2. Applying the Framework: A Walkthrough

Let's walk through an example from start to finish using the 4 steps.

> **Problem:** *Write a function `sum_of_positives(numbers)` that takes a list of numbers and returns the sum of all strictly positive numbers.*

### Step 1: Understand
- **Input:** A list of integers or floats (`numbers`).
- **Output:** A single numerical sum.
- **Edge cases:** 
  - Empty list `[]` $\rightarrow$ should return `0`.
  - All negative numbers `[-5, -2, -9]` $\rightarrow$ should return `0`.
  - List with zeroes `[0, -1, 3]` $\rightarrow$ only strictly positive numbers ($> 0$) count.

### Step 2: Plan (Spec-First)
1. Initialize a variable `total = 0`.
2. Iterate through each number in the input list.
3. If the current number is strictly greater than 0, add it to `total`.
4. Return `total` after the loop finishes.

### Step 3: Execute
```python
def sum_of_positives(numbers):
    total = 0
    for num in numbers:
        if num > 0:
            total += num
    return total
```

### Step 4: Test
```python
# Happy path test
assert sum_of_positives([1, -4, 7, 12]) == 20

# Edge case: All negative values
assert sum_of_positives([-1, -2, -3]) == 0

# Edge case: Empty input list
assert sum_of_positives([]) == 0

# Edge case: Contains zero and mix of numbers
assert sum_of_positives([0, -10, 5, 15]) == 20

print("sum_of_positives passed all validation tests!")
```
```text
sum_of_positives passed all validation tests!
```

---

## Try it Yourself

**Scenario:** Write a function `count_a(word)` that counts how many times the letter `"a"` appears in a given string, ignoring uppercase/lowercase differences (case-insensitive).

### (a) Apply Steps 1 & 2: Understand and Plan
* **Input:** A string `word`.
* **Output:** An integer count of occurrences of `'a'` or `'A'`.
* **Edge Cases:** 
  1. An empty string `""` $\rightarrow$ count must be `0`.
  2. A word with no `'a'` $\rightarrow$ count must be `0`.
  3. Words with capital letters (`'A'`) $\rightarrow$ must count accurately.
* **Spec:** 
  1. Initialize `count = 0`.
  2. Loop over every character `char` in `word`.
  3. If `char.lower() == 'a'`, increment `count` by 1.
  4. Return `count`.

### (b) Apply Steps 3 & 4: Execute and Test

```python
def count_a(word):
    count = 0
    for char in word:
        if char.lower() == 'a':
            count += 1
    return count

# Happy path tests
assert count_a("banana") == 3
assert count_a("cat") == 1

# Edge case 1: Empty string
assert count_a("") == 0

# Edge case 2: Word with no 'a'
assert count_a("rhythm") == 0
assert count_a("python") == 0

# Edge case 3: Words with capital letters ('A' and 'a')
assert count_a("Apple") == 1
assert count_a("ABBA") == 2
assert count_a("ASTRONAUT") == 2

print("count_a passed all happy path and edge case tests!")
```
```text
count_a passed all happy path and edge case tests!
```

---

## Common Mistakes

- **Coding Before Planning:** Starting to type code without a clear plain-English plan leads to logic confusion and bugs.
- **Testing Only the Happy Path:** Verifying only standard inputs while ignoring empty strings or boundary values causes failures in production and grading environments.
- **Violating the Golden Rule:** Submitting code containing copied lines or functions whose internal behavior you cannot explain.

---

## Key Takeaway

Algorithmic problem-solving is a structured, repeatable discipline: Understand, Plan, Execute, and Test. By deliberately decomposing the requirements, planning your logic in plain English before writing code, and testing both standard inputs and boundary cases, you ensure your software is robust and correct. Above all, adhere to the Golden Rule: never submit code you cannot explain line by line.

---

## References

- [George Pólya: How to Solve It](https://en.wikipedia.org/wiki/How_to_Solve_It)
- [GeeksforGeeks: How to Approach a Coding Problem](https://www.geeksforgeeks.org/how-to-solve-a-programming-problem/)
