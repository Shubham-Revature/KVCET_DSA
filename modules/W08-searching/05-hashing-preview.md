# Hashing Preview: Looking Ahead to Constant-Time Search

---

## Learning Objectives

By the end of this preview, you will be able to:

- Compare the trade-offs among **Linear Search** ($O(N)$), **Binary Search** ($O(\log N)$), and **Hashing** ($O(1)$).
- Understand the core concept of **Direct Addressing** and why it motivates hash tables.
- Preview how a hash function maps arbitrary keys to array indices.
- Connect search complexity trade-offs to the upcoming deep dive on Hash Tables in **Week 10**.

---

## Overview

Throughout this module, we examined two primary searching paradigms:
1. **Linear Search:** Operates on any dataset in $O(N)$ time with zero preprocessing.
2. **Binary Search:** Achieves $O(\log N)$ time by continually halving the search space, but strictly requires sorted data.

This raises a practical question in algorithm design: *Can we search for an element in instant **$O(1)$ constant time** without sorting the collection first?*

The answer is yes—using a technique called **Hashing**. In this short preview, we introduce the concept behind Python's `dict` and `set` and look ahead to Week 10, where hash tables and collision resolution are explored in detail.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Direct Addressing** | Storing items in an array where the value or key directly corresponds to an array index. |
| **Hash Function** | A mathematical function that converts arbitrary keys into integer indices. |
| **Hash Table** | A data structure that pairs keys to values using hash functions for expected $O(1)$ lookup time. |
| **Space-Time Trade-Off** | Sacrificing additional memory to gain faster search execution. |

---

## 1. Comparing the Search Paradigms

As input sizes grow, algorithmic complexity dictates which search strategy is viable:

| Search Strategy | Time Complexity (Average) | Data Requirement | Memory Overhead |
|---|---|---|---|
| **Linear Search** | $O(N)$ | None (unsorted data) | $O(1)$ (minimal) |
| **Binary Search** | $O(\log N)$ | Must be sorted | $O(1)$ iterative |
| **Hashing (`dict` / `set`)** | **$O(1)$** | None (hashable keys) | Higher ($O(N)$ hash table capacity) |

---

## 2. The Core Concept: Direct Addressing and Hash Functions

Imagine an array where each person's identification number is their index:
- ID `42` is located directly at `records[42]` in $O(1)$ time.

However, real-world data uses arbitrary strings, large numbers, or composite objects (such as email addresses or timestamps). A **Hash Function** computes a deterministic integer index for any given key:

```python
# Conceptual hash mapping
key = "alice"
slot = hash(key) % 8  # Maps string key to an array index from 0 to 7
```

By computing the index directly from the key, the computer accesses the target in expected **$O(1)$ constant time**, avoiding sequential scans and binary division entirely.

---

## 3. What Lies Ahead in Week 10

While hashing achieves $O(1)$ lookups, it introduces key computer science challenges:
- **Hash Collisions:** What happens when two distinct keys hash to the same slot?
- **Load Factors and Resizing:** How do hash tables maintain $O(1)$ performance as elements are added?
- **Hashable vs. Unhashable Types:** Why can integers, strings, and tuples be keys in Python, but mutable lists cannot?

We explore hash functions, collision resolution (chaining and open addressing), and practical hash-map algorithms in **Week 10 (Hashing & Hash Tables)**.

---

## Key Takeaway

While Binary Search provides $O(\log N)$ lookup on sorted data, **Hashing** achieves expected **$O(1)$ lookup time** on unsorted collections by using a hash function to compute array indices directly from keys. This speed is gained through a classic space-time trade-off, setting the stage for Week 10.

---

## References

- [Python Documentation: Mapping Types — dict](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict)
- [GeeksforGeeks: Hashing Data Structure](https://www.geeksforgeeks.org/hashing-data-structure/)
