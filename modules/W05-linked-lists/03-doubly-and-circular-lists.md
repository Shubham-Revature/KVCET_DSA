# Doubly and Circular Linked Lists

---

## Learning Objectives

By the end of this topic, you will be able to:

- Construct a **`DoublyNode`** class featuring both `next` and `prev` pointers.
- Implement bidirectional insertion (`insert_at_head`, `insert_at_tail`) and deletion in a **Doubly Linked List**.
- Explain the memory trade-offs of storing two pointers per node versus the algorithmic flexibility of two-way traversal.
- Define the structural invariant of a **Circular Linked List** where the tail node references the head node.
- Implement safe traversal algorithms for circular linked lists that terminate cleanly when the head is reached without causing infinite loops.

---

## Overview

The Singly Linked List is lightweight and memory-efficient, but it is strictly a one-way street. If you traverse past a node, you cannot step backward; you must start all over from the Head.

To support bidirectional navigation (like browser back/forward buttons or media players) and to simplify arbitrary node deletions, computer scientists created the **Doubly Linked List**. Additionally, for systems requiring continuous round-robin scheduling, the **Circular Linked List** connects the tail directly back to the head.

In this lesson, we implement the pointer mechanics for doubly linked insertions and deletions, and write robust traversal loops for circular chains.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Doubly Linked List (DLL)** | A linked list where every node maintains both a `next` pointer (forward) and a `prev` pointer (backward). |
| **Circular Linked List** | A linked list variant where the last node points back to the first node, forming a closed ring. |
| **`prev` Pointer** | The reference pointing to the immediate predecessor node in a Doubly Linked List. |
| **Bidirectional Traversal** | The ability to traverse a data structure either forwards or backwards from any arbitrary node. |
| **Ring Traversal** | Looping through a circular list by recording the starting head node and halting when `current is head`. |

---

## 1. The Doubly Linked List Architecture

In a **Doubly Linked List**, each node contains two pointers:

```text
         None <── [prev | Val: 10 | next] <───► [prev | Val: 20 | next] ──► None
```

```python
class DoublyNode:
    def __init__(self, val=0, next=None, prev=None):
        self.val = val
        self.next = next    # Pointer forward
        self.prev = prev    # Pointer backward
```

### The DLL Class with Insertion and Deletion
Managing two pointers per node requires updating both forward and backward arrows during operations:

```python
class DoublyLinkedList:
    def __init__(self):
        self.head = None

    def insert_at_head(self, val):
        """Inserts a new node at the front in O(1) time."""
        new_node = DoublyNode(val, next=self.head)
        if self.head is not None:
            self.head.prev = new_node
        self.head = new_node

    def insert_at_tail(self, val):
        """Inserts a new node at the end in O(N) time (O(1) if tail pointer maintained)."""
        new_node = DoublyNode(val)
        if self.head is None:
            self.head = new_node
            return
            
        current = self.head
        while current.next is not None:
            current = current.next
            
        current.next = new_node
        new_node.prev = current

    def delete_node(self, target_node):
        """
        Deletes a specific node in O(1) time given its reference,
        without needing to traverse from the head!
        """
        if target_node is None or self.head is None:
            return

        # Case 1: Target is the Head
        if target_node is self.head:
            self.head = target_node.next
            if self.head is not None:
                self.head.prev = None
            return

        # Case 2: Target is in middle or at tail
        if target_node.prev is not None:
            target_node.prev.next = target_node.next
        if target_node.next is not None:
            target_node.next.prev = target_node.prev

    def to_list_forward(self) -> list:
        result = []
        current = self.head
        while current is not None:
            result.append(current.val)
            current = current.next
        return result

    def to_list_backward(self) -> list:
        if self.head is None:
            return []
        # Walk to tail
        current = self.head
        while current.next is not None:
            current = current.next
        # Walk backward
        result = []
        while current is not None:
            result.append(current.val)
            current = current.prev
        return result
```

---

## 2. The Circular Linked List

In a **Circular Linked List**, the tail does not point to `None`. Instead, its `next` pointer points back to the `head`:

```text
┌────────────────────────────────────────────────────────┐
▼                                                        │
[ Head: 1 ] ──► [ Node: 2 ] ──► [ Node: 3 ] ──► [ Tail: 4 ]
```

### Traversing a Circular List
If you write `while current is not None:`, the loop will run forever because `None` is never encountered.
To traverse safely, record the starting `head` reference and terminate when `current.next is head`:

```python
class CircularNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def traverse_circular(head: CircularNode) -> list:
    """Traverses a circular linked list exactly once and returns values."""
    if head is None:
        return []
        
    result = []
    current = head
    
    while True:
        result.append(current.val)
        current = current.next
        # Terminate when we loop back to the start
        if current is head:
            break
            
    return result
```

*Real-World Use Cases:* Operating system CPU round-robin scheduling, multi-player turn-based board games (Monopoly, Uno), and audio playlist repeat modes.

---

## Try it Yourself

**Scenario:** Build a 3-element Doubly Linked List, verify bidirectional traversal, delete the middle node, and test with `assert`.

```python
dll = DoublyLinkedList()

# Insert items: [10, 20, 30]
dll.insert_at_tail(10)
dll.insert_at_tail(20)
dll.insert_at_tail(30)

assert dll.to_list_forward() == [10, 20, 30]
assert dll.to_list_backward() == [30, 20, 10]

# Delete middle node (20)
target = dll.head.next  # Pointer to Node(20)
dll.delete_node(target)

assert dll.to_list_forward() == [10, 30]
assert dll.to_list_backward() == [30, 10]

# Delete head node (10)
dll.delete_node(dll.head)
assert dll.to_list_forward() == [30]

print("Doubly Linked List operations verified successfully!")
```

Now create a circular 3-node list and traverse it:
```python
# Construct circular list: 1 -> 2 -> 3 -> 1
c1 = CircularNode(1)
c2 = CircularNode(2)
c3 = CircularNode(3)
c1.next = c2
c2.next = c3
c3.next = c1  # Loops back to c1

assert traverse_circular(c1) == [1, 2, 3]
assert traverse_circular(None) == []
print("Circular traversal verified successfully!")
```
```text
Doubly Linked List operations verified successfully!
Circular traversal verified successfully!
```

---

## Common Mistakes

- **Updating Only Forward Pointers in DLL:** When inserting a node into a Doubly Linked List, updating `next` while forgetting `prev` breaks backward traversal. Always ensure both arrows are established for every node insertion or deletion.
- **Infinite Loops in Circular Lists:** If your traversal condition checks for `None` instead of `current is head`, the program hangs in an infinite loop.
- **Losing Head During DLL Head Deletion:** When deleting the head node in a DLL, you must set the new head's `prev` pointer to `None` (`self.head.prev = None`) to ensure it does not hold a stale reference.

---

## Key Takeaway

While Singly Linked Lists provide lightweight forward traversal, **Doubly Linked Lists** store both `next` and `prev` pointers to enable $O(1)$ arbitrary deletions and two-way navigation at the expense of extra memory overhead per node. **Circular Linked Lists** loop the tail pointer back to the head, creating an infinite ring suited for round-robin scheduling, traversed safely by halting when the current pointer circles back to the recorded head.

---

## References

- [GeeksforGeeks: Doubly Linked List Tutorial](https://www.geeksforgeeks.org/doubly-linked-list/)
- [GeeksforGeeks: Circular Linked List Traversal](https://www.geeksforgeeks.org/circular-linked-list/)
