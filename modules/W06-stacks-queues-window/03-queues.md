# Queues

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define the **FIFO (First-In, First-Out)** principle and explain why a Queue is an Abstract Data Type (ADT).
- Analyze the core Queue operations: **Enqueue**, **Dequeue**, **Front / Peek**, and **IsEmpty**, all requiring $O(1)$ constant time.
- Explain why standard Python lists are inefficient for queues due to $O(N)$ element shifting during `pop(0)`.
- Implement a high-performance Queue using Python's standard library `collections.deque`.
- Construct a dedicated object-oriented `Queue` class built on a singly linked list with `head` and `tail` pointers (for Assessment A2).

---

## Overview

If a Stack is a stack of plates at a buffet (LIFO), a **Queue** is a line of people waiting for a rollercoaster. 

Like the Stack, a Queue is an **Abstract Data Type (ADT)**. It does not dictate physical memory arrangement directly; rather, it enforces an operational contract: **FIFO (First-In, First-Out)**. While a Stack enforces recency, a Queue enforces *fairness*—elements are processed in the exact chronological order in which they arrived.

Queues are fundamental across systems engineering, driving network packet routing, CPU scheduling, asynchronous messaging buffers, and graph algorithms like Breadth-First Search (BFS).

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Queue** | An abstract data type (ADT) where elements are added at the rear and removed from the front. |
| **FIFO** | First-In, First-Out. The operational rule ensuring the oldest element in the collection is served first. |
| **Enqueue** | Adding an element to the rear (tail) of the Queue in $O(1)$ time. |
| **Dequeue** | Removing and returning the front (head) element of the Queue in $O(1)$ time. |
| **Front / Peek** | Inspecting the element at the front without removing it in $O(1)$ time. |
| **Queue Underflow** | The error condition that occurs when attempting to dequeue or peek from an empty queue. |

---

## 1. The FIFO Principle

The defining rule of a Queue is **FIFO: First-In, First-Out**. 

If you are the first customer to join a checkout counter, you are served first. New arrivals join the back of the line, and served customers exit from the front.

```text
                  Enqueue("D")                          Dequeue() -> returns "A"
                      │                                       ▲
                      ▼                                       │
                ┌───────────┬───────────┬───────────┬───────────┐
     Rear --->  │    "D"    │    "C"    │    "B"    │    "A"    │  ---> Front
                └───────────┴───────────┴───────────┴───────────┘
```

### Real-World Software Examples
- **Printer Spoolers:** When multiple users send documents to a networked printer, the print spooler executes print jobs in the exact order received.
- **Customer Support Ticketing:** Support systems enqueue incoming help requests so that older requests are answered before newer ones.
- **Breadth-First Search (BFS):** As we will explore in graph theory, BFS relies on a Queue to explore nodes layer by layer, guaranteeing the shortest path in unweighted graphs.
- **Web Server Request Buffers:** High-throughput servers buffer incoming HTTP requests in a queue when request bursts temporarily exceed CPU worker capacity.

---

## 2. Core Operations

A standard Queue interface provides four essential operations running in **$O(1)$ Constant Time**:

1. **`enqueue(item)`:** Add an item to the rear of the queue ($O(1)$).
2. **`dequeue()`:** Remove and return the item at the front of the queue. Raises an error if empty ($O(1)$).
3. **`peek()` / `front()`:** Inspect the item at the front without removing it ($O(1)$).
4. **`is_empty()`:** Check whether the queue contains zero elements ($O(1)$).

---

## 3. Why Python Lists Fall Short for Queues

When building a Stack, a standard Python `list` is ideal because `.append()` and `.pop()` operate at the right end in $O(1)$ amortized time.

However, using a standard Python list as a Queue creates severe performance bottlenecks:
- We can enqueue with `list.append(item)` in $O(1)$ time.
- But to dequeue from the front, we must call `list.pop(0)`.

As learned in Week 3, a Python list is stored in contiguous memory. Removing the element at index 0 requires Python to physically shift every remaining element one position to the left:

```text
Index:        0       1       2       3       4
Values:     [ 10  ,  20  ,  30  ,  40  ,  50  ]
              ▲
              │ pop(0) removes 10
              
Shift left:  [ 20  <-- 30  <-- 40  <-- 50 ]   --> Takes O(N) linear time!
```

If a queue holds $100,000$ items, every single `dequeue` forces $99,999$ memory shifts. Processing $N$ dequeues would degrade performance to slow **$O(N^2)$ quadratic time**.

---

## 4. Implementing Queues in Python

We have two primary ways to achieve true $O(1)$ queue operations:
1. **`collections.deque`** from Python's standard library.
2. **A Linked-List-based `Queue` class** with `head` and `tail` pointers (required for Assessment A2).

### Approach A: Using `collections.deque`
CPython's `deque` (Double-Ended Queue) is built from doubly linked blocks. It supports both `.append()` and `.popleft()` in guaranteed **$O(1)$ time** without element shifting:

```python
from collections import deque

queue = deque()

# Enqueue (Add to rear) - O(1)
queue.append("Alice")
queue.append("Bob")
queue.append("Charlie")

# Peek at front item - O(1)
print("Front of queue:", queue[0])  # "Alice"

# Dequeue (Remove from front) - O(1)
served = queue.popleft()
print("Served:", served)            # "Alice"
print("Remaining front:", queue[0]) # "Bob"
```

### Approach B: Linked List Queue Class (Assessment A2)
In Assessment A2, you are asked to implement fundamental data structures from scratch. Building on our singly linked list concepts from Week 5, we can build a `Queue` by maintaining both a **`head` pointer** (front) and a **`tail` pointer** (rear):

- **Enqueue:** Append a new node after `tail` and move `tail = tail.next` in $O(1)$ time.
- **Dequeue:** Remove the node at `head` and move `head = head.next` in $O(1)$ time.

```python
class Node:
    """A single node in a linked list."""
    def __init__(self, value):
        self.value = value
        self.next = None


class LinkedQueue:
    """
    A FIFO Queue implementation built on a Singly Linked List
    with explicit head (front) and tail (rear) pointers.
    All core operations run in O(1) time.
    """
    def __init__(self):
        self._head = None  # Front of the queue (where dequeue happens)
        self._tail = None  # Rear of the queue (where enqueue happens)
        self._size = 0

    def enqueue(self, item):
        """Add an item to the rear of the queue. O(1) time."""
        new_node = Node(item)
        if self.is_empty():
            self._head = new_node
            self._tail = new_node
        else:
            self._tail.next = new_node
            self._tail = new_node
        self._size += 1

    def dequeue(self):
        """Remove and return the front item. O(1) time. Raises IndexError if empty."""
        if self.is_empty():
            raise IndexError("dequeue from empty queue")
        
        dequeued_val = self._head.value
        self._head = self._head.next
        self._size -= 1
        
        # If the queue is now empty, reset tail to None as well
        if self._head is None:
            self._tail = None
            
        return dequeued_val

    def peek(self):
        """Return the front item without removing it. O(1) time."""
        if self.is_empty():
            raise IndexError("peek from empty queue")
        return self._head.value

    def is_empty(self):
        """Return True if the queue is empty, False otherwise. O(1) time."""
        return self._head is None

    def size(self):
        """Return the number of elements in the queue. O(1) time."""
        return self._size

    def __len__(self):
        return self.size()


# Verification of LinkedQueue
lq = LinkedQueue()
assert lq.is_empty() is True

lq.enqueue("Task 1")
lq.enqueue("Task 2")
lq.enqueue("Task 3")
assert lq.size() == 3
assert lq.peek() == "Task 1"

assert lq.dequeue() == "Task 1"
assert lq.peek() == "Task 2"
assert lq.dequeue() == "Task 2"
assert lq.dequeue() == "Task 3"
assert lq.is_empty() is True
print("LinkedQueue class passed all unit assertions!")
```

---

## Try it Yourself

**Scenario:** Implement a matchmaking buffer for a competitive multiplayer game. Players enter the queue in order. Whenever at least 2 players are waiting, pair them up and dispatch a match.

```python
from collections import deque

matchmaking_queue = deque()

# 1. Players join the queue
matchmaking_queue.append("Player 1")
matchmaking_queue.append("Player 2")
matchmaking_queue.append("Player 3")

matches = []

# 2. Matchmaking dispatch loop
while len(matchmaking_queue) >= 2:
    p1 = matchmaking_queue.popleft()  # O(1) Dequeue
    p2 = matchmaking_queue.popleft()  # O(1) Dequeue
    matches.append((p1, p2))

assert matches == [("Player 1", "Player 2")]
assert len(matchmaking_queue) == 1
assert matchmaking_queue[0] == "Player 3"
print(f"Match dispatched: {matches[0][0]} vs {matches[0][1]}!")
print(f"Waiting for next opponent: {matchmaking_queue[0]}")
```
```text
Match dispatched: Player 1 vs Player 2!
Waiting for next opponent: Player 3
```

---

## Common Mistakes

- **Using `list.pop(0)` in production or interviews:** While calling `list.pop(0)` produces correct FIFO output logically, it runs in $O(N)$ time per call. On large inputs, this causes significant performance degradation ($O(N^2)$ total runtime). Use `collections.deque` or a pointer-based linked list queue instead.
- **Confusing `pop()` with `popleft()`:** In a `collections.deque`, calling `.pop()` removes an element from the *rear* (behaving like a stack). To maintain FIFO order, always call `.popleft()`.
- **Forgetting to update `tail` in linked queues:** When dequeuing the last remaining element in a singly linked queue, `self._head` becomes `None`. You must also set `self._tail = None` to avoid leaving a stale reference.

---

## Key Takeaway

A **Queue** enforces **FIFO (First-In, First-Out)** order to ensure fair, chronological processing. All primary operations (**Enqueue**, **Dequeue**, **Front/Peek**, and **IsEmpty**) must run in $O(1)$ constant time. Because Python lists incur an $O(N)$ memory shifting cost on `pop(0)`, performant queues must be implemented using `collections.deque` or a singly linked list equipped with both `head` and `tail` pointers.

---

## References

- [Python Documentation: collections.deque](https://docs.python.org/3/library/collections.html#collections.deque)
- [GeeksforGeeks: Queue Data Structure](https://www.geeksforgeeks.org/queue-data-structure/)
