# Best, Average, and Worst Case

---

## Learning Objectives

By the end of this topic, you will be able to:

- Distinguish between **Best Case**, **Average Case**, and **Worst Case** execution scenarios.
- Analyze how the physical arrangement or numerical properties of input data change execution time independently of size $N$.
- Apply scenario analysis to **Linear Search** ($O(1)$ best vs. $O(N)$ worst).
- Apply scenario analysis to **Prime Checking** ($O(1)$ best on even numbers vs. $O(\sqrt{N})$ worst on prime numbers).
- Explain why the software engineering industry and technical interviews focus almost exclusively on **Worst-Case Time Complexity**.

---

## Overview

So far, we have looked at how an algorithm's execution time grows as the input size ($N$) gets larger. However, for many algorithms, the execution time doesn't just depend on the *size* of the input, but also on the *actual data* inside it. 

An algorithm might finish in a single step if the data happens to be arranged favorably, or it might execute millions of steps if the data is adversarial. To give a complete picture of an algorithm's performance, computer scientists evaluate it under three distinct scenarios: the best case, the average case, and the worst case.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Best Case** | The scenario where input data is arranged in the most optimal way possible, minimizing operations. |
| **Average Case** | The expected number of operations averaged across all valid input permutations. |
| **Worst Case** | The scenario where input data is arranged in the most adverse way possible, maximizing operations. |
| **Linear Search** | An algorithm that searches for an item by sequentially scanning elements from start to finish. |
| **Prime Check** | An algorithm to test primality; exhibits $O(1)$ best case (even numbers) and $O(\sqrt{N})$ worst case (prime numbers). |

---

## 1. The Three Scenarios (Linear Search)

Imagine you have a list of $N$ unread emails, and you are looking for an email from your manager. You start at the top and check them one by one. This algorithm is called **Linear Search**.

```python
def find_email(inbox, target_sender):
    for i in range(len(inbox)):
        if inbox[i] == target_sender:
            return f"Found at index {i}!"
    return "Not found."
```

Depending on where the email actually is in the inbox, the number of operations changes drastically:

### The Best Case
What if the email from your manager is the **very first email** in your inbox?
- The loop runs exactly 1 time.
- The algorithm finishes instantly.
- The best-case time complexity is **$O(1)$**.

### The Worst Case
What if the email from your manager is the **very last email**, or was never sent at all?
- You have to check every single email in the inbox.
- The loop runs $N$ times.
- The worst-case time complexity is **$O(N)$**.

### The Average Case
What if you run this search repeatedly over many months? Statistically, the target email will be located somewhere in the middle of the inbox.
- On average, you will check $N / 2$ emails.
- Using our Big-O rule of dropping multiplicative constants ($1/2 \times N$), the average-case time complexity is **$O(N)$**.

---

## 2. Mathematical Case Study: The Prime Number Check

A prime number is an integer greater than 1 that has no positive divisors other than 1 and itself (e.g., 2, 3, 5, 7, 11).

To check if a number $n$ is prime, we test whether any integer from 2 up to $\sqrt{n}$ divides $n$ evenly (`n % i == 0`):

```python
def is_prime(n):
    if n <= 1:
        return False
        
    # Check divisors up to sqrt(n)
    i = 2
    while i * i <= n:
        if n % i == 0:
            return False  # Found a divisor!
        i += 1
        
    return True  # No divisors found; n is prime
```

Notice how dramatically the runtime varies depending on the input value $n$:

### The Best Case: $O(1)$
Suppose $n$ is an even number, such as $n = 1,000,000,000$:
- The loop checks the very first divisor: $i = 2$.
- $10^9 \pmod 2 = 0$, so the function returns `False` immediately.
- It performs exactly **1 division**, regardless of how gigantic $n$ is!
- The **Best-Case Time Complexity** is **$O(1)$**.

### The Worst Case: $O(\sqrt{N})$
Suppose $n$ is a prime number, such as $n = 1,000,000,007$:
- No divisor exists anywhere between 2 and $\sqrt{n}$.
- The loop must test every single candidate all the way up to $\sqrt{10^9} \approx 31,622$.
- The **Worst-Case Time Complexity** is **$O(\sqrt{N})$** (or $O(N)$ if testing all numbers up to $n$).

```python
# Best case: Even number terminates on first iteration (O(1))
assert is_prime(10**9) == False

# Worst case: Prime number tests every candidate up to sqrt(n) (O(sqrt(n)))
assert is_prime(13) == True
assert is_prime(1000000007) == True

# Boundary tests
assert is_prime(1) == False
assert is_prime(0) == False

print("Prime check test cases verified successfully!")
```
```text
Prime check test cases verified successfully!
```

---

## 3. Why We Focus on the Worst Case

If an interviewer asks you, "What is the time complexity of Linear Search?", they do not want to hear $O(1)$.

In software engineering, we must prepare for the worst. If you build a web server and assume the best case, your server will crash the moment user data gets messy. We engineer for the worst case to guarantee stability and prevent latency spikes. Unless an interviewer explicitly asks for the best or average case, **always answer with the worst-case Big-O complexity**.

*(Note: There are a few rare exceptions, like the Quicksort algorithm or Hash Tables, where the average case is heavily used in industry because the worst case is extraordinarily rare. We will cover this in Weeks 9 and 10).*

---

## Try it Yourself

**Scenario:** Analyze the following function. It takes a list of numbers and checks if they are perfectly sorted from smallest to largest.

```python
def is_sorted(numbers):
    for i in range(len(numbers) - 1):
        if numbers[i] > numbers[i + 1]:
            return False  # We found an out-of-order pair!
    return True
```

**(a) What is the Best-Case scenario, and what is its Big-O complexity?**
*Answer:* The list is out of order right at the beginning (e.g., `[9, 1, 2, 3]`). The `if` statement triggers on the very first check, and the function immediately returns `False`. The loop runs 1 time. The Best-Case is **$O(1)$**.

**(b) What is the Worst-Case scenario, and what is its Big-O complexity?**
*Answer:* The list is perfectly sorted (e.g., `[1, 2, 3, 9]`). The function has to check every single adjacent pair to confirm no numbers are out of order. The loop runs $N-1$ times. Dropping the non-dominant $-1$, the Worst-Case is **$O(N)$**.

---

## Common Mistakes

- **Assuming "Average Case" is always easy to calculate:** For simple linear scans, the average case is just $N/2$. For complex structures (like Quicksort or self-balancing trees), calculating the true mathematical average case requires rigorous probability analysis.
- **Selling the Best Case in Interviews:** Telling an interviewer your algorithm runs in $O(1)$ time because "we might get lucky and find the answer on the first try" shows a misunderstanding of engineering priorities. Always lead with the worst case.

---

## Key Takeaway

The efficiency of an algorithm often depends on the arrangement or mathematical properties of the input data, not just its size. We evaluate algorithms across the Best Case (ideal input), the Average Case (statistical expectation), and the Worst Case (most adverse input). Because production systems must guarantee service level agreements (SLAs), software engineering and technical interviews focus predominantly on **Worst-Case Time Complexity**.

---

## References

- [GeeksforGeeks: Worst, Average, and Best Case Analysis of Algorithms](https://www.geeksforgeeks.org/worst-average-and-best-case-analysis-of-algorithms/)
- [Khan Academy: Prime Numbers and Primality Tests](https://www.khanacademy.org/computing/computer-science/cryptography/comp-number-theory/a/prime-numbers)
