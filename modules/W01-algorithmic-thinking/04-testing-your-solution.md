# Testing Your Solution

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain the purpose and professional mindset of the **test-your-solution discipline**.
- Perform manual **dry runs** (desk checking) to catch logic bugs on paper before executing code.
- Connect Python's `assert` statement to the `pytest` testing learned in Semester 1.
- Write automated `assert` statements covering both standard happy paths and tricky edge cases.
- Understand the fundamental limitation of testing: passing tests only proves your code works for the specific test cases you wrote.

---

## Overview

A common trap for junior programmers is the belief that "if the code runs without crashing or showing a red error message, it must be correct." In reality, code that runs smoothly can still produce completely incorrect results—a classic logical bug.

In software engineering, you do not hand your code to a peer or instructor and simply hope it works. You submit code *along with proof* that it works. This is the **test-your-solution discipline**. By actively trying to break your own code with well-chosen tests, you catch embarrassing bugs long before an automated grader or end user ever sees them.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Test-Your-Solution Discipline** | The engineering habit of actively attempting to break your own code to prove its correctness. |
| **Dry Run / Desk Checking** | Manually stepping through an algorithm line by line with a pen and paper, tracking variable values. |
| **`assert` Statement** | A built-in Python keyword that verifies whether a condition is `True`, immediately halting with an `AssertionError` if it is `False`. |
| **Happy Path** | The default, anticipated scenario where normal, well-behaved input is provided. |
| **Edge Case** | Extreme, boundary, or unusual inputs (e.g., empty collection `[]`, negative numbers, single-element input) designed to test resilience. |

---

## 1. The Manual Dry Run (Desk Checking)

Before you press the "Run" button on your code, you should perform a **dry run**. This means pretending to be the computer and manually tracking the state of your variables on paper as you step through the logic.

Consider this function intended to calculate the sum of numbers from 1 up to $N$:

```python
def sum_to_n(n):
    total = 0
    for i in range(n):
        total += i
    return total
```

### Dry Run with $n = 3$:
1. `total` starts at `0`.
2. `range(3)` produces the sequence `0, 1, 2`.
3. **Iteration 1:** `i = 0` $\rightarrow$ `total = 0 + 0 = 0`.
4. **Iteration 2:** `i = 1` $\rightarrow$ `total = 0 + 1 = 1`.
5. **Iteration 3:** `i = 2` $\rightarrow$ `total = 1 + 2 = 3`.
6. Loop terminates. Function returns `3`.

Wait! The mathematical sum of integers up to 3 is $1 + 2 + 3 = 6$. Our dry run returned `3`. 
We just uncovered an off-by-one bug without even executing Python! (The fix is `range(1, n + 1)`). 

---

## 2. Automating Tests with Python's `assert`

Instead of cluttering your terminal with `print()` statements and manually scanning the output with your eyes, you can automate testing using Python's built-in `assert` statement.

### Connection to Semester 1 (`pytest`)
In Semester 1 (Week 13), you learned how `pytest` automatically discovers test functions and validates software using Python's `assert` keyword. In algorithmic problem solving, we use that exact same `assert` keyword directly in our scripts. It allows us to verify functions immediately with zero external libraries or setup required.

An `assert` statement tells Python: *"I expect this condition to evaluate to True. If it evaluates to False, halt execution immediately and raise an `AssertionError`."*

```python
def multiply(a, b):
    return a * b

# Happy path tests
assert multiply(3, 4) == 12
assert multiply(5, 5) == 25

# Edge case tests
assert multiply(10, 0) == 0    # Testing zero
assert multiply(-2, 3) == -6   # Testing negative numbers

print("All assertion tests passed successfully!")
```
```text
All assertion tests passed successfully!
```

If an assertion fails, Python immediately stops and points directly to the line that failed:
```text
Traceback (most recent call last):
  File "solution.py", line 5, in <module>
    assert multiply(3, 4) == 10
AssertionError
```

---

## 3. Happy Path vs. Edge Cases

A thorough test suite must test two distinct types of scenarios:

```text
                       ┌───────────────────────────────────────────┐
                       │             TESTING SPECTRUM              │
                       └─────────────────────┬─────────────────────┘
                                             │
                      ┌──────────────────────┴──────────────────────┐
                      ▼                                             ▼
          ┌────────────────────────┐                   ┌────────────────────────┐
          │       HAPPY PATH       │                   │       EDGE CASES       │
          │ Typical, expected data │                   │ Boundaries & extremes  │
          │ Examples: [4, 1, 3, 2] │                   │ [], [0], [-5], max N   │
          └────────────────────────┘                   └────────────────────────┘
```

1. **Happy Path:**
   * Verifies the core business logic with standard, well-behaved inputs.
   * If you are writing a sorting function, `[4, 1, 3, 2]` is a standard happy path test.
2. **Edge Cases:**
   * Actively seeks out boundary conditions where naive code commonly fails:
     * **Empty input:** What happens if given `[]` or `""`?
     * **Single element:** Does the code work on `[42]`?
     * **Extreme values:** What happens with negative numbers or zeroes?
     * **Duplicates:** Does the algorithm handle identical elements like `[5, 5, 5]`?
     * **Already completed state:** What if the input is already sorted `[1, 2, 3, 4]`?

---

## 4. The Limits of Testing: What Passing Tests Really Means

A common misconception among students is believing that: *"If my code finishes silently with no errors, everything is 100% correct."*

This goes too far. **Tests only cover the specific scenarios you thought to write.** 

If you only test positive numbers, your code could still contain critical bugs that crash on negative numbers or empty lists. As the pioneering computer scientist Edsger Dijkstra famously remarked:

> *"Program testing can be used to show the presence of bugs, but never to show their absence!"*

When all assertions pass silently, it means your code handled your test cases. Your solution is only as dependable as the edge cases you designed.

---

## Try it Yourself

**Scenario:** You have written a function `is_even(number)` that should return `True` if an integer is even, and `False` if it is odd.

```python
def is_even(number):
    return number % 2 == 0
```

Write automated `assert` statements covering:
- (a) A happy path test for an even number.
- (b) A happy path test for an odd number.
- (c) An edge case test for zero (`0` is mathematically even).
- (d) An edge case test for a negative even number.

```python
# (a) Happy path for an even number
assert is_even(4) == True

# (b) Happy path for an odd number
assert is_even(7) == False

# (c) Edge case for zero
assert is_even(0) == True

# (d) Edge case for negative even number
assert is_even(-6) == True

print("All is_even tests passed successfully!")
```
```text
All is_even tests passed successfully!
```

---

## Common Mistakes

- **Relying Only on `print()`:** Manually reading terminal output is error-prone and time-consuming. Use automated `assert` statements so tests self-verify.
- **Assuming Tests Prove Complete Correctness:** Passing tests only verifies the inputs you provided. Always brainstorm hidden corner cases before submitting.
- **Skipping the Desk Check:** Running code repeatedly without dry running the logic on paper often turns debugging into blind guessing.

---

## Key Takeaway

Never submit code without testing it first. Use the **dry run** technique to trace logic and catch off-by-one bugs on paper before running code. Automate your testing using Python's `assert` keyword—the same foundation powering `pytest` from Semester 1—to test both standard **happy path** inputs and critical **edge cases**. Remember that tests prove your code works for the cases you wrote, so thorough edge case design is essential.

---

## References

- [Python Documentation: The assert Statement](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement)
- [pytest Documentation: Assertions](https://docs.pytest.org/en/stable/how-to/assert.html)
