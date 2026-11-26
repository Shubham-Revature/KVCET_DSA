# Greedy Algorithms: The Greedy Choice Property and Canonical Patterns

---

## Learning Objectives

By the end of this topic, you will be able to:

- Formulate the two fundamental pillars of greedy algorithms: the **Greedy Choice Property** and **Optimal Substructure**.
- Explain how a greedy algorithm makes locally optimal choices at each stage without ever looking ahead or backtracking.
- Implement canonical greedy algorithms:
  - **Activity Selection (Interval Scheduling):** Maximizing non-overlapping tasks by sorting by finish time ($O(N \log N)$).
  - **Fractional Knapsack:** Maximizing item value by greedily selecting items by value density ($v_i / w_i$).
  - **Jump Game:** Tracking maximum reachable distance in linear $O(N)$ time.
- Contrast canonical currency systems (where greedy coin change succeeds) with arbitrary denomination systems (where greedy fails).
- Prove the correctness of greedy choices using the **Exchange Argument**.
- Identify when a greedy heuristic fails and dynamic programming is required instead.

---

## Overview

In computer science, **Optimization Problems** require finding the best (maximum or minimum) solution among a large set of candidate solutions.

When faced with an optimization challenge:
- **Brute Force & Backtracking** (Week 7) generates every possible combination. While guaranteed to find the optimum, it suffers from exponential ($O(2^N)$) or factorial ($O(N!)$) time complexity.
- **Dynamic Programming** (covered in files 02–06) solves every subproblem once and combines them systematically, running in polynomial time ($O(N^2)$ or $O(N \cdot W)$).
- **Greedy Algorithms** take a radically faster approach: at every decision point, they choose the **locally optimal immediate option** without looking ahead, and they **never reconsider or backtrack on past choices**.

When a problem possesses the **Greedy Choice Property**, this sequence of local choices directly yields the globally optimal solution in $O(N)$ or $O(N \log N)$ time. 

However, greedy algorithms are deceptive: if the problem does not possess the greedy choice property, a greedy heuristic will make short-sighted decisions that lead to completely suboptimal results. In this module, we dissect how to formulate valid greedy strategies, prove their correctness, and identify their limitations.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Greedy Algorithm** | An algorithmic paradigm that builds a solution step-by-step, always choosing the immediate local optimum. |
| **Greedy Choice Property** | The property that a globally optimal solution can be reached by making locally optimal choices without backtracking. |
| **Optimal Substructure** | The property that an optimal solution to the problem contains optimal solutions to its subproblems. |
| **Exchange Argument** | A formal proof technique showing that any hypothetical optimal solution can be transformed into the greedy solution without reducing quality. |
| **Interval Scheduling** | The problem of selecting the maximum number of non-overlapping activities sharing a resource. |
| **Fractional Knapsack** | A variation of the knapsack problem where fractions of items can be taken, solvable via greedy value-density sorting. |
| **Canonical Coin System** | A currency denomination system (e.g., US or Indian coins) where the greedy algorithm is guaranteed to minimize coin count. |

---

## 1. The Greedy Philosophy

A greedy algorithm adheres to a simple operational rule:
$$\text{At each step, make the choice that looks best right now, and never look back.}$$

### Comparing Algorithmic Paradigms

| Paradigm | Strategy | Memory / State Overhead | Time Complexity | Typical Use Cases |
|---|---|---|---|---|
| **Backtracking (W07)** | Tries a choice, recurses, and **backtracks** if it fails | $O(H)$ recursion stack | Exponential ($O(2^N)$) | N-Queens, Sudoku, Subsets |
| **Dynamic Programming** | Explores all subproblems, **memoizes** intermediate states | $O(N)$ or $O(N^2)$ table | Polynomial ($O(N^2)$) | 0/1 Knapsack, Edit Distance, LCS |
| **Greedy** | Makes **one irrevocable choice** per step; no backtracking | **$O(1)$ auxiliary** (after sorting) | **$O(N \log N)$ or $O(N)$** | Interval Scheduling, Dijkstra, Heapsort |

Because a greedy algorithm never explores alternative branches or re-evaluates decisions, it is exceptionally fast. However, it is only correct if the problem mathematically guarantees that local optimality leads to global optimality.

---

## 2. The Two Pillars of Greedy Algorithms

To prove that a problem can be solved greedily, it must satisfy two mathematical conditions:

### 1. Optimal Substructure
An optimal solution to the overall problem contains within it optimal solutions to subproblems. For example, if the shortest path from $A$ to $C$ passes through $B$, the sub-path from $A$ to $B$ must also be the shortest possible path between $A$ and $B$.

### 2. The Greedy Choice Property
A globally optimal solution can be assembled by making locally optimal (greedy) choices without consulting solutions to subproblems.
- In **Dynamic Programming**, the algorithm solves all subproblems first before deciding which path is best.
- In **Greedy**, the algorithm makes its choice *first*, reducing the remaining problem to a smaller subproblem.

### The Proof Technique: The Exchange Argument
How do we prove that a greedy choice is correct?
1. Assume there exists a hypothetical optimal solution $O$ that differs from our greedy solution $G$.
2. Identify the first point of divergence where $O$ made a non-greedy choice.
3. Show that **exchanging** that non-greedy choice in $O$ with our greedy choice produces a new solution $O'$ that is **at least as good as $O$**.
4. By mathematical induction, we can transform $O$ into $G$ without degrading quality, proving that $G$ is globally optimal!

---

## 3. Pattern 1: Activity Selection (Interval Scheduling)

You are given $N$ activities, each with a `start` time and a `finish` time: `(start, finish)`. A single resource (e.g., a conference room) can only host one activity at a time.
Find the **maximum number of mutually compatible (non-overlapping) activities** that can be scheduled.

```text
Activities:
A1: (1, 4)
A2: (3, 5)
A3: (0, 6)
A4: (5, 7)
A5: (3, 9)
A6: (5, 9)
A7: (6, 10)
A8: (8, 11)
A9: (8, 12)
A10: (2, 14)
A11: (12, 16)
```

### Which Greedy Choice Works?
- **Choice 1: Sort by Start Time?** Fails. An activity starting at time 0 could run until time 100, blocking 20 short activities.
- **Choice 2: Sort by Shortest Duration?** Fails. An activity from (4, 6) of length 2 could conflict with an activity from (1, 5) and another from (5, 9), yielding 1 activity instead of 2.
- **Choice 3: Sort by Finish Time! (Correct)**
  - Select the activity that **finishes earliest**.
  - **Intuition:** Finishing as early as possible frees up the conference room for all remaining activities as quickly as possible!

```python
def activity_selection(activities):
    """
    Selects maximum number of non-overlapping activities.
    activities is a list of tuples: (start_time, finish_time).
    Time Complexity: O(N log N) to sort + O(N) scan.
    Auxiliary Space: O(1) after sorting.
    """
    if not activities:
        return []

    # Sort activities by their finish times in ascending order
    sorted_activities = sorted(activities, key=lambda x: x[1])

    selected = [sorted_activities[0]]
    last_finish_time = sorted_activities[0][1]

    for start, finish in sorted_activities[1:]:
        # If activity starts at or after the previous activity finished -> compatible!
        if start >= last_finish_time:
            selected.append((start, finish))
            last_finish_time = finish

    return selected
```

---

## 4. Pattern 2: The Fractional Knapsack Problem

A thief arrives at a store with a knapsack of maximum weight capacity $W$.
There are $N$ items available. Each item $i$ has a value $v_i$ and a weight $w_i$.
In the **Fractional Knapsack** problem, the thief is allowed to take **arbitrary fractions** of an item (e.g., gold dust, grain, liquids).
Maximize the total value stored in the knapsack.

### The Greedy Choice: Value Density ($v_i / w_i$)
To maximize total value within a weight budget, we should prioritize items that offer the **highest value per unit of weight**:
$$\text{Density}_i = \frac{v_i}{w_i}$$
1. Compute density for every item.
2. Sort items in descending order of density.
3. For each item:
   - If the knapsack can accommodate the entire item, take all of it.
   - If the knapsack cannot fit the entire item, take the fractional portion required to completely fill the remaining capacity, and stop.

```python
def fractional_knapsack(capacity, items):
    """
    Solves Fractional Knapsack via greedy value-density sorting.
    items is a list of tuples: (value, weight).
    Time Complexity: O(N log N)
    Auxiliary Space: O(1)
    """
    # Sort items by value density (value / weight) in descending order
    # item tuple: (value, weight) -> key: value / weight
    sorted_items = sorted(items, key=lambda x: x[0] / x[1], reverse=True)

    total_value = 0.0
    remaining_capacity = capacity

    for value, weight in sorted_items:
        if remaining_capacity == 0:
            break

        if weight <= remaining_capacity:
            # Take the entire item
            total_value += value
            remaining_capacity -= weight
        else:
            # Take the fraction that fits
            fraction = remaining_capacity / weight
            total_value += value * fraction
            remaining_capacity = 0

    return total_value
```

---

## 5. Pattern 3: Coin Change — When Greedy Fails

Given coin denominations and a target amount, find the minimum number of coins needed to make change.

### Canonical Coin Systems (Greedy Works)
In the US coin system `[25, 10, 5, 1]` or Indian rupee denominations `[10, 5, 2, 1]`, a greedy approach (always choosing the largest denomination $\le$ remaining amount) is mathematically guaranteed to produce the minimum number of coins. Such currencies are called **Canonical Coin Systems**.

### Non-Canonical Coin Systems (Greedy Fails!)
Consider an imaginary country with coin denominations:
$$\text{Coins} = [4, 3, 1], \quad \text{Target} = 6$$

Let us trace the Greedy Strategy:
1. Largest coin $\le 6$ is **$4$**. Remaining: $6 - 4 = 2$.
2. Largest coin $\le 2$ is **$1$**. Remaining: $2 - 1 = 1$.
3. Largest coin $\le 1$ is **$1$**. Remaining: $1 - 1 = 0$.
$$\text{Greedy Output: } [4, 1, 1] \implies \mathbf{3 \text{ coins}}$$

**The Globally Optimal Solution:**
$$\text{Two } 3\text{-cent coins: } [3, 3] \implies \mathbf{2 \text{ coins!}}$$

Because the greedy choice locked in the coin $4$, it was blinded to the combination $3 + 3$. This proves that **general Coin Change cannot be solved greedily**; it strictly requires **Dynamic Programming** (covered in file 05).

---

## 6. Pattern 4: Jump Game (Reachability)

You are given an integer array `nums`. You start at the first index, and each element `nums[i]` represents your maximum jump length from that position.
Return `True` if you can reach the last index, or `False` otherwise.

```text
nums = [2, 3, 1, 1, 4] -> True (Jump 1 step from 0 to 1, then 3 steps to index 4)
nums = [3, 2, 1, 0, 4] -> False (All paths reach index 3 with jump 0, trapped!)
```

### The Greedy Strategy: Tracking `max_reachable`
Instead of trying every jump combination recursively ($O(2^N)$), greedily track the **farthest index reachable so far**:
1. Initialize `max_reach = 0`.
2. Iterate through each index $i$:
   - If $i > \text{max\_reach}$, you have walked past the farthest reachable point—return `False`.
   - Update `max_reach = max(max_reach, i + nums[i])`.
   - If `max_reach >= len(nums) - 1`, return `True` immediately!

```python
def can_jump(nums):
    """
    Determines reachability to the last index in linear O(N) time and O(1) space.
    """
    max_reach = 0
    target = len(nums) - 1

    for i, jump in enumerate(nums):
        if i > max_reach:
            # Current index is beyond what can be reached
            return False

        max_reach = max(max_reach, i + jump)
        if max_reach >= target:
            return True

    return True
```

---

## 7. Comprehensive Verification and Edge Cases

```python
# -------------------------------------------------------------
# Test 1: Activity Selection (Interval Scheduling)
# -------------------------------------------------------------
# Activities: (start, finish)
activities = [(1, 4), (3, 5), (0, 6), (5, 7), (3, 9), (5, 9), (6, 10), (8, 11), (8, 12), (2, 14), (12, 16)]
selected = activity_selection(activities)

# Expected optimal selection has 4 activities: (1, 4), (5, 7), (8, 11), (12, 16)
assert len(selected) == 4
assert selected == [(1, 4), (5, 7), (8, 11), (12, 16)]

# Verify all selected intervals are non-overlapping
for i in range(len(selected) - 1):
    assert selected[i][1] <= selected[i + 1][0]

assert activity_selection([]) == []
assert activity_selection([(1, 5)]) == [(1, 5)]


# -------------------------------------------------------------
# Test 2: Fractional Knapsack
# -------------------------------------------------------------
# Items: (value, weight)
# Item 1: (60, 10)  -> density 6.0
# Item 2: (100, 20) -> density 5.0
# Item 3: (120, 30) -> density 4.0
items = [(60, 10), (100, 20), (120, 30)]
capacity = 50

# Greedy takes:
# 1. Item 1 (all): val 60, weight 10. Remaining cap: 40
# 2. Item 2 (all): val 100, weight 20. Remaining cap: 20
# 3. Item 3 (fraction 20/30 = 2/3): val 120 * (2/3) = 80. Remaining cap: 0
# Total value = 60 + 100 + 80 = 240.0
assert fractional_knapsack(capacity=50, items=items) == 240.0

# Zero capacity or empty items
assert fractional_knapsack(0, items) == 0.0
assert fractional_knapsack(50, []) == 0.0


# -------------------------------------------------------------
# Test 3: Jump Game
# -------------------------------------------------------------
assert can_jump([2, 3, 1, 1, 4]) is True
assert can_jump([3, 2, 1, 0, 4]) is False
assert can_jump([0]) is True            # Already at last index!
assert can_jump([2, 0, 0]) is True
assert can_jump([1, 0, 1, 0]) is False

print("All Greedy Algorithm tests and assertions passed successfully!")
```

---

## 8. Common Pitfalls and Clarifications

### 1. Applying Greedy to the 0/1 Knapsack Problem
In the **0/1 Knapsack Problem**, items are discrete: you must either take an entire item or leave it behind (no fractions).
- Consider items: `[(60, 10), (100, 20), (120, 30)]` and `capacity = 50`.
- Sorting by density takes Item 1 (weight 10, val 60) and Item 2 (weight 20, val 100). Remaining capacity is 20. Item 3 (weight 30) cannot fit! Total value = 160.
- But taking Item 2 and Item 3 yields weight $20 + 30 = 50$ and total value $100 + 120 = \mathbf{220}$!
- **Greedy fails on 0/1 Knapsack.** It strictly requires **Dynamic Programming** (covered in file 06).

### 2. Forgetting to Sort First
Most greedy algorithms require an initial sorting step (e.g., sorting by finish time, sorting by density). The algorithm's total runtime is dominated by this sort ($O(N \log N)$), followed by a linear $O(N)$ pass.

---

## Key Takeaways

- **Greedy Algorithms** make irrevocable, locally optimal choices at each step, running in $O(N \log N)$ or $O(N)$ time with minimal memory overhead.
- Requires two pillars: **Optimal Substructure** and the **Greedy Choice Property**.
- **Activity Selection:** Always sort by **earliest finish time** to maximize resource availability.
- **Fractional Knapsack:** Solvable greedily by sorting by **value density ($v_i / w_i$)**.
- When greedy choices fail to produce a global optimum (e.g., non-canonical Coin Change, 0/1 Knapsack), we must utilize **Dynamic Programming**.
- In [02-dynamic-programming-the-idea.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/02-dynamic-programming-the-idea.md), we introduce the core philosophy of **Dynamic Programming**: caching overlapping subproblems to achieve polynomial time solutions.
