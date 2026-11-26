# Week 14 Lab Practice: Greedy Algorithms and Dynamic Programming

---

## Learning Objectives

By the end of this lab practice, you will be able to:

- Implement 7 classic, platform-grade algorithmic challenges spanning Greedy Algorithms and Dynamic Programming in production-ready Python 3.
- Apply the greedy range expansion strategy to solve **Jump Game II** in linear $O(N)$ time.
- Implement $1\text{D}$ dynamic programming with $O(1)$ space optimization for **House Robber**.
- Solve **Coin Change (Fewest Coins)** using unbounded dynamic programming with explicit sentinel handling.
- Formulate the ending-state recurrence to solve **Longest Increasing Subsequence (LIS)** in $O(N^2)$ time.
- Implement the classical **0/1 Knapsack Problem** using a 1D reverse-iteration array in $O(N \cdot W)$ time and $O(W)$ space.
- Solve pairwise string alignment via **Longest Common Subsequence (LCS)** in $O(M \cdot N)$ time.
- Reduce the **Partition Equal Subset Sum** problem to 0/1 Knapsack, validating boolean subset reachability in $O(N \cdot \text{Sum})$.
- Verify all implementations against comprehensive unit test assertions with edge cases and non-trivial inputs.

---

## Overview

This lab problem set brings together the theoretical principles developed across Week 14:
- File 01: [01-greedy-algorithms.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/01-greedy-algorithms.md)
- File 02: [02-dynamic-programming-the-idea.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/02-dynamic-programming-the-idea.md)
- File 03: [03-memoisation-top-down.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/03-memoisation-top-down.md)
- File 04: [04-tabulation-bottom-up.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/04-tabulation-bottom-up.md)
- File 05: [05-classic-1d-dp.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/05-classic-1d-dp.md)
- File 06: [06-2d-dp.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/06-2d-dp.md)
- File 07: [07-choosing-a-technique.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/07-choosing-a-technique.md)

Each problem is accompanied by a concise problem statement, complexity targets, an algorithmic walkthrough, and a clean Python 3 implementation tested with complete assertions.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Jump Game II** | An optimization problem to find the minimum number of jumps required to reach the end of an array. |
| **House Robber** | A 1D DP problem maximizing non-adjacent element sums under security constraints. |
| **Coin Change** | An unbounded DP problem determining the minimum coins needed to make a specific amount. |
| **LIS** | Longest Increasing Subsequence: finding the maximum length of a strictly increasing sub-array. |
| **0/1 Knapsack** | Maximizing total value under a fixed weight budget without dividing items. |
| **LCS** | Longest Common Subsequence between two strings. |
| **Partition Equal Subset** | Determining if an array can be partitioned into two subsets with equal sums. |

---

## Problem Set Overview

| # | Problem Name | Paradigm | Time Target | Space Target |
|---|---|---|---|---|
| 1 | **Jump Game II** | Greedy (Range BFS) | $O(N)$ | $O(1)$ |
| 2 | **House Robber** | 1D Dynamic Programming | $O(N)$ | $O(1)$ |
| 3 | **Coin Change (Fewest Coins)** | 1D Unbounded DP | $O(\text{Amount} \cdot K)$ | $O(\text{Amount})$ |
| 4 | **Longest Increasing Subsequence** | 1D DP (Ending Invariant) | $O(N^2)$ | $O(N)$ |
| 5 | **0/1 Knapsack Problem** | 2D / 1D Dynamic Programming | $O(N \cdot W)$ | $O(W)$ |
| 6 | **Longest Common Subsequence** | 2D Dynamic Programming | $O(M \cdot N)$ | $O(M \cdot N)$ |
| 7 | **Partition Equal Subset Sum** | Knapsack Reduction | $O(N \cdot \text{Sum})$ | $O(\text{Sum})$ |

---

## Problem 1: Jump Game II

### Problem Statement
You are given a 0-indexed array of integers `nums` of length $N$. You are initially positioned at `nums[0]`.
Each element `nums[i]` represents the maximum length of a forward jump from index $i$.
Return the **minimum number of jumps** needed to reach `nums[n - 1]`. You may assume that you can always reach the last index.

### Approach
Instead of testing all paths with DP ($O(N^2)$), use an $O(N)$ **Greedy BFS-range expansion**:
- Maintain the current jump's window: `[left, right]`.
- Within `[left, right]`, find the furthest index reachable: `farthest = max(i + nums[i])`.
- When the loop reaches `right`, increment the jump counter: `jumps += 1`, and update the window: `left = right + 1`, `right = farthest`.

```python
def jump_game_ii(nums: List[int]) -> int:
    """
    Finds the minimum jumps to reach the last index.
    Time Complexity:  O(N)
    Space Complexity: O(1)
    """
    n = len(nums)
    if n <= 1:
        return 0

    jumps = 0
    current_end = 0
    farthest = 0

    # Note: We iterate up to n - 2 because once we reach or exceed n - 1, no further jump is needed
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

## Problem 2: House Robber

### Problem Statement
You are planning to rob houses along a street. Each house has a non-negative cash amount `nums[i]`. Adjacent houses cannot be robbed on the same night. Return the **maximum amount of money** you can rob without alerting the police.

### Approach
Use 1D dynamic programming with two rolling scalar variables:
$$dp[i] = \max(dp[i - 1], \; dp[i - 2] + nums[i])$$

```python
def rob_house(nums: List[int]) -> int:
    """
    Finds maximum loot without robbing adjacent houses.
    Time Complexity:  O(N)
    Space Complexity: O(1)
    """
    rob1 = 0  # dp[i - 2]
    rob2 = 0  # dp[i - 1]

    for money in nums:
        curr = max(rob2, rob1 + money)
        rob1 = rob2
        rob2 = curr

    return rob2
```

---

## Problem 3: Coin Change (Fewest Coins)

### Problem Statement
Given an integer array `coins` and an integer `amount`, return the fewest number of coins needed to make up that amount, or `-1` if impossible. Each coin can be chosen an unlimited number of times.

### Approach
Unbounded DP from 1 up to `amount`:
$$dp[i] = \min_{c \in coins, c \le i} (1 + dp[i - c])$$

```python
def coin_change_min(coins: List[int], amount: int) -> int:
    """
    Computes minimum coins to make amount using unbounded DP.
    Time Complexity:  O(amount * len(coins))
    Space Complexity: O(amount)
    """
    if amount < 0:
        return -1
    if amount == 0:
        return 0

    sentinel = amount + 1
    dp = [sentinel] * (amount + 1)
    dp[0] = 0

    for i in range(1, amount + 1):
        for c in coins:
            if c <= i:
                dp[i] = min(dp[i], 1 + dp[i - c])

    return dp[amount] if dp[amount] != sentinel else -1
```

---

## Problem 4: Longest Increasing Subsequence (LIS)

### Problem Statement
Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

### Approach
Define $dp[i]$ as the length of the LIS ending strictly at index $i$:
$$dp[i] = 1 + \max(\{dp[j] \mid 0 \le j < i \text{ and } nums[j] < nums[i]\} \cup \{0\})$$

```python
def length_of_lis(nums: List[int]) -> int:
    """
    Computes LIS length using O(N^2) dynamic programming.
    Time Complexity:  O(N^2)
    Space Complexity: O(N)
    """
    if not nums:
        return 0

    n = len(nums)
    dp = [1] * n

    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], 1 + dp[j])

    return max(dp)
```

---

## Problem 5: The 0/1 Knapsack Problem

### Problem Statement
Given $N$ items with weights `weights` and values `values`, find the maximum value achievable within capacity `W` without taking fractional items.

### Approach
1D space optimization iterating capacity backward:
$$dp[w] = \max(dp[w], \; val + dp[w - wt])$$

```python
def knapsack_01(weights: List[int], values: List[int], capacity: int) -> int:
    """
    Solves 0/1 knapsack in 1D space with reverse iteration.
    Time Complexity:  O(N * W)
    Space Complexity: O(W)
    """
    dp = [0] * (capacity + 1)

    for wt, val in zip(weights, values):
        for w in range(capacity, wt - 1, -1):
            dp[w] = max(dp[w], val + dp[w - wt])

    return dp[capacity]
```

---

## Problem 6: Longest Common Subsequence (LCS)

### Problem Statement
Given strings `text1` and `text2`, find the length of their longest common subsequence.

### Approach
2D grid alignment DP:
$$dp[i][j] = \begin{cases} 1 + dp[i-1][j-1] & \text{if } text1[i-1] == text2[j-1] \\ \max(dp[i-1][j], dp[i][j-1]) & \text{otherwise} \end{cases}$$

```python
def longest_common_subsequence(text1: str, text2: str) -> int:
    """
    Computes length of LCS between text1 and text2.
    Time Complexity:  O(M * N)
    Space Complexity: O(M * N)
    """
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = 1 + dp[i - 1][j - 1]
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]
```

---

## Problem 7: Partition Equal Subset Sum

### Problem Statement
Given an integer array `nums`, return `True` if you can partition the array into two subsets such that the sum of elements in both subsets is equal, or `False` otherwise.

### Approach (Reduction to 0/1 Knapsack)
1. Let $S = \sum nums$. If $S$ is odd, return `False` immediately (cannot divide an odd sum into two equal integers).
2. The target sum for one subset is $T = S / 2$.
3. The problem reduces to: *Can we find a subset of numbers that sums exactly to $T$?*
4. Use a 1D boolean DP array `dp[w]` where `dp[w]` is `True` if sum $w$ is achievable, iterating backward from $T$ down to $num$.

```python
def can_partition_equal_subset(nums: List[int]) -> bool:
    """
    Determines if nums can be partitioned into two subsets of equal sum.
    Time Complexity:  O(N * Target) where Target = Sum(nums) / 2
    Space Complexity: O(Target)
    """
    total_sum = sum(nums)
    if total_sum % 2 != 0:
        return False

    target = total_sum // 2
    dp = [False] * (target + 1)
    dp[0] = True  # Sum 0 is always achievable (empty set)

    for num in nums:
        for w in range(target, num - 1, -1):
            if dp[w - num]:
                dp[w] = True

        if dp[target]:
            return True

    return dp[target]
```

---

## Comprehensive Test Suite & Assertions

```python
"""
Week 14 Lab Practice Test Suite
File: 08-greedy-dp-practice.md
"""

from typing import List


def run_all_lab_tests() -> None:
    # 1. Jump Game II
    assert jump_game_ii([2, 3, 1, 1, 4]) == 2  # Jump 0 -> 1 -> 4
    assert jump_game_ii([2, 3, 0, 1, 4]) == 2
    assert jump_game_ii([0]) == 0
    assert jump_game_ii([1, 2]) == 1

    # 2. House Robber
    assert rob_house([1, 2, 3, 1]) == 4  # Rob 1 + 3 = 4
    assert rob_house([2, 7, 9, 3, 1]) == 12  # Rob 2 + 9 + 1 = 12
    assert rob_house([10]) == 10
    assert rob_house([]) == 0

    # 3. Coin Change
    assert coin_change_min([1, 2, 5], 11) == 3
    assert coin_change_min([2], 3) == -1
    assert coin_change_min([1], 0) == 0

    # 4. Longest Increasing Subsequence
    assert length_of_lis([10, 9, 2, 5, 3, 7, 101, 18]) == 4
    assert length_of_lis([0, 1, 0, 3, 2, 3]) == 4
    assert length_of_lis([7, 7, 7, 7]) == 1
    assert length_of_lis([]) == 0

    # 5. 0/1 Knapsack
    assert knapsack_01([1, 2, 3], [10, 15, 40], 6) == 65
    assert knapsack_01([10], [50], 5) == 0
    assert knapsack_01([], [], 10) == 0

    # 6. Longest Common Subsequence
    assert longest_common_subsequence("abcde", "ace") == 3
    assert longest_common_subsequence("abc", "abc") == 3
    assert longest_common_subsequence("abc", "def") == 0

    # 7. Partition Equal Subset Sum
    # [1, 5, 11, 5] -> sum 22 -> target 11. Subsets: [1, 5, 5] and [11] -> True
    assert can_partition_equal_subset([1, 5, 11, 5]) is True
    # [1, 2, 3, 5] -> sum 11 (odd) -> False
    assert can_partition_equal_subset([1, 2, 3, 5]) is False
    # [1, 2, 5] -> sum 8 -> target 4. No subset sums to 4 -> False
    assert can_partition_equal_subset([1, 2, 5]) is False
    # Single element -> False
    assert can_partition_equal_subset([10]) is False

    print("All 7 lab practice problems passed all assertions successfully!")


if __name__ == "__main__":
    run_all_lab_tests()
```

---

## Lab Completion Checklist

- [x] Implemented Jump Game II in $O(N)$ greedy time.
- [x] Implemented House Robber with $O(1)$ space optimization.
- [x] Solved Coin Change using unbounded DP with sentinel handling.
- [x] Implemented LIS with the ending-state invariant in $O(N^2)$ time.
- [x] Implemented 0/1 Knapsack with 1D reverse iteration in $O(W)$ space.
- [x] Implemented Longest Common Subsequence (LCS) 2D dynamic programming.
- [x] Reduced Partition Equal Subset Sum to 0/1 Knapsack.
- [x] Tested all 7 algorithms against extensive unit test assertions.
