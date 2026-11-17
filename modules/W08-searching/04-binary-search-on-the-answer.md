# Binary Search on the Answer

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain the concept of **Binary Search on the Answer** across an abstract numerical search space.
- Identify the requirement of **Monotonicity** in feasibility functions.
- Formulate the two-part architecture: the $O(N)$ **Feasibility Function** and the logarithmic **Binary Search Wrapper**.
- Implement foundational answer-space problems including **Integer Square Root** ($\lfloor \sqrt{x} \rfloor$) and **Capacity to Ship Packages within $D$ Days**.
- Establish correct search space bounds (`low` and `high`) and avoid feasibility simulation bugs.

---

## Overview

In previous lessons, we used Binary Search to locate a value inside a pre-existing sorted array in memory. 

However, many optimization problems present no physical array. Instead, they pose a question about finding the optimal threshold:
- *"What is the smallest non-negative integer $k$ such that $k^2 \le x$?"*
- *"What is the minimum cargo ship capacity required to transport all packages within $D$ days?"*

These problems can be solved efficiently by running Binary Search over the **range of possible answers**. In this lesson, we examine how monotonic feasibility conditions enable binary search over continuous and integer solution spaces.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Binary Search on Answer** | Applying binary search over a range of numerical candidate values rather than a physical memory array. |
| **Monotonic Feasibility** | A condition where if candidate answer $k$ is valid, all values in one direction are also valid. |
| **Feasibility Function** | A helper function that returns `True` or `False` testing whether a trial candidate satisfies constraints. |
| **Search Space Bounds** | The theoretical minimum (`low`) and maximum (`high`) bounds containing the optimal answer. |

---

## 1. The Core Insight: Monotonicity

Binary search does not strictly require an array stored in RAM. It requires **monotonicity**: a property where a condition transitions predictably in a single direction without alternating back and forth:

```text
Capacity (C):     10     11     12     13     14  │  15    16    17    18
Feasible in 5d?  False  False  False  False  False │ True  True  True  True
                                                   ▲
                                        First True = Optimal Answer (15)
```

If a capacity of `14` fails, every smaller capacity is guaranteed to fail. If a capacity of `16` succeeds, every larger capacity also succeeds. Because the feasibility predicate is monotonic, we can binary search the answer range directly.

---

## 2. Introductory Example: Integer Square Root

Before tackling multi-parameter simulation problems, let us examine a clean numerical example: finding the integer square root of a non-negative integer $x$.

### Problem Statement
Given a non-negative integer $x$, compute and return $\lfloor \sqrt{x} \rfloor$ (the largest integer $k$ such that $k^2 \le x$).

### Solution Space and Monotonicity
- **Lower bound (`low`):** `0`
- **Upper bound (`high`):** `x`
- **Monotonicity:** If $mid^2 \le x$, then $mid$ might be the answer, but a larger integer might also qualify; search right (`low = mid + 1`). If $mid^2 > x$, $mid$ is too large; search left (`high = mid - 1`).

```python
def my_sqrt(x: int) -> int:
    """
    Computes floor(sqrt(x)) using binary search on the answer.
    Time Complexity: O(log x)
    Space Complexity: O(1)
    """
    if x < 2:
        return x

    low = 1
    high = x // 2
    ans = 1

    while low <= high:
        mid = low + (high - low) // 2

        if mid * mid <= x:
            ans = mid      # Candidate found; try to find a larger one
            low = mid + 1
        else:
            high = mid - 1

    return ans


# Verification
assert my_sqrt(4) == 2
assert my_sqrt(8) == 2    # sqrt(8) ≈ 2.828 -> floor is 2
assert my_sqrt(16) == 4
assert my_sqrt(0) == 0
assert my_sqrt(1) == 1
print("Integer square root assertions passed successfully!")
```

---

## 3. Classic Example: Capacity to Ship Packages Within $D$ Days

### Problem Statement
A conveyor belt carries packages with given weights in sequential order:
$$\text{weights} = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]$$
You must deliver all packages within $D = 5$ days. Packages must be loaded in the order given. Find the **minimum ship capacity** required.

### The Two-Part Architecture

#### Part 1: Feasibility Checker (`can_ship`)
Given a trial capacity `cap`, can we ship all packages within `days`?
We greedily pack items onto the current day's ship. If adding the next package exceeds `cap`, we increment the day count and start a new ship. This runs in **$O(N)$ linear time**.

#### Part 2: Search Space Boundaries
- **`low = max(weights)`:** The ship must carry at least the heaviest single item. If `cap < max(weights)`, that package can never be loaded.
- **`high = sum(weights)`:** A ship with capacity equal to the total weight can deliver everything in a single day.

```python
def ship_within_days(weights: list[int], days: int) -> int:
    """
    Finds minimum ship capacity to deliver packages within given days.
    Time Complexity: O(N * log(sum(weights) - max(weights)))
    Space Complexity: O(1)
    """
    def can_ship(capacity: int) -> bool:
        current_load = 0
        days_needed = 1

        for w in weights:
            if current_load + w > capacity:
                days_needed += 1
                current_load = w
            else:
                current_load += w

        return days_needed <= days

    low = max(weights)
    high = sum(weights)
    best_capacity = high

    while low <= high:
        mid = low + (high - low) // 2

        if can_ship(mid):
            best_capacity = mid   # Feasible; try to find a smaller valid capacity
            high = mid - 1
        else:
            low = mid + 1        # Infeasible; must increase capacity

    return best_capacity


# Verification
sample_weights = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
assert ship_within_days(sample_weights, 5) == 15
assert ship_within_days([3, 2, 2, 4, 1, 4], 3) == 6
print("Ship within days assertions passed successfully!")
```

---

## 4. Complexity Analysis

Let $N$ be the number of elements and $R = (\text{high} - \text{low})$ be the answer range:
- Testing every candidate sequentially takes $O(N \times R)$ time.
- Binary searching the answer space takes $\lceil \log_2(R) \rceil$ iterations.
- Each iteration performs an $O(N)$ simulation check.
- **Total Time Complexity:** **$O(N \log R)$**.
- **Auxiliary Space:** **$O(1)$**.

For $R = 10^9$, $\log_2(10^9) \approx 30$ iterations. Testing 30 candidates with an $O(N)$ check takes a fraction of a millisecond.

---

## Common Mistakes

- **Setting `low` Below `max(weights)`:** If `low` is initialized below the maximum single weight, the trial capacity might be smaller than a package's weight. That package can never fit on any ship, causing the feasibility simulation to produce invalid day counts and wrong answers. Always set `low = max(weights)`.
- **Forgetting Monotonicity Verification:** Binary search on the answer is only valid when the feasibility function transitions monotonically. If increasing the candidate answer does not consistently maintain feasibility, binary search cannot be applied.

---

## Key Takeaway

**Binary Search on the Answer** solves optimization queries by evaluating monotonic feasibility functions over candidate values. Instead of inspecting an in-memory array, it divides the answer space $[ \text{low}, \text{high} ]$ logarithmically, combining an $O(N)$ simulation check with $O(\log R)$ iterations to achieve an overall **$O(N \log R)$** runtime.

---

## References

- [LeetCode 69: Sqrt(x)](https://leetcode.com/problems/sqrtx/)
- [LeetCode 1011: Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)
- [LeetCode 875: Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/)
