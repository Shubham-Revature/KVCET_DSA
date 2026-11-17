# Why Measure Growth?

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain why **timing alone can mislead** when evaluating algorithmic performance.
- Differentiate between measuring wall-clock time (seconds) and counting computational operations.
- Define what the **input size ($N$)** represents and why it dictates algorithmic scaling.
- Conduct empirical **micro-benchmarking using Python's `timeit` module** across $N = 1,000$, $10,000$, and $100,000$.
- Connect empirical benchmark growth directly to mathematical rate-of-growth classes ($O(N)$ vs. $O(N^2)$).

---

## Overview

Imagine you write a Python script to sort a list of numbers, and your friend writes a different script to do the exact same thing. You want to know whose code is "better". Your first instinct might be to grab a stopwatch, run both scripts, and see which one finishes first.

While benchmarking has an important place in performance profiling, **timing alone can mislead.** Your code might run in 0.1 seconds on a brand-new high-end workstation, while your friend's code takes 2.0 seconds on an older laptop. Did you write a better algorithm, or do you just have more powerful hardware? 

To evaluate algorithms fairly, scientifically, and machine-independently, computer scientists do not rely on raw seconds. Instead, we measure **the rate of growth**: how the number of required operations increases as the input data size ($N$) grows large.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Input Size ($N$)** | The quantity of items an algorithm processes (e.g., the length of a list). |
| **Operation** | A fundamental CPU step (e.g., variable assignment, arithmetic, or comparison). |
| **Rate of Growth** | How the number of operations scales relative to increases in the input size $N$. |
| **Micro-Benchmarking** | Measuring the wall-clock execution time of small, isolated code snippets using tools like Python's `timeit`. |
| **Wall-Clock Time** | The actual real-world elapsed time (in seconds or milliseconds) taken by a computer to execute code. |

---

## 1. Why Timing Alone Can Mislead

Raw wall-clock time depends on numerous external variables outside the algorithm's control:

1. **Hardware Disparities:** A modern CPU with higher clock speed and larger cache will always execute identical instructions faster than older hardware.
2. **System Background Load:** If your computer is running an operating system update or a browser with dozens of tabs in the background, your Python script will experience sudden slowdowns.
3. **Language and Runtime Overhead:** The exact same algorithmic logic implemented in C++ or Rust will run 10x to 50x faster than in Python due to interpreter overhead and dynamic typing.

Because of this, saying *"my algorithm takes 0.05 seconds"* is meaningless to another software engineer unless they replicate your exact machine, operating system, and runtime state.

---

## 2. Counting Operations Instead of Seconds

If we do not rely strictly on wall-clock seconds to compare algorithms, what do we measure? We measure **operations**.

An operation is a basic instruction executed by the processor, such as:
- Assigning a value to a variable (`total = 0`)
- Performing basic arithmetic (`x + y`)
- Evaluating a boolean comparison (`if item > target:`)

Instead of asking *"How many seconds does this program take?"*, computer science asks:
> **"How many operations does this algorithm execute as a function of the input size $N$?"**

---

## 3. The Central Role of Input Size ($N$)

Counting operations only makes sense in relation to the **input size**, denoted as $N$.

If your input is a list of 5 items ($N = 5$), almost any algorithm will finish in less than a microsecond. An unoptimized algorithm and an optimal algorithm look virtually identical when $N$ is small.

The true test of an algorithm is its **Rate of Growth**: how rapidly the operation count explodes as $N$ scales from 10, to 1,000, to 1,000,000:

* **Algorithm A (Linear Growth):** The number of operations equals $N$.
  - At $N = 10 \rightarrow 10$ operations.
  - At $N = 1,000,000 \rightarrow 1,000,000$ operations.
* **Algorithm B (Quadratic Growth):** The number of operations equals $N^2$.
  - At $N = 10 \rightarrow 100$ operations.
  - At $N = 1,000,000 \rightarrow 1,000,000,000,000$ (1 trillion operations!).

No matter how fast your hardware is, Algorithm A will always outperform Algorithm B once $N$ is large enough.

---

## 4. Empirical Validation: Micro-Benchmarking with `timeit`

While theoretical operation counting is our primary tool, empirical **micro-benchmarking** allows us to verify our theoretical predictions on real machines. Python provides the built-in `timeit` module specifically for this purpose.

Let's benchmark two functions across $N = 1,000$, $10,000$, and $100,000$:

1. `linear_sum(nums)`: A single loop summing elements ($N$ operations).
2. `count_pairs(nums)`: A nested loop comparing all pairs ($N^2$ operations).

```python
import timeit

def linear_sum(nums):
    total = 0
    for x in nums:
        total += x
    return total

def count_pairs(nums):
    count = 0
    for x in nums:
        for y in nums:
            if x == y:
                count += 1
    return count

# Benchmark linear_sum across N = 1,000, 10,000, 100,000
for n in [1_000, 10_000, 100_000]:
    data = list(range(n))
    t = timeit.timeit(lambda: linear_sum(data), number=50)
    print(f"linear_sum  | N = {n:<7} | Time: {t:.5f}s")
```

### Typical Benchmark Results:
```text
linear_sum  | N = 1000    | Time: 0.00162s
linear_sum  | N = 10000   | Time: 0.01635s  (10x input  -> ~10x time!)
linear_sum  | N = 100000  | Time: 0.16480s  (100x input -> ~100x time!)
```

Now observe what happens to `count_pairs` when we increase $N$ by just a factor of 10:
* At $N = 1,000 \rightarrow \approx 0.03\text{s}$
* At $N = 10,000 \rightarrow \approx 3.2\text{s}$ ($10\times$ larger input results in **$100\times$ more time**!)
* At $N = 100,000 \rightarrow \approx 320\text{s}$ (over 5 minutes!).

Notice how `timeit` confirms the mathematical model:
- When an algorithm has $O(N)$ growth, multiplying $N$ by 10 increases runtime by $\approx 10\times$.
- When an algorithm has $O(N^2)$ growth, multiplying $N$ by 10 increases runtime by $\approx 100\times$ ($10^2$).

---

## Try it Yourself

**Scenario:** Analyze the two loops below. 

```python
def function_one(n):
    for i in range(n):
        pass

def function_two(n):
    for i in range(n):
        for j in range(n):
            pass
```

**(a)** If $N = 100$, how many total loop iterations will execute in `function_one` vs `function_two`?
*Answer:*
- `function_one(100)`: exactly $100$ iterations.
- `function_two(100)`: $100 \times 100 = 10,000$ iterations.

**(b)** If you scale $N$ from $100$ to $1,000$ ($10\times$ increase), how does the iteration count scale for each?
*Answer:*
- `function_one`: grows from $100$ to $1,000$ ($10\times$ increase).
- `function_two`: grows from $10,000$ to $1,000,000$ ($100\times$ increase).

---

## Common Mistakes

- **Assuming Hardware Upgrades Fix Bad Algorithms:** A $2\times$ faster CPU only doubles execution speed linearly. A quadratic ($N^2$) or exponential ($2^N$) algorithm grows so fast that no hardware upgrade can compensate for large datasets.
- **Obsessing Over Exact Nanosecond Counts:** Micro-benchmarks fluctuate due to background OS tasks. We care about the **scaling factor** as $N$ multiplies, not the exact millisecond number.

---

## Key Takeaway

Timing alone can mislead because raw seconds fluctuate across machines, operating systems, and background system loads. Instead, we evaluate algorithms scientifically based on their **rate of growth**: how the required number of computational operations scales relative to the input size ($N$). While micro-benchmarking with Python's `timeit` provides practical validation, mathematical operation counting gives us a permanent, hardware-independent standard.

---

## References

- [Python Documentation: timeit — Measure execution time of small code snippets](https://docs.python.org/3/library/timeit.html)
- [Khan Academy: Asymptotic Analysis](https://www.khanacademy.org/computing/computer-science/algorithms/asymptotic-notation/a/asymptotic-notation)
