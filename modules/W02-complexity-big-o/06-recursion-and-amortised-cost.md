# Recursion Complexity: Call Stack, Limits, and Branching

---

## Learning Objectives

By the end of this topic, you will be able to:

- Analyze the **Time Complexity** of recursive algorithms by counting total recursive function calls.
- Analyze the **Auxiliary Space Complexity** of recursion by measuring the depth of the **Call Stack**.
- Explain Python's default **recursion limit of approximately 1,000 calls** and interpret `RecursionError`.
- Diagram a recursive call tree for **branching recursion** (e.g. naive Fibonacci) to demonstrate why it exhibits exponential **$O(2^N)$** time complexity.
- Differentiate between the exponential time ($O(2^N)$) and linear space ($O(N)$) of a binary recursion tree.

---

## Overview

Up to this point, our complexity analysis has examined iterative loops (`for` and `while`). But what happens when an algorithm uses **recursion**—when a function solves a problem by calling copies of itself with smaller inputs?

Recursion introduces unique complexity dynamics. In particular, recursive functions consume memory silently through the computer's **Call Stack**, even when no explicit lists or data structures are created in code. Furthermore, when a recursive function makes more than one self-call per invocation (**branching recursion**), the execution time can explode exponentially.

In this lesson, we demystify the time and space complexity of recursive functions and examine Python's built-in recursion safety boundaries.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Recursion** | A problem-solving method where a function calls itself to solve smaller subproblems until reaching a base case. |
| **Call Stack** | An internal memory structure managed by the operating system/interpreter that stores the execution state (variables, return address) of active, paused functions. |
| **Stack Frame** | A block of memory pushed onto the call stack for each individual function invocation. |
| **Recursion Limit** | A safety threshold in Python (default $\approx 1,000$) preventing infinite recursion from crashing system memory. |
| **Branching Recursion** | A recursive structure where a single function call spawns two or more subsequent recursive calls, forming a recursion tree. |

---

## 1. Linear Recursion and the Call Stack

Consider a recursive function that calculates the sum of numbers from $N$ down to 1:

```python
def sum_recursive(n):
    if n <= 1:
        return 1
    return n + sum_recursive(n - 1)
```

### Time Complexity: $O(N)$
To find the time complexity, count the total number of function invocations:
- `sum_recursive(5)` calls `sum_recursive(4)` $\dots$ down to `sum_recursive(1)`.
- For input $N$, exactly $N$ function calls occur. Each call performs $O(1)$ arithmetic.
- Total Time Complexity: **$O(N)$**.

### Space Complexity: The Hidden Call Stack — $O(N)$
Notice that `sum_recursive` does not create any lists, sets, or dictionaries. Does it have $O(1)$ auxiliary space? **No.**

When `sum_recursive(5)` calls `sum_recursive(4)`, Python cannot discard `sum_recursive(5)`. It must pause `sum_recursive(5)` and remember that it still needs to add `5` to the eventual return value. 

To remember this, Python pushes a **stack frame** onto the internal **Call Stack**:

```text
┌───────────────────────────────────────┐  ▲
│  sum_recursive(1) -> returns 1        │  │ Call Stack Depth = 5
├───────────────────────────────────────┤  │
│  sum_recursive(2) -> waiting for 1    │  │ Memory consumed scales
├───────────────────────────────────────┤  │ directly with N:
│  sum_recursive(3) -> waiting for 2    │  │ O(N) Auxiliary Space!
├───────────────────────────────────────┤  │
│  sum_recursive(4) -> waiting for 3    │  │
├───────────────────────────────────────┤  │
│  sum_recursive(5) -> waiting for 4    │  │
└───────────────────────────────────────┘  ▼
```

Because there are $N$ paused stack frames simultaneously resident in RAM at the deepest point of recursion, the **Auxiliary Space Complexity is $O(N)$**.

---

## 2. Python's Recursion Limit: About 1,000 Calls

Because each stack frame consumes physical memory, unbounded recursion would eventually exhaust RAM and crash the Python interpreter with a fatal operating system segmentation fault.

To protect against this, Python enforces a strict **recursion limit of approximately 1,000 calls** (accessible via `sys.getrecursionlimit()`):

```python
import sys

print("Python recursion limit:", sys.getrecursionlimit())  # Typically 1000

def infinite_recurse(step):
    return infinite_recurse(step + 1)

# infinite_recurse(1)
# Raises: RecursionError: maximum recursion depth exceeded while calling a Python object
```

If your problem constraint specifies $N = 10^5$, a simple recursive algorithm will crash with a **Runtime Error (`RecursionError`)** on any online grading platform. You must rewrite the solution iteratively using a loop or use an explicit data structure.

---

## 3. Branching Recursion: The Exponential $O(2^N)$ Explosion

In linear recursion, each function call makes at most **one** recursive call. But what happens when a function calls itself **twice**?

The classic example is naive calculation of Fibonacci numbers ($F_n = F_{n-1} + F_{n-2}$):

```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)
```

### The Recursion Tree
When we call `fibonacci(4)`, it spawns two sub-calls, each of which spawns two more, forming a binary tree:

```text
                         fib(4)
                    /              \
               fib(3)              fib(2)
              /      \            /      \
          fib(2)    fib(1)     fib(1)    fib(0)
         /      \
      fib(1)   fib(0)
```

Let's count the number of function calls at each level of the tree:
* Level 0: $2^0 = 1$ call
* Level 1: $2^1 = 2$ calls
* Level 2: $2^2 = 4$ calls
* Level $k$: $2^k$ calls

For an input of size $N$, the maximum depth of the tree is $N$. The total number of nodes (function calls) across all levels is approximately:
$$1 + 2 + 4 + 8 + \dots + 2^N = 2^{N+1} - 1 \approx 2^N$$

Because the number of operations doubles with every single increment of $N$, the Time Complexity is **Exponential: $O(2^N)$**.
* At $N = 10 \rightarrow \approx 1,000$ operations.
* At $N = 30 \rightarrow \approx 1,000,000,000$ operations.
* At $N = 50 \rightarrow \approx 10^{15}$ operations (takes weeks to compute!).

### Space Complexity of Branching Recursion: $O(N)$
Does `fibonacci(N)` use $O(2^N)$ memory? **No.**

The computer executes recursive trees using depth-first traversal: it dives down one path to the bottom, pops completed frames off the call stack, and only then dives down the next branch. 

The maximum number of stack frames stored in memory at any single moment is equal to the **maximum height of the tree**, which is $N$. Therefore, the Auxiliary Space Complexity is **$O(N)$**.

---

## Try it Yourself

**Scenario:** Analyze the recursive function below.

```python
def print_binary_paths(n, path=""):
    if n == 0:
        print(path)
        return
    print_binary_paths(n - 1, path + "0")
    print_binary_paths(n - 1, path + "1")
```

**(a) What is the Time Complexity of this function?**
*Answer:* **$O(2^N)$**. At each step, the function branches into two recursive calls, creating a binary recursion tree of depth $N$ with $2^N$ total leaves.

**(b) What is the Auxiliary Space Complexity?**
*Answer:* **$O(N)$**. The call stack grows only to the maximum depth of the tree ($N$ frames). (Note: String slicing/concatenation of length up to $N$ also uses at most $O(N)$ space per branch).

---

## Common Mistakes

- **Ignoring the Call Stack in Space Complexity:** Assuming that avoiding lists means an algorithm has $O(1)$ space. Every recursive call level consumes memory on the Call Stack.
- **Forgetting Python's Recursion Limit:** Attempting to recurse $10^5$ times in Python. The interpreter will halt with `RecursionError` around call 1,000.
- **Confusing Time and Space in Branching Recursion:** Assuming $O(2^N)$ time requires $O(2^N)$ space. Because stack frames are reclaimed as branches finish, the space is only proportional to the tree depth ($O(N)$).

---

## Key Takeaway

Recursive complexity is governed by two pillars: the total number of calls determines **Time Complexity**, and the maximum depth of the active **Call Stack** determines **Auxiliary Space Complexity**. Linear recursion executes $N$ calls with $O(N)$ stack space, bounded by Python's built-in limit of approximately 1,000 frames. Branching recursion (like naive Fibonacci) doubles operations at each depth level, resulting in an exponential $O(2^N)$ time complexity while maintaining $O(N)$ maximum stack depth.

---

## References

- [Python Documentation: sys.getrecursionlimit](https://docs.python.org/3/library/sys.html#sys.getrecursionlimit)
- [MIT OpenCourseWare: Recursion and Tree Traversal Complexity](https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/)
