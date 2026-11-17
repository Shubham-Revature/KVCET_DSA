# Analyzing Real Code

---

## Learning Objectives

By the end of this topic, you will be able to:

- Inspect real Python code snippets and determine their Big-O time complexity with confidence.
- Analyze **dependent nested loops** where the inner loop's range depends on the outer loop variable ($O(N^2)$).
- Analyze loops over **multiple inputs** to distinguish between additive $O(N + M)$ and multiplicative $O(N \times M)$ complexities.
- Identify **halving loops** that produce logarithmic time complexity ($O(\log N)$).
- Explain how the prime check algorithm optimizes from $O(N)$ down to $O(\sqrt{N})$.
- Recognize **hidden loops** inside Python built-in operations (`in`, `sum()`, `sorted()`, and slicing).
- Reference the **Input Size vs. Target Complexity Table** to select the right algorithmic strategy during problem-solving.

---

## Overview

In the previous topic, we explored the mathematical foundations of asymptotic notation. Now, we apply those principles directly to actual Python code.

Determining the Big-O complexity of a real function requires understanding its control flow: how many times loops iterate, how nested structures interact, and whether built-in functions or operations perform hidden work behind the scenes. 

In this lesson, we break down the most essential loop patterns and Pythonic constructs you will encounter in technical interviews and production code.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Dependent Inner Loop** | A nested loop where the inner loop's iteration count depends on the outer loop index (e.g. `range(i, n)`), yielding $\sum i = O(N^2)$. |
| **Halving Loop** | A loop whose control variable is divided by 2 each iteration, executing in logarithmic $O(\log N)$ steps. |
| **Additive Complexity ($O(N + M)$)** | Complexity resulting from sequential loops over two distinct inputs of size $N$ and $M$. |
| **Multiplicative Complexity ($O(N \times M)$)** | Complexity resulting from nested loops where an outer loop of size $N$ contains an inner loop of size $M$. |
| **Hidden Loop** | A Python built-in operation (e.g., `in`, `sum()`, `sorted()`, list slicing) that performs linear or linearithmic work under the hood without an explicit `for` statement. |

---

## 1. Fundamental Patterns: From $O(1)$ to $O(N)$

### Constant Time: $O(1)$
Code that executes a fixed number of operations regardless of input size runs in $O(1)$:

```python
def get_head(items):
    return items[0]  # Instant indexed lookup

def compute_tax(subtotal):
    return subtotal * 0.18  # Single arithmetic operation
```

**Beware the "No Loops" Myth:** Having no explicit `for` or `while` loop does **NOT** guarantee $O(1)$! If your code calls a built-in function like `sum(items)` or uses slicing like `items[1:]`, Python is running a loop internally.

### Linear Time: $O(N)$
A single loop that inspects each element of an input of size $N$ once runs in $O(N)$:

```python
def find_maximum(nums):
    highest = nums[0]
    for x in nums:           # Iterates N times
        if x > highest:      # O(1) comparison
            highest = x
    return highest
```

---

## 2. Advanced Loop Patterns

### Pattern A: Halving Loop — $O(\log N)$
When a loop halves its input size (or divides its counter by 2) on every iteration, it runs in **logarithmic time**:

```python
def count_divisions_by_two(n):
    steps = 0
    while n > 1:
        n = n // 2   # Halves n on every single iteration
        steps += 1
    return steps
```
* If $N = 16$: $16 \to 8 \to 4 \to 2 \to 1$ ($4$ steps).
* If $N = 1,000,000$: takes only $\approx 20$ iterations because $2^{20} > 1,000,000$.
* Time Complexity: **$O(\log N)$**.

### Pattern B: The Dependent Inner Loop — $O(N^2)$
What happens when the inner loop's start or end depends on the outer loop's index `i`?

```python
def print_triangular_pairs(nums):
    n = len(nums)
    for i in range(n):
        for j in range(i, n):   # Starts at i, not 0!
            print(nums[i], nums[j])
```
* When $i = 0$, inner loop runs $N$ times.
* When $i = 1$, inner loop runs $N - 1$ times.
* ...
* When $i = N - 1$, inner loop runs $1$ time.
* Total operations:
  $$N + (N - 1) + (N - 2) + \dots + 1 = \frac{N(N + 1)}{2} = \frac{N^2}{2} + \frac{N}{2}$$
* Dropping constants and non-dominant terms yields: **$O(N^2)$**.
Even though the inner loop does half the work of a full $N \times N$ grid, its asymptotic growth remains quadratic!

### Pattern C: Multiple Inputs — $O(N + M)$ vs. $O(N \times M)$
When your code processes two distinct data collections of sizes $N$ and $M$, you must not collapse them into a single variable:

```python
# Sequential: Additive Complexity -> O(N + M)
def print_both_lists(list_a, list_b):
    for x in list_a:    # Runs N times
        print(x)
    for y in list_b:    # Runs M times
        print(y)

# Nested: Multiplicative Complexity -> O(N * M)
def cross_product(list_a, list_b):
    for x in list_a:        # Runs N times
        for y in list_b:    # Runs M times for every x
            print(x, y)
```
* Sequential loops over separate inputs give **$O(N + M)$**.
* Nested loops over separate inputs give **$O(N \times M)$** (or $O(NM)$).

---

## 3. Algorithmic Optimization: $O(N)$ to $O(\sqrt{N})$

Testing whether an integer $N$ is prime provides a classic example of reducing complexity from linear to sub-linear:

### Naive Prime Check: $O(N)$
```python
def is_prime_naive(n):
    if n <= 1:
        return False
    for i in range(2, n):    # Tests all integers up to n - 1
        if n % i == 0:
            return False
    return True
```
For $N = 10^8$, this requires up to $100,000,000$ operations!

### Optimized Prime Check: $O(\sqrt{N})$
Divisors always exist in complementary pairs $(d, N/d)$. For example, the factors of 36 are:
$$1 \times 36, \quad 2 \times 18, \quad 3 \times 12, \quad 4 \times 9, \quad 6 \times 6$$
If $N$ has any factor, at least one factor in the pair **must be $\le \sqrt{N}$**. Therefore, we only need to test divisors up to $\sqrt{N}$:

```python
def is_prime_optimized(n):
    if n <= 1:
        return False
    i = 2
    while i * i <= n:        # Loop terminates when i > sqrt(n)
        if n % i == 0:
            return False
        i += 1
    return True
```
* For $N = 10^8$, $\sqrt{10^8} = 10,000$.
* Operations dropped from $100,000,000$ to $10,000$—a **$10,000\times$ speedup**!
* Time Complexity: **$O(\sqrt{N})$**.

---

## 4. Hidden Loops in Python Built-ins

A frequent interview trap is failing to account for operations hidden inside Python's built-in functions:

| Python Expression | What Happens Under the Hood | Time Complexity |
|---|---|---|
| `x in my_list` | Linear scan through the list until `x` is found | **$O(N)$** |
| `sum(my_list)` | Iterates through every element to accumulate total | **$O(N)$** |
| `max(my_list)` / `min(...)` | Iterates through every element to find boundary | **$O(N)$** |
| `my_list[1:]` (slicing) | Allocates a new list and copies $N-1$ elements | **$O(N)$** |
| `my_list.insert(0, val)` | Shifts all $N$ elements to the right | **$O(N)$** |
| `sorted(my_list)` | Executes Timsort over the elements | **$O(N \log N)$** |

### Code Example: The Accidental $O(N^2)$ Trap
```python
def contains_duplicates_trap(nums):
    for x in nums:               # Loop 1: Runs N times
        if nums.count(x) > 1:    # Hidden Loop: count() scans the entire list (O(N))!
            return True
    return False
```
Because `.count()` is an $O(N)$ linear scan running inside an $O(N)$ outer loop, this innocent-looking 4-line function is actually **$O(N^2)$**!

---

## 5. Input Size vs. Passing Complexity

In Week 1 (Lesson 03), we learned that Python platforms budget roughly **$10^7$ operations per second**. When reading problem constraints, use this industry cheat-sheet to know which complexity class will pass:

| Input Size Constraint ($N$) | Maximum Acceptable Complexity | Typical Algorithms / Strategies |
|---|---|---|
| $N \le 10$ to $12$ | $O(N!)$ or $O(2^N \cdot N)$ | Permutations, brute-force traveling salesperson |
| $N \le 20$ to $25$ | $O(2^N)$ | Subset generation, backtracking, bitmask DP |
| $N \le 500$ | $O(N^3)$ | Floyd-Warshall shortest paths, 3D dynamic programming |
| $N \le 5,000$ | $O(N^2)$ | Nested loops, insertion sort, bubble sort, 2D DP |
| $N \le 10^5$ to $10^6$ | $O(N \log N)$ or $O(N)$ | Merge sort, Heapsort, Two-pointer, Sliding window, Hash maps |
| $N \ge 10^8$ to $10^9$ | $O(\sqrt{N})$ or $O(\log N)$ or $O(1)$ | Prime check ($O(\sqrt{N})$), Binary search ($O(\log N)$), Math formulas ($O(1)$) |

---

## Try it Yourself

**Scenario:** Analyze the function below. What is its overall Big-O Time Complexity?

```python
def process_records(list_a, list_b):
    # Step 1: Sum elements of list_a (Length N)
    total_a = sum(list_a)
    
    # Step 2: Nested loop over list_b (Length M)
    m = len(list_b)
    pairs = 0
    for i in range(m):
        for j in range(i, m):
            pairs += list_b[i] * list_b[j]
            
    return total_a + pairs
```

*Answer:*
1. **Step 1:** `sum(list_a)` has a hidden loop of length $N$, taking $O(N)$ time.
2. **Step 2:** The nested loop over `list_b` has length $M$ with a dependent inner loop: $\sum_{i=0}^{M-1} (M - i) = \frac{M(M+1)}{2} = O(M^2)$ time.
3. **Total Complexity:** The steps run sequentially, so we add them: **$O(N + M^2)$**.

---

## Common Mistakes

- **Assuming No Loops Means $O(1)$:** Forgetting that operations like `x in my_list`, `sum()`, and slicing `nums[1:]` contain hidden $O(N)$ loops.
- **Collapsing Separate Inputs:** Calling `cross_product(list_a, list_b)` $O(N^2)$ when the inputs have different lengths. It is $O(N \times M)$.
- **Ignoring the Bound on Prime Check:** Dividing up to $N$ when checking primality takes $O(N)$; stopping at $\sqrt{N}$ optimizes it to $O(\sqrt{N})$.

---

## Key Takeaway

To accurately analyze real Python code, map every control flow structure to its mathematical growth rate: simple scans are $O(N)$, halving loops are $O(\log N)$, dependent nested loops remain $O(N^2)$, and operations over distinct inputs yield $O(N + M)$ or $O(NM)$. Always inspect Python built-ins (`in`, `sum()`, slicing) for hidden linear scans, and consult the input constraint table to verify your algorithm meets the platform's execution budget.

---

## References

- [Python Wiki: Time Complexity of Python Operations](https://wiki.python.org/moin/TimeComplexity)
- [HackerEarth: Complexity Analysis of Common Patterns](https://www.hackerearth.com/practice/notes/big-o-cheatsheet-series-data-structures-and-algorithms-with-python/)
