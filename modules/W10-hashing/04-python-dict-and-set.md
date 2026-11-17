# Python Dict and Set: Practical Usage and Internals

---

## Learning Objectives

By the end of this topic, you will be able to:

- Contrast the operational characteristics of Python's built-in `dict` and `set`.
- Explain why Python dictionaries guarantee **insertion order** (since Python 3.7) while sets do not.
- Implement **frequency counting** using plain dictionaries with `in` checks and the `.get(key, default)` idiom.
- Apply specialized container tools from `collections` (`defaultdict` and `Counter`) to streamline counting and grouping.
- Evaluate the computational complexity of common set operations (union, intersection, difference) and apply sets for fast membership filtering.

---

## Overview

In Python, the dictionary (`dict`) and set (`set`) are fundamental, highly optimized built-in data structures. 

Under the hood, both structures are powered by hash tables, providing expected **$O(1)$ Constant Time** insertions, lookups, and deletions. However, their ordering semantics and API capabilities differ in important ways:
- **`dict`:** Maps unique keys to values and **guarantees insertion order**.
- **`set`:** Stores unique keys only and **does not guarantee order**.

In this topic, we master practical dictionary patterns—particularly manual **frequency counting**—and explore set operations for deduplication and filtering.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **`dict`** | A hash-table-backed key-value mapping that preserves insertion order. |
| **`set`** | An unordered collection of unique, hashable elements. |
| **`.get(key, default)`** | A dictionary method that retrieves the value for `key`, or returns `default` if the key is absent. |
| **`defaultdict`** | A dictionary subclass from `collections` that automatically supplies a default value for missing keys. |
| **`Counter`** | A dictionary subclass from `collections` designed specifically for counting hashable objects. |
| **Set Intersection (`&`)** | Finding elements present in both sets, running in $O(\min(\text{len}(s_1), \text{len}(s_2)))$ average time. |

---

## 1. Dictionaries and Sets in Modern Python

Python's `dict` and `set` are both hash tables, but they serve distinct roles:

- **`dict` (Key-Value Mapping):** Used when each piece of data is identified by a unique key. Since Python 3.7, dictionaries are officially guaranteed to maintain elements in the exact order they were inserted.
- **`set` (Unique Elements Only):** Used for instant $O(1)$ membership testing (`x in my_set`) and mathematical set operations (unions, intersections, differences). 

> **Important Ordering Note:** While dictionaries preserve insertion order, **sets do not guarantee insertion order**. Iteration order over a `set` is arbitrary and can vary between Python executions. Never rely on the ordering of elements in a set.

---

## 2. Frequency Counting: From Plain Dicts to `Counter`

Frequency counting (tallying occurrences of characters, words, or numbers) is the foundational pattern tested in lab assessments and interview questions.

### Method 1: The Plain `in` Check
The most fundamental approach checks if the key exists before updating:

```python
text = "banana"
counts = {}

for char in text:
    if char in counts:
        counts[char] += 1
    else:
        counts[char] = 1

# Result: {'b': 1, 'a': 3, 'n': 2}
```

### Method 2: The `.get(key, 0)` Idiom (Standard Interview Pattern)
Instead of an `if-else` block, Python's `.get()` method returns a default value (`0`) when the key is not yet present. This condenses the tally to a single line:

```python
counts = {}
for char in text:
    counts[char] = counts.get(char, 0) + 1
```

### Method 3: `collections.defaultdict`
A `defaultdict` automatically invokes a factory function (such as `int`, which returns `0`) when an unassigned key is accessed:

```python
from collections import defaultdict

counts = defaultdict(int)
for char in text:
    counts[char] += 1
```

### Method 4: `collections.Counter`
For quick scripts, `Counter` tallies elements in a single pass:

```python
from collections import Counter

counts = Counter(text)
print(counts.most_common(1))  # [('a', 3)]
```

> **Curriculum Recommendation:** In coding assessments, you will often be expected to implement frequency counting using **Method 1 (`in` check) or Method 2 (`.get()`)** before reaching for convenience tools like `Counter`. Always know how to build tallies manually with a plain dictionary.

---

## 3. High-Performance Set Operations

Sets excel at filtering duplicates and performing mathematical comparisons:

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

# Union: Elements in either set
union_set = a | b              # {1, 2, 3, 4, 5, 6}

# Intersection: Elements in both sets
intersect_set = a & b          # {3, 4}

# Difference: Elements in a but not in b
diff_set = a - b               # {1, 2}

# Symmetric Difference: Elements in exactly one set
sym_diff = a ^ b               # {1, 2, 5, 6}
```

### Complexity of Set Operations
- **`x in my_set`:** Expected **$O(1)$ Constant Time**.
- **`a & b` (Intersection):** Runs in **$O(\min(|a|, |b|))$** average time by iterating over the smaller set and checking membership in the larger set.
- **`a | b` (Union):** Runs in **$O(|a| + |b|)$** time.

### Deduplicating While Preserving Order
Converting a list to a set (`set(my_list)`) removes duplicates in $O(N)$ time, but scrambles the original sequence order. To remove duplicates while preserving order:

```python
data = [3, 1, 4, 1, 5, 9, 2, 6, 5]
unique_ordered = list(dict.fromkeys(data))
assert unique_ordered == [3, 1, 4, 5, 9, 2, 6]
```

---

## Try it Yourself

**Scenario:** Implement and verify frequency counting using both manual `.get()` and plain `dict`, then calculate common elements across two lists using sets.

```python
def count_frequencies_manual(items: list) -> dict:
    """Frequency count using the .get() idiom."""
    tally = {}
    for item in items:
        tally[item] = tally.get(item, 0) + 1
    return tally

# 1. Frequency counting verification
words = ["apple", "banana", "apple", "cherry", "banana", "apple"]
counts = count_frequencies_manual(words)
assert counts["apple"] == 3
assert counts["banana"] == 2
assert counts["cherry"] == 1

# 2. Set intersection for common items
list_x = [1, 2, 2, 3, 4]
list_y = [2, 4, 6]
common = set(list_x) & set(list_y)
assert common == {2, 4}

# 3. Order preservation in dict keys
d = {}
d["z"] = 1
d["a"] = 2
d["m"] = 3
assert list(d.keys()) == ["z", "a", "m"]  # Insertion order strictly preserved

print("All dict and set tests passed successfully!")
```
```text
All dict and set tests passed successfully!
```

---

## Common Mistakes

- **Relying on Set Ordering:** Assuming elements in a `set` will appear in sorted order or insertion order leads to subtle bugs. Sets are unordered.
- **Accessing Missing Keys with `my_dict[key]`:** If `key` is absent, bracket access raises an immediate `KeyError`. Use `my_dict.get(key, default)` or `if key in my_dict:` to access keys defensively.
- **Modifying a Dictionary While Iterating:** Mutating a dictionary's keys during iteration raises `RuntimeError: dictionary changed size during iteration`. Iterate over a copy of the keys (`for k in list(d.keys()):`) instead.

---

## Key Takeaway

Python's **`dict`** provides $O(1)$ key-value lookups with **guaranteed insertion order**, making it the primary tool for frequency counting and grouping via `.get(key, 0)`. Python's **`set`** provides $O(1)$ membership checks and efficient collection comparisons, but **does not guarantee order**.

---

## References

- [Python Documentation: Mapping Types — dict](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict)
- [Python Documentation: Set Types — set, frozenset](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset)
- [Python Documentation: collections.Counter](https://docs.python.org/3/library/collections.html#collections.Counter)
