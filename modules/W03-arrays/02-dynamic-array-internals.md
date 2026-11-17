# Dynamic Array Internals

---

## Learning Objectives

By the end of this topic, you will be able to:

- Explain how high-level **dynamic arrays** overcome the fixed-size limitation of true arrays.
- Differentiate between a list's **Length ($N$)** and its allocated **Capacity ($C$)**.
- Describe the 4-step internal resize sequence: **Allocate**, **Copy**, **Update Pointer**, and **Deallocate**.
- Understand that "doubling capacity" is a simplified pedagogical model, whereas CPython uses a geometric growth factor of approximately **$1.125\times$**.
- Explain why appending elements runs in $O(1)$ **most of the time**, but requires $O(N)$ **occasionally**, yielding an **Amortized $O(1)$** cost.
- Observe memory allocation jumps experimentally using Python's `sys.getsizeof()`.

---

## Overview

In the previous lesson, we learned that fundamental hardware arrays have a strictly fixed size. If you allocate an array of 5 slots, it can never hold a 6th item in place.

Yet in Python, you can initialize an empty list `nums = []` and repeatedly call `nums.append(x)` thousands of times without memory errors. How does Python do this? 

Under the hood, Python lists are **Dynamic Arrays**. They manage a hidden, fixed-size reference array and automatically handle reallocation behind the scenes. In this lesson, we examine how dynamic arrays balance capacity, resizing, and amortized time complexity.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Dynamic Array** | A resizable array implementation that automatically allocates new memory when capacity is exhausted. |
| **Length (Size)** | The number of actual elements currently stored in the array (`len(my_list)`). |
| **Capacity** | The total number of memory slots currently allocated and reserved in RAM for the array. |
| **Geometric Resizing** | Multiplying array capacity by a growth factor during reallocation so that resize costs are amortized over many future appends. |
| **Amortized Time** | The average time per operation evaluated over a worst-case sequence of operations. |

---

## 1. How Dynamic Arrays Resize

A dynamic array begins its lifecycle wrapping a small, fixed-size contiguous array of references:

```text
Initial Capacity = 4, Length = 0:
[  Empty  |  Empty  |  Empty  |  Empty  ]

After 4 appends (Length = 4, Capacity = 4 - FULL):
[ Item 0  | Item 1  | Item 2  | Item 3  ]
```

When you attempt to append a 5th element, the underlying array has no available slots. Python executes a 4-step resize procedure:

1. **Allocate:** The memory manager requests a brand new, contiguous block of memory with a larger capacity.
2. **Copy:** It copies all references from the old array into the new array ($O(N)$ operations).
3. **Append:** It stores the new 5th element in the first available free slot.
4. **Deallocate:** It frees the memory occupied by the old array.

```text
New Array Allocated with Expanded Capacity:
[ Item 0 | Item 1 | Item 2 | Item 3 | Item 4 | Empty | Empty | Empty ]
  ▲──────────────────────▲           ▲
      Copied from Old                New Element
```

---

## 2. Growth Factors: Doubling vs. CPython's $1.125\times$

In introductory computer science textbooks, dynamic arrays are often presented using the **Doubling Model**:
$$\text{New Capacity} = 2 \times \text{Old Capacity} \quad (4 \to 8 \to 16 \to 32)$$

### Educational Simplification vs. Real Python
Doubling is a conceptual simplification. While doubling makes the mathematical proof of amortized analysis easy to follow, multiplying by 2 consumes excessive memory on large lists (a list with 10 million elements would jump to 20 million slots!).

In actual **CPython** source code (`listobject.c`), Python uses a more conservative geometric formula that expands capacity by roughly **$1.125\times$ plus a small constant**:
$$\text{new\_allocated} = (\text{newsize} \gg 3) + (\text{newsize} < 9 \text{ ? } 3 : 6) + \text{newsize}$$
This growth pattern (typically $0 \to 4 \to 8 \to 16 \to 24 \to 34 \dots$) provides optimal cache friendliness while avoiding excessive memory wastage.

---

## 3. Amortized Time Complexity of `.append()`

Why does computer science accept this occasional expensive resize?

* **Most of the time (Capacity > Length):**
  An empty slot is already allocated in memory. Python simply writes the memory address to the next index. This takes instant **$O(1)$ Constant Time**.
* **Occasionally (Capacity == Length):**
  The array is full. Python must allocate a new array and copy all $N$ elements over. This takes **$O(N)$ Linear Time**.

Because capacity expands geometrically, the expensive $O(N)$ copy happens less and less frequently as $N$ grows. Every time a resize occurs, it "pre-pays" for many subsequent $O(1)$ insertions before the next resize is required.

When we average the total cost over $N$ appends, the average cost per append is a small constant ($O(1)$). We formally state:
> **The Amortized Time Complexity of `.append()` is $O(1)$.**

---

## Try it Yourself

We can inspect Python's dynamic reallocation in real time by observing how a list's byte size jumps using `sys.getsizeof()`:

```python
import sys

demo_list = []
last_size = sys.getsizeof(demo_list)
print(f"Empty list initial memory: {last_size} bytes\n")

for i in range(25):
    demo_list.append(i)
    current_size = sys.getsizeof(demo_list)
    if current_size != last_size:
        print(f"Resize! Length: {len(demo_list):<2} | Allocated Size: {current_size} bytes (+{current_size - last_size})")
        last_size = current_size
```

### Observed Output:
```text
Empty list initial memory: 56 bytes

Resize! Length: 1  | Allocated Size: 88 bytes (+32)
Resize! Length: 5  | Allocated Size: 120 bytes (+32)
Resize! Length: 9  | Allocated Size: 184 bytes (+64)
Resize! Length: 17 | Allocated Size: 256 bytes (+72)
```

Notice that the byte size does not change on every single `append`. It stays flat across multiple insertions, and then jumps periodically whenever Python reallocates a larger reference buffer.

---

## Common Mistakes

- **Confusing `.append()` with `.insert(0, val)`:** Appending places an element at the end of the array, which runs in amortized $O(1)$. Inserting at index `0` forces every single element in the array to physically shift one position to the right, which is always an expensive $O(N)$ operation.
- **Assuming Resizing Happens Every Step:** Dynamic arrays pre-allocate extra buffer slots specifically to avoid allocating on every insertion.
- **Thinking `.append()` is Strictly Guaranteed $O(1)$ Real-Time:** In safety-critical real-time systems (e.g. cardiac monitors, avionics, high-frequency trading), an occasional $O(N)$ latency spike during resize can be unacceptable. Such systems use fixed ring buffers or pre-sized arrays instead.

---

## Key Takeaway

Python lists are dynamic arrays built atop contiguous reference arrays. By maintaining both a current **length** and a reserved **capacity**, dynamic arrays ensure that appending elements runs in $O(1)$ constant time **most of the time**. Although reallocating and copying elements is an $O(N)$ process, it occurs **occasionally** enough that the overall **amortized cost** per append remains $O(1)$.

---

## References

- [CPython Source Code: listobject.c Growth Formula](https://github.com/python/cpython/blob/main/Objects/listobject.c)
- [GeeksforGeeks: How Dynamic Arrays Work Internally](https://www.geeksforgeeks.org/how-do-dynamic-arrays-work/)
