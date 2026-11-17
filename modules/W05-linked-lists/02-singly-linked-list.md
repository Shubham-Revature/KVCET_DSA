# The Singly Linked List

---

## Learning Objectives

By the end of this topic, you will be able to:

- Construct a foundational **`Node`** class in Python storing data and a `next` pointer.
- Implement a complete **`LinkedList`** class supporting `insert_at_head`, `insert_at_tail`, `insert_at_position`, `delete_by_value`, and `search`.
- Apply the **Dummy (Sentinel) Head trick** to eliminate edge-case branching when deleting or inserting at the head.
- Know exactly when to use **`while current is not None:`** (visiting all nodes) versus **`while current.next is not None:`** (stopping at the tail node).
- Avoid the critical bug of unintentionally mutating `self.head` during list traversal.
- Implement a **`to_list()`** helper method to write automated test assertions across empty, single-node, and multi-node test cases.

---

## Overview

In the previous lesson, we established the theory: a linked list is a sequence of scattered **Nodes** connected by **Pointers**.

Unlike arrays (built into Python as `list`), linked lists are not a native primitive type in Python. If you want a linked list, you build it yourself using Object-Oriented Programming (OOP).

In this lesson, we build a production-grade singly linked list from scratch, implement core operations (insertion, search, deletion), study the sentinel dummy node pattern, and explore how to safely test linked data structures.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Singly Linked List** | A unidirectional linked list where each node points only to the subsequent node. |
| **Node** | An object containing a data payload (`val`) and a reference to the next node (`next`). |
| **Sentinel (Dummy) Node** | An artificial temporary node prepended to the head (`dummy.next = head`) to simplify edge-case pointer mutations. |
| **Traversal Pointer** | A local variable (typically `current`) that advances through nodes without altering the permanent `self.head` pointer. |
| **Unlinking (Deletion)** | Removing a node by redirecting the previous node's `next` pointer to bypass it: `prev.next = prev.next.next`. |

---

## 1. The Building Block: The `Node` Class

Every linked list is built from individual `Node` instances:

```python
class Node:
    def __init__(self, val=0, next=None):
        self.val = val      # The data payload
        self.next = next    # Pointer to the next Node (defaults to None)
```

If we instantiate `node_a = Node("Alice")`, its `next` attribute is `None`, signifying that it is currently an isolated node.

---

## 2. Traversal Invariants: `current` vs. `current.next`

When writing loops to traverse a linked list, beginners often confuse two distinct loop conditions:

```text
Condition 1: while current is not None:
Visits: Node 0 ──► Node 1 ──► Node 2 ──► None (Loop stops AFTER visiting all nodes)
Use when: Reading values, searching, printing, converting to list, counting length.

Condition 2: while current.next is not None:
Visits: Node 0 ──► Node 1 ──► STOPS at Node 2 (Does NOT advance to None)
Use when: Appending to the tail, where you must stop AT the last node to attach new_node!
```

* **Use `while current is not None:`** when your goal is to inspect or process **every node** in the list.
* **Use `while current.next is not None:`** when your goal is to find the **tail node** so you can update its pointer: `current.next = new_node`.

---

## 3. The Full `LinkedList` Class Implementation

Here is a complete, self-contained `LinkedList` class implementing all required operations:

```python
class LinkedList:
    def __init__(self):
        self.head = None  # Initially empty

    def insert_at_head(self, val):
        """Inserts a new value at the very front in O(1) time."""
        new_node = Node(val, next=self.head)
        self.head = new_node

    def insert_at_tail(self, val):
        """Inserts a new value at the end of the list."""
        new_node = Node(val)
        if self.head is None:
            self.head = new_node
            return
            
        # Use while current.next is not None to stop AT the tail
        current = self.head
        while current.next is not None:
            current = current.next
        current.next = new_node

    def insert_at_position(self, index, val):
        """Inserts val at a specific 0-based index."""
        if index <= 0 or self.head is None:
            self.insert_at_head(val)
            return
            
        dummy = Node(0, next=self.head)
        current = dummy
        pos = 0
        
        while current.next is not None and pos < index:
            current = current.next
            pos += 1
            
        new_node = Node(val, next=current.next)
        current.next = new_node
        self.head = dummy.next

    def delete_by_value(self, val):
        """
        Deletes the first node containing val using the Dummy Node trick.
        Eliminates the special-case check for deleting the head!
        """
        dummy = Node(0, next=self.head)
        current = dummy
        
        while current.next is not None:
            if current.next.val == val:
                # Bypass and unlink the target node
                current.next = current.next.next
                break
            current = current.next
            
        self.head = dummy.next

    def search(self, val) -> bool:
        """Returns True if val exists in the list, False otherwise in O(N) time."""
        current = self.head
        while current is not None:
            if current.val == val:
                return True
            current = current.next
        return False

    def to_list(self) -> list:
        """Helper method converting linked nodes to a standard Python list for testing."""
        result = []
        current = self.head
        while current is not None:
            result.append(current.val)
            current = current.next
        return result
```

---

## 4. The Power of the Dummy (Sentinel) Node

Deleting a node requires pointing the *previous* node's `next` arrow past the deleted node:
$$\text{prev.next} = \text{prev.next.next}$$

What happens if the node to delete is the **Head**? The head has no previous node! Without a dummy node, you must write messy special-case logic:
```python
# Without a dummy node (messy):
if self.head and self.head.val == target:
    self.head = self.head.next
    return
```

By creating an artificial **Dummy Node** pointing to `self.head`:
```text
[ Dummy: 0 ] ──► [ Head: 10 ] ──► [ Node: 20 ] ──► None
     ▲                 ▲
  current         current.next
```
Even if the head is deleted, the dummy node acts as its previous node! We simply update `current.next = current.next.next`, and restore the real head with `self.head = dummy.next`. This eliminates 100% of head-deletion bugs.

---

## Try it Yourself

**Scenario:** Validate your `LinkedList` class against standard happy paths and tricky edge cases (empty list, single node, deleting the head).

```python
ll = LinkedList()

# 1. Edge Case: Verify operations on an empty list
assert ll.to_list() == []
assert ll.search(42) == False

# 2. Insertions: Head, Tail, and arbitrary index
ll.insert_at_head(20)          # [20]
ll.insert_at_head(10)          # [10, 20]
ll.insert_at_tail(40)          # [10, 20, 40]
ll.insert_at_position(2, 30)   # [10, 20, 30, 40]
assert ll.to_list() == [10, 20, 30, 40]

# 3. Search validation
assert ll.search(30) == True
assert ll.search(99) == False

# 4. Edge Case: Delete the Head node (10)
ll.delete_by_value(10)
assert ll.to_list() == [20, 30, 40]

# 5. Delete a middle node (30) and tail node (40)
ll.delete_by_value(30)
assert ll.to_list() == [20, 40]
ll.delete_by_value(40)
assert ll.to_list() == [20]

# 6. Edge Case: Delete the only remaining node (single node list)
ll.delete_by_value(20)
assert ll.to_list() == []

print("All LinkedList operations and edge cases passed successfully!")
```
```text
All LinkedList operations and edge cases passed successfully!
```

---

## Common Mistakes

- **Accidentally Mutating `self.head` During Traversal:** In helper functions, writing `current = head; current = current.next` only reassigns a local pointer variable. But inside a class method, writing `while self.head: self.head = self.head.next` permanently moves the list's actual head pointer, destroying all earlier nodes! Always assign a temporary pointer: `current = self.head`.
- **Using the Wrong Loop Termination Condition:** Writing `while current.next is not None:` when printing or converting to a list stops at the tail node, completely omitting the final item! Use `while current is not None:`.
- **Forgetting Sentinel Restoration:** When using a dummy node, failing to reassign `self.head = dummy.next` after pointer mutations will leave the list in an inconsistent state.

---

## Key Takeaway

A Singly Linked List is constructed using `Node` objects chained together via `next` pointers. Building a complete class involves managing insertions at the head ($O(1)$) and tail ($O(N)$ or $O(1)$ with tail pointer), sequential searches ($O(N)$), and deletions. Prepending a dummy sentinel node eliminates conditional branching when mutating the head, while implementing `to_list()` provides a clean mechanism for unit testing edge cases.

---

## References

- [LeetCode 707: Design Linked List](https://leetcode.com/problems/design-linked-list/)
- [GeeksforGeeks: Singly Linked List Implementation in Python](https://www.geeksforgeeks.org/python-linked-list/)
