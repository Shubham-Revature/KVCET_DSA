# Stack Applications

---

## Learning Objectives

By the end of this topic, you will be able to:

- Identify problems where recent elements must be resolved before older elements using the **LIFO** property.
- Implement the classic **Balanced Parentheses** algorithm, correctly filtering and parsing arithmetic expressions containing non-bracket characters.
- Define a **Monotonic Stack** and explain how it maintains strictly increasing or decreasing order.
- Apply the Monotonic Stack pattern to solve the **Next Greater Element (NGE)** problem in $O(N)$ linear time.
- Conduct an amortized analysis proving that monotonic stack operations run in $O(N)$ overall despite nested loops.

---

## Overview

A Stack is more than a simple storage buffer; it is a powerful algorithmic mechanism for processing sequences where **recent context dictates future actions**.

In this topic, we study two indispensable stack patterns:
1. **Balanced Symbol Matching:** Parsing nested delimiters (parentheses, brackets, braces) in compiler design and code validation, handling expressions that contain variables and arithmetic operators.
2. **The Monotonic Stack Pattern:** An advanced yet pervasive technique that eliminates $O(N^2)$ brute-force comparisons for nearest-element search problems (such as the Next Greater Element) by maintaining elements in strictly sorted order.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Balanced Parentheses** | A sequence where every opening delimiter is matched with its correct closing partner in proper nested order. |
| **Monotonic Stack** | A stack whose elements are maintained in strictly ascending or strictly descending order. |
| **Monotonic Decreasing Stack** | A stack where values decrease from bottom to top; useful for finding the Next Greater Element. |
| **Next Greater Element (NGE)** | For each element in an array, the first value to its right that is strictly larger. |
| **Amortized $O(N)$ Analysis** | An analysis showing that although individual steps may pop multiple elements, every element is pushed and popped at most once across the entire run. |

---

## 1. The Balanced Parentheses Problem

Imagine you are developing a code editor or compiler parser. You must verify whether all brackets in a code file are properly paired and nested.

Consider these strings:
- `"({[]})"` $\to$ **Valid:** perfectly nested.
- `"(a + b) * [c - {d / 2}]"` $\to$ **Valid:** brackets are nested; mathematical tokens between them are ignored.
- `"([)]"` $\to$ **Invalid:** counts are equal, but delimiters overlap and close out of order.
- `"("` or `")"` $\to$ **Invalid:** missing matching partners.

### Why Simple Counting Fails
Beginners often attempt to count opening and closing brackets using counters (e.g., `round_count += 1`). This fails completely on strings like `"[(])"`. The counts match, but the square bracket cannot be closed until the inner round bracket closes first.

**Rule of Resolution:** *The most recently opened delimiter must be the first one closed.* This is the exact definition of **LIFO (Last-In, First-Out)**.

### The Algorithm
1. Define a mapping of closing brackets to their matching opening brackets: `{")": "(", "}": "{", "]": "["}`.
2. Maintain an empty stack.
3. Traverse the string character by character:
   - If the character is an **opening bracket** (`(`, `{`, `[`), push it onto the stack.
   - If the character is a **closing bracket** (`)`, `}`, `]`):
     - If the stack is empty, return `False` (unmatched closing bracket).
     - Pop the top element. If it does not match the expected opening bracket, return `False`.
   - If the character is a letter, digit, space, or operator, **skip it**.
4. When the loop ends, return `True` only if the stack is completely empty (no leftover open brackets).

### Python Implementation

```python
def is_valid(s: str) -> bool:
    """
    Validates that all brackets in s are balanced.
    Ignores non-bracket characters (letters, numbers, operators).
    Time Complexity: O(N)
    Space Complexity: O(N)
    """
    stack = []
    bracket_map = {")": "(", "}": "{", "]": "["}
    opening_brackets = set(bracket_map.values())

    for char in s:
        if char in opening_brackets:
            # Push opening bracket
            stack.append(char)
        elif char in bracket_map:
            # Closing bracket: check underflow and matching pair
            if not stack:
                return False
            top = stack.pop()
            if top != bracket_map[char]:
                return False
        # All other characters (letters, numbers, symbols) are safely skipped

    # Valid only if no open brackets remain unmatched
    return len(stack) == 0


# Tests
assert is_valid("({[]})") is True
assert is_valid("([)]") is False
assert is_valid("(a + b) * [c - {d / 2}]") is True  # Handles arithmetic/variable expressions!
assert is_valid("(((") is False
assert is_valid(")") is False
assert is_valid("print('hello')") is True
print("Balanced parentheses tests passed successfully!")
```

---

## 2. The Monotonic Stack Pattern

Suppose you have an array of numbers and need to find the **Next Greater Element** for every position. 

A naive approach checks every item to the right with an inner loop, taking slow **$O(N^2)$** time. To optimize this to **$O(N)$ linear time**, we use a **Monotonic Stack**.

### What is a Monotonic Stack?
A Monotonic Stack is a regular stack where elements are deliberately kept in a **strictly monotonic order** (either always increasing or always decreasing from bottom to top).

```text
Monotonic Decreasing Stack (Bottom to Top):
Values: [50, 30, 20, 10]  <-- Top is 10 (smallest)
```

Whenever a new element would break the monotonic property, we repeatedly **pop** existing elements off the stack until the property is restored, then push the new element.

### Why is Monotonic Stack $O(N)$ Overall?
Even though there is a `while` loop inside the `for` loop, the algorithm is **$O(N)$ amortized time**:
- Each array element is pushed onto the stack **exactly once**.
- Each element is popped from the stack **at most once**.
- Across the entire execution of an array of length $N$, at most $N$ pushes and $N$ pops can ever occur ($2N$ operations total). Therefore, the overall time complexity is strictly $O(N)$.

---

## 3. Worked Example: Next Greater Element (NGE)

### Problem Statement
Given an array `nums`, find the first greater element to the right of each element. If no greater element exists to its right, output `-1` for that position.

**Example:**
- Input: `nums = [2, 1, 2, 4, 3]`
- Output: `[4, 2, 4, -1, -1]`
  - For `2` at index 0: next greater is `4`
  - For `1` at index 1: next greater is `2`
  - For `2` at index 2: next greater is `4`
  - For `4` at index 3: no greater element exists $\to -1$
  - For `3` at index 4: no element to the right $\to -1$

### Monotonic Stack Strategy
We traverse the array and maintain a stack of **indices** whose next greater element has not yet been found. The values at those indices form a **monotonic decreasing sequence** on the stack:

1. Initialize `result = [-1] * len(nums)` and `stack = []`.
2. For each index `i` and value `num = nums[i]`:
   - While `stack` is not empty and `num > nums[stack[-1]]`:
     - The current number `num` is the next greater element for the index sitting on top of the stack!
     - `prev_index = stack.pop()`
     - `result[prev_index] = num`
   - Push current index `i` onto `stack`.
3. Return `result`.

### Step-by-Step Trace for `[2, 1, 2, 4, 3]`

| Step | Current `i`, `nums[i]` | Stack Before (Indices) | Condition `nums[i] > nums[stack[-1]]` | Action Taken | Result Array |
|---|---|---|---|---|---|
| 0 | `i=0, val=2` | `[]` | False (empty) | Push `0` | `[-1, -1, -1, -1, -1]` |
| 1 | `i=1, val=1` | `[0]` | `1 > 2` (False) | Push `1` | `[-1, -1, -1, -1, -1]` |
| 2 | `i=2, val=2` | `[0, 1]` | `2 > nums[1]=1` (True) | Pop `1`, `result[1]=2` | `[-1, 2, -1, -1, -1]` |
|   |                  | `[0]` | `2 > nums[0]=2` (False) | Push `2` | `[-1, 2, -1, -1, -1]` |
| 3 | `i=3, val=4` | `[0, 2]` | `4 > nums[2]=2` (True) | Pop `2`, `result[2]=4` | `[-1, 2, 4, -1, -1]` |
|   |                  | `[0]` | `4 > nums[0]=2` (True) | Pop `0`, `result[0]=4` | `[4, 2, 4, -1, -1]` |
|   |                  | `[]` | Empty | Push `3` | `[4, 2, 4, -1, -1]` |
| 4 | `i=4, val=3` | `[3]` | `3 > nums[3]=4` (False) | Push `4` | `[4, 2, 4, -1, -1]` |

End of loop: remaining indices on stack (`[3, 4]`) keep their initial value `-1`. Final answer: `[4, 2, 4, -1, -1]`.

### Python Implementation

```python
def next_greater_element(nums: list[int]) -> list[int]:
    """
    Finds the next greater element for each item in nums.
    Returns a list of equal length with the next greater values (or -1).
    Time Complexity: O(N)
    Space Complexity: O(N)
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # Stores indices of elements waiting for a greater value

    for i in range(n):
        current_val = nums[i]
        # While current value is greater than the value at stack's top index
        while stack and current_val > nums[stack[-1]]:
            resolved_index = stack.pop()
            result[resolved_index] = current_val
        
        # Push current index onto the monotonic decreasing stack
        stack.append(i)

    return result


# Test cases
assert next_greater_element([2, 1, 2, 4, 3]) == [4, 2, 4, -1, -1]
assert next_greater_element([4, 3, 2, 1]) == [-1, -1, -1, -1]  # Strictly decreasing
assert next_greater_element([1, 2, 3, 4]) == [2, 3, 4, -1]      # Strictly increasing
print("Next Greater Element algorithm executed successfully!")
```

---

## Common Mistakes

- **Pushing non-bracket characters:** Pushing identifiers, numbers, or math operators onto the bracket stack causes valid code like `"(a + b)"` to fail matching. Only push recognized opening bracket characters.
- **Forgetting to check `if not stack` before pop:** Calling `stack.pop()` when encountering a closing bracket without verifying whether the stack has elements will crash with an `IndexError` on strings like `")"`.
- **Storing values instead of indices in Monotonic Stack:** If you push raw values onto the monotonic stack, you cannot update the correct position in the output array when duplicate values exist. Storing **indices** (`i`) allows direct access to both `nums[i]` and `result[i]`.
- **Assuming nested while loop means $O(N^2)$:** Do not misclassify monotonic stack algorithms as quadratic. Because each item enters and exits the stack once, total inner iterations across the entire loop sum to at most $N$.

---

## Key Takeaway

Stacks excel whenever sequence processing requires recent items to be handled first:
- **Balanced Parentheses** uses a stack to match every closing bracket with its most recent open partner, running in $O(N)$ time while ignoring non-bracket symbols.
- **Monotonic Stacks** maintain elements in sorted order to find nearest smaller or larger neighbors in amortized **$O(N)$ time**, replacing brute-force nested iterations.

---

## References

- [LeetCode 20: Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
- [LeetCode 496: Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/)
- [GeeksforGeeks: Next Greater Element using Stack](https://www.geeksforgeeks.org/next-greater-element/)
