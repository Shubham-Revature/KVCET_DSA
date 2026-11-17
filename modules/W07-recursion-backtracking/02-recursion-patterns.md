# Recursion Patterns (The Recursion Tree)

---

## Learning Objectives

By the end of this topic, you will be able to:

- Distinguish between **Linear Recursion** (single recursive call per step) and **Tree Recursion** (multiple recursive calls per step).
- Construct and analyze a **Recursion Tree** to visualize branching function invocations and call sequences.
- Trace the branching execution order of the recursive Fibonacci sequence.
- Analyze the time and space complexity of multi-branch recursive algorithms, identifying **$O(2^N)$ Exponential Time** growth.
- Compare exponential complexity with higher growth rates (such as factorial $O(N!)$) and understand the necessity of memoization.

---

## Overview

The `factorial` and `countdown` algorithms studied in the previous lesson are examples of **Linear Recursion**—the function invokes itself exactly once per step. For purely linear sequences, an iterative loop is generally faster and uses less memory because it avoids call stack frame allocation.

The real utility of recursion emerges when an algorithm must explore problems that naturally branch in multiple directions. This pattern is known as **Tree Recursion**.

In this topic, we examine multi-branch recursion using the classic Fibonacci sequence, construct its recursion tree, and analyze why unoptimized branching leads to redundant computation and exponential time complexity ($O(2^N)$).

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Linear Recursion** | A recursive pattern where a function makes at most one recursive call per execution frame. |
| **Tree Recursion** | A recursive pattern where a function invokes itself two or more times per frame, creating a branching tree of calls. |
| **Recursion Tree** | A hierarchical diagram illustrating the parent-child relationships and execution paths of branching recursive calls. |
| **$O(2^N)$ Exponential Time** | A complexity class where operational steps double with each unit increase in input size. |
| **Redundant Sub-problems** | Identical subproblem instances that are calculated independently multiple times across different branches of a recursion tree. |

---

## 1. Multiple Recursive Branches

The classic demonstration of Tree Recursion is computing the **Fibonacci Sequence**:
$$0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, \dots$$

The mathematical recurrence relation is:
$$F(0) = 0, \quad F(1) = 1, \quad F(n) = F(n - 1) + F(n - 2) \quad \text{for } n \ge 2$$

To evaluate this relation recursively, the function must invoke itself **twice** within the same frame:

```python
def fib(n: int) -> int:
    """Computes the nth Fibonacci number using naive tree recursion."""
    # Base Cases
    if n == 0:
        return 0
    if n == 1:
        return 1
        
    # Recursive Case: Two branching calls!
    return fib(n - 1) + fib(n - 2)
```

---

## 2. The Recursion Tree

When a function executes multiple recursive calls, its execution path is no longer a linear sequence of stack frames. Instead, it branches outward into a **Recursion Tree**:

```text
                                fib(4)
                             /          \
                     fib(3)              fib(2)
                    /      \             /     \
               fib(2)      fib(1)     fib(1)   fib(0)
              /      \
          fib(1)    fib(0)
```

### Execution Traversal Order
A computer with a single execution thread does not evaluate both branches concurrently. CPython evaluates expressions from left to right:
1. It traverses all the way down the **left-most branch** (`fib(4) -> fib(3) -> fib(2) -> fib(1)`) until reaching a base case.
2. It resolves the base case, unwinds to the parent frame, and evaluates the right sibling (`fib(0)`).
3. It combines their results, returns up the stack, and begins evaluating the right subtree.

---

## 3. Computational Cost: Exponential Growth

While tree recursion expresses mathematical recurrence relations cleanly, unoptimized branching carries a severe computational penalty: **overlapping, redundant calculations**.

Examining the recursion tree for `fib(4)` reveals that:
- `fib(2)` is computed twice from scratch.
- `fib(1)` is computed three times from scratch.
- `fib(0)` is computed twice from scratch.

Because the number of nodes approximately doubles at every level of the tree, the total number of operations for input $n$ scales as **$O(2^N)$ Exponential Time**:

- Calling `fib(10)` requires **177 function calls**.
- Calling `fib(20)` requires **21,891 function calls**.
- Calling `fib(30)` requires **2,692,537 function calls**.
- Calling `fib(50)` requires **approximately 40.7 billion function calls** (the exact number of calls made by naive `fib(n)` is given by $2 \times F(n+1) - 1$). On standard consumer hardware, this takes hours of redundant CPU cycles.

### Is $O(2^N)$ the Worst Complexity?
While exponential growth ($O(2^N)$) is notoriously inefficient for large inputs, it is not the steepest growth class in computer science. **Factorial Time ($O(N!)$)**—which arises when generating all permutations of an array (as we study in backtracking)—grows even faster than $O(2^N)$!

```text
Growth Rate Comparison:
N = 10:   2^10 = 1,024                   10! = 3,628,800
N = 20:   2^20 = 1,048,576               20! ≈ 2.43 × 10^18
```

---

## Try it Yourself

**Scenario:** Let us implement the naive recursive Fibonacci function with an invocation counter to observe exponential call growth firsthand.

```python
call_count = 0

def fib_traced(n: int) -> int:
    global call_count
    call_count += 1
    
    if n == 0:
        return 0
    if n == 1:
        return 1
        
    return fib_traced(n - 1) + fib_traced(n - 2)


# Reset counter and test for N = 10
call_count = 0
result_10 = fib_traced(10)
assert result_10 == 55
assert call_count == 177
print(f"fib(10) = {result_10} computed in {call_count} recursive calls.")

# Reset counter and test for N = 15
call_count = 0
result_15 = fib_traced(15)
assert result_15 == 610
assert call_count == 1973
print(f"fib(15) = {result_15} computed in {call_count} recursive calls.")
```
```text
fib(10) = 55 computed in 177 recursive calls.
fib(15) = 610 computed in 1973 recursive calls.
```

---

## Common Mistakes

- **Using Tree Recursion When Linear Recursion or Iteration Suffices:** Beginners sometimes apply tree recursion indiscriminately. A linear loop or simple mathematical accumulator handles simple counting in $O(N)$ time with $O(1)$ memory. Save tree recursion for problems that inherently branch, such as tree and graph traversals.
- **Neglecting Subproblem Redundancy:** Recomputing identical subproblems across branches is the sole reason naive Fibonacci is slow. In the very next lesson ([03-memoisation.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W07-recursion-backtracking/03-memoisation.md)), and later in Week 14 (Dynamic Programming), we explore **Memoization**—caching previous results in a dictionary so each subproblem is evaluated only once, transforming $O(2^N)$ into $O(N)$ linear time.

---

## Key Takeaway

**Tree Recursion** occurs when a function invokes itself multiple times within a single execution frame, producing a branching recursion tree. While ideal for modeling divide-and-conquer logic and combinatorial state spaces, unoptimized tree recursion exhibits **$O(2^N)$ Exponential Time** due to redundant evaluation of identical subproblems.

---

## References

- [GeeksforGeeks: Program for nth Fibonacci number](https://www.geeksforgeeks.org/program-for-nth-fibonacci-number/)
- [Khan Academy: Recursive Fibonacci Algorithm](https://www.khanacademy.org/computing/computer-science/algorithms)
