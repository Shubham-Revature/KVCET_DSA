# Top-Down Dynamic Programming: Memoization and Recursion with Caching

---

## Learning Objectives

By the end of this topic, you will be able to:

- Formalize the architecture of **Top-Down Dynamic Programming** (Recursion combined with Memoization).
- Trace how top-down memoization achieves **lazy evaluation**, exploring only the reachable subproblem states rather than the entire state space.
- Implement explicit memoization using both pre-allocated arrays (for dense $1\text{D}$ integer states) and hash tables (for sparse or multi-parameter states).
- Leverage Python's standard library decorators (`@functools.lru_cache` and `@functools.cache`), analyzing their internal mechanics, caching semantics, and limitations.
- Diagnose and manage the physical constraints of the Python call stack, including `sys.getrecursionlimit()`, `RecursionError`, and stack frame memory consumption.
- Solve canonical interview problems using top-down memoization: **Min Cost Climbing Stairs** and **Decode Ways**, validating correctness with comprehensive unit test assertions.

---

## Overview

In [Week 7 (Recursion & Backtracking)](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W07-recursion-backtracking/03-memoisation.md), we introduced the intuition behind caching repeated computations. We now elevate memoization into a formal algorithmic paradigm: **Top-Down Dynamic Programming**.

The term **Top-Down** describes the execution trajectory of the algorithm:
1. We invoke the solver with the **original, full-scale problem** at the "top" of the conceptual hierarchy (e.g., solve for index $N$ or a full string of length $L$).
2. The function recursively requests the answers to smaller subproblems (e.g., $N - 1, N - 2$).
3. As the recursion unwinds, solutions are returned up the call tree.
4. Crucially, before returning from any subproblem, the function writes the computed result into a **memoization table** (a hash map or array). If any subsequent branch requires that exact same state, the function intercepts the call and returns the cached answer in $O(1)$ time without making further recursive calls.

Top-down dynamic programming is often the most intuitive approach to implement because its code directly mirrors the mathematical recurrence relation. However, it carries physical limitations: every recursive call consumes a stack frame in system memory, making it vulnerable to stack overflow when subproblem chains grow deep.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Top-Down DP** | A dynamic programming strategy that decomposes the original problem recursively from top to bottom, caching subproblem solutions as they return. |
| **Memoization** | An optimization technique that speeds up programs by storing the results of expensive function calls and returning the cached result when the same inputs recur. |
| **Memo Table** | The data structure (array or hash table) used to store the computed results indexed by state parameters. |
| **Lazy Evaluation** | Computing only the subproblem states that are strictly necessary to answer the original problem query, skipping unreachable states. |
| **Cache Hit / Miss** | A *cache hit* occurs when the requested state is already present in the memo table ($O(1)$ return); a *cache miss* requires recursive computation. |
| **Recursion Depth Limit** | The maximum number of simultaneous call frames allowed on the Python interpreter stack (default: 1,000), enforced by `sys.getrecursionlimit()`. |
| **`@lru_cache`** | Python's standard library decorator (`functools`) that automatically caches function returns based on argument tuples using a Least Recently Used eviction policy. |

---

## 1. The Anatomy of Top-Down Memoization

The top-down recipe transforms any recursive formulation into dynamic programming through a standard 3-part blueprint:

```mermaid
flowchart TD
    Start["Call solve(state)"] --> Check{"Is state in memo?"}
    Check -- Yes (Cache Hit) --> ReturnCached["Return memo[state] in O(1)"]
    Check -- No (Cache Miss) --> BaseCheck{"Is base case?"}
    BaseCheck -- Yes --> SetBase["result = base_value"]
    BaseCheck -- No --> Recurse["Compute result from solve(smaller_states)"]
    SetBase --> Store["memo[state] = result"]
    Recurse --> Store
    Store --> ReturnResult["Return result"]
```

### The Standard Code Blueprint

```python
def solve_top_down(state, memo=None):
    if memo is None:
        memo = {}
        
    # 1. Check cache (Cache Hit)
    if state in memo:
        return memo[state]
        
    # 2. Base Cases
    if is_base_case(state):
        return base_case_value(state)
        
    # 3. Recurrence: Compute from smaller subproblems (Cache Miss)
    result = combine(solve_top_down(sub_state, memo) for sub_state in get_transitions(state))
    
    # 4. Save to memo table before returning
    memo[state] = result
    return result
```

### Why Top-Down Uses "Lazy Evaluation"

A major advantage of the top-down approach is **lazy evaluation**: it only computes subproblems that are actually reachable from the starting state.

Consider a 2D problem on an $M \times N$ grid where certain cells are blocked by obstacles:
- **Bottom-Up Tabulation** typically allocates an $M \times N$ matrix and loops through all $M \times N$ cells sequentially, regardless of whether a cell is actually reachable from the origin.
- **Top-Down Memoization** only visits cells along valid paths. If half the grid is cut off behind a wall of obstacles, the top-down recursion never evaluates those unreachable states, saving substantial computation time and memory.

---

## 2. Implementing Explicit Memoization: Array vs. Hash Table

When storing computed states, you have two primary choices:

### Option A: Pre-allocated List / Array (Fastest for Dense 1D States)
If the state is a single integer index ranging from $0$ to $N$, a pre-allocated Python list initialized with a sentinel value (such as `-1` or `None`) is optimal.

```python
def fib_array_memo(n: int) -> int:
    # Allocate memo array of size n + 1
    memo = [-1] * (n + 1)
    
    def helper(k: int) -> int:
        if k <= 0:
            return 0
        if k == 1:
            return 1
        if memo[k] != -1:
            return memo[k]
            
        memo[k] = helper(k - 1) + helper(k - 2)
        return memo[k]
        
    return helper(n)
```
- **Time Overhead:** Directly indexes `memo[k]` via array pointer arithmetic ($O(1)$ with low constant factor).
- **Space Overhead:** Exactly $O(N)$ contiguous memory.

### Option B: Hash Table / Dictionary (Most Flexible for Multi-Variable States)
If the state consists of multiple parameters (e.g., `(index, remaining_capacity)`), a hash map (`dict`) with tuple keys is standard:

```python
def knapsack_memo(weights, values, capacity):
    memo = {}  # key: (index, remaining_capacity)
    
    def helper(i: int, rem_cap: int) -> int:
        if i >= len(weights) or rem_cap <= 0:
            return 0
        state = (i, rem_cap)
        if state in memo:
            return memo[state]
            
        # Decision: Skip item i vs. Take item i
        skip = helper(i + 1, rem_cap)
        take = 0
        if weights[i] <= rem_cap:
            take = values[i] + helper(i + 1, rem_cap - weights[i])
            
        memo[state] = max(skip, take)
        return memo[state]
        
    return helper(0, capacity)
```
- **Flexibility:** Only allocates space for the specific `(i, rem_cap)` combinations that are actually visited.

---

## 3. Built-in Python Caching: `@functools.lru_cache`

Python provides first-class support for function memoization in its standard `functools` module via `@lru_cache` and `@cache`.

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_decorator(n: int) -> int:
    if n <= 0:
        return 0
    if n == 1:
        return 1
    return fib_decorator(n - 1) + fib_decorator(n - 2)
```

### Critical Rules When Using `@lru_cache`

1. **Always Set `maxsize=None` in Competitive Programming / DSA:**
   By default, `@lru_cache(maxsize=128)` only keeps the 128 most recently used return values. For DP problems where $N > 128$, older subproblem answers will be evicted from the cache, causing silent exponential recomputations! Always pass `maxsize=None` (or use `@functools.cache` in Python 3.9+) to permit unbounded caching.
2. **All Arguments Must Be Hashable:**
   Python uses a dictionary under the hood where the function arguments form the key. Passing mutable arguments (such as `list` or `set`) will raise a `TypeError: unhashable type: 'list'`. Convert lists to immutable `tuple`s before passing them to cached functions.
3. **Inspect Cache Statistics:**
   You can inspect cache efficiency using `fib_decorator.cache_info()`:
   ```text
   CacheInfo(hits=48, misses=51, maxsize=None, currsize=51)
   ```
   For $N = 50$, exactly 51 states were computed (misses), and 48 were retrieved from the cache (hits)!

---

## 4. The Achilles' Heel of Top-Down: Recursion Call Stack Limits

While top-down DP is elegant and intuitive, it suffers from a fundamental systems-level constraint: **the hardware and interpreter call stack**.

Every time a function calls itself, the operating system allocates a **stack frame** storing:
- Return address (program counter).
- Local variables and arguments.
- Frame pointer and register states.

### The Python Recursion Limit

To protect against unbounded recursion and C-level stack overflows, Python enforces an internal recursion depth limit:

```python
import sys
print(sys.getrecursionlimit())  # Typically 1000 in standard CPython
```

If your DP state graph requires a dependency chain deeper than 1,000 calls (for instance, solving `fib(2000)` or a linear array problem of size $10,000$), Python will immediately terminate execution:

```text
RecursionError: maximum recursion depth exceeded while calling a Python object
```

### Can We Just Increase `sys.setrecursionlimit()`?

```python
import sys
sys.setrecursionlimit(200000)
```

While increasing the limit allows deeper recursion for competitive programming on Linux, it is dangerous in production:
1. Each stack frame consumes memory. A stack depth of $100,000$ can consume tens of megabytes of stack memory.
2. If the OS thread stack size (typically 1MB to 8MB) is exceeded, Python will **crash hard** with a native Segmentation Fault (`SIGSEGV`), bypassing Python's exception handling entirely.

**Key Rule:** For linear state problems where $N \ge 10^4$, **Bottom-Up Tabulation (File 04)** is mandatory to eliminate stack overflow risk.

---

## 5. Problem 1: Min Cost Climbing Stairs

Let us apply top-down DP to a classic problem with cost evaluation.

### Problem Statement
You are given an integer array `cost` where `cost[i]` is the cost of stepping on the $i$-th stair. Once you pay the cost, you can climb either **1 step or 2 steps**.
You can start your journey at either **index 0 or index 1**.
Return the **minimum cost** to reach the top of the staircase (which is located at index $N$, past the end of the array).

### 4-Step Formulation
1. **State:** Let $f(i)$ = minimum cost to reach the top starting from stair $i$.
2. **Transition:** From stair $i$, you can pay $cost[i]$ and move to $i + 1$ or $i + 2$:
   $$f(i) = cost[i] + \min(f(i + 1), f(i + 2))$$
3. **Base Cases:**
   - $f(N) = 0$ (Already at the top; 0 cost).
   - $f(N + 1) = 0$ (Overshot the top; 0 cost).
4. **Answer:** Since you can start at index 0 or index 1:
   $$\text{Answer} = \min(f(0), f(1))$$

---

## 6. Problem 2: Decode Ways

### Problem Statement
A message containing letters from `A-Z` can be encoded into numbers using the mapping:
`'A' -> "1"`, `'B' -> "2"`, ..., `'Z' -> "26"`.

Given a string `s` containing only digits, return the **number of ways** to decode it.

### Tricky Edge Cases
- Leading zero: `"0"` cannot be decoded into any letter. If a subproblem begins with `'0'`, there are 0 valid decodings from that position.
- Two-digit groupings: A pair of digits $s[i:i+2]$ is valid if and only if it represents a value between $10$ and $26$.

### Recurrence
Let $f(i)$ be the number of ways to decode the substring starting at index $i$:
- If $s[i] == '0' \implies f(i) = 0$.
- Single digit choice: Take 1 digit $s[i]$ ($1 \le s[i] \le 9$) $\implies$ contribute $f(i + 1)$.
- Two digit choice: If $i + 1 < \text{len}(s)$ and $10 \le \text{int}(s[i:i+2]) \le 26$ $\implies$ contribute $f(i + 2)$.
$$f(i) = f(i + 1) + (\text{if valid } s[i:i+2] \text{ then } f(i + 2) \text{ else } 0)$$
Base Case: $f(\text{len}(s)) = 1$ (An empty suffix represents 1 valid completed decoding).

---

## 7. Python Implementation & Verification

The following production-ready module implements top-down dynamic programming across array-based memoization, dictionary memoization, and `@lru_cache`, accompanied by exhaustive unit assertions.

```python
"""
Top-Down Dynamic Programming (Memoization) Implementations and Assertions
File: 03-memoisation-top-down.md
"""

from functools import lru_cache
from typing import Dict, List, Optional


# =====================================================================
# 1. Min Cost Climbing Stairs (Top-Down)
# =====================================================================

def min_cost_climbing_stairs_explicit(cost: List[int]) -> int:
    """
    Computes minimum cost to reach the top using explicit array memoization.
    
    Time Complexity:  O(N)
    Space Complexity: O(N) recursion stack and memo table
    """
    n = len(cost)
    if n == 0:
        return 0
    if n == 1:
        return cost[0]

    memo: List[int] = [-1] * (n + 2)

    def dp(i: int) -> int:
        if i >= n:
            return 0
        if memo[i] != -1:
            return memo[i]

        take_one = dp(i + 1)
        take_two = dp(i + 2)
        memo[i] = cost[i] + min(take_one, take_two)
        return memo[i]

    # Can start at either index 0 or index 1
    return min(dp(0), dp(1))


def min_cost_climbing_stairs_lru(cost: List[int]) -> int:
    """Same logic implemented using @lru_cache."""
    n = len(cost)
    if n == 0:
        return 0

    @lru_cache(maxsize=None)
    def dp(i: int) -> int:
        if i >= n:
            return 0
        return cost[i] + min(dp(i + 1), dp(i + 2))

    return min(dp(0), dp(1))


# =====================================================================
# 2. Decode Ways (Top-Down with Dict Memoization)
# =====================================================================

def num_decodings_memo(s: str) -> int:
    """
    Counts the number of valid decodings for digit string s.
    
    Time Complexity:  O(N) where N is length of string
    Space Complexity: O(N) recursion stack and hash table
    """
    if not s:
        return 0

    memo: Dict[int, int] = {}
    n = len(s)

    def dp(i: int) -> int:
        # Base case: successfully parsed to the end
        if i == n:
            return 1
        
        # Leading zero cannot be mapped to any letter ('A'-'Z')
        if s[i] == '0':
            return 0
            
        if i in memo:
            return memo[i]

        # Choice 1: Decode single digit s[i]
        ways = dp(i + 1)

        # Choice 2: Decode two digits s[i:i+2] if valid (10 to 26)
        if i + 1 < n:
            two_digit = int(s[i:i+2])
            if 10 <= two_digit <= 26:
                ways += dp(i + 2)

        memo[i] = ways
        return ways

    return dp(0)


# =====================================================================
# 3. Comprehensive Unit Test Assertions
# =====================================================================

def test_min_cost_climbing_stairs() -> None:
    # Example 1: cost = [10, 15, 20]
    # Start at index 1 (cost 15), climb 2 steps to reach the top. Total = 15.
    c1 = [10, 15, 20]
    assert min_cost_climbing_stairs_explicit(c1) == 15
    assert min_cost_climbing_stairs_lru(c1) == 15

    # Example 2: cost = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]
    # Path: index 0 (1) -> 2 (1) -> 4 (1) -> 6 (1) -> 7 (1) -> 9 (1) -> top. Total = 6.
    c2 = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]
    assert min_cost_climbing_stairs_explicit(c2) == 6
    assert min_cost_climbing_stairs_lru(c2) == 6

    # Edge cases: 2 steps
    assert min_cost_climbing_stairs_explicit([5, 10]) == 5
    assert min_cost_climbing_stairs_lru([5, 10]) == 5

    # All identical costs
    assert min_cost_climbing_stairs_explicit([2, 2, 2, 2]) == 4  # 0->2->top (2+2) or 1->3->top (2+2)


def test_num_decodings() -> None:
    # Standard examples
    # "12" -> "AB" (1, 2) or "L" (12) -> 2 ways
    assert num_decodings_memo("12") == 2

    # "226" -> "BZ" (2, 26), "VF" (22, 6), "BBF" (2, 2, 6) -> 3 ways
    assert num_decodings_memo("226") == 3

    # Leading zero cases: invalid single character
    assert num_decodings_memo("0") == 0
    assert num_decodings_memo("06") == 0

    # Embedded zero cases: "10" is valid ("J"), "20" is valid ("T")
    assert num_decodings_memo("10") == 1
    assert num_decodings_memo("20") == 1
    assert num_decodings_memo("100") == 0  # second 0 cannot be decoded

    # Edge cases: single character
    assert num_decodings_memo("7") == 1
    assert num_decodings_memo("") == 0

    # Complex string with multiple branches
    # "11106": "1" + "1" + "10" + "6" (AAJF) or "11" + "10" + "6" (KJF) -> 2 ways
    assert num_decodings_memo("11106") == 2


def test_memo_cache_efficiency() -> None:
    # Verify that cache prevents exponential explosion on long inputs
    long_ones = "1" * 30
    # On 30 ones, naive recursion would take 2^30 operations (~1 billion).
    # Top-down memoization evaluates it instantly in linear time.
    ways = num_decodings_memo(long_ones)
    assert ways > 0


if __name__ == "__main__":
    test_min_cost_climbing_stairs()
    test_num_decodings()
    test_memo_cache_efficiency()
    print("All top-down memoization tests passed successfully!")
```

---

## Top-Down Trade-Off Summary

```mermaid
graph LR
    subgraph Strengths
        S1["Natural translation of mathematical recurrence"]
        S2["Lazy Evaluation: only computes reachable states"]
        S3["Clean prototyping with @functools.lru_cache"]
    end
    
    subgraph Vulnerabilities
        V1["Recursion stack frame memory overhead"]
        V2["Subject to RecursionError (depth limit: 1000)"]
        V3["Function call dispatch overhead vs. iterative loops"]
    end
```

In the next topic, [04-tabulation-bottom-up.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/04-tabulation-bottom-up.md), we explore the **Bottom-Up (Tabulation)** approach, eliminating recursion entirely through iterative table filling and learning how to compress memory footprints from $O(N)$ down to $O(1)$.
