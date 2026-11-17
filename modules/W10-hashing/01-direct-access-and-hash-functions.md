# Direct Access and Hash Functions

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain how **Direct Access Tables (DAT)** achieve $O(1)$ lookups, and identify why they fail on large, sparse, or non-integer key universes.
- Define a **Hash Function** and explain the two-stage pipeline: **Hash Code Generation** and **Compression**.
- Analyze the three essential properties of a hash function for hash tables: **Determinism**, **Uniform Distribution**, and **High Computational Efficiency**.
- Implement the **Division Method** and polynomial string hashing in Python.
- Contrast division method prime sizing with power-of-two table sizing.
- Explain Python's hashability contract: why keys must be immutable so their hash value remains constant while stored.

---

## Overview

Throughout our study of data structures, we have balanced speed against operational constraints:
- **Arrays** allow instant $O(1)$ random lookups, but only when indexed by sequential integers.
- **Binary Search** finds items in $O(\log N)$ time, but strictly requires sorted data.
- **Linear Search** works on arbitrary data, but requires an $O(N)$ sequential scan.

This brings us to a core capability of modern software: **Can we achieve expected $O(1)$ lookups for arbitrary keys (strings, numbers, or objects) without sorting?**

The solution begins with direct memory addressing and culminates in the mathematical engine behind dictionaries and sets: the **Hash Function**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Direct Access Table (DAT)** | An array where each key directly serves as an array index for $O(1)$ access. |
| **Hash Function** | A deterministic function that maps keys from a large universe into a bounded range of array indices. |
| **Hash Code** | An integer generated from an arbitrary object representing its identity for hashing. |
| **Compression Function** | A mathematical operation (such as modulo `m`) that fits a wide hash code into table bounds `[0, m - 1]`. |
| **Hashability** | In Python, an object is hashable if it has a hash value that never changes during its lifetime and can be compared for equality. |

---

## 1. Direct Access Tables (DAT)

Imagine managing an apartment building with 100 units numbered `0` through `99`. You can store resident records in a simple array of size 100:

```python
tenants = [None] * 100

tenants[42] = "Alice"     # INSERT: O(1)
resident = tenants[42]    # SEARCH: O(1) -> "Alice"
tenants[42] = None        # DELETE: O(1)
```

This is a **Direct Access Table (DAT)**. When keys are small, non-negative, consecutive integers, direct addressing is unbeatable. Every lookup executes in $O(1)$ constant time because the CPU computes the target memory address in a single arithmetic instruction:

$$\text{Memory Address} = \text{Base Address} + (\text{Key} \times \text{Element Size})$$

---

## 2. Why Direct Access Fails in Practice

Direct addressing breaks down when applied to real-world data:

1. **Massive Key Universes (Memory Sparsity):** If keys are 10-digit account numbers, a direct table requires an array of 10 billion slots (80 GB of RAM). If you only have 5,000 active users, over 99.99% of that memory is wasted.
2. **Non-Integer Keys:** Real keys are frequently strings (e.g. `"alice_wonderland"`, `"user@email.com"`). RAM addresses are positive integers; you cannot directly access `array["alice_wonderland"]`.

We need an intermediary translator: a mathematical function that converts arbitrary keys into compact array indices. That translator is the **Hash Function**.

---

## 3. The Hash Function Architecture

A **Hash Function** ($h$) maps a key $k$ from a large universe $U$ into a bounded range of indices $[0, m - 1]$, where $m$ is the capacity of the storage array:

$$h: U \to \{0, 1, 2, \dots, m - 1\}$$

```text
Key ("alice") ──► [ 1. Hash Code Generation ] ──► 6298371982736192
                           │
                           ▼
                  [ 2. Compression: % m ]      ──► Index 2 (Target Slot)
```

1. **Hash Code Generation:** Converts an arbitrary data type into a wide integer.
2. **Compression Function:** Bounds that integer into the array range $[0, m - 1]$ (most commonly $\text{index} = \text{hash\_code} \bmod m$).

---

## 4. Three Core Properties of a Good Hash Function

A hash function designed for hash tables must satisfy three fundamental properties:

| Property | Rule | Why It Matters |
|---|---|---|
| **1. Determinism** | If $k_1 == k_2$, then $h(k_1)$ must equal $h(k_2)$. | Identical keys must always hash to the same slot, or stored items could never be retrieved. |
| **2. Uniform Distribution** | Keys should spread evenly across all $m$ slots. | Minimizes collisions where multiple keys map to the same slot. |
| **3. High Efficiency** | Must compute in $O(1)$ time (or $O(L)$ for a string of length $L$). | If hashing is computationally expensive, it negates the speed advantage of $O(1)$ lookups. |

*(Note: The "avalanche effect" is a property of cryptographic hashes like SHA-256, but is not required for hash tables).*

---

## 5. Classical Hash Function Design

### The Division Method
The simplest compression function takes key $k$ modulo table size $m$:

$$h(k) = k \bmod m$$

- **When using the simple division method:** Choosing $m$ as a **prime number** helps distribute keys evenly if keys have common factors.
- **Power-of-two sizing:** Systems like Python's `dict` use table sizes that are powers of 2 ($m = 2^k$) combined with bit masking (`hash & (m - 1)`) and advanced mixing functions rather than prime sizes, achieving fast bitwise execution.

### Polynomial Rolling Hash for Strings
For strings, we convert characters to integers using their ASCII values (`ord(c)`) and multiply by a prime base (commonly 31 or 37):

$$\text{hash} = (c_0 \cdot b^{k-1} + c_1 \cdot b^{k-2} + \dots + c_{k-1}) \bmod m$$

```python
def simple_string_hash(s: str, m: int = 10007) -> int:
    """Computes a polynomial hash code for string s modulo m."""
    hash_val = 0
    prime_base = 31
    for char in s:
        hash_val = (hash_val * prime_base + ord(char)) % m
    return hash_val
```

---

## 6. Python's Hash Contract and Hashability

In Python, an object is **hashable** if:
1. It possesses a hash value that never changes during its lifetime (implements `__hash__()`).
2. It can be compared for equality with other objects (implements `__eq__()`).
3. If two objects are equal (`a == b`), their hash values must be equal (`hash(a) == hash(b)`).

### Why Only Immutable Types Are Hashable
Only immutable objects (`int`, `float`, `str`, `tuple`, `frozenset`) are hashable by default. Mutable containers (`list`, `dict`, `set`) are unhashable:

```python
# Valid dictionary keys (immutable)
valid_dict = {
    42: "Integer",
    "alice": "String",
    (10, 20): "Tuple",
}

# Invalid dictionary key (mutable list raises TypeError)
try:
    bad_dict = {[1, 2]: "List key"}
except TypeError as e:
    print("Caught expected error:", e)
```

**The Core Reason:** If a key were mutable, modifying its contents (e.g. `my_list.append(99)`) would alter its hash code. The key would then belong in an entirely different slot in the table, making it impossible to locate.

### Note on Hash Randomization
To protect servers against denial-of-service attacks, Python randomizes the hash seeds for `str` and `bytes` on each process startup. For strings, `hash("test")` produces different integers across separate Python runs. However, for integers, `hash(42)` is always `42`.

---

## Try it Yourself

**Scenario:** Verify polynomial hashing determinism, compression bounds, and integer hash behavior.

```python
def polynomial_hash(s: str, m: int = 1007) -> int:
    h = 0
    for ch in s:
        h = (h * 31 + ord(ch)) % m
    return h

# 1. Determinism: identical strings must yield identical hashes
assert polynomial_hash("data") == polynomial_hash("data")

# 2. Bounded compression: hash must fall strictly within [0, m - 1]
m = 1007
for word in ["apple", "banana", "cat", "car"]:
    slot = polynomial_hash(word, m)
    assert 0 <= slot < m

# 3. Integer hash behavior in Python
assert hash(42) == 42
assert hash(0) == 0

print("Hash function tests passed successfully!")
```
```text
Hash function tests passed successfully!
```

---

## Common Mistakes

- **Using Mutable Objects as Keys:** Using a list as a dictionary key raises `TypeError: unhashable type: 'list'`. Use a `tuple` instead.
- **Assuming Prime Sizing is Universal:** While the textbook division method recommends prime sizes, real-world implementations (including Python `dict`) use power-of-two capacities with bit masking and multi-step mixing for speed.
- **Expecting String Hashes to Persist Across Sessions:** Python randomizes string hash seeds per process execution. Never persist Python's `hash()` output to an external database or file; use standard hash algorithms like SHA-256 for persistent serialization.

---

## Key Takeaway

**Direct Access Tables** provide $O(1)$ lookups but are impractical for large or non-integer key spaces. **Hash Functions** solve this by transforming arbitrary keys into compact array indices using a two-stage process: hash code generation and compression. For a hash table to function correctly, keys must be **immutable** so that their computed hash value never changes while stored.

---

## References

- [Python Documentation: hash() built-in](https://docs.python.org/3/library/functions.html#hash)
- [GeeksforGeeks: Hash Functions and their characteristics](https://www.geeksforgeeks.org/hash-functions-and-list-types-of-hash-functions/)
