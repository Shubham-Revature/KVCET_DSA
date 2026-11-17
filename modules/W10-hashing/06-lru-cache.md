# The LRU Cache (Optional Advanced Topic)

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain the **Least Recently Used (LRU)** eviction policy in memory-constrained caching systems.
- Explain why neither a Hash Map nor a Linked List alone can satisfy the $O(1)$ time requirement for both `get` and `put`.
- Construct an LRU Cache by combining a **Hash Map** ($O(1)$ lookup) and a **Doubly Linked List** ($O(1)$ node removal and insertion).
- Use sentinel dummy head and tail nodes to simplify pointer re-linking without null-pointer edge cases.
- Analyze the $O(1)$ time complexity and $O(\text{Capacity})$ auxiliary space of the combined data structure.

---

## Overview

> **Curriculum Note:** This lesson is an **optional advanced stretch topic**. While building an LRU cache from scratch is a classic systems design question, it is not tested in the core Week 10 assessment. It is included here to demonstrate how multiple fundamental data structures can be synthesized to solve challenging operational constraints.

In caching architectures (operating systems, web browsers, CDNs, and databases), high-speed RAM is strictly finite. When a cache reaches its maximum capacity and a new item must be stored, the system must decide which existing item to discard.

The most widely adopted eviction policy is **LRU: Least Recently Used**. It states:
> *When capacity is exceeded, evict the element that has not been accessed for the longest duration.*

In this topic, we implement an LRU Cache that achieves guaranteed **$O(1)$ Constant Time** for both reads (`get`) and writes (`put`).

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Cache** | A high-speed temporary storage layer holding frequently requested data in memory. |
| **LRU (Least Recently Used)** | An eviction policy that discards the oldest unaccessed item when cache capacity is exceeded. |
| **MRU (Most Recently Used)** | The element that was most recently retrieved or inserted, placed at the front of the cache. |
| **Doubly Linked Node** | A node containing pointers to both its previous (`prev`) and next (`next`) neighbors, enabling $O(1)$ node extraction. |
| **Sentinel Nodes** | Dummy head and tail nodes that eliminate edge cases when inserting or deleting at boundaries. |

---

## 1. Operational Requirements

An LRU Cache with capacity $C$ must support two primary operations in strict **$O(1)$ time**:

1. **`get(key)`:** If `key` exists, return its value and move the node to the **Most Recently Used (MRU)** position. If absent, return `-1`.
2. **`put(key, value)`:** 
   - If `key` exists, update its value and move to MRU.
   - If `key` is new, insert it as MRU.
   - If adding the new key exceeds capacity $C$, **evict the Least Recently Used (LRU)** node before inserting.

---

## 2. Why Combine Hash Map and Doubly Linked List?

To achieve $O(1)$ for both operations, evaluate standard data structures:

| Data Structure | Key Lookup Speed | Node Removal & Reordering Speed |
|---|---|---|
| **Python List / Array** | $O(N)$ lookup by key | $O(N)$ (element shifting) |
| **Singly Linked List** | $O(N)$ traversal | $O(N)$ (cannot unlink node in $O(1)$ without `prev`) |
| **Hash Map Alone** | **$O(1)$ lookup** | $O(N)$ (no chronological recency order) |
| **Doubly Linked List Alone** | $O(N)$ traversal | **$O(1)$ unlinking and reordering** |

### The Combined Hybrid
By pairing a **Hash Map** with a **Doubly Linked List**:
1. The **Hash Map** stores `{key: Node_reference}` for instant **$O(1)$ key lookups**.
2. The **Doubly Linked List** stores the nodes in chronological order, allowing **$O(1)$ node extractions and insertions**:
   - The node directly after `head` is always the **Most Recently Used (MRU)**.
   - The node directly before `tail` is always the **Least Recently Used (LRU)**.

```text
               HashMap: { "A": NodeA, "B": NodeB, "C": NodeC }
                                │
                                ▼
[Head Sentinel] <---> [NodeC (MRU)] <---> [NodeB] <---> [NodeA (LRU)] <---> [Tail Sentinel]
```

---

## 3. Implementation with Sentinel Nodes

Using dummy `head` and `tail` sentinels avoids special-case code for empty lists or single-element lists:

```python
class Node:
    def __init__(self, key: int = 0, val: int = 0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None


class LRUCache:
    """
    Least Recently Used Cache operating in O(1) time for get and put.
    """
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> Node

        # Initialize dummy sentinel boundaries
        self.head = Node()
        self.tail = Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: Node) -> None:
        """Unlinks a node from the doubly linked list in O(1) time."""
        prev_node = node.prev
        next_node = node.next
        prev_node.next = next_node
        next_node.prev = prev_node

    def _add_to_front(self, node: Node) -> None:
        """Inserts a node directly after head sentinel (MRU position) in O(1) time."""
        node.prev = self.head
        node.next = self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1

        node = self.cache[key]
        # Move accessed node to front (MRU)
        self._remove(node)
        self._add_to_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            # Update existing node and move to front
            node = self.cache[key]
            node.val = value
            self._remove(node)
            self._add_to_front(node)
        else:
            # Check capacity; evict LRU if full
            if len(self.cache) >= self.capacity:
                lru_node = self.tail.prev
                self._remove(lru_node)
                del self.cache[lru_node.key]

            # Insert new node at front
            new_node = Node(key, value)
            self.cache[key] = new_node
            self._add_to_front(new_node)
```

---

## Try it Yourself

**Scenario:** Step through cache insertions, updates, and capacity evictions.

```python
lru = LRUCache(2)

lru.put(1, 1)  # cache is {1: 1}
lru.put(2, 2)  # cache is {1: 1, 2: 2}

assert lru.get(1) == 1  # returns 1, marks key 1 as MRU; key 2 is now LRU

lru.put(3, 3)  # evicts key 2! cache is now {1: 1, 3: 3}
assert lru.get(2) == -1  # key 2 was evicted!

lru.put(4, 4)  # evicts key 1! cache is now {3: 3, 4: 4}
assert lru.get(1) == -1  # key 1 was evicted!
assert lru.get(3) == 3   # key 3 is present
assert lru.get(4) == 4   # key 4 is present

print("LRU Cache operations executed successfully in O(1) time!")
```
```text
LRU Cache operations executed successfully in O(1) time!
```

---

## Common Mistakes

- **Forgetting to Store `key` in the Node:** When evicting from the tail of the linked list (`lru_node = self.tail.prev`), you must delete that entry from the dictionary (`del self.cache[lru_node.key]`). If the node only holds `value`, you cannot determine which dictionary key to delete in $O(1)$!
- **Not Updating Recency on `get`:** Calling `get(key)` is an access event. Failing to move the accessed node to the MRU position causes active items to be mistakenly evicted.

---

## Key Takeaway

An **LRU Cache** combines the $O(1)$ lookup capability of a **Hash Map** with the $O(1)$ dynamic reordering of a **Doubly Linked List**. Storing `{key: Node}` references allows instant retrieval while sentinel-bounded pointer manipulation guarantees constant-time recency tracking and eviction.

---

## References

- [LeetCode 146: LRU Cache](https://leetcode.com/problems/lru-cache/)
- [Python collections.OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict)
