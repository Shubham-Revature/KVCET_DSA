# Classic 1D Dynamic Programming: Patterns and State Formulations

---

## Learning Objectives

By the end of this topic, you will be able to:

- Master the four essential patterns of **1D Dynamic Programming**: Prefix Subproblems, Circular Reductions, Unbounded knapsack transitions, and Quad-time Sequence Alignments.
- Solve and contrast **House Robber I** (linear street) and **House Robber II** (circular street), decomposing a cyclic topology into two independent linear dynamic programming runs.
- Implement **Coin Change (Fewest Coins)**, deriving the unbounded recurrence $dp[i] = \min_{c} (1 + dp[i - c])$ and managing unreachable states via sentinel values.
- Formulate and solve the classical $O(N^2)$ **Longest Increasing Subsequence (LIS)**, understanding why the state definition requires fixing the ending element: "LIS ending strictly at index $i$".
- Implement the **Word Break** problem using dynamic programming with hash-set lookups.
- Validate all implementations with comprehensive unit test assertions, verifying correct handling of unsolvable targets, duplicate values, and boundary inputs.

---

## Overview

One-Dimensional (1D) Dynamic Programming represents the cornerstone of dynamic programming in interviews and algorithmic engineering. A problem is classified as 1D DP when its subproblem state can be uniquely characterized by a single scalar parameter—such as an array prefix index $i$, a string index $k$, or a remaining monetary amount $w$.

While the state space is simply a 1D vector of length $N$, the nature of the **state transition** varies significantly across problem archetypes:

```mermaid
graph TD
    Patterns["1D DP Transition Archetypes"]
    
    P1["1. Constant Window Lookback<br/>dp[i] depends on dp[i-1], dp[i-2]<br/>Time: O(N) | Space: O(1)"]
    P2["2. Circular Topology Reduction<br/>Decompose circular cycle into 2 linear DP passes<br/>Time: O(N) | Space: O(1)"]
    P3["3. Variable-Choice Unbounded Lookback<br/>dp[i] = min over all coins c of dp[i - c]<br/>Time: O(Amount * Coins) | Space: O(Amount)"]
    P4["4. All-Prefix Search (LIS)<br/>dp[i] = max over all j < i of dp[j] + 1<br/>Time: O(N^2) | Space: O(N)"]
    
    Patterns --> P1
    Patterns --> P2
    Patterns --> P3
    Patterns --> P4
```

In this module, we dissect each of these canonical patterns, establishing clear mental models for state definition and boundary handling.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **1D Dynamic Programming** | DP where the subproblem state is parameterized by a single variable (e.g., array index or capacity). |
| **Prefix Subproblem** | Defining subproblems over prefixes $[0 \dots i]$ of an input array or sequence. |
| **Circular Reduction** | A technique that breaks a cyclic constraint (where the first and last elements are neighbors) into two linear sub-instances. |
| **Unbounded Transition** | A state transition where choices (such as coin denominations) can be selected an unlimited number of times. |
| **LIS (Longest Increasing Subsequence)** | The longest sequence of elements from an array that appear in strictly increasing order without changing relative order. |
| **Ending State Invariant** | Defining $dp[i]$ as the optimal solution *that must include or end at element $i$*, ensuring consistency during comparisons. |
| **Sentinel Value** | A dummy value (e.g., `float('inf')` or `-1`) used to denote impossible or unreachable states. |
| **Word Break** | Determining whether a string can be segmented into a space-separated sequence of valid dictionary words. |

---

## 1. Pattern 1: Circular House Robber (House Robber II)

In [File 04](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/04-tabulation-bottom-up.md), we solved the linear House Robber problem where houses are arranged in a straight line.

Now consider the circular variant: **House Robber II**.
The houses are arranged in a **circle**. That means the first house is adjacent to the last house!
If you rob the first house (`nums[0]`), you **cannot** rob the last house (`nums[n - 1]`). Conversely, if you rob the last house, you cannot rob the first house.

```text
Circular Arrangement:
        House 0  ----  House 1
          /              \
     House 3  -------- House 2
  (House 0 and House 3 are adjacent!)
```

### The Reduction Trick
A circular dependency breaks standard left-to-right topological ordering. How do we resolve it?
Notice that among the two conflicting houses (`nums[0]` and `nums[n - 1]`), we can rob **at most one** of them:
- **Case 1:** Exclude the last house. Solve linear House Robber on the slice: `nums[0 : n - 1]`.
- **Case 2:** Exclude the first house. Solve linear House Robber on the slice: `nums[1 : n]`.

The maximum loot possible on the circular street is simply:
$$\text{Max Loot} = \max(\text{linear\_rob}(nums[0 : n - 1]), \; \text{linear\_rob}(nums[1 : n]))$$

We have decomposed one complex cyclic problem into two standard linear problems, maintaining $O(N)$ time and $O(1)$ auxiliary space!

---

## 2. Pattern 2: Coin Change (Fewest Coins)

### Problem Statement
You are given an integer array `coins` representing coin denominations and an integer `amount` representing a target total money.
Return the **fewest number of coins** that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return `-1`.
You may assume that you have an **infinite number** of each kind of coin.

### Step 1: State Definition
Let $dp[i]$ be the **minimum number of coins needed to make up amount $i$**.

### Step 2: State Transition
To form amount $i$, suppose our *last coin* chosen was coin $c \in coins$ (where $c \le i$).
Before picking coin $c$, we must have formed amount $i - c$.
To minimize the total coins for amount $i$, we take 1 plus the minimum coins needed for amount $i - c$, taken over all available coins:
$$dp[i] = \min_{c \in coins, \; c \le i} \left(1 + dp[i - c]\right)$$

### Step 3: Base Cases and Sentinel Values
- Base Case: $dp[0] = 0$ (0 coins are needed to make amount 0).
- Initialization: Set $dp[i] = \infty$ for all $i > 0$. In Python, we can initialize with `amount + 1` (since the absolute maximum coins possible using 1-cent coins is `amount`, so `amount + 1` serves as an unreachable sentinel).
- Unsolvable Check: If $dp[amount]$ remains `amount + 1`, no valid combination exists; return `-1`.

```text
Example: coins = [1, 2, 5], amount = 11
dp[0] = 0
dp[1] = 1 + dp[0] = 1              (coin 1)
dp[2] = min(1+dp[1], 1+dp[0]) = 1  (coin 2)
dp[5] = min(...) = 1               (coin 5)
...
dp[11] = 1 + dp[11 - 5] = 1 + dp[6] = 1 + 2 = 3 (Coins: [5, 5, 1])
```

---

## 3. Pattern 3: Longest Increasing Subsequence (LIS)

### Problem Statement
Given an integer array `nums`, return the length of the **longest strictly increasing subsequence**.

A **subsequence** is a sequence that can be derived from an array by deleting some or no elements without changing the order of the remaining elements. For example, `[3, 6, 2, 7]` is a subsequence of `[0, 3, 1, 6, 2, 2, 7]`.

### The State Definition Trap
A naive state definition might be:
"Let $dp[i]$ = the length of the LIS in the subarray $nums[0 \dots i]$."
**Why this fails:** If you only know the length of the LIS in $nums[0 \dots i - 1]$, you do not know the *value* of the last element in that subsequence! Without knowing the ending value, you cannot decide whether $nums[i]$ can be appended to it.

### The Correct Invariant: The Ending State
$$\text{Let } dp[i] = \text{the length of the longest increasing subsequence that \textbf{ends strictly at index }} i.$$

By forcing $nums[i]$ to be the final element of the subsequence:
1. Every element $nums[j]$ (where $j < i$) that is strictly smaller than $nums[i]$ ($nums[j] < nums[i]$) can serve as a valid predecessor to $nums[i]$.
2. The recurrence scans all previous indices $j < i$:
   $$dp[i] = 1 + \max(\{dp[j] \mid 0 \le j < i \text{ and } nums[j] < nums[i]\} \cup \{0\})$$
3. Base Case: $dp[i] = 1$ for all $i$ (a single element is an increasing subsequence of length 1).
4. Overall Answer: The overall LIS is not necessarily at the last index $dp[n - 1]$; it is the maximum value across the entire table:
   $$\text{LIS Length} = \max_{0 \le i < n} dp[i]$$

**Complexity:** Two nested loops $\implies O(N^2)$ time and $O(N)$ space. (Note: LIS can be optimized to $O(N \log N)$ using patient sorting and binary search; we explore that trade-off in File 07).

---

## 4. Pattern 4: Word Break

### Problem Statement
Given a string `s` and a dictionary of strings `wordDict`, return `True` if `s` can be segmented into a space-separated sequence of one or more dictionary words.
You may reuse dictionary words an unlimited number of times.

### Step-by-Step DP Formulation
1. **State:** Let $dp[i]$ be a boolean flag (`True` or `False`) indicating whether the prefix $s[0 \dots i]$ can be validly segmented.
2. **Base Case:** $dp[0] = True$ (An empty string prefix is vacuously valid).
3. **Transition:** For each ending position $i$ from $1$ to $N$, check all possible split points $j$ from $0$ to $i - 1$:
   $$dp[i] = \text{True} \quad \text{if there exists some } j < i \text{ such that } dp[j] == \text{True and } s[j : i] \in wordDict$$
4. **Answer:** $dp[N]$.

```text
Example: s = "leetcode", wordDict = ["leet", "code"]
dp[0] = True   ("")
dp[4] = True   ("leet" in dict and dp[0] is True)
dp[8] = True   ("code" in dict and dp[4] is True)
Result: dp[8] is True.
```

---

## 5. Python Implementation & Verification

The following script implements all four 1D dynamic programming patterns with unit assertions covering nominal, cyclic, unsolvable, and edge-case inputs.

```python
"""
Classic 1D Dynamic Programming Patterns and Test Suite
File: 05-classic-1d-dp.md
"""

from typing import List, Set


# =====================================================================
# 1. House Robber II (Circular Topology)
# =====================================================================

def rob_circular(nums: List[int]) -> int:
    """
    Solves House Robber II on a circular street.
    Time Complexity:  O(N)
    Space Complexity: O(1)
    """
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]

    def rob_linear(houses: List[int]) -> int:
        rob1, rob2 = 0, 0
        for money in houses:
            curr = max(rob2, rob1 + money)
            rob1 = rob2
            rob2 = curr
        return rob2

    # Case 1: Exclude last house nums[:-1]
    # Case 2: Exclude first house nums[1:]
    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))


# =====================================================================
# 2. Coin Change (Fewest Coins - Unbounded Knapsack Transition)
# =====================================================================

def coin_change(coins: List[int], amount: int) -> int:
    """
    Computes minimum coins to make amount, or -1 if impossible.
    Time Complexity:  O(amount * len(coins))
    Space Complexity: O(amount)
    """
    if amount < 0:
        return -1
    if amount == 0:
        return 0

    # Sentinel value: amount + 1 is strictly greater than any valid coin count
    sentinel = amount + 1
    dp = [sentinel] * (amount + 1)
    dp[0] = 0

    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], 1 + dp[i - coin])

    return dp[amount] if dp[amount] != sentinel else -1


# =====================================================================
# 3. Longest Increasing Subsequence (LIS - O(N^2) Dynamic Programming)
# =====================================================================

def length_of_lis(nums: List[int]) -> int:
    """
    Computes length of LIS using O(N^2) ending-state dynamic programming.
    Time Complexity:  O(N^2)
    Space Complexity: O(N)
    """
    if not nums:
        return 0

    n = len(nums)
    # dp[i] stores length of LIS ending strictly at index i
    dp = [1] * n

    for i in range(1, n):
        for j in range(0, i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], 1 + dp[j])

    return max(dp)


# =====================================================================
# 4. Word Break (String Partitioning DP)
# =====================================================================

def word_break(s: str, word_dict: List[str]) -> bool:
    """
    Determines if s can be segmented into words from word_dict.
    Time Complexity:  O(N^2 * L) where L is max word length
    Space Complexity: O(N + total_dict_characters)
    """
    words_set: Set[str] = set(word_dict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True  # Empty prefix is valid

    for i in range(1, n + 1):
        for j in range(0, i):
            if dp[j] and s[j:i] in words_set:
                dp[i] = True
                break  # Found valid split, proceed to next i

    return dp[n]


# =====================================================================
# 5. Unit Test Suite and Assertions
# =====================================================================

def test_house_robber_ii() -> None:
    # Single house
    assert rob_circular([5]) == 5
    # Two houses
    assert rob_circular([2, 3]) == 3
    # Three houses: [2, 3, 2] -> Cannot rob house 0 and house 2. Best is house 1 (3).
    assert rob_circular([2, 3, 2]) == 3
    # Four houses: [1, 2, 3, 1] -> Rob house 0 and 2 = 4, or house 1 = 2. Max is 4.
    assert rob_circular([1, 2, 3, 1]) == 4
    # All identical
    assert rob_circular([1, 1, 1, 1]) == 2


def test_coin_change() -> None:
    # Standard reachable case: 11 = 5 + 5 + 1 (3 coins)
    assert coin_change([1, 2, 5], 11) == 3
    # Exact single coin match
    assert coin_change([1, 2, 5], 5) == 1
    # Unreachable amount: coins [2], amount 3 -> impossible
    assert coin_change([2], 3) == -1
    # Amount 0 requires 0 coins
    assert coin_change([1], 0) == 0
    # Large denominations
    assert coin_change([186, 419, 83, 408], 6249) == 20


def test_length_of_lis() -> None:
    # Standard array: [10, 9, 2, 5, 3, 7, 101, 18] -> [2, 3, 7, 101] (len 4)
    assert length_of_lis([10, 9, 2, 5, 3, 7, 101, 18]) == 4
    # All elements strictly increasing
    assert length_of_lis([1, 2, 3, 4, 5]) == 5
    # All elements strictly decreasing
    assert length_of_lis([5, 4, 3, 2, 1]) == 1
    # All identical elements (must be strictly increasing)
    assert length_of_lis([7, 7, 7, 7, 7]) == 1
    # Empty list
    assert length_of_lis([]) == 0


def test_word_break() -> None:
    # Standard segmentable case
    assert word_break("leetcode", ["leet", "code"]) is True
    # Word reuse: "applepenapple" -> "apple", "pen", "apple"
    assert word_break("applepenapple", ["apple", "pen"]) is True
    # Non-segmentable case
    assert word_break("catsandog", ["cats", "dog", "sand", "and", "cat"]) is False
    # Empty string is segmentable
    assert word_break("", ["a", "b"]) is True


if __name__ == "__main__":
    test_house_robber_ii()
    test_coin_change()
    test_length_of_lis()
    test_word_break()
    print("All classic 1D dynamic programming tests passed successfully!")
```

---

## Summary and Key Patterns

1. **Circular DP (House Robber II):** Resolve circular adjacency by running linear DP twice: once excluding the last element, once excluding the first element.
2. **Unbounded Transitions (Coin Change):** Minimize over all choices $c$: $dp[i] = \min(dp[i], 1 + dp[i - c])$, using a sentinel value to detect impossible states.
3. **Ending State Invariant (LIS):** When comparisons depend on previous element attributes, define the state as ending *at* index $i$, then scan all predecessors $j < i$.
4. **Partition DP (Word Break):** Use a boolean array to record whether a prefix is decomposable, checking all valid split suffixes.

In the next topic, [06-2d-dp.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W14-greedy-dp/06-2d-dp.md), we expand from 1D vectors into **2D Dynamic Programming**, mastering Grid Navigation, Longest Common Subsequence (LCS), and the Classical 0/1 Knapsack Problem.
