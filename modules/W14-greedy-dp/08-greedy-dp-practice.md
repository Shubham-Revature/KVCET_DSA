# Week 14 Lab Practice: Greedy Algorithms and Dynamic Programming

---

## Learning Objectives

By the end of this lab practice, you will be able to:

- Implement 8 classic platform problems spanning Greedy Algorithms and Dynamic Programming in Python 3.
- Apply range-greedy expansion to minimize transitions (**Jump Game II**).
- Greedily match resources to demands using two pointers on sorted arrays (**Assign Cookies**).
- Formulate activity-selection greedy pruning by sorting interval endpoints (**Non-overlapping Intervals**).
- Solve circular gas and cost balance tracking in linear time (**Gas Station**).
- Reduce subset-sum reachability to a space-optimized 0/1 knapsack formulation (**Partition Equal Subset Sum**).
- Model multi-duration pass decisions across discrete calendars (**Min Cost Tickets**).
- Formulate unbounded square decompositions using bottom-up tabulation (**Perfect Squares**).
- Transform element-deletion dependencies into non-adjacent house robber transitions (**Delete and Earn**).
- State the time and space complexity for greedy and dynamic programming solutions.

---

## Overview

This lab problem set brings together the algorithmic paradigms developed across Week 14:
- File 01: [01-greedy-algorithms.md](01-greedy-algorithms.md)
- File 02: [02-dynamic-programming-the-idea.md](02-dynamic-programming-the-idea.md)
- File 03: [03-memoisation-top-down.md](03-memoisation-top-down.md)
- File 04: [04-tabulation-bottom-up.md](04-tabulation-bottom-up.md)
- File 05: [05-classic-1d-dp.md](05-classic-1d-dp.md)
- File 06: [06-2d-dp.md](06-2d-dp.md)
- File 07: [07-choosing-a-technique.md](07-choosing-a-technique.md)

Each problem features a problem statement, an algorithmic strategy walkthrough, a self-contained Python implementation with written complexity analysis, and verification unit tests.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Greedy Choice** | Selecting the locally best option at each step, relying on problem invariants to guarantee global optimality. |
| **Activity Selection** | A greedy pattern where intervals are sorted by end times to maximize non-overlapping selections. |
| **Circuit Invariant** | In circular routing, if the total sum of gas is at least the total cost, a valid starting station is guaranteed to exist. |
| **Subset Sum Reduction** | Formulating decision problems as 0/1 knapsack instances over half of the array sum. |
| **Point Aggregation** | Grouping values to transform value-adjacency constraints into non-adjacent DP selections. |

---

## Problem Set Overview

| # | Problem Name | Paradigm | Time Target | Space Target |
|---|---|---|---|---|
| 1 | **Jump Game II** | Greedy (Range Expansion) | $O(N)$ | $O(1)$ |
| 2 | **Assign Cookies** | Greedy (Two Pointers) | $O(N \log N + M \log M)$ | $O(1)$ |
| 3 | **Non-overlapping Intervals** | Greedy (Interval Scheduling) | $O(N \log N)$ | $O(1)$ |
| 4 | **Gas Station** | Greedy (Running Balance) | $O(N)$ | $O(1)$ |
| 5 | **Partition Equal Subset Sum** | 0/1 Knapsack Reduction | $O(N \cdot \text{Target})$ | $O(\text{Target})$ |
| 6 | **Min Cost Tickets** | 1D Dynamic Programming | $O(\text{LastDay})$ | $O(\text{LastDay})$ |
| 7 | **Perfect Squares** | 1D Dynamic Programming | $O(N \sqrt{N})$ | $O(N)$ |
| 8 | **Delete and Earn** | 1D DP (Reduction to House Robber) | $O(N + \text{MaxVal})$ | $O(\text{MaxVal})$ |

---

## Problem 1: Jump Game II

### Problem Statement
You are given a 0-indexed array of integers `nums` of length $N$. You are initially positioned at `nums[0]`. Each element `nums[i]` represents the maximum length of a forward jump from index $i$.

Return the **minimum number of jumps** needed to reach `nums[n - 1]`. You may assume that you can always reach the last index.

**Example:**
```text
nums = [2, 3, 1, 1, 4]
Output: 2 (Jump 1 step from index 0 to 1, then 3 steps to index 4)
```

### Algorithmic Strategy
Instead of quadratic dynamic programming ($O(N^2)$), use an $O(N)$ **Greedy BFS-range expansion**:
1. Maintain the current jump's reachable boundary: `current_end`.
2. Within `[0, current_end]`, track the furthest reachable index: `farthest = max(farthest, i + nums[i])`.
3. When the loop index reaches `current_end`, increment `jumps += 1` and advance `current_end = farthest`.
4. Stop when `current_end >= n - 1`.

```python
from typing import List


def jump_game_ii(nums: List[int]) -> int:
    """Finds the minimum jumps to reach the last index."""
    # O(N) time, single pass through array. O(1) space, only index pointers tracked.
    n = len(nums)
    if n <= 1:
        return 0

    jumps = 0
    current_end = 0
    farthest = 0

    for i in range(n - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
            if current_end >= n - 1:
                break

    return jumps
```

---

## Problem 2: Assign Cookies

### Problem Statement
Assume you are an awesome parent and want to give your children some cookies. But, you should give each child at most one cookie.

Each child $i$ has a greed factor `g[i]`, which is the minimum size of a cookie that the child will be content with; and each cookie $j$ has a size `s[j]`. If `s[j] >= g[i]`, we can assign the cookie $j$ to the child $i$, and the child $i$ will be content. Your goal is to maximize the number of your content children and output the maximum number.

**Example:**
```text
g = [1, 2, 3], s = [1, 1]
Output: 1 (You have 3 children and 2 cookies. The greed factors of 3 children are 1, 2, 3. Even though you have 2 cookies, since their size is both 1, you can only make the child whose greed factor is 1 content.)
```

### Algorithmic Strategy
1. Sort both the greed factors `g` and cookie sizes `s` in ascending order.
2. Iterate through cookies with pointer `cookie_j` and children with `child_i`.
3. Greedily satisfy the child with the smallest greed factor using the smallest adequate cookie.
4. If `s[cookie_j] >= g[child_i]`, advance both pointers; otherwise, advance only the cookie pointer to find a larger cookie.

```python
from typing import List


def find_content_children(g: List[int], s: List[int]) -> int:
    """Maximizes content children by greedily assigning smallest adequate cookies."""
    # O(N log N + M log M) time for sorting greed factors and cookie sizes. O(1) space.
    g.sort()
    s.sort()
    child_i, cookie_j = 0, 0

    while child_i < len(g) and cookie_j < len(s):
        if s[cookie_j] >= g[child_i]:
            child_i += 1
        cookie_j += 1

    return child_i
```

---

## Problem 3: Non-overlapping Intervals

### Problem Statement
Given an array of intervals `intervals` where `intervals[i] = [start_i, end_i]`, return the minimum number of intervals you need to remove to make the rest of the intervals non-overlapping.

**Example:**
```text
intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1 (Remove [1,3] so that the remaining intervals are non-overlapping.)
```

### Algorithmic Strategy
1. Minimizing removals is equivalent to **maximizing the number of compatible non-overlapping intervals** (the classic Activity Selection problem).
2. Sort intervals by their **end coordinates**: `intervals.sort(key=lambda x: x[1])`.
3. Iterate through intervals. If the current interval's start is less than `prev_end`, it overlaps with the earliest-ending compatible interval, so increment `removals`.
4. Otherwise, update `prev_end = interval[1]`.

```python
from typing import List


def erase_overlap_intervals(intervals: List[List[int]]) -> int:
    """Finds minimum intervals to remove to make the rest non-overlapping."""
    # O(N log N) time for sorting by end coordinates. O(1) space.
    if not intervals:
        return 0

    intervals.sort(key=lambda x: x[1])
    removals = 0
    prev_end = intervals[0][1]

    for i in range(1, len(intervals)):
        if intervals[i][0] < prev_end:
            removals += 1
        else:
            prev_end = intervals[i][1]

    return removals
```

---

## Problem 4: Gas Station

### Problem Statement
There are $N$ gas stations along a circular route, where the amount of gas at the $i$-th station is `gas[i]`. You have a car with an unlimited gas tank and it costs `cost[i]` of gas to travel from the $i$-th station to its next $(i + 1)$-th station. You begin the journey with an empty tank at one of the gas stations.

Given two integer arrays `gas` and `cost`, return the starting gas station's index if you can travel around the circuit once in the clockwise direction, otherwise return `-1`. If there exists a solution, it is guaranteed to be unique.

**Example:**
```text
gas = [1,2,3,4,5], cost = [3,4,5,1,2]
Output: 3
```

### Algorithmic Strategy
1. **Global Feasibility:** If $\sum \text{gas} < \sum \text{cost}$, it is impossible to complete a full circuit; return `-1`.
2. **Greedy Start Selection:** Maintain `total_tank = 0`. Iterate through stations $i$:
   - Add `gas[i] - cost[i]` to `total_tank`.
   - If `total_tank < 0`, no station from `start_index` up to $i$ can serve as a valid start (each accumulated a non-negative balance that eventually dropped below 0). Reset `start_index = i + 1` and `total_tank = 0`.
3. Return `start_index`.

```python
from typing import List


def can_complete_circuit(gas: List[int], cost: List[int]) -> int:
    """Finds starting gas station index to complete circular circuit."""
    # O(N) time, single pass calculating running tank balance. O(1) space.
    if sum(gas) < sum(cost):
        return -1

    total_tank = 0
    start_index = 0

    for i in range(len(gas)):
        total_tank += gas[i] - cost[i]
        if total_tank < 0:
            start_index = i + 1
            total_tank = 0

    return start_index
```

---

## Problem 5: Partition Equal Subset Sum

### Problem Statement
Given an integer array `nums`, return `True` if you can partition the array into two subsets such that the sum of the elements in both subsets is equal, or `False` otherwise.

**Example:**
```text
nums = [1, 5, 11, 5]
Output: True (The array can be partitioned as [1, 5, 5] and [11].)
```

### Algorithmic Strategy
1. If the total sum of `nums` is odd, equal integer partitioning is impossible; return `False`.
2. Target subset sum is `target = sum(nums) // 2`.
3. This is a boolean 0/1 Knapsack problem: can we select a subset that sums exactly to `target`?
4. Allocate a 1D boolean array `dp = [False] * (target + 1)` with `dp[0] = True`.
5. For each number `num` in `nums`, iterate $w$ backward from `target` down to `num`:
   $$dp[w] = dp[w] \lor dp[w - num]$$

```python
from typing import List


def can_partition(nums: List[int]) -> bool:
    """Checks if array can be partitioned into two subsets with equal sum."""
    # O(N * Target) time, iterating through numbers and target sums. O(Target) space.
    total = sum(nums)
    if total % 2 != 0:
        return False

    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True

    for num in nums:
        for w in range(target, num - 1, -1):
            if dp[w - num]:
                dp[w] = True

    return dp[target]
```

---

## Problem 6: Min Cost Tickets

### Problem Statement
You have planned some train traveling one year in advance. The days of the year in which you will travel are given as an integer array `days`. Each day is an integer from 1 to 365.

Train tickets are sold in three different ways:
- A 1-day pass is sold for `costs[0]` dollars.
- A 7-day pass is sold for `costs[1]` dollars.
- A 30-day pass is sold for `costs[2]` dollars.

The passes allow that many days of consecutive travel. Return the minimum number of dollars you need to travel every day in the given list of `days`.

**Example:**
```text
days = [1,4,6,7,8,20], costs = [2,7,15]
Output: 11
```

### Algorithmic Strategy
1. Store travel days in a set `day_set` for $O(1)$ membership checks.
2. Let $dp[i]$ be the minimum cost to cover all travel days up to day $i$, up to `last_day = days[-1]`.
3. For day $i$ from 1 to `last_day`:
   - If day $i$ is not a travel day: $dp[i] = dp[i - 1]$.
   - If day $i$ is a travel day, take the minimum of 3 pass options:
     $$dp[i] = \min(dp[i - 1] + costs[0], \; dp[\max(0, i - 7)] + costs[1], \; dp[\max(0, i - 30)] + costs[2])$$

```python
from typing import List


def mincost_tickets(days: List[int], costs: List[int]) -> int:
    """Computes minimum cost to travel on all given days."""
    # O(LastDay) time, computes cost for each day up to max day. O(LastDay) space.
    day_set = set(days)
    last_day = days[-1]
    dp = [0] * (last_day + 1)

    for i in range(1, last_day + 1):
        if i not in day_set:
            dp[i] = dp[i - 1]
        else:
            dp[i] = min(
                dp[i - 1] + costs[0],
                dp[max(0, i - 7)] + costs[1],
                dp[max(0, i - 30)] + costs[2]
            )

    return dp[last_day]
```

---

## Problem 7: Perfect Squares

### Problem Statement
Given an integer $n$, return the least number of perfect square numbers that sum to $n$.

A **perfect square** is an integer that is the square of an integer; in other words, it is the product of some integer with itself (e.g., 1, 4, 9, 16).

**Example:**
```text
n = 12
Output: 3 (12 = 4 + 4 + 4)
```

### Algorithmic Strategy
1. This is an unbounded Coin Change variant where the available denominations are perfect squares $\{1^2, 2^2, 3^2, \dots, j^2 \le n\}$.
2. Initialize `dp = [float("inf")] * (n + 1)` with `dp[0] = 0`.
3. For each target $i$ from 1 to $n$:
   - For every integer $j$ where $j^2 \le i$:
     $$dp[i] = \min(dp[i], \; 1 + dp[i - j^2])$$
4. Return $dp[n]$.

```python
def num_squares(n: int) -> int:
    """Finds least number of perfect square numbers that sum to n."""
    # O(N * sqrt(N)) time, evaluates squares up to i for each target. O(N) space.
    dp = [float("inf")] * (n + 1)
    dp[0] = 0

    for i in range(1, n + 1):
        j = 1
        while j * j <= i:
            dp[i] = min(dp[i], dp[i - j * j] + 1)
            j += 1

    return int(dp[n])
```

---

## Problem 8: Delete and Earn

### Problem Statement
You are given an integer array `nums`. You want to maximize the number of points you get by performing the following operation any number of times:
- Pick any `nums[i]` and delete it to earn `nums[i]` points. Afterwards, you must delete **every** element equal to `nums[i] - 1` and **every** element equal to `nums[i] + 1`.

Return the maximum number of points you can earn.

**Example:**
```text
nums = [3, 4, 2]
Output: 6 (Delete 4 to earn 4 points, deleting 3. Then delete 2 to earn 2 points. Total = 6.)
```

### Algorithmic Strategy
1. **Reduction to House Robber:**
   - If we pick value $x$, we earn all occurrences of $x$ (points $= x \times \text{count}[x]$).
   - Picking $x$ prohibits picking $x - 1$ and $x + 1$.
   - This matches House Robber where values are houses, and adjacent values cannot both be selected!
2. Aggregate points per value: `points[x] = x * count(x)`.
3. Run space-optimized House Robber from 1 to $\max(nums)$:
   $$curr = \max(rob2, \; rob1 + points[val])$$

```python
from collections import Counter
from typing import List


def delete_and_earn(nums: List[int]) -> int:
    """Maximizes points by choosing numbers while deleting neighbors nums[i] +/- 1."""
    # O(N + MaxVal) time, aggregates points by value and runs House Robber. O(MaxVal) space.
    if not nums:
        return 0

    points = Counter()
    for num in nums:
        points[num] += num

    max_val = max(points.keys())
    rob1, rob2 = 0, 0

    for val in range(1, max_val + 1):
        curr = max(rob2, rob1 + points[val])
        rob1 = rob2
        rob2 = curr

    return rob2
```

---

## Comprehensive Unit Verification

```python
from collections import Counter
from typing import List

# -------------------------------------------------------------
# Test 1: Jump Game II
# -------------------------------------------------------------
assert jump_game_ii([2, 3, 1, 1, 4]) == 2
assert jump_game_ii([2, 3, 0, 1, 4]) == 2
assert jump_game_ii([1]) == 0


# -------------------------------------------------------------
# Test 2: Assign Cookies
# -------------------------------------------------------------
assert find_content_children([1, 2, 3], [1, 1]) == 1
assert find_content_children([1, 2], [1, 2, 3]) == 2
assert find_content_children([1, 2, 3], []) == 0


# -------------------------------------------------------------
# Test 3: Non-overlapping Intervals
# -------------------------------------------------------------
assert erase_overlap_intervals([[1, 2], [2, 3], [3, 4], [1, 3]]) == 1
assert erase_overlap_intervals([[1, 2], [1, 2], [1, 2]]) == 2
assert erase_overlap_intervals([[1, 2], [2, 3]]) == 0


# -------------------------------------------------------------
# Test 4: Gas Station
# -------------------------------------------------------------
assert can_complete_circuit([1, 2, 3, 4, 5], [3, 4, 5, 1, 2]) == 3
assert can_complete_circuit([2, 3, 4], [3, 4, 3]) == -1


# -------------------------------------------------------------
# Test 5: Partition Equal Subset Sum
# -------------------------------------------------------------
assert can_partition([1, 5, 11, 5]) is True
assert can_partition([1, 2, 3, 5]) is False
assert can_partition([2]) is False


# -------------------------------------------------------------
# Test 6: Min Cost Tickets
# -------------------------------------------------------------
days1 = [1, 4, 6, 7, 8, 20]
costs1 = [2, 7, 15]
assert mincost_tickets(days1, costs1) == 11

days2 = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 30, 31]
assert mincost_tickets(days2, costs1) == 17


# -------------------------------------------------------------
# Test 7: Perfect Squares
# -------------------------------------------------------------
assert num_squares(12) == 3  # 4 + 4 + 4
assert num_squares(13) == 2  # 4 + 9
assert num_squares(1) == 1
assert num_squares(16) == 1


# -------------------------------------------------------------
# Test 8: Delete and Earn
# -------------------------------------------------------------
assert delete_and_earn([3, 4, 2]) == 6
assert delete_and_earn([2, 2, 3, 3, 3, 4]) == 9
assert delete_and_earn([]) == 0

print("All Week 14 Greedy and Dynamic Programming practice tests passed successfully!")
```

---

## Key Takeaways

- **Greedy Range BFS (Jump Game II):** Track the furthest reachable index within each jump's window to achieve optimal linear time.
- **Two-Pointer Greedy Matching (Assign Cookies):** Sort both consumer demands and supplier resources to satisfy constraints with minimal waste.
- **Activity Selection (Non-overlapping Intervals):** Sorting by interval end time guarantees maximal room for subsequent non-overlapping choices.
- **Running Balance Invariant (Gas Station):** When total supply exceeds total cost, the station following the most negative deficit point is the unique valid start.
- **Subset Sum Reduction (Partition Equal Subset Sum):** Transform boolean partition questions into 0/1 knapsack subproblems over $\text{Total} / 2$.
- **Calendar DP (Min Cost Tickets):** Progress day by day, taking the minimum over candidate pass durations.
- **Unbounded Square Transitions (Perfect Squares):** Evaluate all square choices up to $\sqrt{N}$ at each subproblem amount.
- **Constraint Reduction (Delete and Earn):** Aggregate raw numbers into total points per value to reduce complex elimination rules to standard House Robber.
- In **[Week 15: Choose & Justify Structures and Algorithms](../W15-choose-justify/01-choosing-a-technique.md)**, we conclude the curriculum by synthesizing all paradigms into an end-to-end algorithm selection and justification methodology.
