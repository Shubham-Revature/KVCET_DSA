# Recursion Mechanics

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define **Recursion** as a computational problem-solving technique where a function calls itself with a smaller input.
- Explain the role of the **Call Stack** in managing active recursive function frames and local variable environments.
- Formulate the two mandatory components of every recursive algorithm: the **Base Case** and the **Recursive Case**.
- Trace the step-by-step execution and return values of linear recursive functions such as `factorial` and `countdown`.
- Identify and prevent recursion hazards including missing base cases, non-terminating branches, and Python's `RecursionError`.

---

## Overview

Recursion is one of the foundational patterns in computer science. While it is sometimes perceived as mysterious or difficult to debug, recursion relies on standard, deterministic computer architecture: the **Call Stack** (which we studied in Week 6).

Whenever a function calls itself, the computer pauses the current function frame, saves its state onto the call stack, and initiates a new instance of the function with modified arguments. In this topic, we unpack how linear recursion executes in memory, examine how base cases prevent stack overflow, and trace how return values propagate back up the stack.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Recursion** | A technique where a function solves a problem by calling itself with smaller sub-instances of the same problem. |
| **Base Case** | The explicit stopping condition that returns a value directly without making further recursive calls. |
| **Recursive Case** | The execution branch where the function calls itself with an input that progresses closer to the base case. |
| **Call Stack** | The internal LIFO stack that the runtime environment uses to manage active function frames and return addresses. |
| **RecursionError** | The exception raised by CPython when the call stack exceeds the predefined recursion depth limit (~1,000 frames). |

---

## 1. What is Recursion?

In programming, **Recursion** occurs when a function calls itself to solve a smaller piece of the original problem.

Instead of using iterative structures (such as `for` or `while` loops) to repeat an action, a recursive function delegates smaller portions of the workload to new invocations of itself until it reaches a trivial state that can be solved immediately.

Every valid recursive function must possess two essential components:
1. **The Base Case:** The terminating condition that produces an answer without further recursion.
2. **The Recursive Case:** The logic that divides or reduces the problem and invokes the function on the smaller input.

---

## 2. The Two Golden Rules of Recursion

### Rule 1: The Base Case (The Stopping Condition)
If a function repeatedly calls itself without an exit condition, it will continue indefinitely until the execution environment intervenes. 

In CPython, the runtime environment protects your operating system from exhausting physical memory by setting a recursion depth limit (typically 1,000 frames). When this limit is breached, Python immediately halts execution and raises a `RecursionError: maximum recursion depth exceeded`. 

The **Base Case** is an explicit conditional check (usually an `if` statement at the very beginning of the function) that detects when the smallest subproblem has been reached and returns an answer directly.

### Rule 2: The Recursive Case (Moving Toward the Base Case)
Every recursive call must strictly modify the argument so that it moves closer to the base case. If your base case checks for $n \le 1$, and your function begins at $n = 5$, subsequent recursive calls must pass $n - 1$ (or a smaller fraction of $n$). Calling the function with the same argument repeatedly results in infinite recursion.

---

## 3. The Call Stack in Memory

Let us trace a recursive function that calculates the factorial of a non-negative integer ($n! = n \times (n - 1) \times \dots \times 1$, with $0! = 1$).

```python
def factorial(n: int) -> int:
    """Calculates n! recursively for any non-negative integer n."""
    # 1. Base Case: handles both 0! = 1 and 1! = 1
    if n <= 1:
        return 1
        
    # 2. Recursive Case: progress toward base case by passing n - 1
    return n * factorial(n - 1)
```

### Memory Trace for `factorial(3)`
CPython manages active functions using an internal **Call Stack** operating on LIFO (Last-In, First-Out) rules:

```text
Step 1: factorial(3) called.
        Needs: 3 * factorial(2). Pauses factorial(3); pushes frame onto Call Stack.

Step 2: factorial(2) called.
        Needs: 2 * factorial(1). Pauses factorial(2); pushes frame onto Call Stack.

Step 3: factorial(1) called.
        Hits Base Case: (n <= 1) -> returns 1 immediately. Pops frame.

Step 4: factorial(2) un-pauses.
        Receives 1 from factorial(1). Computes 2 * 1 = 2. Returns 2. Pops frame.

Step 5: factorial(3) un-pauses.
        Receives 2 from factorial(2). Computes 3 * 2 = 6. Returns 6. Pops frame.
        Call Stack is empty; final answer is 6.
```

```text
[Call Stack Evolution]
   Push:                     Pop & Return:
┌──────────────┐          ┌──────────────┐
│ factorial(1) │ (n=1)    │ returns 1    │ ---> pops
├──────────────┤          ├──────────────┤
│ factorial(2) │ (n=2)    │ returns 2    │ ---> pops
├──────────────┤          ├──────────────┤
│ factorial(3) │ (n=3)    │ returns 6    │ ---> pops (final answer)
└──────────────┘          └──────────────┘
```

---

## Try it Yourself

**Scenario:** Implement a recursive countdown timer that prints integers from $n$ down to 1, followed by `"Liftoff!"`.

*Specification:*
1. Define `countdown(n)`.
2. **Base Case:** If $n \le 0$, print `"Liftoff!"` and return.
3. **Recursive Case:** Print $n$, then call `countdown(n - 1)`.

```python
def countdown(n: int) -> None:
    if n <= 0:
        print("Liftoff!")
        return

    print(n)
    countdown(n - 1)


# Demonstration
countdown(3)

# Unit assertions on factorial
assert factorial(0) == 1   # Handled correctly by n <= 1
assert factorial(1) == 1
assert factorial(3) == 6
assert factorial(5) == 120
print("Factorial and countdown assertions passed successfully!")
```
```text
3
2
1
Liftoff!
Factorial and countdown assertions passed successfully!
```

---

## Common Mistakes

- **Incorrect Base Case Boundary:** Writing `if n == 1:` fails when the function is called with `0` (`factorial(0)` would recurse to `-1, -2, \dots` until hitting `RecursionError`). Always guard non-negative domains with `if n <= 1:`.
- **Forgetting the `return` Keyword:** If you write `n * factorial(n - 1)` without `return`, the inner call computes its value at the bottom of the stack, but the outer frame returns `None`.
- **Exceeding Python's Recursion Limit:** Deep linear recursion (e.g. $N > 1,000$) runs out of stack frames in CPython. For linear repetitive counting over large datasets, an iterative loop is preferred because it uses $O(1)$ auxiliary stack space.

---

## Key Takeaway

A **recursive function** solves a problem by invoking itself with smaller sub-problems. Every valid recursive implementation must provide an explicit **Base Case** to terminate execution and a **Recursive Case** that steadily moves toward that base case. The runtime manages active recursive calls using the **Call Stack**, resuming paused execution frames once deeper calls return their computed values.

---

## References

- [GeeksforGeeks: Recursion in Python](https://www.geeksforgeeks.org/recursion-in-python/)
- [Python Documentation: sys.getrecursionlimit](https://docs.python.org/3/library/sys.html#sys.getrecursionlimit)
