# Asymptotic Notation

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define the mathematical meaning of **Asymptotic Notation** as input size approaches infinity ($N \to \infty$).
- Accurately define **Big-O ($O$)**, **Big-Omega ($\Omega$)**, and **Big-Theta ($\Theta$)** as mathematical bounds on functions, distinguishing them from algorithm execution cases (best/worst case).
- Understand why Big-O is used to bound *any* case function (e.g. bounding the best-case runtime as $O(1)$ and the worst-case runtime as $O(N)$).
- Apply the two simplification rules: **Drop Multiplicative Constants** and **Drop Non-Dominant Terms**.
- Compare the major algorithmic growth classes ($O(1)$, $O(\log N)$, $O(N)$, $O(N \log N)$, $O(N^2)$, $O(2^N)$) across input scales of $N = 10$, $1,000$, and $1,000,000$.

---

## Overview

In the previous topic, we established that measuring raw execution seconds can mislead, and that we must evaluate algorithms by their **rate of growth** as input size ($N$) increases. 

To communicate these rates of growth precisely, computer scientists use a standardized mathematical language called **Asymptotic Notation**. Asymptotic analysis focuses on how an algorithm's operation count behaves in the limit as the input size $N$ becomes arbitrarily large ($N \to \infty$).

In this lesson, we demystify the three primary asymptotic notations—Big-O ($O$), Big-Omega ($\Omega$), and Big-Theta ($\Theta$)—and introduce the standard hierarchy of computational complexity classes.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Asymptotic Notation** | Mathematical notation describing the limiting growth behavior of a function as input size $N$ approaches infinity. |
| **Big-O ($O$)** | An asymptotic **upper bound**; $f(N)$ will not grow faster than $c \cdot g(N)$ for sufficiently large $N$. |
| **Big-Omega ($\Omega$)** | An asymptotic **lower bound**; $f(N)$ will grow at least as fast as $c \cdot g(N)$ for sufficiently large $N$. |
| **Big-Theta ($\Theta$)** | An asymptotic **tight bound**; $f(N)$ grows at the exact same rate as $g(N)$ within constant multiples. |
| **Upper Bound vs. Worst Case** | Big-O is a mathematical upper bound on a mathematical function; Worst Case is the scenario where the algorithm encounters the most adversarial input data. |

---

## 1. The Three Asymptotic Notations: Mathematical Bounds

A widespread misconception among junior programmers is believing that *"Big-O means worst case, Big-Omega means best case, and Big-Theta means average case."* **This is mathematically incorrect.**

Big-O, Big-Omega, and Big-Theta are **mathematical bounds on functions**, not algorithm execution scenarios:

```text
       f(N) <= c * g(N)                 f(N) >= c * g(N)            c1 * g(N) <= f(N) <= c2 * g(N)
┌───────────────────────────────┐┌───────────────────────────────┐┌───────────────────────────────┐
│          BIG-O (O)            ││        BIG-OMEGA (Ω)          ││         BIG-THETA (Θ)         │
│          Upper Bound          ││          Lower Bound          ││          Tight Bound          │
│ "Grows no faster than g(N)"   ││   "Grows at least as fast"    ││ "Sandwiched between constants"│
└───────────────────────────────┘└───────────────────────────────┘└───────────────────────────────┘
```

1. **Big-O ($O$): The Upper Bound**
   * Formally: $f(N) = O(g(N))$ means there exist positive constants $c$ and $N_0$ such that $f(N) \le c \cdot g(N)$ for all $N \ge N_0$.
   * It provides a mathematical ceiling: the function will never exceed this growth rate.
2. **Big-Omega ($\Omega$): The Lower Bound**
   * Formally: $f(N) = \Omega(g(N))$ means there exist positive constants $c$ and $N_0$ such that $f(N) \ge c \cdot g(N)$ for all $N \ge N_0$.
   * It provides a mathematical floor: the algorithm will require at least this many operations.
3. **Big-Theta ($\Theta$): The Tight Bound**
   * Formally: $f(N) = \Theta(g(N))$ if and only if $f(N) = O(g(N))$ **and** $f(N) = \Omega(g(N))$.
   * It means $f(N)$ is bounded above and below by the same function $g(N)$.

### How Big-O Relates to Algorithm Scenarios
Because Big-O is an upper bound on a function, you can use Big-O to analyze **any** scenario:
* For Linear Search, the **best-case** runtime function is $f_{\text{best}}(N) = 1$, which is bounded by **$O(1)$**.
* For Linear Search, the **worst-case** runtime function is $f_{\text{worst}}(N) = N$, which is bounded by **$O(N)$**.

In the software industry and technical interviews, we are primarily concerned with guaranteeing that code does not crash under peak loads, so engineers routinely focus on finding the **Big-O upper bound of the worst-case scenario**.

---

## 2. The Two Golden Rules of Asymptotic Simplification

When evaluating algorithms asymptotically, we care about massive scaling trends, not microscopic differences. We simplify algebraic expressions using two fundamental rules:

### Rule 1: Drop Multiplicative Constants
Constant coefficients do not change the underlying curve shape of growth.
* $5N \to O(N)$
* $100N \to O(N)$
* $\frac{1}{2}N \to O(N)$

### Rule 2: Drop Non-Dominant Terms
When $N$ grows toward infinity, the term with the highest power or exponent completely eclipses all smaller terms:
* If $f(N) = N^2 + 100N + 5000$:
  - When $N = 1,000,000$:
    - $N^2 = 1,000,000,000,000$ ($10^{12}$)
    - $100N = 100,000,000$ ($10^8$)
    - $5000 = 5,000$
  - The $N^2$ term accounts for over $99.99\%$ of all operations. The smaller terms are negligible. We drop $100N$ and $5000$ to get **$O(N^2)$**.

---

## 3. The Spectrum of Common Growth Classes

Here are the primary algorithmic complexity classes you will encounter throughout this curriculum, ordered from fastest to slowest:

```text
O(1)  <  O(log N)  <  O(N)  <  O(N log N)  <  O(N²)  <  O(2ᴺ)
Fastest ───────────────────────────────────────────────► Slowest
```

### Growth Class Scaling Comparison Table
To see why choosing the right growth class matters, observe the approximate number of operations each class requires as $N$ increases from $10$ to $1,000$ to $1,000,000$:

| Complexity Class | Common Name | $N = 10$ | $N = 1,000$ | $N = 1,000,000$ ($10^6$) | Real-World Feasibility |
|---|---|---|---|---|---|
| **$O(1)$** | Constant | $1$ op | $1$ op | $1$ op | Instantaneous |
| **$O(\log N)$** | Logarithmic | $\approx 3$ ops | $\approx 10$ ops | $\approx 20$ ops | Blazingly fast (e.g. Binary Search) |
| **$O(N)$** | Linear | $10$ ops | $1,000$ ops | $1,000,000$ ops | Standard single scan ($< 0.05$s) |
| **$O(N \log N)$** | Linearithmic | $\approx 33$ ops | $\approx 10,000$ ops | $\approx 2 \times 10^7$ ops | Fast comparison sorting (Merge Sort, Timsort) |
| **$O(N^2)$** | Quadratic | $100$ ops | $1,000,000$ ops | $10^{12}$ ops (1 trillion) | Slow on large $N$; acceptable only for $N \le 5,000$ |
| **$O(2^N)$** | Exponential | $1,024$ ops | $1.07 \times 10^{301}$ ops | Exceeds atoms in universe | Infeasible for $N > 30$ (Naive recursion) |

Notice the staggering contrast: at $N = 1,000,000$, an $O(\log N)$ algorithm needs only **20 operations**, while an $O(N^2)$ algorithm demands **1 trillion operations**!

---

## Try it Yourself

**Scenario:** An algorithmic procedure executes exactly $f(N) = 7N \log_2(N) + 25N + 3N^2 + 1500$ operations.

**Question:** What is the formal Big-O bound of this function? Show your simplification steps.

*Answer:*
1. **Identify terms:** The terms in $f(N)$ are $3N^2$, $7N \log N$, $25N$, and $1500$.
2. **Apply Rule 2 (Drop Non-Dominant Terms):** Comparing growth rates:
   $$N^2 \gg N \log N \gg N \gg 1500$$
   $N^2$ dominates all other terms. We drop $7N \log N$, $25N$, and $1500$, leaving $3N^2$.
3. **Apply Rule 1 (Drop Constants):** Drop the constant multiplier $3$.
4. **Final Result:** **$O(N^2)$**.

---

## Common Mistakes

- **Equating Bounds with Cases:** Saying "Big-O means worst case" is inaccurate. Big-O is an upper bound that can describe *any* scenario function. We say "the worst-case runtime is $O(N)$" or "the best-case runtime is $O(1)$".
- **Leaving Constants in Big-O:** Never write $O(3N)$ or $O(N + 5)$. Always simplify to $O(N)$.
- **Confusing $\log N$ and $N$:** Logarithmic growth ($O(\log N)$) is exponentially faster than linear growth ($O(N)$). At $N = 10^6$, $\log_2(10^6) \approx 20$.

---

## Key Takeaway

Asymptotic notation provides a rigorous, hardware-independent framework for quantifying algorithmic growth as $N \to \infty$. Big-O ($O$) defines an upper bound, Big-Omega ($\Omega$) defines a lower bound, and Big-Theta ($\Theta$) defines a tight bound. By dropping multiplicative constants and non-dominant terms, we classify algorithms into clear complexity classes—from instant $O(1)$ and logarithmic $O(\log N)$ to linear $O(N)$ and infeasible exponential $O(2^N)$.

---

## References

- [GeeksforGeeks: Analysis of Algorithms — Asymptotic Notations](https://www.geeksforgeeks.org/analysis-of-algorithms-set-2-asymptotic-analysis/)
- [MIT OpenCourseWare: Introduction to Algorithms — Asymptotic Notation](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
