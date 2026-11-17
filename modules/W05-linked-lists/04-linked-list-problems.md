# Classic Linked List Problems

---

## Learning Objectives

By the end of this topic, you will be able to:

- Reverse a Singly Linked List in-place using the **3-pointer technique** (`prev`, `current`, `next_node`) in $O(N)$ time and $O(1)$ space.
- Detect cycles in a linked list using **Floyd's Tortoise and Hare algorithm** with node identity checks (`is`).
- Find the **middle node** of a linked list in a single pass using slow and fast pointers.
- Implement the $N$-th node from the end pattern using spaced pointers.
- Merge two sorted linked lists into a single sorted list using a **dummy sentinel head** in $O(N + M)$ time and $O(1)$ space.
- Identify `collections.deque` (covered in Week 6) as the standard library data structure for $O(1)$ double-ended operations.

---

## Overview

Because linked lists lack contiguous memory and direct index lookups, classic array techniques (like slicing, two-sum on indices, or `len()`) cannot be applied directly.

Instead, linked list mastery centers on **pointer manipulation**. In technical interviews, interviewers use linked lists to evaluate whether you can update references safely without orphaning data or creating unintended memory leaks.

In this lesson, we study the definitive quartet of classic linked list algorithms: in-place reversal, cycle detection, finding the middle node, and merging two sorted lists.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **In-Place Reversal** | Reversing node pointers in-place without creating duplicate nodes, requiring $O(1)$ auxiliary space. |
| **Cycle** | An error state in a linked list where a node points back to a previous node, creating an infinite traversal loop. |
| **Floyd's Tortoise and Hare** | A cycle detection algorithm where a slow pointer (1 step) and fast pointer (2 steps) advance until they meet (`slow is fast`). |
| **Middle Node Algorithm** | Using slow and fast pointers to locate the center of a linked list in a single traversal pass. |
| **Dummy Head Merger** | Merging two sorted lists by attaching smaller nodes to a sentinel `dummy` pointer in $O(1)$ space. |

---

## 1. Reversing a Linked List In-Place

To reverse a singly linked list without allocating new nodes, we must reverse the direction of every `next` pointer:

```text
Original:    [ 1 ] ──► [ 2 ] ──► [ 3 ] ──► None
Reversed:    None ◄── [ 1 ] ◄── [ 2 ] ◄── [ 3 ]  (Return 3 as new Head)
```

To prevent orphaning the rest of the list when we overwrite `current.next`, we must coordinate **three pointers**:
1. `prev`: The node behind us (initially `None`).
2. `current`: The node we are currently rewiring.
3. `next_node`: Temporary reference saving the unvisited rest of the list.

```python
class Node:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def reverse_list(head: Node) -> Node:
    prev = None
    current = head
    
    while current is not None:
        next_node = current.next   # 1. Save reference to remaining list
        current.next = prev        # 2. Reverse current node's pointer
        prev = current             # 3. Advance prev pointer
        current = next_node        # 4. Advance current pointer
        
    return prev  # prev is now the new Head of the reversed list
```
* **Time Complexity:** $O(N)$ (Each node visited once).
* **Auxiliary Space:** $O(1)$ (Only three pointer variables maintained).

---

## 2. Fast & Slow Pointers: Finding the Middle Node

Suppose you need to find the middle node of a linked list. The naive approach traverses the list to count length $N$, and traverses a second time to index $N/2$.

Using the **Fast & Slow Pointer technique**, we can find the middle in a **single pass**:
* `slow` moves **1 step** at a time.
* `fast` moves **2 steps** at a time.
* When `fast` reaches the end of the list, `slow` is guaranteed to be at the exact middle!

```python
def find_middle_node(head: Node) -> Node:
    slow = head
    fast = head
    
    while fast is not None and fast.next is not None:
        slow = slow.next          # 1 step
        fast = fast.next.next     # 2 steps
        
    return slow  # slow is now at the middle node
```
* For odd lengths `[1, 2, 3, 4, 5]`: returns node `3`.
* For even lengths `[1, 2, 3, 4, 5, 6]`: returns the second middle node `4`.

---

## 3. Fast & Slow Pointers: Cycle Detection

In production systems, subtle pointer manipulation bugs (e.g. an incorrect cache splice or tail attachment) can cause a node to point back to an earlier node, creating an infinite loop known as a **Cycle**.

If a cycle exists, traversing with a standard `while current:` loop will hang indefinitely.

Using Floyd's Cycle Detection algorithm, `fast` and `slow` both start at `head`. If a cycle exists, `fast` will enter the ring and inevitably lap `slow` from behind:

```python
def has_cycle(head: Node) -> bool:
    slow = head
    fast = head
    
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
        
        # Use 'is' to verify object identity (checking if pointers reference the identical Node)
        if slow is fast:
            return True  # Collision detected!
            
    return False  # fast hit None, so no cycle exists
```
* **Time Complexity:** $O(N)$.
* **Auxiliary Space:** $O(1)$.

---

## 4. Merging Two Sorted Linked Lists

> **Problem:** Given the heads of two sorted linked lists `l1` and `l2`, merge them into a single sorted list by splicing the existing nodes together in $O(1)$ auxiliary memory.

We initialize a **dummy sentinel node** and attach whichever node has the smaller value, advancing that list's pointer:

```python
def merge_two_sorted_lists(l1: Node, l2: Node) -> Node:
    dummy = Node(0)
    tail = dummy
    
    while l1 is not None and l2 is not None:
        if l1.val <= l2.val:
            tail.next = l1
            l1 = l1.next
        else:
            tail.next = l2
            l2 = l2.next
        tail = tail.next
        
    # Attach whatever remains of the non-empty list
    tail.next = l1 if l1 is not None else l2
    
    return dummy.next
```
* **Time Complexity:** $O(N + M)$
* **Auxiliary Space:** $O(1)$ (Splices existing nodes; zero new nodes allocated).

---

## 5. Looking Ahead: `collections.deque` in Python

While building linked lists from scratch is one of the most critical conceptual topics in computer science, production Python applications rarely use hand-rolled linked lists. 

In Week 6, we will study **`collections.deque`** (Double-Ended Queue) from Python's standard library. Under the hood, `deque` is implemented as an optimized doubly linked list of memory blocks, providing true **$O(1)$ append and pop operations at both the head and tail**.

---

## Try it Yourself

**Scenario:** Validate `reverse_list`, `find_middle_node`, and `merge_two_sorted_lists` with automated assertions.

```python
# Helper to convert list to array
def to_list(head):
    res = []
    curr = head
    while curr:
        res.append(curr.val)
        curr = curr.next
    return res

# 1. Test In-Place Reversal: 1 -> 2 -> 3
n3 = Node(3)
n2 = Node(2, n3)
n1 = Node(1, n2)
reversed_head = reverse_list(n1)
assert to_list(reversed_head) == [3, 2, 1]

# 2. Test Middle Node: 10 -> 20 -> 30 -> 40 -> 50
m5 = Node(50)
m4 = Node(40, m5)
m3 = Node(30, m4)
m2 = Node(20, m3)
m1 = Node(10, m2)
mid = find_middle_node(m1)
assert mid.val == 30

# 3. Test Merging Two Lists: [1, 3, 5] and [2, 4]
a3 = Node(5); a2 = Node(3, a3); a1 = Node(1, a2)
b2 = Node(4); b1 = Node(2, b2)
merged_head = merge_two_sorted_lists(a1, b1)
assert to_list(merged_head) == [1, 2, 3, 4, 5]

# 4. Test Cycle Detection
c1 = Node(1)
c2 = Node(2)
c3 = Node(3)
c1.next = c2
c2.next = c3
assert has_cycle(c1) == False
c3.next = c1  # Introduce cycle: 3 -> 1
assert has_cycle(c1) == True

print("All classic linked list problems verified successfully!")
```
```text
All classic linked list problems verified successfully!
```

---

## Practice Challenge: $N$-th Node From End
To find the $N$-th node from the end of a linked list in a single pass:
1. Initialize two pointers `first = head` and `second = head`.
2. Advance `first` by $N$ steps.
3. Advance both `first` and `second` one step at a time until `first` reaches `None`.
4. `second` will be pointing directly to the $N$-th node from the end in $O(N)$ time and $O(1)$ space!

---

## Common Mistakes

- **Comparing Nodes with `==` in Cycle Detection:** Writing `if slow == fast:` checks value equality if `__eq__` is defined. In linked list algorithms, you must verify **object identity** (whether both pointers refer to the exact same node instance in RAM) using `if slow is fast:`.
- **Converting to Python Lists in Interviews:** Converting a linked list to an array with `vals = to_list(head)`, manipulating the array, and rebuilding a linked list works, but consumes $O(N)$ auxiliary space and misses the core interview goal of demonstrating $O(1)$ pointer manipulation.
- **Forgetting Remaining Slices in Merge:** When merging sorted lists, unlike arrays, you do not need a loop to append remaining elements. Because nodes are linked, simply writing `tail.next = l1 if l1 else l2` stitches the entire remaining chain in a single $O(1)$ pointer assignment!

---

## Key Takeaway

Classic linked list algorithms solve complex data reorganization without extra memory through disciplined pointer manipulation. In-place reversal flips pointers backwards using three tracking variables. Fast and slow pointers find the middle node and detect cycles via object identity checks (`is`) in $O(1)$ memory. Merging sorted lists links nodes sequentially using a dummy sentinel head, while production workloads utilize Python's `collections.deque` for $O(1)$ double-ended performance.

---

## References

- [LeetCode 206: Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)
- [LeetCode 141: Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)
- [LeetCode 21: Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)
- [LeetCode 876: Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/)
