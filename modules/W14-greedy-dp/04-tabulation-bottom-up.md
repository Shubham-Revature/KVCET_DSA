# Bottom-Up Dynamic Programming: Tabulation and State Space Optimization

---

## Learning Objectives

By the end of this topic, you will be able to:

- Formulate the architecture of **Bottom-Up Dynamic Programming (Tabulation)**, building solutions iteratively from the smallest base cases up to the target state.
- Derive the **topological dependency ordering** across states in a subproblem DAG to guarantee every subproblem is evaluated prior to its consumers.
- Compare Bottom-Up Tabulation against Top-Down Memoization across cache locality, runtime overhead, and call stack vulnerability.
- Master the **State Space Optimization Pattern**: compressing $O(N)$ lookup tables down to $O(1)$ auxiliary memory when state transitions depend only on a bounded history.
- Implement iterative tabulated solutions for **Climbing Stairs**, **Min Cost Climbing Stairs**, and **House Robber**.
- Prove algorithmic equivalence between uncompressed tables and space-optimized implementations using comprehensive unit test assertions.

---

## Overview

While [Top-Down Dynamic Programming (File 03)](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/03-memoisation-top-down.md) starts with the final problem and recursively decomposes it into smaller parts, **Bottom-Up Dynamic Programming** flips this perspective entirely.

In the bottom-up paradigm, also known as **Tabulation**:
1. We start at the absolute foundation: the **base cases** (e.g., $dp[0], dp[1]$).
2. We fill a table (typically a Python `list` or a multi-dimensional matrix) sequentially in an iterative loop.
3. Every subsequent entry $dp[i]$ is calculated directly from values that have already been computed and stored in previous indices.
4. By the time the loop reaches $N$, the final answer is sitting ready in $dp[N]$.

Tabulation completely eliminates recursive function calls, bypassing Python's `sys.getrecursionlimit()` and delivering predictable $O(N)$ execution with zero stack frame overhead. Furthermore, because subproblems are accessed sequentially in contiguous memory, tabulation exhibits superior **cache locality**, making it the preferred method for performance-critical systems.

Crucially, tabulation unlocks **State Space Optimization**: once we observe that $dp[i]$ only looks back at the immediately preceding one or two elements, we can discard the entire $N$-element array and maintain only two scalar variables—reducing auxiliary space from $O(N)$ to $O(1)$.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Tabulation** | The bottom-up dynamic programming technique of filling a table iteratively starting from known base cases. |
| **Bottom-Up DP** | An iterative evaluation strategy that solves smaller subproblems first before combining them into larger ones. |
| **Dependency Order** | The exact topological sequence in which states must be computed so that all required inputs for a state are ready. |
| **State Compression** | Reducing the memory complexity of a DP table by keeping only the minimal preceding states required by the recurrence. |
| **Rolling Variables** | Using a fixed set of scalar variables (e.g., `prev2, prev1, curr`) instead of an array to achieve $O(1)$ auxiliary space. |
| **Cache Locality** | The performance advantage gained when sequential array lookups hit high-speed CPU hardware caches (L1/L2). |
| **Base Invariant** | The pre-populated states at the start of the table representing trivial subproblem solutions. |

---

## 1. The Mechanics of Bottom-Up Tabulation

Consider the subproblem DAG of the Fibonacci sequence:
$$F(0) \to F(1) \to F(2) \to F(3) \to \dots \to F(N)$$

In Top-Down recursion, execution travels backward against the arrows: from $F(N)$ down to $F(0)$, waiting for the stack to unwind. In Bottom-Up tabulation, execution travels **forward along the arrows**, precisely following the topological order of the DAG:

```mermaid
flowchart LR
    Base0["dp[0] = 0"] --> Base1["dp[1] = 1"]
    Base1 --> State2["dp[2] = dp[1] + dp[0]"]
    State2 --> State3["dp[3] = dp[2] + dp[1]"]
    State3 --> Dots["..."]
    Dots --> Target["dp[N] = dp[N-1] + dp[N-2]"]
```

### The 4 Pillars of a Tabulated Solution

1. **Table Allocation:** Allocate a list of size $(N + 1)$ initialized with zeros or default values.
2. **Base Case Seeding:** Explicitly set known values for $dp[0], dp[1], \dots$ before entering any loop.
3. **Iterative Transition Loop:** Iterate an index variable $i$ from the first non-base index up to $N$. Within the loop, apply the recurrence relation:
   $$dp[i] = \text{transition}(dp[i - 1], dp[i - 2], \dots)$$
4. **Result Retrieval:** Return $dp[N]$ (or the maximum/minimum value accumulated across the table).

---

## 2. Head-to-Head: Top-Down vs. Bottom-Up

Both approaches achieve identical polynomial time complexities, but their mechanical profiles differ substantially:

| Characteristic | Top-Down (Memoization) | Bottom-Up (Tabulation) |
|---|---|---|
| **Programming Paradigm** | Recursive with cache lookup | Iterative with loop constructs |
| **Subproblem Ordering** | On-demand (lazy evaluation) | Pre-determined (topological sweep) |
| **Stack Overflow Risk** | **High** (limited by recursion depth) | **Zero** (no call stack frames) |
| **Memory Allocation** | Hash table or array + call stack | Pre-allocated array or $O(1)$ variables |
| **Cache Locality** | Variable (hash keys, jumpy stack) | **Excellent** (contiguous memory traversal) |
| **State Space Optimization** | Difficult / Unnatural | **Straightforward** (rolling variables) |
| **Sparse Subproblems** | Computes only reachable states | Computes all states within the table |

**Engineering Recommendation:**
Use Top-Down when prototyping complex multi-parameter state spaces where many states are unreachable. Transition to Bottom-Up Tabulation for linear 1D and grid 2D problems to ensure bulletproof stability against large inputs ($N \ge 10^4$).

---

## 3. The State Space Optimization Pattern ($O(N) \to O(1)$)

Look closely at the standard recurrence for Climbing Stairs or Fibonacci:
$$dp[i] = dp[i - 1] + dp[i - 2]$$

To compute $dp[i]$, does the algorithm ever need $dp[i - 3]$? Does it ever inspect $dp[i - 10]$?
**Never.**

Once $dp[i]$ is computed, $dp[i - 2]$ will never be referenced again in any future step. Storing an entire array of size $N$ wastes $O(N)$ memory holding obsolete history!

```text
Full O(N) Table:
Index:   0    1    2    3    4    5    6    ...   N
Value:  [1]  [1]  [2]  [3]  [5]  [8]  [13]  ...  [?]
                  ↑    ↑    ↑
               prev2 prev1 curr

Optimized O(1) Sliding Window:
Step i=2:  prev2=1, prev1=1  --> curr = 1 + 1 = 2
Shift:     prev2=1, prev1=2
Step i=3:  prev2=1, prev1=2  --> curr = 1 + 2 = 3
Shift:     prev2=2, prev1=3
```

### The State Compression Blueprint
1. Replace the list `dp = [0] * (n + 1)` with two scalar variables: `prev2` and `prev1`.
2. Seed them with the base cases: `prev2 = dp[0]`, `prev1 = dp[1]`.
3. In each iteration:
   $$\text{curr} = \text{transition}(\text{prev1}, \text{prev2})$$
   $$\text{prev2} = \text{prev1}$$
   $$\text{prev1} = \text{curr}$$
4. Return `prev1`.

This simple transformation reduces auxiliary space from **$O(N)$ to $O(1)$**, allowing your program to compute values for $N = 1,000,000$ without allocating megabytes of heap memory.

---

## 4. Problem Walkthrough 1: Min Cost Climbing Stairs

### Recurrence Recap
$$dp[i] = cost[i] + \min(dp[i + 1], dp[i + 2])$$
Alternatively, looking backward:
Let $dp[i]$ be the minimum cost to reach step $i$:
$$dp[i] = \min(dp[i - 1] + cost[i - 1], \; dp[i - 2] + cost[i - 2])$$
Base cases:
- $dp[0] = 0$ (Start at step 0 paying nothing yet).
- $dp[1] = 0$ (Can freely choose to start at step 1 paying nothing yet).

### Tracing the Table for `cost = [10, 15, 20]`
1. Array size: $N + 1 = 4$ steps (indices 0, 1, 2, 3 where 3 is the top floor).
2. $dp[0] = 0, \quad dp[1] = 0$.
3. $i = 2$: $dp[2] = \min(dp[1] + cost[1], dp[0] + cost[0]) = \min(0 + 15, 0 + 10) = 10$.
4. $i = 3$: $dp[3] = \min(dp[2] + cost[2], dp[1] + cost[1]) = \min(10 + 20, 0 + 15) = 15$.
5. Final Answer: $dp[3] = 15$.

---

## 5. Problem Walkthrough 2: House Robber

### Problem Statement
You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed: `nums = [2, 7, 9, 3, 1]`.
Adjacent houses have a security system connected: **if two adjacent houses are broken into on the same night, the alarm automatically alerts the police**.

Given an integer array `nums`, return the **maximum amount of money** you can rob tonight without alerting the police.

### Step 1: State Definition
Let $dp[i]$ be the **maximum loot obtainable from the prefix of houses $[0 \dots i]$**.

### Step 2: State Transition
At house $i$, you have exactly two choices:
- **Choice A (Do not rob house $i$):** If you skip house $i$, your loot is whatever maximum loot you gathered up to house $i - 1$. Value = $dp[i - 1]$.
- **Choice B (Rob house $i$):** If you rob house $i$, you cannot have robbed house $i - 1$. Therefore, your loot is the loot from house $i - 2$ plus the cash in the current house $nums[i]$. Value = $dp[i - 2] + nums[i]$.

Taking the best of both choices:
$$dp[i] = \max(dp[i - 1], \; dp[i - 2] + nums[i])$$

### Step 3: Base Cases
- 1 house ($N = 1$): Rob it! $dp[0] = nums[0]$.
- 2 houses ($N = 2$): Rob the richer house: $dp[1] = \max(nums[0], nums[1])$.

### Step 4: Space Optimization
Since $dp[i]$ depends only on $dp[i - 1]$ and $dp[i - 2]$, we can maintain two variables:
- `rob1` = $dp[i - 2]$
- `rob2` = $dp[i - 1]$
- `current` = $\max(rob2, rob1 + nums[i])$

---

## 6. Python Implementation & Verification

```python
"""
Bottom-Up Dynamic Programming (Tabulation) and Space Optimization
File: 04-tabulation-bottom-up.md
"""

from typing import List


# =====================================================================
# 1. Min Cost Climbing Stairs: Tabulated vs. Space-Optimized
# =====================================================================

def min_cost_climbing_stairs_table(cost: List[int]) -> int:
    """
    Computes min cost using an O(N) tabulated array.
    Time Complexity:  O(N)
    Space Complexity: O(N)
    """
    n = len(cost)
    if n <= 1:
        return 0

    # dp[i] is the minimum cost to reach step i
    dp = [0] * (n + 1)
    dp[0] = 0
    dp[1] = 0

    for i in range(2, n + 1):
        dp[i] = min(dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2])

    return dp[n]


def min_cost_climbing_stairs_optimized(cost: List[int]) -> int:
    """
    Computes min cost using O(1) rolling scalar variables.
    Time Complexity:  O(N)
    Space Complexity: O(1)
    """
    n = len(cost)
    if n <= 1:
        return 0

    prev2 = 0  # dp[i - 2]
    prev1 = 0  # dp[i - 1]

    for i in range(2, n + 1):
        curr = min(prev1 + cost[i - 1], prev2 + cost[i - 2])
        prev2 = prev1
        prev1 = curr

    return prev1


# =====================================================================
# 2. House Robber: Tabulated vs. Space-Optimized
# =====================================================================

def house_robber_table(nums: List[int]) -> int:
    """
    Solves House Robber using an O(N) dynamic programming array.
    Time Complexity:  O(N)
    Space Complexity: O(N)
    """
    if not nums:
        return 0
    n = len(nums)
    if n == 1:
        return nums[0]

    dp = [0] * n
    dp[0] = nums[0]
    dp[1] = max(nums[0], nums[1])

    for i in range(2, n):
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])

    return dp[n - 1]


def house_robber_optimized(nums: List[int]) -> int:
    """
    Solves House Robber using O(1) auxiliary space.
    Time Complexity:  O(N)
    Space Complexity: O(1)
    """
    if not nums:
        return 0

    rob1 = 0  # max loot two houses back (dp[i - 2])
    rob2 = 0  # max loot one house back  (dp[i - 1])

    for money in nums:
        curr = max(rob2, rob1 + money)
        rob1 = rob2
        rob2 = curr

    return rob2


# =====================================================================
# 3. Unit Assertions Suite
# =====================================================================

def test_min_cost_climbing_stairs_equivalence() -> None:
    test_cases = [
        [10, 15, 20],
        [1, 100, 1, 1, 1, 100, 1, 1, 100, 1],
        [0, 0, 0, 0],
        [5, 10],
        [10, 5],
        [100] * 50
    ]

    for cost in test_cases:
        res_table = min_cost_climbing_stairs_table(cost)
        res_opt = min_cost_climbing_stairs_optimized(cost)
        assert res_table == res_opt, f"Mismatch on {cost}: {res_table} != {res_opt}"

    # Verify specific answers
    assert min_cost_climbing_stairs_optimized([10, 15, 20]) == 15
    assert min_cost_climbing_stairs_optimized([1, 100, 1, 1, 1, 100, 1, 1, 100, 1]) == 6


def test_house_robber_equivalence_and_edge_cases() -> None:
    # Empty street
    assert house_robber_table([]) == 0
    assert house_robber_optimized([]) == 0

    # Single house
    assert house_robber_table([10]) == 10
    assert house_robber_optimized([10]) == 10

    # Two houses
    assert house_robber_table([10, 20]) == 20
    assert house_robber_optimized([10, 20]) == 20

    # Standard cases
    # [1, 2, 3, 1] -> Rob house 0 (1) and house 2 (3) = 4
    assert house_robber_optimized([1, 2, 3, 1]) == 4
    assert house_robber_table([1, 2, 3, 1]) == 4

    # [2, 7, 9, 3, 1] -> Rob house 0 (2), house 2 (9), house 4 (1) = 12
    assert house_robber_optimized([2, 7, 9, 3, 1]) == 12
    assert house_robber_table([2, 7, 9, 3, 1]) == 12

    # All zeros
    assert house_robber_optimized([0, 0, 0, 0]) == 0


def test_large_input_stability() -> None:
    # Tabulation easily handles N = 100,000 without stack overflow
    large_n = 50000
    uniform_costs = [1] * large_n
    result = min_cost_climbing_stairs_optimized(uniform_costs)
    assert result == large_n // 2


if __name__ == "__main__":
    test_min_cost_climbing_stairs_equivalence()
    test_house_robber_equivalence_and_edge_cases()
    test_large_input_stability()
    print("All bottom-up tabulation and space optimization tests passed successfully!")
```

---

## Summary and Next Steps

- **Bottom-Up Tabulation** evaluates subproblems iteratively in topological dependency order starting from the base cases.
- It eliminates the recursive call stack, eliminating `RecursionError` and providing superior CPU cache locality.
- **State Space Optimization** compresses $O(N)$ tables to $O(1)$ scalar variables when a state transition depends only on a bounded historical window.

In the next topic, [05-classic-1d-dp.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/05-classic-1d-dp.md), we explore the core patterns of **Classic 1D Dynamic Programming**, tackling **House Robber II (Circular)**, **Coin Change (Fewest Coins)**, **Longest Increasing Subsequence (LIS)**, and **Word Break**.
