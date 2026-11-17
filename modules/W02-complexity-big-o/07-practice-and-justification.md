# Big-O Justification Format and 10 Practice Snippets

---

## Learning Objectives

By the end of this topic, you will be able to:

- Format Big-O time and space complexity justifications using the **standard 4-part A1 Assessment Rubric**.
- Avoid scoring penalties by clearly articulating loop bounds, built-in costs, and asymptotic reductions.
- Annotate and analyze the time and space complexity of **10 diverse real-world Python code snippets**.
- Identify common pitfalls in student justifications during assessments.

---

## Overview

In technical interviews and academic evaluations (such as Assessment A1), writing down the correct Big-O notation alone (e.g. "$O(N^2)$") is only worth partial credit. To achieve full marks, engineers must provide a **rigorous mathematical and structural justification**.

When different students and teaching assistants evaluate code using arbitrary explanations, grading becomes inconsistent. To ensure every submission is graded fairly and uniformly, this guide establishes the **official agreed justification format for A1**, followed by a comprehensive practice set of 10 code snippets with complete model answers.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **A1 Assessment Template** | The standard 4-step framework required for all complexity justifications in assignments and exams. |
| **Iteration Count** | The exact number of times a loop executes expressed as a function of input size $N$. |
| **Statement Cost** | The time complexity of individual expressions executed inside the body of a loop (e.g., $O(1)$ arithmetic vs $O(N)$ search). |
| **Asymptotic Reduction** | The algebraic step where multiplicative constants and non-dominant terms are formally eliminated to yield the final Big-O class. |

---

## 1. The Standard A1 Justification Format

Whenever an assessment or lab asks you to *"Determine and justify the Big-O Time and Space Complexity"*, your answer **must** follow this 4-step structure:

```text
┌────────────────────────────────────────────────────────────────────────┐
│                      A1 JUSTIFICATION TEMPLATE                         │
│                                                                        │
│ 1. Input Variables:                                                    │
│    Define all input parameters and their sizes (e.g., N = len(nums)).  │
│                                                                        │
│ 2. Loop / Call Count Analysis:                                         │
│    State the number of times each loop or recursive call executes.     │
│                                                                        │
│ 3. Statement & Built-in Cost:                                          │
│    State the cost of operations executed inside the loop body          │
│    (flagging any hidden loops in built-in methods).                    │
│                                                                        │
│ 4. Algebraic Reduction & Final Bound:                                  │
│    Combine the terms, apply the simplification rules (drop constants   │
│    and non-dominant terms), and state the final Big-O bound.           │
└────────────────────────────────────────────────────────────────────────┘
```

### Model Exemplar Using the Template
**Question:** Determine the Time Complexity of:
```python
def example(nums):
    total = 0
    for i in range(len(nums)):
        total += nums[i]
    return total
```

**Standard Justification:**
1. **Input Variables:** Let $N = \text{len}(nums)$ be the number of elements in the list.
2. **Loop Analysis:** The `for i in range(len(nums))` loop iterates exactly $N$ times from $i = 0$ to $i = N - 1$.
3. **Statement Cost:** Inside the loop, array indexing `nums[i]` and integer addition `total += ...` are basic $O(1)$ constant-time operations. No built-in hidden loops exist.
4. **Reduction & Final Bound:** Total operations: $T(N) = N \times O(1) = c \cdot N$. Dropping the constant gives **Time Complexity: $O(N)$**. Space Complexity is **$O(1)$ auxiliary space** because only two integer variables (`total`, `i`) are stored.

---

## 2. Practice Set: 10 Snippets with Model Solutions

---

### Snippet 1: Constant Math & Indexing
```python
def snippet_1(arr, index):
    if index < 0 or index >= len(arr):
        return None
    val = arr[index]
    result = (val * 42) + 7
    return result
```
* **Time Complexity:** **$O(1)$**
  - *Justification:* Let $N = \text{len}(arr)$. The length check, boundary comparisons, list index lookup, and basic arithmetic operations execute in a fixed number of CPU cycles that do not depend on $N$.
* **Auxiliary Space:** **$O(1)$** (Only constant scalar variables `val` and `result` allocated).

---

### Snippet 2: Stepped Linear Loop
```python
def snippet_2(nums):
    total = 0
    for i in range(0, len(nums), 3):
        total += nums[i]
    return total
```
* **Time Complexity:** **$O(N)$**
  - *Justification:* Let $N = \text{len}(nums)$. The loop steps by 3, executing $\lceil N / 3 \rceil$ iterations. Each iteration performs an $O(1)$ addition. Total operations: $T(N) = \frac{1}{3}N \cdot O(1)$. By the First Golden Rule of Big-O, drop the multiplicative constant $\frac{1}{3} \to O(N)$.
* **Auxiliary Space:** **$O(1)$**.

---

### Snippet 3: The Halving Loop
```python
def snippet_3(n):
    count = 0
    val = n
    while val > 1:
        val = val // 2
        count += 1
    return count
```
* **Time Complexity:** **$O(\log N)$**
  - *Justification:* In each iteration of the while loop, `val` is halved using integer division. The loop terminates when $\frac{N}{2^k} \le 1$, which solves to $k = \log_2(N)$ iterations. Each step executes $O(1)$ division. Total complexity is $O(\log N)$.
* **Auxiliary Space:** **$O(1)$**.

---

### Snippet 4: Quadratic Matrix Traversal
```python
def snippet_4(matrix):
    n = len(matrix)
    for r in range(n):
        for c in range(n):
            if matrix[r][c] == 0:
                print("Zero detected")
```
* **Time Complexity:** **$O(N^2)$**
  - *Justification:* Let $N$ be the dimension of the $N \times N$ matrix. The outer loop runs $N$ times. For each outer iteration, the inner loop runs $N$ times. The body contains $O(1)$ indexing and comparisons. Total operations: $N \times N \times O(1) = O(N^2)$.
* **Auxiliary Space:** **$O(1)$**.

---

### Snippet 5: Dependent Triangular Loop
```python
def snippet_5(nums):
    n = len(nums)
    pair_count = 0
    for i in range(n):
        for j in range(i + 1, n):
            if nums[i] == nums[j]:
                pair_count += 1
    return pair_count
```
* **Time Complexity:** **$O(N^2)$**
  - *Justification:* Let $N = \text{len}(nums)$. Outer loop runs for $i = 0, 1, \dots, N-1$. For index $i$, the inner loop executes $N - 1 - i$ times. Total iterations:
    $$\sum_{i=0}^{N-1} (N - 1 - i) = (N - 1) + (N - 2) + \dots + 1 + 0 = \frac{N(N - 1)}{2} = \frac{1}{2}N^2 - \frac{1}{2}N$$
    Dropping non-dominant terms ($-\frac{1}{2}N$) and constants ($\frac{1}{2}$) yields $O(N^2)$.
* **Auxiliary Space:** **$O(1)$**.

---

### Snippet 6: Multiple Inputs (Additive)
```python
def snippet_6(list_a, list_b):
    for x in list_a:
        print(x)
    for y in list_b:
        print(y)
```
* **Time Complexity:** **$O(N + M)$**
  - *Justification:* Let $N = \text{len}(list\_a)$ and $M = \text{len}(list\_b)$. The two loops are sequential, not nested. Loop 1 takes $N \times O(1) = O(N)$ and Loop 2 takes $M \times O(1) = O(M)$. Because $N$ and $M$ are independent inputs of unknown relative sizes, neither can be dropped. The time complexity is $O(N + M)$.
* **Auxiliary Space:** **$O(1)$**.

---

### Snippet 7: Hidden Loop via `in` Operator
```python
def snippet_7(list_a, list_b):
    common = []
    for item in list_a:
        if item in list_b:       # Hidden loop!
            common.append(item)
    return common
```
* **Time Complexity:** **$O(N \times M)$**
  - *Justification:* Let $N = \text{len}(list\_a)$ and $M = \text{len}(list\_b)$. The outer `for` loop iterates $N$ times. Inside the loop, the expression `item in list_b` performs a linear search across `list_b`, taking $O(M)$ time in the worst case. Total time: $N \times O(M) = O(N \times M)$ (or $O(N^2)$ if $N = M$).
* **Auxiliary Space:** **$O(\min(N, M))$** (Stores common elements in a new list).

---

### Snippet 8: Optimized Primality Verification
```python
def snippet_8(n):
    if n <= 1:
        return False
    d = 2
    while d * d <= n:
        if n % d == 0:
            return False
        d += 1
    return True
```
* **Time Complexity:** **$O(\sqrt{N})$**
  - *Justification:* Let $N$ be the input integer. In the worst case ($N$ is prime), the loop runs until $d^2 > n$, which terminates at $d = \lfloor \sqrt{N} \rfloor + 1$. Each iteration performs $O(1)$ modulo and arithmetic operations. The loop executes $\approx \sqrt{N}$ times, resulting in $O(\sqrt{N})$ time complexity.
* **Auxiliary Space:** **$O(1)$**.

---

### Snippet 9: Sorting Followed by Linear Pass
```python
def snippet_9(nums):
    sorted_nums = sorted(nums)      # Step 1: Sorting
    count = 0
    for i in range(len(sorted_nums) - 1): # Step 2: Linear scan
        if sorted_nums[i] == sorted_nums[i + 1]:
            count += 1
    return count
```
* **Time Complexity:** **$O(N \log N)$**
  - *Justification:* Let $N = \text{len}(nums)$.
    1. `sorted(nums)` uses Python's Timsort, running in $O(N \log N)$ time.
    2. The subsequent loop runs $N - 1$ times with $O(1)$ comparisons, taking $O(N)$ time.
    3. Total time: $T(N) = O(N \log N) + O(N)$. By Rule 2 (Drop Non-Dominant Terms), $N \log N$ dominates $N$. The overall time complexity is $O(N \log N)$.
* **Auxiliary Space:** **$O(N)$** (Timsort allocates temporary merge memory and returns a new list of size $N$).

---

### Snippet 10: Binary Tree Branching Recursion
```python
def snippet_10(n):
    if n <= 1:
        return 1
    return snippet_10(n - 1) + snippet_10(n - 1)
```
* **Time Complexity:** **$O(2^N)$**
  - *Justification:* Let $N$ be the input integer. Each invocation makes two recursive calls with argument $N - 1$, forming a binary call tree. At depth $k$, there are $2^k$ calls. The total number of calls across all levels from $0$ to $N$ is $\sum_{k=0}^N 2^k = 2^{N+1} - 1 = O(2^N)$.
* **Auxiliary Space:** **$O(N)$**
  - *Justification:* The maximum depth of the call stack at any point in time equals the height of the recursion tree, which is $N$ stack frames.

---

## Common Mistakes in Assessment Justifications

- **Writing Only the Final Answer:** Writing just "$O(N^2)$" without the 4 justification steps will result in point deductions on assessment A1.
- **Forgetting Hidden Loops:** Treating `item in list` as an $O(1)$ operation instead of $O(M)$ linear search.
- **Dropping Independent Variables:** Simplifying $O(N + M)$ to $O(N)$. Unless you are explicitly told $N \gg M$, both variables must remain.
- **Confusing Recursion Time with Space:** Claiming Snippet 10 uses $O(2^N)$ memory. Remember that the Call Stack only grows to the maximum depth of the active branch ($O(N)$).

---

## Key Takeaway

Full marks on Assessment A1 require a standardized, step-by-step justification: specify the input variables, count loop/call iterations, evaluate internal statement costs (including hidden built-in loops), and algebraically reduce the expression by dropping constants and non-dominant terms. Practice identifying complexity across diverse patterns—from constant lookups ($O(1)$) and halving loops ($O(\log N)$) to prime checks ($O(\sqrt{N})$), linearithmic sorts ($O(N \log N)$), and branching trees ($O(2^N)$).

---

## References

- [Python Wiki: Time Complexity](https://wiki.python.org/moin/TimeComplexity)
- [Big-O Cheat Sheet](https://www.bigocheatsheet.com/)
