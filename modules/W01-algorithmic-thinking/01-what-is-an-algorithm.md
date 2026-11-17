# What is an Algorithm?

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define what an **algorithm** is in computer science and distinguish it from a program.
- Understand that **correctness** and **finiteness** are non-negotiable requirements, while **efficiency** is what makes an algorithm good.
- Differentiate between a **brute-force** approach and an **optimized** approach.
- Solve a single problem in **three different ways** in code and analyze the trade-offs.
- Spot and handle critical edge cases (such as empty inputs) in algorithmic implementations.
- Apply the Golden Rule of Engineering: never submit code you cannot explain line by line.

---

## Overview

In the first semester, you learned how to write Python code to make the computer perform tasks. Now, we are shifting our focus from *writing code* to *solving problems*. An algorithm is the step-by-step logic used to solve a computational problem. Before writing a single line of Python, you must first design the algorithm. Understanding algorithms is the foundation of becoming an industry-ready engineer who can write correct, robust, and scalable software.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Algorithm** | A finite, unambiguous sequence of computational steps that transforms valid inputs into correct outputs. |
| **Brute-Force** | The most direct, obvious approach to solve a problem—usually checking every possibility. Slow, but correct. |
| **Optimization** | Redesigning an algorithm to solve the same problem using less time (CPU cycles) or less memory (RAM). |
| **Algorithmic Thinking** | The process of deconstructing a problem, identifying edge cases, and designing a repeatable logical procedure to solve it. |
| **The Golden Rule** | Never submit code you cannot explain line by line. |

---

## 1. Defining an Algorithm

An **algorithm** is a finite sequence of well-defined, unambiguous instructions designed to solve a specific problem or perform a computation.

**Daily-life example:** Think of a recipe for baking bread. The recipe provides a list of ingredients (inputs) and an ordered sequence of instructions to produce a loaf of bread (output). If you follow the steps correctly, you will get bread every time.

**Beginner-friendly way to remember:** A *program* is the concrete code you write in a specific language (like Python). An *algorithm* is the underlying *logic* and *idea* behind that code. The algorithm is language-independent: the exact same algorithm can be implemented in Python, C++, Java, or Go.

### Required Characteristics vs. What Makes an Algorithm "Good"

Not every sequence of steps qualifies as a viable algorithm. We must distinguish between what is **strictly required** and what makes an algorithm **good**:

1. **Required: Correctness**
   - An algorithm *must* produce the correct, expected result for all valid inputs, including edge cases. An algorithm that is lightning-fast but produces the wrong answer is completely useless.
2. **Required: Finiteness**
   - An algorithm *must* terminate after a finite number of steps. An infinite loop is not an algorithm.
3. **Required: Unambiguity**
   - Every single step must be mathematically and logically clear, leaving zero room for interpretation.
4. **What Makes an Algorithm Good: Efficiency**
   - While correctness and finiteness are non-negotiable prerequisites, **efficiency** is what makes an algorithm truly *good*.
   - A correct algorithm that takes 3 weeks to process a list of 100,000 numbers is practically unusable. A good algorithm uses computer resources—**execution time** (CPU operations) and **memory space** (RAM)—wisely and sparingly.

---

## 2. Handling Edge Cases: Spot the Bug!

Consider this straightforward algorithm written to find the maximum number in a list:

```python
def find_maximum(numbers):
    highest = numbers[0]
    for num in numbers:
        if num > highest:
            highest = num
    return highest
```

### Spot the Bug!
What happens if someone calls `find_maximum([])` with an empty list?
Because `numbers` has no elements, accessing `numbers[0]` immediately crashes the program with an `IndexError: list index out of range`!

A correct algorithm must anticipate and safely handle boundary conditions:

```python
def find_maximum(numbers):
    # Guard clause: handle the empty list edge case
    if not numbers:
        return None  # Or raise ValueError("Cannot find maximum of an empty list")
    
    highest = numbers[0]
    for num in numbers:
        if num > highest:
            highest = num
    return highest

# Tests
assert find_maximum([4, 1, 9, -2, 5]) == 9
assert find_maximum([]) is None
assert find_maximum([-10, -3, -20]) == -3
print("find_maximum passed all tests safely!")
```
```text
find_maximum passed all tests safely!
```

---

## 3. Brute-Force vs. Optimized Solutions

When you encounter a new problem, it is natural and healthy to think of the **brute-force** solution first. A brute-force algorithm is the most straightforward, obvious approach. It often examines every possible candidate or pair to find the answer.

* Always start by ensuring your brute-force idea is **correct**.
* Once you have a working baseline, you look for opportunities to **optimize** it so it runs faster or uses less memory.

### One Problem Solved Three Ways: Checking for Duplicates

To see the power of algorithmic thinking, consider this classic problem:
> **Problem:** Given a list of numbers, determine whether any number appears at least twice. Return `True` if duplicates exist, and `False` if every element is distinct.

Here are **three fundamentally different algorithms** to solve this exact same problem in Python:

#### Way 1: The Brute-Force Approach (Nested Loops)
Compare every single number with every other number in the list.

```python
def contains_duplicates_brute_force(nums):
    n = len(nums)
    # Compare every pair (i, j) where i < j
    for i in range(n):
        for j in range(i + 1, n):
            if nums[i] == nums[j]:
                return True
    return False
```
* **How it works:** A loop inside a loop. For $N$ numbers, it performs roughly $\frac{N^2}{2}$ comparisons.
* **Trade-off:** Works without extra memory ($O(1)$ space), but on a list of $100,000$ elements, it takes $\approx 5 \times 10^9$ operations and will freeze your computer!

#### Way 2: The Sorting Approach
Sort the list first. If there are duplicates, identical values will end up directly next to each other!

```python
def contains_duplicates_sorting(nums):
    # Create a sorted copy so we do not mutate the input
    sorted_nums = sorted(nums)
    for i in range(len(sorted_nums) - 1):
        if sorted_nums[i] == sorted_nums[i + 1]:
            return True
    return False
```
* **How it works:** Sorting takes $O(N \log N)$ time. The single scan takes $O(N)$ comparisons.
* **Trade-off:** Dramatically faster than nested loops. On $100,000$ numbers, it takes $\approx 1.7 \times 10^6$ operations—finishing in a fraction of a second.

#### Way 3: The Hash Set Approach
Iterate through the list while remembering every number we have already encountered using a `set`.

```python
def contains_duplicates_set(nums):
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False
```
* **How it works:** Looking up an item in a Python `set` takes instant $O(1)$ time on average. We only scan the list once ($O(N)$ time).
* **Trade-off:** The fastest runtime possible ($O(N)$), but it uses extra RAM to store the `seen` set ($O(N)$ space).

### Testing All Three Approaches
```python
test_with_dups = [4, 1, 8, 3, 1]
test_without_dups = [10, 20, 30, 40]

for name, fn in [
    ("Brute-Force", contains_duplicates_brute_force),
    ("Sorting", contains_duplicates_sorting),
    ("Hash Set", contains_duplicates_set)
]:
    assert fn(test_with_dups) == True
    assert fn(test_without_dups) == False
    print(f"{name} passed!")
```
```text
Brute-Force passed!
Sorting passed!
Hash Set passed!
```

---

## 4. The Golden Rule of Engineering

As you begin your journey into Data Structures and Algorithms, commit this rule to memory:

> **The Golden Rule:** Never submit code you cannot explain line by line.

In technical interviews and production environments, getting the code to "run" is only half of your job. You must be able to justify *why* you chose a specific loop, what your data structures are doing in memory, what trade-offs you made, and how your code handles extreme inputs.

---

## Try it Yourself

**Scenario:** You need to determine whether a target number `target` exists in a list `numbers`.

1. Write the plain English steps for a straightforward linear search.
2. Implement your algorithm in Python.
3. Include a guard check for an empty list.

```python
def find_number(target, numbers):
    if not numbers:
        return "Not found"
        
    for num in numbers:
        if num == target:
            return "Found it"
    return "Not found"

# Tests
assert find_number(7, [2, 4, 6, 8, 10]) == "Not found"
assert find_number(6, [2, 4, 6, 8, 10]) == "Found it"
assert find_number(7, []) == "Not found"

print("All search tests passed successfully!")
```
```text
All search tests passed successfully!
```

---

## Common Mistakes

- **Confusing required characteristics with good characteristics:** Correctness and finiteness are basic prerequisites. Efficiency is what separates a naive solution from a production-grade algorithm.
- **Forgetting empty input boundaries:** Algorithms that read `numbers[0]` or slice without checking length will crash on empty inputs (`[]`). Always check boundary conditions.
- **Submitting code you cannot explain:** If you paste a snippet from an online forum or an AI assistant without understanding each line, you will fail interview dry runs and create subtle bugs in production.

---

## Key Takeaway

An algorithm is a finite, unambiguous, and language-independent procedure to solve a problem. Correctness and finiteness are mandatory requirements; efficiency (runtime and memory) is what makes an algorithm good. The exact same problem can often be solved in multiple ways—from simple brute-force checks ($O(N^2)$) to sorting ($O(N \log N)$) and hash lookups ($O(N)$)—each with clear trade-offs.

---

## References

- [Khan Academy: What is an algorithm?](https://www.khanacademy.org/computing/computer-science/algorithms/intro-to-algorithms/v/what-are-algorithms)
- [Python Documentation: Sets and Membership Testing](https://docs.python.org/3/tutorial/datastructures.html#sets)
