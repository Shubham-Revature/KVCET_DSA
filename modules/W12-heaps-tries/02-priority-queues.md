# Priority Queues: Abstract Data Type and Python's heapq

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define the **Priority Queue (PQ) Abstract Data Type** and contrast its operational semantics with standard FIFO queues (Week 6).
- Evaluate the trade-offs of implementing a Priority Queue via unsorted lists, sorted lists, balanced search trees, and binary heaps.
- Master Python's standard library **`heapq`** module: `heappush`, `heappop`, `heapify`, `heappushpop`, `heapreplace`, `nsmallest`, and `nlargest`.
- Implement priority queues for complex objects using **tuples `(priority, item)`**, and prevent the **`TypeError` comparison trap** using monotonic sequence counters and `__lt__` operator overloading.
- Build a thread-safe, production-grade `PriorityQueue` wrapper supporting dynamic priorities and stable FIFO tie-breaking.
- Apply priority queues to real-world system patterns, including event-driven simulations and operating system task scheduling.

---

## Overview

In [Week 6 (Stacks & Queues)](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W06-stacks-queues-window/), we implemented the standard Queue data structure. A standard queue enforces a strict **First-In, First-Out (FIFO)** arrival policy: the element that arrives first is guaranteed to be serviced first.

However, in many real-world computing environments, items have unequal urgency:
- In an emergency department triage system, a patient suffering a cardiac arrest must be treated ahead of patients with minor injuries, regardless of arrival order.
- In an operating system kernel, real-time audio playback tasks must preempt background virus scans and disk indexing.
- In pathfinding algorithms (such as **Dijkstra's Shortest Path** in Week 13), the algorithm must always inspect the unvisited graph node with the smallest cumulative path weight.

A **Priority Queue** decouples the removal order from arrival time. Each element is paired with a numerical priority, and the element with the highest (or lowest) priority is always dequeued first.

Having built binary heaps from first principles in [01-heaps.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/01-heaps.md), we now examine how heaps implement the Priority Queue ADT and explore Python's high-performance standard library module: **`heapq`**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Priority Queue (PQ)** | An Abstract Data Type where every element has an associated priority, and dequeue always removes the element with the highest priority. |
| **FIFO Queue** | A queue where dequeue order is determined strictly by chronological arrival order. |
| **`heapq`** | Python's standard library module providing in-place binary heap algorithms on standard Python lists. |
| **`heappush` / `heappop`** | Dynamic insertion ($O(\log N)$) and minimum extraction ($O(\log N)$) on a heapified list. |
| **Lexicographical Comparison** | Comparing tuples element-by-element: `(a1, b1) < (a2, b2)` checks `a1 < a2`; if equal, it checks `b1 < b2`. |
| **Monotonic Tie-Breaker** | An incrementing integer counter placed inside priority tuples to prevent unorderable object collisions and ensure stable FIFO ordering. |
| **Min-Priority vs. Max-Priority** | Min-Priority serves the smallest numerical key first (default in `heapq`); Max-Priority serves the largest key first. |

---

## 1. The Priority Queue Abstract Data Type

A **Priority Queue** is defined by four core operations:
1. `push(item, priority)`: Inserts an item with an assigned priority key.
2. `pop()`: Removes and returns the item with the highest priority.
3. `peek()`: Inspects the highest priority item without removing it.
4. `is_empty()`: Returns `True` if the queue contains zero elements.

### Implementation Trade-Off Comparison
How should a Priority Queue be implemented under the hood?

| Underlying Data Structure | `push(item, priority)` | `pop()` (extract extremum) | `peek()` | Space Overhead |
|---|---|---|---|---|
| **Unsorted Array / List** | $O(1)$ (append to end) | $O(N)$ (linear scan for min) | $O(N)$ | Minimal (contiguous) |
| **Sorted Array / List** | $O(N)$ (binary search + shift) | $O(1)$ (pop from end) | $O(1)$ | Minimal (contiguous) |
| **Balanced BST (AVL / RB)** | $O(\log N)$ | $O(\log N)$ | $O(\log N)$ | High (2 pointers per node) |
| **Binary Heap** | **$O(\log N)$** | **$O(\log N)$** | **$O(1)$** | **Optimal (zero pointers)** |

The **Binary Heap** provides the optimal balance of speed and memory:
- Both insertion and deletion execute in logarithmic $O(\log N)$ time.
- The highest-priority element is inspected in $O(1)$ time.
- Flat array storage provides excellent cache locality with zero pointer overhead.

---

## 2. Python's Standard `heapq` Module

Python does not provide a separate `PriorityQueue` or `Heap` data structure class in its core built-ins. Instead, the standard library provides the **`heapq`** module (`import heapq`), which implements binary min-heap algorithms directly on standard Python `list` objects.

### Core API Functions

```python
import heapq

# 1. heapify(iterable): Transforms a list into a valid min-heap in-place in O(N) time
numbers = [20, 14, 2, 15, 10, 5]
heapq.heapify(numbers)
# numbers is now a valid min-heap: [2, 10, 5, 15, 14, 20]

# 2. heappush(heap, item): Pushes a new item onto the heap in O(log N) time
heapq.heappush(numbers, 1)
# numbers is now: [1, 10, 2, 15, 14, 20, 5]

# 3. heappop(heap): Pops and returns the smallest item in O(log N) time
smallest = heapq.heappop(numbers)  # Returns 1

# 4. heappushpop(heap, item): Pushes item, then pops smallest. Faster than heappush followed by heappop!
result = heapq.heappushpop(numbers, 8)

# 5. heapreplace(heap, item): Pops smallest first, then pushes item.
# Useful for fixed-size heaps.
result = heapq.heapreplace(numbers, 99)

# 6. nsmallest(k, iterable) and nlargest(k, iterable):
# Returns the k smallest or k largest elements in O(N log k) time
three_smallest = heapq.nsmallest(3, numbers)
two_largest = heapq.nlargest(2, numbers)
```

---

## 3. Managing Priorities: Tuples and the Comparison Trap

In real-world applications, we rarely store bare integers in a priority queue. Instead, we store rich objects (e.g., `Task`, `Patient`, `NetworkPacket`) paired with a numeric priority.

### Strategy 1: Storing Priority Tuples `(priority, item)`
Python lists and heaps compare tuples **lexicographically** from left to right:
- Given `tuple1 = (p1, item1)` and `tuple2 = (p2, item2)`:
  - If `p1 < p2`, `tuple1 < tuple2` evaluates to `True`.
  - If `p1 > p2`, `tuple1 < tuple2` evaluates to `False`.
  - **If `p1 == p2`:** Python moves to index 1 and evaluates `item1 < item2`.

### The Critical `TypeError` Trap
If two items have the **exact same priority**, Python attempts to compare the payload objects:

```python
class Task:
    def __init__(self, name):
        self.name = name

import heapq
pq = []
heapq.heappush(pq, (1, Task("Write Report")))
# Both tasks have priority 1:
heapq.heappush(pq, (1, Task("Send Email")))
# CRASHES WITH:
# TypeError: '<' not supported between instances of 'Task' and 'Task'
```

Because `Task` does not implement comparison operators (`<`), Python raises a `TypeError` and crashes the program!

---

### Solution A: The Monotonic Sequence Counter (Recommended)
To prevent Python from ever comparing the payload items, insert an auto-incrementing integer `count` into the tuple:
$$\text{entry} = (\text{priority}, \text{count}, \text{item})$$

1. `priority` is compared first.
2. If two priorities are identical, `count` is compared next.
3. Because `count` is unique for every inserted item, `count1 == count2` is **impossible**.
4. Python **never evaluates `item1 < item2`**, completely eliminating the `TypeError`!
5. **Bonus Advantage:** Items with identical priorities are served in **stable FIFO order** (the item inserted earlier has a smaller `count` and is dequeued first!).

```python
class SafePriorityQueue:
    def __init__(self):
        self._heap = []
        self._counter = 0  # Monotonically increasing tie-breaker counter

    def push(self, item, priority):
        # Entry format: (priority, counter, item)
        entry = (priority, self._counter, item)
        heapq.heappush(self._heap, entry)
        self._counter += 1

    def pop(self):
        if not self._heap:
            raise IndexError("pop from empty priority queue")
        priority, count, item = heapq.heappop(self._heap)
        return item
```

---

### Solution B: Operator Overloading (`__lt__`)
Alternatively, define the rich comparison method `__lt__` (Less Than) on the payload class itself:

```python
class Task:
    def __init__(self, name, priority):
        self.name = name
        self.priority = priority

    def __lt__(self, other):
        """Enables heapq to compare Task objects directly."""
        if not isinstance(other, Task):
            return NotImplemented
        return self.priority < other.priority

    def __repr__(self):
        return f"Task({self.name!r}, priority={self.priority})"
```

---

## 4. Building a Complete `PriorityQueue` Class

Below is a production-grade, flexible `PriorityQueue` supporting:
- Min-priority (lowest number served first) or Max-priority (highest number served first).
- Guaranteed stable FIFO tie-breaking for equal priorities.
- `peek()`, `is_empty()`, and `__len__`.

```python
import heapq


class PriorityQueue:
    """
    A robust Priority Queue implementation backed by Python's heapq.
    Supports min-priority or max-priority with stable FIFO tie-breaking.
    """

    def __init__(self, is_max_priority=False):
        self._heap = []
        self._counter = 0
        self._is_max = is_max_priority

    def __len__(self):
        return len(self._heap)

    def is_empty(self):
        return len(self._heap) == 0

    def push(self, item, priority):
        """
        Inserts an item with an assigned priority.
        Time Complexity: O(log N).
        """
        # If max-priority is desired, negate numerical priority key
        effective_priority = -priority if self._is_max else priority

        # Tuple format: (effective_priority, count, item)
        entry = (effective_priority, self._counter, item)
        heapq.heappush(self._heap, entry)
        self._counter += 1

    def pop(self):
        """
        Removes and returns the highest priority item.
        Time Complexity: O(log N).
        """
        if self.is_empty():
            raise IndexError("pop from empty PriorityQueue")
        _, _, item = heapq.heappop(self._heap)
        return item

    def peek(self):
        """
        Inspects the highest priority item without removing it.
        Time Complexity: O(1).
        """
        if self.is_empty():
            raise IndexError("peek from empty PriorityQueue")
        return self._heap[0][2]
```

---

## 5. Real-World Application: Operating System Task Scheduler

Let us model a CPU task scheduler where tasks arrive with varying priority tiers (`CRITICAL = 1`, `HIGH = 2`, `MEDIUM = 3`, `LOW = 4`).

When the CPU requests the next job, the scheduler must dispatch the highest priority job. If two jobs share the same priority tier, they must be processed in **FIFO order**:

```python
class SystemJob:
    def __init__(self, job_id, name):
        self.job_id = job_id
        self.name = name

    def __repr__(self):
        return f"Job(id={self.job_id}, name={self.name!r})"


# Priority tiers (Lower numerical value = higher urgency)
CRITICAL = 1
HIGH = 2
MEDIUM = 3
LOW = 4

scheduler = PriorityQueue(is_max_priority=False)

# Enqueue jobs in arrival order:
scheduler.push(SystemJob(101, "Backup Database"), priority=LOW)
scheduler.push(SystemJob(102, "Render Video Frame"), priority=MEDIUM)
scheduler.push(SystemJob(103, "Kernel Security Patch"), priority=CRITICAL)
scheduler.push(SystemJob(104, "User Mouse Click"), priority=HIGH)
scheduler.push(SystemJob(105, "User Keyboard Input"), priority=HIGH)  # Same priority as 104!

# Dispatch order verification:
# 1. Critical first: Job 103 (Kernel Patch)
# 2. High tier (FIFO order): Job 104 (Mouse Click), then Job 105 (Keyboard Input)
# 3. Medium tier: Job 102 (Render Frame)
# 4. Low tier: Job 101 (Backup Database)

dispatched = []
while not scheduler.is_empty():
    dispatched.append(scheduler.pop().job_id)

assert dispatched == [103, 104, 105, 102, 101]
```

---

## 6. Comprehensive Verification and Edge Cases

```python
import heapq

# -------------------------------------------------------------
# Test 1: Bare heapq Functions
# -------------------------------------------------------------
raw = [50, 10, 40, 20, 30]
heapq.heapify(raw)
assert raw[0] == 10  # Minimum element at root

heapq.heappush(raw, 5)
assert raw[0] == 5

popped = heapq.heappop(raw)
assert popped == 5
assert raw[0] == 10

# heappushpop: pushes 8, pops 8 (since 8 < 10)
assert heapq.heappushpop(raw, 8) == 8
assert raw[0] == 10

# heappushpop: pushes 25, pops 10 (since 10 < 25)
assert heapq.heappushpop(raw, 25) == 10
assert raw[0] == 20


# -------------------------------------------------------------
# Test 2: Tuple Ordering and Monotonic Tie-Breaker
# -------------------------------------------------------------
# Two tasks with unorderable custom class
class NonComparable:
    def __init__(self, label):
        self.label = label

pq = PriorityQueue(is_max_priority=False)
item1 = NonComparable("First")
item2 = NonComparable("Second")

# Both have priority 10
pq.push(item1, priority=10)
pq.push(item2, priority=10)

# Stable FIFO: item1 arrived first, so item1 MUST pop first
assert pq.pop().label == "First"
assert pq.pop().label == "Second"
assert pq.is_empty() is True


# -------------------------------------------------------------
# Test 3: Max-Priority Queue Verification
# -------------------------------------------------------------
max_pq = PriorityQueue(is_max_priority=True)
max_pq.push("Task A", priority=10)
max_pq.push("Task B", priority=99)
max_pq.push("Task C", priority=50)

# Highest priority is 99 (Task B), then 50 (Task C), then 10 (Task A)
assert max_pq.pop() == "Task B"
assert max_pq.peek() == "Task C"
assert max_pq.pop() == "Task C"
assert max_pq.pop() == "Task A"
assert max_pq.is_empty() is True


# -------------------------------------------------------------
# Test 4: nlargest and nsmallest
# -------------------------------------------------------------
scores = [78, 92, 45, 88, 99, 61, 83]
top_three = heapq.nlargest(3, scores)
bottom_two = heapq.nsmallest(2, scores)

assert top_three == [99, 92, 88]
assert bottom_two == [45, 61]


# -------------------------------------------------------------
# Test 5: Empty Queue Exceptions
# -------------------------------------------------------------
empty_pq = PriorityQueue()
try:
    empty_pq.pop()
    assert False, "Should have raised IndexError"
except IndexError:
    pass

try:
    empty_pq.peek()
    assert False, "Should have raised IndexError"
except IndexError:
    pass

print("All Priority Queue and heapq tests passed successfully!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Forgetting to `heapify` Before Calling `heappop`
`heapq.heappop` assumes the underlying list already satisfies the binary heap invariant. Calling `heappop` on an arbitrary, un-heapified list produces unpredictable and incorrect results:
```python
nums = [5, 3, 1, 4, 2]
# BUG: Calling heappop directly without heapify!
# popped = heapq.heappop(nums)  # Returns 5 (nums[0]), which is NOT the minimum!

# CORRECT:
heapq.heapify(nums)
popped = heapq.heappop(nums)    # Returns 1 (guaranteed minimum)
```

### 2. Modifying an Item's Priority in Place
If an item is already inside a heapified list and you mutate its priority field directly, the heap invariant is silently corrupted. The heap does not detect external mutations. To update a priority, you must locate the item, update the priority, and re-call `heapify(heap)`, or mark the old entry as invalid and push a new entry (Lazy Deletion).

### 3. `queue.PriorityQueue` vs. `heapq`
Python also provides `queue.PriorityQueue` in the standard library.
- `queue.PriorityQueue` is a synchronized, thread-safe wrapper built on `heapq` using threading locks.
- For single-threaded algorithmic problems and competitive programming, always use **`heapq`** directly; it avoids synchronization locking overhead and runs up to $10\times$ faster.

---

## Key Takeaways

- A **Priority Queue** services elements strictly by priority rather than arrival time.
- A **Binary Heap** provides optimal performance: $O(\log N)$ push/pop and $O(1)$ peek with zero pointer overhead.
- Python's standard library **`heapq`** implements min-heap operations directly on standard lists.
- To store objects safely without `TypeError`, use the **3-tuple pattern: `(priority, counter, item)`**, which simultaneously provides stable FIFO tie-breaking.
- In [03-heap-problem-patterns.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/03-heap-problem-patterns.md), we apply heaps to solve classic algorithmic challenges: **Heapsort** (transferred from Week 9), **Top-K Frequent Elements**, and **Merging K Sorted Lists**.
