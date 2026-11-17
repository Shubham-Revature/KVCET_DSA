# Building a Hash Table from Scratch

---

## Learning Objectives

By the end of this topic, you will be able to:

- Construct a fully functioning, object-oriented **Hash Table from scratch in Python** using Separate Chaining.
- Implement Python Data Model magic methods (`__setitem__`, `__getitem__`, `__delitem__`, `__contains__`, `__len__`).
- Calculate the **Load Factor** dynamically and trigger automatic table resizing.
- Explain why simple array copying fails during resizing and why every element must undergo **Rehashing**.
- Prove that dynamic resizing achieves **Amortized $O(1)$** insertion time.

---

## Overview

In the previous lessons, we examined the theory behind hash functions and collision resolution strategies.

Now, we bridge theory and implementation by constructing a complete, dictionary-like **Hash Table from scratch in Python**. We implement the core data operations (insert, search, delete) using Separate Chaining, equip the class with Python's bracket indexing syntax (`table[key] = value`), and implement dynamic resizing with rehashing to guarantee average-case $O(1)$ performance.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Buckets Array** | The primary internal list containing chains of key-value pairs. |
| **Magic (Dunder) Methods** | Special Python methods with double underscores (e.g. `__setitem__`) that enable native operator syntax. |
| **Rehashing** | Recalculating slot positions for all existing keys after the table capacity changes. |
| **Amortized Analysis** | Spreading the occasional $O(N)$ resizing cost across $N$ prior $O(1)$ insertions to yield an $O(1)$ average cost. |
| **Load Factor Threshold** | The critical capacity ratio (commonly $0.75$) that triggers automatic table doubling. |

---

## 1. Internal Architecture

Our custom `HashTable` class maintains four internal attributes:

```text
               HashTable (Separate Chaining Model)
┌──────────────────────────────────────────────────────────┐
│ capacity = 4                                            │
│ size = 2                                                │
│ load_factor = 2 / 4 = 0.50                              │
│                                                          │
│ buckets:                                                 │
│ [ 0 ] ──► [ ["key1", val1] ] ──► None                    │
│ [ 1 ] ──► None                                           │
│ [ 2 ] ──► [ ["key2", val2] ] ──► None                    │
│ [ 3 ] ──► None                                           │
└──────────────────────────────────────────────────────────┘
```

1. **`self.capacity`:** The number of available bucket slots (starts small, e.g. 4, to observe resizing).
2. **`self.size`:** The count of unique key-value pairs stored.
3. **`self.buckets`:** A list of size `capacity`, where each bucket is a list of `[key, value]` pairs.
4. **`LOAD_FACTOR_THRESHOLD = 0.75`:** The trigger ratio. When $\alpha = \text{size} / \text{capacity} > 0.75$, the table doubles capacity.

---

## 2. Python Magic Methods for Clean Syntax

To give our class the familiar syntax of Python dictionaries, we implement standard dunder methods:

| Operator Syntax | Magic Method | Responsibility |
|---|---|---|
| `ht[key] = value` | `__setitem__(self, key, value)` | Inserts a new key-value pair or updates an existing key. |
| `val = ht[key]` | `__getitem__(self, key)` | Retrieves the value for `key`, or raises `KeyError`. |
| `del ht[key]` | `__delitem__(self, key)` | Removes the pair, or raises `KeyError`. |
| `key in ht` | `__contains__(self, key)` | Returns `True` if `key` exists, `False` otherwise. |
| `len(ht)` | `__len__(self)` | Returns `self.size`. |

---

## 3. Dynamic Resizing and Rehashing

If elements are added indefinitely to a table of fixed capacity, the chains grow long, causing search performance to degrade from $O(1)$ to $O(N)$ linear time.

To maintain $O(1)$ performance, the table must **dynamically double its capacity** when $\alpha > 0.75$.

### Why Rehashing is Mandatory
You cannot simply copy old bucket lists into the new doubled array. Because slot positions depend on capacity (`hash(key) % capacity`), changing the capacity changes the destination index:
- In a table of size 4: `hash(key) % 4` might equal `0`.
- In a table of size 8: `hash(key) % 8` might equal `4`.

Every key must be extracted and **rehashed** into its correct slot in the expanded array.

---

## 4. Complete Implementation

```python
class HashTable:
    INITIAL_CAPACITY = 4
    LOAD_FACTOR_THRESHOLD = 0.75

    def __init__(self, capacity: int = INITIAL_CAPACITY):
        self.capacity = capacity
        self.size = 0
        self.buckets = [[] for _ in range(self.capacity)]

    def _hash(self, key) -> int:
        """Compresses key's hash code into [0, capacity - 1]."""
        return hash(key) % self.capacity

    @property
    def load_factor(self) -> float:
        return self.size / self.capacity

    def __setitem__(self, key, value) -> None:
        idx = self._hash(key)
        bucket = self.buckets[idx]

        # 1. Update existing key
        for pair in bucket:
            if pair[0] == key:
                pair[1] = value
                return

        # 2. Insert new pair
        bucket.append([key, value])
        self.size += 1

        # 3. Check for resizing
        if self.load_factor > self.LOAD_FACTOR_THRESHOLD:
            self._resize()

    def __getitem__(self, key):
        idx = self._hash(key)
        for k, v in self.buckets[idx]:
            if k == key:
                return v
        raise KeyError(f"Key '{key}' not found.")

    def __delitem__(self, key) -> None:
        idx = self._hash(key)
        bucket = self.buckets[idx]

        for i, (k, v) in enumerate(bucket):
            if k == key:
                del bucket[i]
                self.size -= 1
                return

        raise KeyError(f"Key '{key}' not found.")

    def __contains__(self, key) -> bool:
        idx = self._hash(key)
        for k, v in self.buckets[idx]:
            if k == key:
                return True
        return False

    def __len__(self) -> int:
        return self.size

    def _resize(self) -> None:
        """Doubles capacity and rehashes all existing entries."""
        old_buckets = self.buckets
        self.capacity *= 2
        self.size = 0
        self.buckets = [[] for _ in range(self.capacity)]

        for bucket in old_buckets:
            for k, v in bucket:
                self[k] = v  # Re-insert into expanded table
```

---

## Try it Yourself

**Scenario:** Verify insertion, update, retrieval, deletion, and automatic resizing.

```python
ht = HashTable(capacity=4)

# 1. Insert elements
ht["apple"] = 10
ht["banana"] = 20
ht["cherry"] = 30
assert len(ht) == 3
assert ht.capacity == 4

# 2. Trigger resizing (4th element pushes load factor to 4/4 = 1.0 > 0.75)
ht["date"] = 40
assert ht.capacity == 8  # Capacity doubled!
assert len(ht) == 4

# 3. Retrieval and updates
assert ht["banana"] == 20
ht["banana"] = 25  # Update existing key
assert ht["banana"] == 25
assert len(ht) == 4  # Size unchanged on update

# 4. Membership and deletion
assert "cherry" in ht
del ht["cherry"]
assert "cherry" not in ht
assert len(ht) == 3

# 5. Missing key raises KeyError
try:
    _ = ht["missing"]
    assert False, "Should have raised KeyError"
except KeyError:
    pass

print("Custom HashTable passed all unit tests!")
```
```text
Custom HashTable passed all unit tests!
```

---

## Common Mistakes

- **Incrementing `size` on Updates:** When updating an existing key (`table["a"] = 2` followed by `table["a"] = 3`), do not increment `self.size`. Size must only track unique keys.
- **Copying Buckets Without Rehashing:** Copying old buckets directly into the new table leaves keys in invalid slots because index calculations depend on capacity.
- **Forgetting Amortized Cost Analysis:** While a single resize operation takes $O(N)$ time, it happens infrequently enough that the average cost per insertion remains $O(1)$ amortized.

---

## Key Takeaway

A custom **Hash Table** pairs array indexing with dynamic collision resolution. By implementing Python dunder methods (`__getitem__`, `__setitem__`), we enable natural dictionary syntax. Monitoring the **Load Factor** and doubling capacity with **Rehashing** prevents bucket chains from growing, guaranteeing **$O(1)$ Amortized Time** across operations.

---

## References

- [Python Documentation: Emulating container types](https://docs.python.org/3/reference/datamodel.html#emulating-container-types)
- [GeeksforGeeks: Implementation of Hash Table in Python](https://www.geeksforgeeks.org/hash-map-in-python/)
