# Stacks

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define the **LIFO (Last-In, First-Out)** principle and explain why a Stack is an Abstract Data Type (ADT).
- Identify and analyze the four core Stack operations: **Push**, **Pop**, **Peek (Top)**, and **IsEmpty**, all running in $O(1)$ constant time.
- Implement a Stack using Python's built-in dynamic array (`list`) with `.append()` and `.pop()`.
- Construct a dedicated object-oriented `Stack` class encapsulating core operations and guarding against underflow errors.
- Evaluate real-world software applications of stacks (undo buffers, browser navigation history, function call stacks).

---

## Overview

In previous weeks, we learned how data is physically arranged in memory (contiguous Arrays versus pointer-based Linked Lists). A **Stack** is an **Abstract Data Type (ADT)**. Rather than prescribing a new way to lay out memory cells, an ADT defines a strict operational interface: a collection governed by rules specifying how elements can be added, inspected, and removed.

The defining characteristic of a Stack is **LIFO (Last-In, First-Out)**. All interactions are restricted exclusively to a single end called the **Top**. This intentional constraint makes Stacks both conceptually simple and computationally optimal: every core operation runs in guaranteed $O(1)$ constant time.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Stack** | An abstract data type (ADT) serving as a linear collection where elements are added and removed only from the top. |
| **LIFO** | Last-In, First-Out. The operational rule where the most recently added item is the first one removed. |
| **Push** | Adding an element to the top of a Stack ($O(1)$ time). |
| **Pop** | Removing and returning the element currently at the top of a Stack ($O(1)$ time). |
| **Peek (Top)** | Inspecting the value of the top element without removing it ($O(1)$ time). |
| **IsEmpty** | Checking whether the stack contains zero elements ($O(1)$ time). |
| **Stack Underflow** | The error condition that occurs when attempting to pop or peek from an empty stack. |

---

## 1. The LIFO Principle

The defining rule of a Stack is **LIFO: Last-In, First-Out**. 

Imagine a physical stack of plates in a cafeteria dispenser. When the kitchen staff washes a plate, they place it onto the very top of the stack. When you arrive to serve food, you lift the plate off the very top. The *last* plate added to the dispenser is the *first* plate retrieved. 

In a Stack, you cannot access or remove elements from the middle or the bottom. You can only interact with the **Top**.

```text
               Push("C")          Pop() -> returns "C"
                  │                      ▲
                  ▼                      │
             ┌─────────┐            ┌─────────┐
    Top ---> │   "C"   │            │   "B"   │ <--- Top
             ├─────────┤            ├─────────┤
             │   "B"   │            │   "B"   │
             ├─────────┤            ├─────────┤
             │   "A"   │            │   "A"   │
             └─────────┘            └─────────┘
```

### Real-World Software Examples
- **The "Undo" Button (Ctrl+Z / Cmd+Z):** Every text edit or brush stroke is pushed onto an undo stack. Pressing Undo pops the most recent action and reverses it.
- **Browser Navigation History:** Clicking a hyperlink pushes the current URL onto a history stack. Clicking the "Back" arrow pops the latest URL to return to the previous page.
- **The Call Stack:** As seen in Week 2, runtime engines (including CPython) track active function frames, local variables, and return addresses on an internal execution Call Stack.

---

## 2. Core Operations

A standard Stack interface supports four primary operations, each running in **$O(1)$ Constant Time**:

1. **`push(item)`:** Adds a new item to the top of the stack ($O(1)$ amortized).
2. **`pop()`:** Removes and returns the top item. Raises an error if the stack is empty ($O(1)$).
3. **`peek()` (or `top()`):** Returns the top item without removing it. Raises an error if the stack is empty ($O(1)$).
4. **`is_empty()`:** Returns `True` if the stack contains no elements, otherwise `False` ($O(1)$).

Checking `is_empty()` before calling `pop()` or `peek()` prevents crashes known as **Stack Underflow**.

---

## 3. Implementing a Stack in Python

In Python, we do not need to import a specialized third-party module to use a stack. We can implement a stack in two ways:
1. **Directly using a standard Python `list`** (idiomatic for quick scripts and competitive programming).
2. **Encapsulating a `list` inside an object-oriented `Stack` class** (required for Assessment A2 and production code).

### Method A: Idiomatic Python `list`
A Python `list` is a dynamic array whose end functions naturally as the top of a stack:
- `list.append(x)` pushes an element onto the top in $O(1)$ amortized time.
- `list.pop()` removes and returns the top element in $O(1)$ time.
- `list[-1]` peeks at the top element in $O(1)$ time.
- `len(list) == 0` or `not list` checks if the stack is empty in $O(1)$ time.

```python
stack = []

# Push items
stack.append("A")
stack.append("B")
stack.append("C")

# Check empty
assert not (len(stack) == 0)

# Peek
print("Top item:", stack[-1])  # "C"

# Pop
removed = stack.pop()
print("Removed:", removed)     # "C"
print("Current top:", stack[-1])  # "B"
```

### Method B: Object-Oriented `Stack` Class (Assessment A2)
For formal software design and assessment requirements, we encapsulate list operations inside a dedicated class with explicit method names and error guarding:

```python
class Stack:
    """A LIFO Stack implementation built on a Python dynamic array."""
    
    def __init__(self):
        self._data = []
        
    def push(self, item):
        """Add an item to the top of the stack. O(1) amortized."""
        self._data.append(item)
        
    def pop(self):
        """Remove and return the top item. O(1). Raises IndexError if empty."""
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._data.pop()
        
    def peek(self):
        """Return the top item without removing it. O(1). Raises IndexError if empty."""
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._data[-1]
        
    def is_empty(self):
        """Return True if the stack has no items, False otherwise. O(1)."""
        return len(self._data) == 0
        
    def size(self):
        """Return the number of items in the stack. O(1)."""
        return len(self._data)
        
    def __len__(self):
        return self.size()
        
    def __repr__(self):
        return f"Stack({self._data})"


# Demonstration of Stack class
s = Stack()
assert s.is_empty() is True

s.push(10)
s.push(20)
s.push(30)
assert s.size() == 3
assert s.peek() == 30

popped_val = s.pop()
assert popped_val == 30
assert s.peek() == 20
assert s.is_empty() is False
print("Stack class operates correctly!")
```

---

## Try it Yourself

**Scenario:** Build a browser history simulator tracking visits and the "Back" button using a Stack.

*Your Spec:*
1. Create a `history = Stack()`.
2. A user visits `"google.com"`, then `"youtube.com"`, then `"github.com"`. Push these onto the stack.
3. The user clicks "Back". Pop the current page off and save it.
4. Peek to see the page currently on screen.

```python
history = Stack()

# 2. User navigates
history.push("google.com")
history.push("youtube.com")
history.push("github.com")

# 3. User clicks Back
closed_page = history.pop()

# 4. Current page on screen
current_page = history.peek()

assert closed_page == "github.com"
assert current_page == "youtube.com"
assert history.size() == 2
print("Browser history successfully navigated!")
```
```text
Browser history successfully navigated!
```

---

## Common Mistakes

- **Popping from an empty Stack (Underflow):** If your stack has 0 elements and you call `.pop()` or access `[-1]`, Python raises an `IndexError`. Always guard operations with `if not stack.is_empty():` or `if stack:`.
- **Using `.pop(0)` or `.insert(0, val)`:** Some learners mistakenly treat index 0 as the top of the stack. Because lists are contiguous arrays, mutating index 0 forces all remaining items to shift right or left, degrading performance from $O(1)$ to slow $O(N)$ linear time. Always push and pop at the end of the list.

---

## Key Takeaway

A **Stack** is an abstract data type governed strictly by **LIFO (Last-In, First-Out)** order. You can only interact with the top element. Because additions and removals occur at one end, all four core operations (**Push**, **Pop**, **Peek**, and **IsEmpty**) execute in $O(1)$ time. In Python, stacks can be used directly via `list.append()` and `list.pop()`, or wrapped in a dedicated `Stack` class for clean encapsulation.

---

## References

- [GeeksforGeeks: Stack Data Structure](https://www.geeksforgeeks.org/stack-data-structure/)
- [Python Documentation: Using Lists as Stacks](https://docs.python.org/3/tutorial/datastructures.html#using-lists-as-stacks)
