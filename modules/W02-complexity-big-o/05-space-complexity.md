# Space Complexity

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define **Space Complexity** and distinguish between total space and **Auxiliary Space**.
- Identify **in-place algorithms** that operate in constant $O(1)$ auxiliary space.
- Implement an in-place list reversal using **two pointers** and analyze why it requires $O(1)$ auxiliary space.
- Understand why Python's `list.sort()` uses $O(N)$ auxiliary space rather than $O(1)$.
- Recognize out-of-place algorithms that allocate $O(N)$ memory for new lists, sets, or dictionaries.
- Analyze the fundamental **Time-Space Tradeoff** in algorithm design.

---

## Overview

So far, our discussions of Big-O have focused primarily on **Time Complexity**: counting operations to determine how long an algorithm runs. But time is only one half of system performance.

Algorithms also consume memory (RAM) to store variables, references, call frames, and data structures. **Space Complexity** uses the exact same asymptotic Big-O notation to describe how the amount of memory requested by an algorithm scales as the input size ($N$) increases.

In this lesson, we explore how to measure memory usage, differentiate between total space and auxiliary space, and understand why in-place pointer techniques are vital for memory-constrained environments.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Space Complexity** | The total amount of memory required by an algorithm to execute, including the memory holding the input data. |
| **Auxiliary Space** | The *extra or temporary* working memory allocated by the algorithm during its execution, excluding the input data. |
| **In-Place Algorithm** | An algorithm that modifies the input data structure directly using only $O(1)$ extra variables, without allocating new collections. |
| **Out-of-Place Algorithm** | An algorithm that creates new data structures (lists, dicts, copies) whose size scales with input size $N$. |
| **Time-Space Tradeoff** | The principle that algorithmic speed can often be increased by using more memory, and memory usage can be decreased by sacrificing speed. |

---

## 1. Space Complexity vs. Auxiliary Space

When discussing memory consumption, software engineers make a clear distinction:
* **Total Space Complexity:** The entire memory footprint of the program, which includes the input data itself plus any temporary data.
* **Auxiliary Space:** The *extra* memory allocated by your algorithm to perform its computation, excluding the input data.

In technical interviews and algorithm analysis, when people ask for "Space Complexity", they are almost always referring to **Auxiliary Space** unless explicitly stated otherwise. 

If your function receives an input list containing $1,000,000$ integers, the input data already occupies memory before your function begins. If your function simply iterates over that list with a couple of integer counters, your algorithm only requested a constant number of bytes. The **Auxiliary Space Complexity is $O(1)$**.

---

## 2. In-Place Algorithms: $O(1)$ Auxiliary Space

An algorithm is considered **In-Place** if it transforms the input data directly without allocating new data structures that grow with $N$. 

### The Canonical Example: Reversing a List with Two Pointers
Many beginners reverse a list by writing `return items[::-1]` or creating a new list. While that works, slicing allocates a brand new list in memory, taking $O(N)$ auxiliary space.

We can reverse a list **in-place** using two pointers (`left` and `right`) and swapping elements:

```python
def reverse_in_place(nums):
    left = 0
    right = len(nums) - 1
    
    while left < right:
        # Swap elements in place
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
        right -= 1
        
    return nums

# Test
sample = [1, 2, 3, 4, 5]
reverse_in_place(sample)
assert sample == [5, 4, 3, 2, 1]
print("In-place reversal verified!")
```
```text
In-place reversal verified!
```

### Why this is $O(1)$ Auxiliary Space:
- We only created two integer pointer variables (`left` and `right`).
- Whether `nums` has 5 items or 50,000,000 items, the function only allocates memory for those two pointers.
- Therefore, the Auxiliary Space is strictly **$O(1)$**.

**Why `list.sort()` is NOT $O(1)$ Space:** You might assume that calling `nums.sort()` in Python uses $O(1)$ auxiliary space because it modifies the list in place. However, Python's underlying sorting algorithm (**Timsort**) requires temporary working arrays to merge sorted runs, using up to **$O(N)$ auxiliary memory**.

---

## 3. Out-of-Place Algorithms: $O(N)$ Space

An algorithm is **Out-of-Place** if it allocates new memory structures whose capacity scales proportionally with the input size $N$:

```python
def get_even_numbers(items):
    evens = []              # Allocating a new list
    for num in items:
        if num % 2 == 0:
            evens.append(num)
    return evens
```

In the worst-case scenario (where every number in `items` is even), the newly allocated `evens` list will store $N$ elements. Because the memory requested from the operating system grows linearly with $N$, the auxiliary space complexity is **$O(N)$**.

Common operations that consume $O(N)$ auxiliary space:
* Creating a new list via `.append()` in a loop or list comprehension: `[x * 2 for x in nums]`
* Converting a list to a set or dictionary: `seen = set(nums)`
* List slicing: `sub = nums[1:N]`
* String concatenation in loops: `s += char` (because Python strings are immutable, each concatenation creates a new string in memory).

---

## 4. The Time-Space Tradeoff

In software engineering, you rarely get optimal speed and minimal memory at the same time. This reality is known as the **Time-Space Tradeoff**:

* **Optimizing for Time (Faster):** You pre-calculate answers, create lookup tables, or store seen items in a hash set ($O(N)$ space). This cuts your runtime from $O(N^2)$ to $O(N)$, but demands more RAM.
* **Optimizing for Space (Leaner):** You keep only a few pointers ($O(1)$ space), but may have to rescan or recompute values repeatedly, increasing runtime.

When designing real-world architectures, engineers choose where to sit on this spectrum based on whether CPU time or available RAM is the scarce bottleneck.

---

## Try it Yourself

**Scenario:** Compare the auxiliary space of the two list doubling functions below:

```python
# Approach A
def double_in_place(nums):
    for i in range(len(nums)):
        nums[i] *= 2
    return nums

# Approach B
def double_copy(nums):
    return [x * 2 for x in nums]
```

**(a) What is the Auxiliary Space Complexity of Approach A?**
*Answer:* **$O(1)$**. It modifies the existing list elements directly via index assignment. It creates only a single loop index integer `i`, requiring no extra memory that scales with $N$.

**(b) What is the Auxiliary Space Complexity of Approach B?**
*Answer:* **$O(N)$**. The list comprehension builds and returns an entirely new list of size $N$ in memory.

---

## Common Mistakes

- **Confusing Total Space with Auxiliary Space:** Reporting $O(N)$ space for an in-place algorithm just because the input list contains $N$ items. Always report auxiliary space unless an interviewer explicitly requests total space.
- **Assuming `list.sort()` is $O(1)$ Space:** Python's built-in Timsort requires up to $O(N)$ auxiliary space to merge slices. To demonstrate genuine $O(1)$ space, use pointer manipulation like two-pointer reversal.
- **Forgetting String Immutability:** In Python, modifying a string creates a new string object. Repeated string concatenation in a loop without `.join()` consumes $O(N^2)$ cumulative space!

---

## Key Takeaway

Space complexity quantifies how an algorithm's memory usage grows as input size increases. Auxiliary space measures only the *additional* memory allocated by the algorithm beyond the input data. In-place algorithms (such as two-pointer list reversal) operate in $O(1)$ auxiliary space by modifying data directly, whereas out-of-place algorithms allocate $O(N)$ auxiliary space by generating new collections. System designers balance the Time-Space Tradeoff to optimize whichever resource is most constrained.

---

## References

- [Python Documentation: Common Sequence Operations and Slicing Memory](https://docs.python.org/3/library/stdtypes.html#typesseq)
- [GeeksforGeeks: In-place algorithm](https://www.geeksforgeeks.org/in-place-algorithm/)
