# Dynamic Programming: Overlapping Subproblems and Optimal Substructure

---

## Learning Objectives

By the end of this topic, you will be able to:

- Formulate the core concept of **Dynamic Programming (DP)** and contrast it with Divide-and-Conquer and Greedy algorithms.
- Identify the two mandatory mathematical prerequisites for dynamic programming: **Overlapping Subproblems** and **Optimal Substructure**.
- Analyze the naive recursive call tree disaster in problems like Fibonacci, proving how time complexity explodes to $O(2^N)$ through redundant recomputations.
- Conceptualize a dynamic programming problem as a **Directed Acyclic Graph (DAG)** of states where shared subproblem nodes are computed exactly once.
- Apply the universal 4-step framework for solving any dynamic programming problem: State Definition, Recurrence Relation, Base Cases, and Computation Order.
- Trace and implement the foundational **Climbing Stairs** problem using state transitions, proving correctness with rigorous assertions.

---

## Overview

In the 1950s, mathematician Richard Bellman coined the term **Dynamic Programming** to describe a systematic method for solving complex multistage decision and optimization problems. In modern computer science, dynamic programming is an algorithmic paradigm that solves optimization and counting problems by breaking them down into simpler subproblems, solving each subproblem **exactly once**, and storing their results in memory to avoid redundant recomputations.

To understand why dynamic programming is essential, compare it to the paradigms previously studied:
- **Divide and Conquer** (Week 8 & 9, e.g., Merge Sort, Binary Search) divides a problem into **independent, non-overlapping** subproblems. Sorting the left half of an array has zero bearing or shared computation with sorting the right half.
- **Greedy Algorithms** (Week 14, File 01) make a single, irrevocable, locally optimal choice at each step without looking ahead or backtracking.
- **Dynamic Programming** is required when subproblems **overlap extensively** and greedy local choices fail to guarantee global optimality. Instead of guessing or recomputing, DP methodically explores all potential state transitions, but caches the answers so that no distinct state is ever evaluated more than once.

This file establishes the foundational mental model, mathematical criteria, and structural mechanics of dynamic programming before we delve into top-down memoization (File 03) and bottom-up tabulation (File 04).

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Dynamic Programming (DP)** | An algorithmic strategy that solves complex problems by combining the solutions to shared, cached subproblems. |
| **Overlapping Subproblems** | A problem structure where a recursive breakdown repeatedly revisits the exact same subproblems with the same inputs. |
| **Optimal Substructure** | A property where the globally optimal solution to a problem contains optimal solutions to its constituent subproblems. |
| **State** | A minimal set of parameters that completely and uniquely identifies a subproblem configuration. |
| **Recurrence Relation** | A mathematical equation that expresses the solution of a state in terms of smaller, previously solved states. |
| **Base Case** | The smallest, trivial subproblem states whose values are known upfront without further decomposition. |
| **Subproblem DAG** | A Directed Acyclic Graph where vertices represent states and directed edges represent subproblem dependencies. |
| **State Space** | The total number of distinct valid states in a problem, governing the algorithm's theoretical complexity. |

---

## 1. The Curse of Redundancy: The Naive Fibonacci Disaster

To see why dynamic programming exists, consider the canonical definition of the Fibonacci sequence:
$$F(0) = 0, \quad F(1) = 1$$
$$F(n) = F(n - 1) + F(n - 2) \quad \text{for } n \ge 2$$

Writing this directly as a naive recursive function in Python:

```python
def fib_naive(n: int) -> int:
    if n <= 0:
        return 0
    if n == 1:
        return 1
    return fib_naive(n - 1) + fib_naive(n - 2)
```

### The Explosive Call Tree

When executing `fib_naive(5)`, observe the resulting tree of recursive invocations:

```text
                             fib(5)
                     /                   \
               fib(4)                     fib(3)
             /        \                  /      \
        fib(3)        fib(2)          fib(2)    fib(1)
       /      \       /    \          /    \
   fib(2)   fib(1) fib(1) fib(0)   fib(1) fib(0)
   /    \
fib(1) fib(0)
```

Notice the staggering amount of redundant work:
- `fib(3)` is computed independently **2 times**.
- `fib(2)` is computed independently **3 times**.
- `fib(1)` is evaluated as a base case **5 times**.
- `fib(0)` is evaluated as a base case **3 times**.

As $N$ grows, the call tree branches out with a branching factor of 2. The recurrence for the time complexity is:
$$T(N) = T(N - 1) + T(N - 2) + O(1)$$

This recurrence is bounded tightly by the golden ratio $\phi \approx 1.618$:
$$T(N) = \Theta\left(\left(\frac{1 + \sqrt{5}}{2}\right)^N\right) \approx \Theta(1.618^N) = O(2^N)$$

### The Growth of Computational Waste

| $N$ | Total Recursive Calls in Naive Fibonacci | Time on a Modern CPU |
|---|---|---|
| $10$ | $177$ | $< 1$ microsecond |
| $20$ | $21,891$ | $\approx 2$ milliseconds |
| $30$ | $2,692,537$ | $\approx 0.3$ seconds |
| $40$ | $331,160,281$ | $\approx 35$ seconds |
| $50$ | $40,730,022,147$ | $\approx 1.2$ hours |
| $60$ | $\approx 5 \times 10^{12}$ | $\approx 5.8$ days |
| $100$ | $\approx 1.14 \times 10^{21}$ | $\approx 36,000$ years |

Yet, how many **distinct** questions did we actually need to answer to find $F(50)$?
Only $51$ questions: $F(0), F(1), F(2), \dots, F(50)$!

Evaluating 51 unique questions generated over 40 billion redundant function calls. Dynamic programming eliminates this redundancy completely by ensuring that each distinct subproblem is evaluated **once and only once**.

---

## 2. The Two Mandatory Pillars of Dynamic Programming

A problem can be solved using dynamic programming if and only if it satisfies two fundamental properties:

```mermaid
graph TD
    DP["Dynamic Programming Prerequisites"]
    P1["1. Overlapping Subproblems"]
    P2["2. Optimal Substructure"]
    
    DP --> P1
    DP --> P2
    
    P1 --> S1["Same subproblems are visited<br/>repeatedly across different branches"]
    P1 --> S2["Enables Caching (Memoization/Tabulation)"]
    
    P2 --> O1["Optimal solution to overall problem<br/>contains optimal solutions to subproblems"]
    P2 --> O2["Enables Recurrence Relations"]
```

### 1. Overlapping Subproblems

A problem exhibits **overlapping subproblems** when a recursive breakdown produces the identical subproblem configurations repeatedly.

- **Divide and Conquer (e.g., Merge Sort):**
  When Merge Sort splits an array $[8, 3, 2, 9, 1, 5, 4, 7]$ into $[8, 3, 2, 9]$ and $[1, 5, 4, 7]$, the elements in the left sub-array have zero overlap with the right sub-array. The subproblems are completely independent and disjoint. Caching intermediate results in Merge Sort provides no benefit because the exact same sub-array is never sorted twice.
- **Dynamic Programming (e.g., Fibonacci, Shortest Path):**
  Both `fib(5)` and `fib(4)` require `fib(3)`. Both `paths(r+1, c)` and `paths(r, c+1)` must compute paths from `paths(r+1, c+1)`. The subproblem states are heavily shared.

### 2. Optimal Substructure

A problem exhibits **optimal substructure** if an optimal solution to the problem can be constructed directly from the optimal solutions to its subproblems.

**Example of Valid Optimal Substructure (Shortest Path):**
Suppose the shortest driving route from Boston to Washington D.C. passes through New York City. Then:
$$\text{dist}(Boston \to D.C.) = \text{dist}(Boston \to NYC) + \text{dist}(NYC \to D.C.)$$
The segment from $Boston \to NYC$ **must** be the shortest possible route between Boston and NYC. If a shorter route existed between Boston and NYC, we could substitute it into the overall trip and achieve a shorter total route, contradicting our premise.

**Example where Optimal Substructure FAILS (Longest Simple Path):**
Finding the longest simple (cycle-free) path between two vertices in an unweighted general graph does **not** have optimal substructure. 
Consider a graph with vertices $A, B, C, D$ and edges $(A, B), (B, C), (C, D), (D, A), (A, C)$.
The longest simple path from $A$ to $D$ is $A \to B \to C \to D$ (length 3).
However, the sub-path from $A$ to $C$ in this solution is $A \to B \to C$ (length 2). 
The actual longest simple path from $A$ to $C$ is $A \to D \to C$ (length 2). But if you combine the longest path from $A$ to $C$ ($A \to D \to C$) with the edge $(C, D)$, you get $A \to D \to C \to D$, which contains a cycle and is not a simple path! Because choices in one subproblem constrain the choices available in another, optimal substructure is violated, and dynamic programming cannot be directly applied.

---

## 3. The Subproblem Graph: From Trees to DAGs

Every dynamic programming problem can be visualized as a **Directed Acyclic Graph (DAG)** of states:
- **Vertices (Nodes):** Represent unique problem states (e.g., $F(0), F(1), \dots, F(N)$).
- **Directed Edges:** Represent dependencies between states ($u \to v$ means state $u$ requires the solution of state $v$).

### Transforming Fibonacci from Tree to DAG

In the naive recursive formulation, the call graph is an exponential tree with repeated nodes. Dynamic programming collapses all duplicate nodes into single vertices, transforming the tree into a linear DAG:

```text
Naive Recursive Call Tree (Exponential Node Duplication):
        [5]
       /   \
     [4]   [3]
    /  \   /  \
  [3] [2] [2] [1]
  ...

Collapsed Dynamic Programming State DAG:
[0] <--- [2] <--- [3] <--- [4] <--- [5]
  ^      |        ^        ^
  |      v        |        |
  +----+ [1] <----+--------+
```

Notice that:
1. Every state $i$ depends only on $i - 1$ and $i - 2$.
2. There are no directed cycles (a state never depends on itself or on future states). Hence, it is strictly an **Acyclic Graph (DAG)**.
3. The number of unique vertices in the DAG is $N + 1$.
4. The number of directed edges in the DAG is $2(N - 1) = O(N)$.

**The Fundamental Principle of DP Complexity:**
$$\text{Time Complexity} = \sum_{\text{all states } s} (\text{Number of transitions from state } s) = O(|V| + |E|)$$
$$\text{Space Complexity} = O(|V|) \quad (\text{to store the state answers})$$

Because $|V| = N + 1$ and $|E| = 2N - 2$, solving Fibonacci with DP takes exactly $O(N)$ time and $O(N)$ space—reducing the runtime for $N=50$ from 1.2 hours to a fraction of a millisecond!

---

## 4. The 4-Step Universal Framework for Dynamic Programming

When tackling any dynamic programming problem, never write code immediately. Follow this structured 4-step framework:

```text
Step 1: State Definition
  └─ Define what dp[i] or dp[i][j] represents in plain, unambiguous English.

Step 2: Recurrence Relation (State Transition)
  └─ Express the value of the current state in terms of smaller, already-known states.

Step 3: Base Cases & Boundary Conditions
  └─ Identify the simplest starting states whose values require no computation.

Step 4: Computation Order
  └─ Determine the dependency ordering (topological order) to ensure subproblems
     are solved before they are needed.
```

### Detailed Breakdown of the Steps

1. **State Definition:** 
   Identify the minimal variables that describe a subproblem. If a problem asks for the minimum cost to reach index $i$, your state is:
   $$\text{Let } dp[i] = \text{the minimum cost to reach step } i.$$
2. **State Transition:**
   Consider the **last decision** made to reach the current state. What choices were available? Take the best (`min`, `max`, or `sum`) over all valid previous choices:
   $$dp[i] = \min(\text{choice}_1, \text{choice}_2, \dots)$$
3. **Base Cases:**
   What are the boundary conditions where the recurrence cannot look further back? For an index $0$, what is the known result? Missing a base case causes an index out of bounds or an infinite recursion loop.
4. **Order of Computation:**
   Since a state depends on smaller subproblems, determine which direction to iterate:
   - For 1D DP: Usually from $0$ up to $N$.
   - For 2D Grid DP: Usually row-by-row or column-by-column from top-left to bottom-right.
   - For Interval DP: In increasing order of interval length.

---

## 5. Pedagogical Walkthrough: The Climbing Stairs Problem

Let us apply this complete framework to a classic interview and exam problem: **Climbing Stairs**.

### Problem Statement
You are climbing a staircase that has $N$ steps. Each time, you can climb either **1 step** or **2 steps**. In how many distinct ways can you climb to the top?

### Step-by-Step DP Derivation

1. **Step 1: State Definition**
   Let $dp[i]$ denote the **number of distinct ways to reach step $i$**.

2. **Step 2: Recurrence Relation**
   To arrive at step $i$, you must have come from either:
   - Step $i - 1$ (by taking a single step of size 1), OR
   - Step $i - 2$ (by taking a single step of size 2).
   
   These two sets of paths are mutually exclusive (you cannot simultaneously take a 1-step and a 2-step as your final leap). Therefore, by the Addition Rule of combinatorics:
   $$dp[i] = dp[i - 1] + dp[i - 2]$$

3. **Step 3: Base Cases**
   - For $N = 0$: There is 1 way to be at the ground (stand there): $dp[0] = 1$.
   - For $N = 1$: There is 1 way to reach step 1 (take one 1-step): $dp[1] = 1$.
   - For $N = 2$: $dp[2] = dp[1] + dp[0] = 1 + 1 = 2$ (ways: $[1, 1]$ and $[2]$).

4. **Step 4: Computation Order**
   Since $dp[i]$ requires $dp[i - 1]$ and $dp[i - 2]$, we must compute from smallest to largest: $i = 2, 3, 4, \dots, N$.

---

## 6. Python Implementation & Verification

The following script implements:
1. The naive recursive solution with an explicit invocation counter demonstrating exponential call explosion.
2. The dynamic programming memoized and tabulated solutions demonstrating linear scaling.
3. Complete test assertions covering base cases, intermediate values, and mathematical properties.

```python
"""
Dynamic Programming Foundations: Call Counter and Climbing Stairs
File: 02-dynamic-programming-the-idea.md
"""

from typing import Dict, List, Tuple


# =====================================================================
# 1. Naive Recursive Fibonacci with Call Profiling
# =====================================================================

class RecursiveProfiler:
    """Tracks function invocations to demonstrate exponential call tree explosion."""
    
    def __init__(self) -> None:
        self.call_count: int = 0
        self.call_frequency: Dict[int, int] = {}

    def fib_counted(self, n: int) -> int:
        self.call_count += 1
        self.call_frequency[n] = self.call_frequency.get(n, 0) + 1
        
        if n <= 0:
            return 0
        if n == 1:
            return 1
        return self.fib_counted(n - 1) + self.fib_counted(n - 2)


# =====================================================================
# 2. Dynamic Programming: Climbing Stairs
# =====================================================================

def climb_stairs_tabulated(n: int) -> int:
    """
    Computes distinct ways to climb n stairs taking 1 or 2 steps.
    
    Time Complexity:  O(N)
    Space Complexity: O(N)
    """
    if n < 0:
        raise ValueError("Step count cannot be negative.")
    if n <= 1:
        return 1

    # dp[i] holds distinct ways to reach step i
    dp: List[int] = [0] * (n + 1)
    dp[0] = 1
    dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]


def climb_stairs_space_optimized(n: int) -> int:
    """
    Computes distinct ways to climb n stairs with O(1) auxiliary space.
    
    Time Complexity:  O(N)
    Space Complexity: O(1)
    """
    if n < 0:
        raise ValueError("Step count cannot be negative.")
    if n <= 1:
        return 1

    prev2: int = 1  # represents dp[i - 2]
    prev1: int = 1  # represents dp[i - 1]

    for _ in range(2, n + 1):
        curr: int = prev1 + prev2
        prev2 = prev1
        prev1 = curr

    return prev1


# =====================================================================
# 3. Verification and Assertions
# =====================================================================

def test_fibonacci_call_explosion() -> None:
    profiler = RecursiveProfiler()
    result = profiler.fib_counted(7)
    assert result == 13, f"Expected Fib(7) == 13, got {result}"
    
    # fib(7) requires 41 total recursive calls in naive recursion
    assert profiler.call_count == 41, f"Expected 41 calls, got {profiler.call_count}"
    
    # Subproblem fib(2) is evaluated 8 separate times!
    assert profiler.call_frequency[2] == 8, f"Expected 8 evaluations of fib(2), got {profiler.call_frequency[2]}"
    # Subproblem fib(3) is evaluated 5 separate times!
    assert profiler.call_frequency[3] == 5, f"Expected 5 evaluations of fib(3), got {profiler.call_frequency[3]}"


def test_climb_stairs_base_and_edge_cases() -> None:
    # Base cases
    assert climb_stairs_tabulated(0) == 1
    assert climb_stairs_tabulated(1) == 1
    assert climb_stairs_space_optimized(0) == 1
    assert climb_stairs_space_optimized(1) == 1

    # Small values
    # N = 2: [1+1, 2] -> 2 ways
    assert climb_stairs_tabulated(2) == 2
    assert climb_stairs_space_optimized(2) == 2

    # N = 3: [1+1+1, 1+2, 2+1] -> 3 ways
    assert climb_stairs_tabulated(3) == 3
    assert climb_stairs_space_optimized(3) == 3

    # N = 4: [1111, 112, 121, 211, 22] -> 5 ways
    assert climb_stairs_tabulated(4) == 5
    assert climb_stairs_space_optimized(4) == 5

    # N = 5: -> 8 ways
    assert climb_stairs_tabulated(5) == 8
    assert climb_stairs_space_optimized(5) == 8


def test_tabulated_vs_optimized_equivalence() -> None:
    # Verify both implementations yield identical results across a broad range
    for n in range(0, 35):
        tab_res = climb_stairs_tabulated(n)
        opt_res = climb_stairs_space_optimized(n)
        assert tab_res == opt_res, f"Mismatch at n={n}: {tab_res} != {opt_res}"

    # Verify invalid input handling
    try:
        climb_stairs_tabulated(-1)
        assert False, "Expected ValueError on negative input"
    except ValueError:
        pass


if __name__ == "__main__":
    test_fibonacci_call_explosion()
    test_climb_stairs_base_and_edge_cases()
    test_tabulated_vs_optimized_equivalence()
    print("All dynamic programming foundation tests passed successfully!")
```

---

## 7. Paradigm Comparison: Divide-and-Conquer vs. Greedy vs. DP

The following matrix synthesizes the structural and conceptual differences across the three major design strategies:

| Dimension | Divide and Conquer | Greedy Algorithms | Dynamic Programming |
|---|---|---|---|
| **Subproblem Relationship** | Disjoint, non-overlapping | Subproblems chosen irrevocably | Extensively overlapping |
| **Decision Making** | Solves all subproblems recursively and merges results | Makes one locally optimal choice per step; never backtracks | Explores all choices, combining optimal subproblem results |
| **Prerequisites** | Independent division | Greedy Choice Property + Optimal Substructure | Overlapping Subproblems + Optimal Substructure |
| **Backtracking / Undo** | No (parallel branches) | No | Solves all branches systematically without re-evaluating |
| **Typical Runtime** | $O(N \log N)$ | $O(N)$ or $O(N \log N)$ | Polynomial: $O(N^2)$, $O(N \cdot W)$, $O(V + E)$ |
| **Canonical Examples** | Merge Sort, Quick Sort, Binary Search | Interval Scheduling, Fractional Knapsack, Prim's / Kruskal's | Coin Change, 0/1 Knapsack, Longest Common Subsequence |

---

## Summary and Next Steps

- **Dynamic Programming** solves optimization and counting problems by combining solutions to overlapping subproblems.
- Naive recursion on overlapping subproblems causes an **exponential explosion** ($O(2^N)$) of identical calculations.
- The two mandatory conditions for DP are **Overlapping Subproblems** and **Optimal Substructure**.
- Every DP problem forms a **Directed Acyclic Graph (DAG)** of states where edges represent transition dependencies.
- Applying DP requires 4 structured steps: State Definition, Recurrence Relation, Base Cases, and Computation Order.

In the next topic, [03-memoisation-top-down.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/03-memoisation-top-down.md), we explore the **Top-Down (Memoization)** approach, analyzing how recursive structures maintain readability while caching results using hash tables, arrays, and Python's `@functools.lru_cache`.
