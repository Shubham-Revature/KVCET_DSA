# Hash Collisions and Resolution Strategies

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain why collisions are mathematically guaranteed in hash tables via the **Pigeonhole Principle** and the **Birthday Paradox**.
- Define the **Load Factor ($\alpha = N / m$)** and its relationship to collision frequency and search latency.
- Contrast the two primary collision resolution paradigms: **Separate Chaining** and **Open Addressing**.
- Trace insertion, search, and tombstone deletion under **Linear Probing**.
- Briefly distinguish Linear Probing from **Quadratic Probing** and **Double Hashing**.
- Evaluate the practical engineering trade-offs between chaining (pointer overhead) and open addressing (cache-friendly contiguous memory).

---

## Overview

In the previous lesson, we saw how a hash function maps keys into array slots $[0, m - 1]$. 

However, because the universe of possible keys is vast while table capacity $m$ is finite, **collisions are mathematically inevitable**. A collision occurs when two distinct keys yield the identical index:

$$h(k_1) = h(k_2)$$

A hash table must implement a deterministic strategy to store and retrieve multiple items that map to the same slot. In this lesson, we study the two primary collision resolution paradigms: **Separate Chaining** and **Open Addressing**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Collision** | An event where two distinct keys produce the same array index: $h(k_1) = h(k_2)$. |
| **Load Factor ($\alpha$)** | The ratio of stored elements to total array slots: $\alpha = N / m$. |
| **Separate Chaining** | A collision resolution strategy where each array slot references an independent list of key-value pairs. |
| **Open Addressing** | A strategy where all key-value pairs reside directly in the table array; collisions probe alternative empty slots. |
| **Linear Probing** | An open addressing technique that checks sequential slots (`(h(k) + i) % m`) to resolve collisions. |
| **Tombstone** | A sentinel marker used in open addressing deletions to ensure search chains remain intact. |
| **Primary Clustering** | The tendency of occupied slots in linear probing to form contiguous clusters, increasing probe lengths. |

---

## 1. Why Collisions Are Guaranteed

Beginners often ask whether a hash function can be engineered to prevent collisions entirely. In general computing, collisions are unavoidable for two mathematical reasons:

1. **The Pigeonhole Principle:** If you have 10 items to place into 9 slots, at least one slot must hold 2 or more items. Because possible keys (e.g. all 10-character usernames) vastly outnumber array slots $m$, collisions must occur.
2. **The Birthday Paradox:** Collisions happen far sooner than intuition suggests. In a room of just 23 people, the probability that two people share the same birthday (out of 365 days) exceeds 50%. In a hash table, when the number of items reaches roughly $\sqrt{m}$, collisions become highly probable.

---

## 2. The Load Factor ($\alpha$)

The primary health indicator of a hash table is its **Load Factor ($\alpha$)**:

$$\alpha = \frac{N}{m} = \frac{\text{Number of elements stored}}{\text{Total number of array slots}}$$

- **Low Load Factor ($\alpha \approx 0.1$ to $0.3$):** Table is mostly empty; collisions are rare, but memory is underutilized.
- **High Load Factor ($\alpha > 0.7$ to $0.8$):** Table is crowded; collisions multiply, increasing search times.
- When $\alpha$ exceeds a threshold (typically $0.66$ to $0.75$), hash tables automatically resize (rehash) to restore $O(1)$ performance.

---

## 3. Strategy 1: Separate Chaining

In **Separate Chaining**, array slots do not hold values directly. Instead, each slot contains a pointer to a **Linked List** (or bucket):

```text
Array Slots               Buckets (Chains)
[ 0 ] ─────────────► None
[ 1 ] ─────────────► [ ("charlie", 40) ] ──► None
[ 2 ] ─────────────► [ ("alice", 25) ] ───► [ ("eve", 90) ] ──► None  (Collision!)
[ 3 ] ─────────────► [ ("bob", 30) ] ─────► None
```

### Operations
- **Insert:** Hash key to slot `i = h(k) % m`. Traverse list at `buckets[i]`. If key exists, update value; otherwise, append new node.
- **Search:** Hash key to slot `i`. Walk the linked list comparing keys with `==`.
- **Delete:** Hash key to slot `i`, locate node, and unlink it.

### Characteristics
- The load factor $\alpha$ can exceed $1.0$ (chains simply grow longer).
- Average lookup time is $\Theta(1 + \alpha)$. With $\alpha \le 1.0$, operations run in average **$O(1)$ time**.
- **Drawback:** Linked list nodes require pointer overhead and can cause cache misses due to scattered memory allocations.

---

## 4. Strategy 2: Open Addressing

In **Open Addressing**, all key-value pairs reside directly in the table array itself—no secondary linked lists are created:

```text
Table Array of size m = 5:
[ None,  ("alice", 10),  ("bob", 20),  None,  ("carol", 30) ]
```

When inserting key $k$, if the initial slot $h(k) % m$ is already occupied, the algorithm **probes** through a deterministic sequence of alternative slots until it finds an empty slot.

### A. Linear Probing
The simplest probing method checks sequential neighboring slots:

$$\text{slot}_i = (h(k) + i) \bmod m \quad \text{for } i = 0, 1, 2, \dots$$

```text
Insert "david" where h("david") % 5 = 1 (Occupied by "alice"):
- Check slot 1: Occupied ("alice")
- Check slot 2: Occupied ("bob")
- Check slot 3: Empty! Place ("david", 40) in slot 3.
```

- **Advantage:** Highly **cache-friendly** because probing scans contiguous memory sequentially.
- **Disadvantage (Primary Clustering):** Occupied slots tend to clump together into long contiguous runs, causing future insertions to probe through ever-longer clusters.

### B. Quadratic Probing & Double Hashing (Brief Overview)
To mitigate primary clustering:
- **Quadratic Probing:** Adds a quadratic offset: $(h(k) + c_1 i + c_2 i^2) \bmod m$.
- **Double Hashing:** Uses a second independent hash function to compute the step size: $(h_1(k) + i \cdot h_2(k)) \bmod m$.

---

## 5. Deletion in Open Addressing: The Tombstone Problem

In Open Addressing, simply setting a deleted slot to `None` breaks search chains:

```text
Slots: [ None, ("alice"), ("bob"), ("david") ]  (where "david" collided with "alice")
Delete "bob" by setting slot to None:
Slots: [ None, ("alice"),   None,  ("david") ]

Search for "david":
- Check slot 1: "alice" (no match, probe next)
- Check slot 2: None! Algorithm assumes "david" does not exist and stops prematurely!
```

### The Solution: Tombstones
Instead of writing `None`, mark the slot with a special sentinel marker: `TOMBSTONE` (or `DELETED`):
- **During Search:** Treat `TOMBSTONE` as an occupied slot; continue probing past it.
- **During Insert:** Treat `TOMBSTONE` as an empty slot; new keys may overwrite it.

---

## 6. Comparing Separate Chaining vs. Open Addressing

| Dimension | Separate Chaining | Open Addressing (Linear Probing) |
|---|---|---|
| **Storage Layout** | Array of linked lists (pointers) | Flat array of direct slots |
| **Max Load Factor** | Can exceed $\alpha > 1.0$ | Strictly must stay $\alpha < 1.0$ (typically $\le 0.7$) |
| **Cache Behavior** | Moderate (scattered node allocations) | Excellent (contiguous memory scanning) |
| **Sensitivity to $\alpha$** | Degrades gracefully as $\alpha$ rises | Degrades steeply as $\alpha \to 1.0$ |
| **Real-World Uses** | **Redis**, Java `HashMap` | Python `dict` / `set` (open addressing variants) |

---

## Try it Yourself

**Scenario:** Trace linear probing insertion and search logic on a small table of capacity $m = 5$.

```python
def linear_probing_trace():
    m = 5
    table = [None] * m

    def insert(key, val):
        idx = hash(key) % m
        for step in range(m):
            probe_idx = (idx + step) % m
            if table[probe_idx] is None or table[probe_idx][0] == key:
                table[probe_idx] = (key, val)
                return probe_idx
        raise OverflowError("Table is full")

    def search(key):
        idx = hash(key) % m
        for step in range(m):
            probe_idx = (idx + step) % m
            if table[probe_idx] is None:
                return None  # Reached empty slot; key is absent
            if table[probe_idx][0] == key:
                return table[probe_idx][1]
        return None

    return insert, search, table

insert, search, table = linear_probing_trace()

# Insert elements
insert("key1", 100)
insert("key2", 200)

assert search("key1") == 100
assert search("key2") == 200
assert search("missing") is None
print("Linear probing trace passed successfully!")
```
```text
Linear probing trace passed successfully!
```

---

## Common Mistakes

- **Allowing Open Addressing Tables to Reach $\alpha \ge 1.0$:** Once a table has 0 empty slots, search for missing items enters an infinite loop. Open addressing must rehash before reaching capacity.
- **Deleting with `None` in Open Addressing:** Erasing a slot with `None` terminates search probes prematurely, hiding downstream collided elements. Always use tombstones.
- **Confusing Chaining and Open Addressing in Industry:** Note that **Redis** uses Separate Chaining for its hash tables, while Python's `dict` uses Open Addressing.

---

## Key Takeaway

Collisions are guaranteed by the **Pigeonhole Principle** and the **Birthday Paradox**. **Separate Chaining** stores collided items in linked lists, handling load factors $\alpha > 1.0$ with pointer overhead. **Open Addressing** stores all items in a single contiguous array using probing sequences (such as cache-friendly Linear Probing) and requires sentinel **tombstones** for safe deletions.

---

## References

- [GeeksforGeeks: Collision Resolution Techniques](https://www.geeksforgeeks.org/collision-resolution-techniques-in-hashing/)
- [OpenDSA: Hash Table Collision Resolution](https://opendsa-server.cs.vt.edu/)
