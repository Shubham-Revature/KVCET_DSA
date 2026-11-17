# Memoisation (Caching)

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define **Memoisation** as a top-down caching strategy that stores the results of expensive function calls.
- Identify the computational conditions that justify memoisation: **Overlapping Sub-problems** and **Deterministic Output**.
- Implement manual memoisation in Python using an auxiliary dictionary (`memo`).
- Apply Python's standard library decorator `from functools import lru_cache` to automate recursive caching.
- Contrast exponential $O(2^N)$ tree recursion with linear $O(N)$ memoised execution.
- Understand memoisation as a preview of the broader Dynamic Programming paradigm developed in Week 14.

---

## Overview

In the previous lesson, we observed that naive Tree Recursion computes identical subproblems repeatedly, inflating computational cost to $O(2^N)$ exponential time.

To eliminate this redundancy, we introduce **Memoisation**—an optimization strategy that gives our recursive function a memory. By recording each computed answer in an auxiliary data structure (such as a dictionary), any subsequent request for the same subproblem is answered instantly in $O(1)$ lookup time.

> **Curriculum Note:** This lesson serves as an introductory preview of top-down caching. In **Week 14 (Dynamic Programming)**, we will build comprehensively on this foundation, studying state-transition equations, memoisation vs. bottom-up tabulation, and space optimization.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Memoisation** | An optimization technique where the results of deterministic function calls are cached for instant reuse upon identical inputs. |
| **Overlapping Sub-problems** | A structural property where recursive execution trees evaluate the exact same subproblem instances repeatedly. |
| **Lookup Cache (`memo`)** | A dictionary or array used to store input-output pairs during recursive execution. |
| **`@lru_cache`** | A Python decorator from `functools` that automatically adds a Least Recently Used cache to a function. |
| **Pruning** | Skipping entire branches of a recursion tree because the answer is already available in cache. |

---

## 1. What is Memoisation?

The term **Memoisation** originates from the Latin word *memorandum* ("to be remembered"). 

The core operational principle is straightforward: **Never calculate the answer to an identical subproblem twice.**

When a function is called with argument `n`:
1. **Check Cache:** Does `n` already exist in our cache? If yes, return the saved result in $O(1)$ time.
2. **Compute:** If `n` is not in cache, compute the result via the standard recursive formula.
3. **Store:** Before returning, save the computed result into the cache under key `n`.

---

## 2. Implementing Manual Memoisation

To memoise our recursive Fibonacci function, we pass a dictionary `memo` across recursive invocations.

```python
def fib_memo(n: int, memo: dict = None) -> int:
    """
    Computes the nth Fibonacci number using top-down memoisation.
    Time Complexity: O(N)
    Space Complexity: O(N) auxiliary stack and dictionary space.
    """
    # 1. Initialize the memo dictionary on the top-level call
    if memo is None:
        memo = {}

    # 2. CHECK: Return previously saved result if available
    if n in memo:
        return memo[n]

    # Standard Base Cases
    if n == 0:
        return 0
    if n == 1:
        return 1

    # 3. COMPUTE and 4. STORE in the memo dictionary
    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    
    return memo[n]
```

### Why Does Time Complexity Drop to $O(N)$?
In the naive version, evaluating `fib(4)` generated 9 function calls because `fib(2)` and `fib(1)` were duplicated. 

With memoisation:
- The function computes `fib(0)`, `fib(1)`, `fib(2)`, $\dots$, `fib(n)` **exactly once**.
- Whenever a duplicate branch is encountered, it is pruned immediately in $O(1)$ dictionary lookup time.
- The total number of computations drops from an exponential $O(2^N)$ down to a predictable **$O(N)$ Linear Time**.

---

## 3. Automated Memoisation with `functools.lru_cache`

Python provides a built-in standard library module that automates recursive caching without requiring manual dictionary plumbing:

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_cached(n: int) -> int:
    """Computes nth Fibonacci number with automated CPython caching."""
    if n == 0:
        return 0
    if n == 1:
        return 1
    return fib_cached(n - 1) + fib_cached(n - 2)
```

The `@lru_cache(maxsize=None)` decorator transparently intercepts function calls, checks an internal hash table, and memoises return values automatically.

---

## Try it Yourself

**Scenario:** Let us compare call counts between naive Fibonacci and our memoised version to measure optimization efficiency directly.

```python
from functools import lru_cache

call_count = 0

def fib_memo_traced(n: int, memo: dict = None) -> int:
    global call_count
    call_count += 1
    
    if memo is None:
        memo = {}
        
    if n in memo:
        return memo[n]
        
    if n == 0:
        return 0
    if n == 1:
        return 1
        
    memo[n] = fib_memo_traced(n - 1, memo) + fib_memo_traced(n - 2, memo)
    return memo[n]


# Test for n = 10
call_count = 0
ans_10 = fib_memo_traced(10)
assert ans_10 == 55
assert call_count == 19   # Down from 177 naive calls!
print(f"fib_memo(10) = {ans_10} evaluated in {call_count} calls.")

# Test for n = 50
call_count = 0
ans_50 = fib_memo_traced(50)
assert ans_50 == 12586269025
assert call_count == 99   # Naive would require ~40 billion calls!
print(f"fib_memo(50) = {ans_50} evaluated in {call_count} calls.")

# Test standard library decorator
@lru_cache(maxsize=None)
def fib_auto(n: int) -> int:
    if n <= 1:
        return n
    return fib_auto(n - 1) + fib_auto(n - 2)

assert fib_auto(50) == 12586269025
print("lru_cache decorator computed fib(50) instantly!")
```
```text
fib_memo(10) = 55 evaluated in 19 calls.
fib_memo(50) = 12586269025 evaluated in 99 calls.
lru_cache decorator computed fib(50) instantly!
```

---

## Common Mistakes

- **The Mutable Default Argument Trap:** Never write `def fib(n, memo={}):`. In Python, default dictionary arguments are evaluated once at function definition time, not at invocation time. All subsequent calls across your application would share the same dictionary instance, leading to state contamination. Always write `memo: dict = None` and initialize `if memo is None: memo = {}`.
- **Memoising Non-Deterministic Functions:** Memoisation assumes that calling `f(x)` will *always* return the identical output for argument `x`. If a function reads a random number, depends on time, or queries mutable external state, memoisation will produce stale or incorrect results.
- **Neglecting Space Complexity:** While memoisation reduces time complexity to $O(N)$, it requires $O(N)$ auxiliary memory to store cached key-value pairs plus $O(N)$ call stack frames. In Week 14, we will learn how bottom-up tabulation can often optimize space down to $O(1)$.

---

## Key Takeaway

When recursive problems exhibit **overlapping subproblems**, **Memoisation** eliminates redundant computation by caching previously resolved values in an auxiliary dictionary or via `functools.lru_cache`. This reduces execution time from exponential $O(2^N)$ down to linear $O(N)$, establishing the top-down conceptual foundation for Dynamic Programming.

---

## References

- [Python Documentation: functools.lru_cache](https://docs.python.org/3/library/functools.html#functools.lru_cache)
- [GeeksforGeeks: Memoization Technique](https://www.geeksforgeeks.org/memoization-1d-2d-and-3d/)
