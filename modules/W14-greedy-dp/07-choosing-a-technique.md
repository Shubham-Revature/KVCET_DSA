# Choosing the Right Algorithmic Technique: A Decision Framework

*Note: This synthesis topic corresponds to [Week 15: Choose & Justify Structures and Algorithms](../W15-choose-justify/01-choosing-a-technique.md).*

---

## Learning Objectives

By the end of this topic, you will be able to:

- Synthesize the core algorithmic paradigms mastered throughout the course: **Greedy, Dynamic Programming, Divide-and-Conquer, Backtracking, and Two-Pointers/Sliding Window**.
- Apply the **Constraint-Based Deduction Strategy**: reverse-engineering the intended algorithm family directly from input size limits ($N$).
- Navigate the **Decision Tree** to systematically diagnose and categorize unseen algorithmic problems.
- Distinguish subtle boundary problems where greedy heuristics fail and dynamic programming is required (e.g., Fractional vs. 0/1 Knapsack, Canonical vs. Arbitrary Coins, Unweighted vs. Weighted Interval Scheduling).
- Make informed architectural trade-offs between Top-Down Memoization and Bottom-Up Tabulation in production systems.
- Validate classification logic and algorithmic implementations using complete Python test suites.

---

## Overview

In algorithmic interviews, competitive exams, and software engineering, problems never announce their intended paradigm. You will never be told: *"Solve this graph problem using Breadth-First Search"* or *"Use 2D Tabulation for this array"*. Instead, you are given a problem description, a set of input constraints, and a strict time limit (typically 1.0 to 2.0 seconds in an automated judge, or 100 milliseconds in interactive production services).

The mark of an experienced software engineer is the ability to rapidly diagnose the computational fingerprint of a problem. By synthesizing two key signals:
1. **The Mathematical Nature of the Goal:** Are we finding an optimal value (min/max)? Counting combinations? Generating all permutations? Verifying reachability?
2. **The Input Constraint Envelope ($N$):** What is the maximum value of $N$, and what maximum Big-O runtime will execute within $10^7$ to $10^8$ operations per second?

You can eliminate invalid algorithm families within seconds and focus your engineering efforts on the correct paradigm. This topic establishes the definitive decision framework.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Constraint-Based Deduction** | The process of using input constraints ($N$) to deduce the maximum allowable asymptotic time complexity. |
| **Operation Budget** | The rule of thumb that a modern CPU executes approximately $10^7$ to $10^8$ basic operations per second in Python/CPython. |
| **Exchange Argument** | The formal proof technique used to verify whether a greedy choice property holds. |
| **Overlapping Subproblems** | The signature characteristic separating Dynamic Programming from Divide-and-Conquer. |
| **Bitmask DP** | A dynamic programming technique where small sets ($N \le 20$) are represented as binary integers to achieve $O(2^N \cdot N)$ complexity. |
| **State Compression** | Reducing the memory dimensions of a DP table by tracking only recent dependent rows or rolling scalar variables. |

---

## 1. The Algorithm Family Taxonomy

Throughout this course, we have analyzed six foundational algorithmic strategies:

```mermaid
graph TD
    Root["Algorithmic Paradigms"]
    
    A1["1. Two-Pointers & Sliding Window (W02-W03)<br/>Monotonic arrays, contiguous sub-arrays<br/>Complexity: O(N)"]
    A2["2. Divide & Conquer (W08-W09)<br/>Independent disjoint subproblems<br/>Complexity: O(N log N)"]
    A3["3. Greedy (W14)<br/>Irrevocable local optimum leads to global optimum<br/>Complexity: O(N) or O(N log N)"]
    A4["4. Dynamic Programming (W14)<br/>Overlapping subproblems + Optimal substructure<br/>Complexity: Polynomial O(N^2), O(N*W)"]
    A5["5. Backtracking (W07)<br/>Exhaustive search with pruning when constraints fail<br/>Complexity: Exponential O(2^N) or O(N!)"]
    A6["6. Graph Search & Shortest Path (W13)<br/>BFS, DFS, Dijkstra, Union-Find<br/>Complexity: O(V + E) or O(E log V)"]
    
    Root --> A1
    Root --> A2
    Root --> A3
    Root --> A4
    Root --> A5
    Root --> A6
```

---

## 2. The Input Constraint Compass

The single most reliable indicator in an algorithmic specification is the **Input Constraint $N$**.
A modern automated test runner allows roughly $10^7$ to $10^8$ operations per second. If your algorithm requires more operations than this budget allows, it will fail with a **Time Limit Exceeded (TLE)** error.

| Constraint on $N$ | Allowable Big-O Complexity | Intended Algorithmic Families |
|---|---|---|
| $N \le 10$ to $12$ | $O(N!)$ or $O(N^2 \cdot 2^N)$ | Exhaustive Permutations, Traveling Salesperson (TSP) via Brute Force |
| $N \le 20$ to $25$ | $O(2^N)$ or $O(N \cdot 2^N)$ | Backtracking (Subsets), Bitmask Dynamic Programming |
| $N \le 50$ to $100$ | $O(N^4)$ or $O(N^3)$ | Floyd-Warshall (All-Pairs Shortest Path), 3D Dynamic Programming, Matrix Chain Multiplication |
| $N \le 500$ to $2,000$ | $O(N^2)$ | 2D Dynamic Programming (LCS, Knapsack, Grids), Nested Loops, All-Pairs Comparisons |
| $N \le 10^5$ to $2 \times 10^5$ | $O(N \log N)$ or $O(N)$ | Sorting, Heaps / Priority Queues, Binary Search, Greedy, Disjoint Set (Union-Find), BFS / DFS |
| $N \le 10^7$ | $O(N)$ | Linear Scan, Two Pointers, Sliding Window, Prefix Sums, Sieve of Eratosthenes |
| $N \ge 10^9$ | $O(\log N)$ or $O(1)$ | Binary Search on Answer, Fast Matrix Exponentiation, Mathematical Closed-Form Formulas |

**The Immediate Filter:**
- If $N = 10^5$, any $O(N^2)$ dynamic programming approach is dead on arrival ($10^{10}$ operations). You *must* find an $O(N \log N)$ or $O(N)$ greedy, sorting, or binary search solution.
- If $N = 20$, an $O(2^N)$ backtracking or bitmask DP algorithm is usually the intended, optimal solution.

---

## 3. The Master Decision Tree

Use this systematic decision flowchart when analyzing a new problem:

```mermaid
flowchart TD
    Q1{"Is it an optimization (min/max)<br/>or counting problem?"}
    
    Q1 -- No (Find all configurations / Valid paths) --> Q2{"Are you required to return<br/>ALL valid combinations?"}
    Q2 -- Yes --> Backtrack["Use Backtracking (W07)<br/>Complexity: O(2^N) or O(N!)"]
    Q2 -- No (Just check reachability / connectivity) --> Graph["Use BFS, DFS, or Union-Find (W13)<br/>Complexity: O(V + E)"]
    
    Q1 -- Yes (Find MIN, MAX, or COUNT) --> Q3{"Does the locally optimal choice<br/>guarantee global optimality?"}
    
    Q3 -- Yes (Proved via Exchange Argument) --> Greedy["Use Greedy Algorithm (W14 File 01)<br/>Sort + Scan: O(N log N) or O(N)"]
    
    Q3 -- No / Uncertain --> Q4{"Are subproblems independent<br/>and non-overlapping?"}
    
    Q4 -- Yes --> DC["Use Divide & Conquer (W08)<br/>Merge Sort, Binary Search: O(N log N)"]
    
    Q4 -- No (Heavily Overlapping Subproblems) --> DP["Use Dynamic Programming (W14 Files 02-06)<br/>Check state dimensions: 1D or 2D"]
```

---

## 4. Borderline Showdowns: Greedy vs. Dynamic Programming

The most common trap in technical interviews is confusing a greedy problem with a dynamic programming problem. The following case studies illustrate where greedy breaks and DP becomes mandatory:

### Case Study 1: Fractional Knapsack vs. 0/1 Knapsack
- **Fractional Knapsack:** Items can be sliced into fractions.
  - **Correct Approach: Greedy ($O(N \log N)$)**. Sort items strictly by value density ($v_i / w_i$). Always take as much of the highest-density item as possible. Proved optimal via the exchange argument.
- **0/1 Knapsack:** Items must be taken as whole entities or left behind.
  - **Greedy Fails:** A high-density item might leave behind awkward remaining space that cannot be filled, while two lower-density items might fill the knapsack completely and achieve higher total value.
  - **Correct Approach: 2D Dynamic Programming ($O(N \cdot W)$)**.

### Case Study 2: Unweighted vs. Weighted Interval Scheduling
- **Unweighted Interval Scheduling (Activity Selection):** Every activity has equal value (count = 1).
  - **Correct Approach: Greedy ($O(N \log N)$)**. Sort activities by earliest finish time. Irrevocably pick the next compatible activity.
- **Weighted Interval Scheduling:** Each activity has a distinct profit $w_i$.
  - **Greedy Fails:** Picking the activity that finishes earliest might yield \$1, while a slightly longer activity that finishes a minute later might yield \$1,000.
  - **Correct Approach: Dynamic Programming ($O(N \log N)$)**. Sort by finish time, define $dp[i] = \max(dp[i - 1], w_i + dp[\text{latest\_compatible}(i)])$ using binary search.

### Case Study 3: Canonical vs. Arbitrary Coin Change
- **Canonical Currency (US, Euro, Indian Rupee):** Coins like $[1, 2, 5, 10, 20, 50, 100]$.
  - **Correct Approach: Greedy ($O(\text{number of coins})$)**. Always take the largest denomination that fits.
- **Arbitrary Currency:** Denominations like $[1, 3, 4]$, Target = 6.
  - **Greedy Fails:** Greedy picks $4$, then $1, 1$ (Total: 3 coins). The true optimum is $3 + 3$ (Total: 2 coins).
  - **Correct Approach: Dynamic Programming ($O(N \cdot \text{Amount})$)**.

---

## 5. Top-Down vs. Bottom-Up: Engineering Guidelines

When Dynamic Programming is required, how do you choose between Top-Down Memoization and Bottom-Up Tabulation?

```text
Decision Matrix:
                  TOP-DOWN (Memoization)              BOTTOM-UP (Tabulation)
========================================================================================
When to choose:   - Complex multi-parameter states     - Simple 1D or 2D grid states
                  - Many states are unreachable        - Subproblem dependency order is obvious
                  - Rapid prototyping in interviews    - Space optimization to O(1) is needed
                  - State space is sparse              - High-throughput / Production services

Vulnerabilities:  - Recursion call stack limit (1000) - Computes all states, even unreachable
                  - Higher constant-factor overhead   - Requires topological ordering upfront
```

---

## 6. Python Synthesis & Verification Suite

The following module implements practical decision-making assertions, demonstrating how algorithmic choices match constraints and properties.

```python
"""
Decision Framework: Comparative Tests and Paradigm Verifications
File: 07-choosing-a-technique.md
"""

from typing import List, Tuple


# =====================================================================
# 1. Showdown 1: Arbitrary Coin Change (Greedy vs. DP)
# =====================================================================

def coin_change_greedy_flawed(coins: List[int], amount: int) -> int:
    """Greedy choice: always pick largest coin. May fail on arbitrary coins!"""
    sorted_coins = sorted(coins, reverse=True)
    count = 0
    rem = amount
    for c in sorted_coins:
        if rem >= c:
            num = rem // c
            count += num
            rem -= num * c
    return count if rem == 0 else -1


def coin_change_dp_exact(coins: List[int], amount: int) -> int:
    """Exact DP approach guaranteed to find the true minimum coins."""
    sentinel = amount + 1
    dp = [sentinel] * (amount + 1)
    dp[0] = 0

    for i in range(1, amount + 1):
        for c in coins:
            if c <= i:
                dp[i] = min(dp[i], 1 + dp[i - c])

    return dp[amount] if dp[amount] != sentinel else -1


# =====================================================================
# 2. Showdown 2: Fractional Knapsack (Greedy) vs. 0/1 Knapsack (DP)
# =====================================================================

def fractional_knapsack_greedy(weights: List[float], values: List[float], capacity: float) -> float:
    """Fractional Knapsack: Greedy by density is strictly optimal."""
    items = sorted(zip(weights, values), key=lambda x: x[1] / x[0], reverse=True)
    total_val = 0.0
    rem_cap = capacity

    for wt, val in items:
        if rem_cap <= 0:
            break
        if wt <= rem_cap:
            total_val += val
            rem_cap -= wt
        else:
            total_val += val * (rem_cap / wt)
            rem_cap = 0

    return total_val


def knapsack_01_dp(weights: List[int], values: List[int], capacity: int) -> int:
    """0/1 Knapsack: Dynamic Programming is strictly required."""
    dp = [0] * (capacity + 1)
    for wt, val in zip(weights, values):
        for w in range(capacity, wt - 1, -1):
            dp[w] = max(dp[w], val + dp[w - wt])
    return dp[capacity]


# =====================================================================
# 3. Comprehensive Unit Assertions
# =====================================================================

def test_greedy_vs_dp_coin_change() -> None:
    # On canonical coins [1, 2, 5, 10], both succeed
    canonical_coins = [1, 2, 5, 10]
    target = 18
    assert coin_change_greedy_flawed(canonical_coins, target) == 4  # 10 + 5 + 2 + 1
    assert coin_change_dp_exact(canonical_coins, target) == 4

    # On arbitrary coins [1, 3, 4], target = 6:
    # Greedy picks: 4, 1, 1 (3 coins)
    # DP picks: 3, 3 (2 coins) -> Greedy FAILS!
    arbitrary_coins = [1, 3, 4]
    target = 6
    greedy_res = coin_change_greedy_flawed(arbitrary_coins, target)
    dp_res = coin_change_dp_exact(arbitrary_coins, target)
    assert greedy_res == 3, f"Greedy should take 3 coins, got {greedy_res}"
    assert dp_res == 2, f"DP optimal is 2 coins (3+3), got {dp_res}"
    assert dp_res < greedy_res, "Dynamic Programming proved superior on arbitrary coins"


def test_knapsack_showdown() -> None:
    # Weights: [10, 20, 30], Values: [60, 100, 120], Capacity: 50
    # Densities: 6.0, 5.0, 4.0
    weights = [10, 20, 30]
    values = [60, 100, 120]
    cap = 50

    # Fractional Knapsack takes:
    # Item 0 (wt 10, val 60) + Item 1 (wt 20, val 100) + 2/3 of Item 2 (wt 20, val 80) = 240.0
    frac_val = fractional_knapsack_greedy([float(w) for w in weights], [float(v) for v in values], float(cap))
    assert abs(frac_val - 240.0) < 1e-6

    # 0/1 Knapsack cannot take fractions:
    # Best combinations: Item 1 (20) + Item 2 (30) = wt 50, val 220
    # or Item 0 (10) + Item 1 (20) = wt 30, val 160
    # Max is 220
    val_01 = knapsack_01_dp(weights, values, cap)
    assert val_01 == 220, f"Expected 220, got {val_01}"


def test_constraint_deduction_bounds() -> None:
    # Verify behavior on boundary values
    assert knapsack_01_dp([5], [10], 4) == 0
    assert knapsack_01_dp([5], [10], 5) == 10
    assert coin_change_dp_exact([2], 3) == -1
    assert coin_change_dp_exact([1], 0) == 0


if __name__ == "__main__":
    test_greedy_vs_dp_coin_change()
    test_knapsack_showdown()
    test_constraint_deduction_bounds()
    print("All technique selection and decision framework tests passed successfully!")
```

---

## Summary of the Course Curriculum Progression

Congratulations! Across Weeks 1 to 14, you have systematically built an industrial-grade foundation in Data Structures and Algorithms:
- **Weeks 01–06:** Foundational linear structures, arrays, pointers, linked lists, stacks, and queues.
- **Week 07:** Recursion, backtracking search trees, and memoization preview.
- **Weeks 08–10:** Divide-and-conquer, logarithmic searching, and comparison vs. non-comparison sorting.
- **Weeks 11–12:** Hierarchical structures: Binary Trees, BSTs, Heaps, Priority Queues, and Tries.
- **Week 13:** Graph theory: Adjacency representations, BFS, DFS, Topological Sorting, Union-Find, and Dijkstra's Shortest Path.
- **Week 14:** Greedy optimization, Top-Down Memoization, Bottom-Up Tabulation, 1D & 2D Dynamic Programming, and algorithm decision frameworks.

To solidify your mastery of Week 14, proceed to the lab practice set: [08-greedy-dp-practice.md](08-greedy-dp-practice.md).
