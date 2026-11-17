# Backtracking

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define **Backtracking** as a systematic depth-first search strategy across combinatorial state spaces.
- Execute the standard three-step backtracking engine: **Choose**, **Explore**, and **Un-choose (Backtrack)**.
- Implement the **Subsets (Power Set)** problem by traversing decision trees with include/exclude logic.
- Implement **Permutations** using a boolean array to track used positions, correctly handling duplicate and repeated characters.
- Solve the classic **N-Queens-Lite (4-Queens on a 4x4 board)** problem using coordinate sets for $O(1)$ constraint validation.
- Avoid common backtracking bugs, including mutating shared path references and forgetting state rollback.

---

## Overview

The final recursive pattern we study in this module is **Backtracking**. 

Backtracking is a specialized form of Tree Recursion used when an algorithm must systematically explore possible combinations or paths to find one or all solutions (such as navigating a maze, generating combinations, or solving Sudoku). 

Unlike a brute-force search that blindly generates every possibility to completion, a backtracking algorithm builds candidates incrementally. The moment it detects that the current partial candidate cannot possibly lead to a valid solution, it **prunes** that branch, steps backward ("backtracks"), and tries the next candidate.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Backtracking** | An algorithmic technique that builds solutions incrementally and abandons (backtracks from) candidate branches that fail constraints. |
| **State Space Tree** | A tree representing all possible states and choices explored during a backtracking search. |
| **Pruning** | Halting recursion early along an invalid branch to avoid wasting operations on fruitless sub-trees. |
| **Choose - Explore - Un-choose** | The standard 3-phase template governing backtracking state transitions. |
| **Subset (Power Set)** | Any selection of 0 or more elements from a set, resulting in $2^N$ total combinations. |
| **Permutation** | An ordered arrangement of elements from a set, resulting in $N!$ total arrangements for distinct items. |

---

## 1. What is Backtracking?

Imagine navigating a physical maze:
1. You arrive at an intersection with three pathways: Left, Straight, and Right.
2. You **Choose** to proceed down the Left corridor.
3. After walking a short distance, you encounter a solid brick wall (a dead end).
4. Rather than remaining trapped at the dead end, you step backward to the intersection, **Undo** your previous choice, and explore the Straight corridor instead.

```text
                     [ Intersection ]
                      /      |      \
                  Choose   Choose   Choose
                  Left    Straight  Right
                  /          |         \
              [Dead End]   [Goal!]   [Unvisited]
                 │
             Backtrack! (Undo choice, return to parent)
```

In software, backtracking operates by maintaining a dynamic trial path. When a path reaches a solution or violates a problem constraint, the algorithm un-does the most recent modification and evaluates the next sibling choice.

### The Standard Three-Step Template

Every backtracking function follows this fundamental pattern inside a recursive loop:

```python
def backtrack(current_path, options):
    if is_solution(current_path):
        record_solution(current_path)
        return

    for choice in options:
        if is_valid(choice, current_path):
            # 1. CHOOSE: Apply decision to current path
            current_path.append(choice)

            # 2. EXPLORE: Recurse into the new state
            backtrack(current_path, remaining_options)

            # 3. UN-CHOOSE: Roll back the decision (Backtrack)
            current_path.pop()
```

---

## 2. Worked Example 1: Generating Subsets (Power Set)

### Problem Statement
Given an integer array `nums` of unique elements, return all possible subsets (the power set). A set of $N$ elements has exactly $2^N$ subsets.

**Example:**
- Input: `nums = [1, 2, 3]`
- Output: `[[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]`

### Algorithmic Strategy
At each recursive step starting from index `start`:
1. Every state reached in the recursion tree represents a valid subset, so we append a copy of `current_path` to `results`.
2. Iterate `i` from `start` to `len(nums) - 1`:
   - **Choose:** Add `nums[i]` to `current_path`.
   - **Explore:** Recurse with `i + 1` so future elements must appear after the current element (preventing duplicate combinations).
   - **Un-choose:** Remove `nums[i]` from `current_path` with `.pop()`.

```python
def subsets(nums: list[int]) -> list[list[int]]:
    """
    Generates all subsets (power set) of nums.
    Time Complexity: O(N * 2^N) - 2^N subsets, each copied in O(N).
    Space Complexity: O(N) auxiliary recursion stack space.
    """
    results = []

    def backtrack(start: int, current_path: list[int]):
        # Every node in the decision tree is a valid subset
        results.append(list(current_path))

        for i in range(start, len(nums)):
            # 1. CHOOSE
            current_path.append(nums[i])
            # 2. EXPLORE
            backtrack(i + 1, current_path)
            # 3. UN-CHOOSE
            current_path.pop()

    backtrack(0, [])
    return results


# Verification
sample_subsets = subsets([1, 2, 3])
assert len(sample_subsets) == 8  # 2^3 = 8
assert [] in sample_subsets
assert [1, 2, 3] in sample_subsets
assert [1, 3] in sample_subsets
print(f"Generated all {len(sample_subsets)} subsets successfully!")
```

---

## 3. Worked Example 2: Permutations with Position Tracking

### The Bug with `if letter in current_path:`
Beginners often write permutation checks using `if letter in current_path: continue`. This naive check fails when strings contain repeated letters (e.g. `"AAB"`). 

When inspecting the second `'A'`, the code sees that `'A'` is already inside `current_path`, mistakenly skips it, and fails to generate any permutations!

### The Correct Strategy: Boolean Position Tracking
To correctly handle all inputs, we track **indices** using a boolean array `used = [False] * len(text)`:

1. Maintain `used` where `used[i] == True` indicates that index `i` is currently in the candidate path.
2. In the loop, check `if used[i]: continue`.
3. To avoid duplicate duplicate words when identical characters exist, sort the characters first and skip duplicate siblings: `if i > 0 and text[i] == text[i - 1] and not used[i - 1]: continue`.

```python
def get_permutations(text: str) -> list[str]:
    """
    Generates all unique permutations of text.
    Handles duplicate characters correctly using boolean index tracking.
    Time Complexity: O(N * N!)
    Space Complexity: O(N) auxiliary space.
    """
    chars = sorted(list(text))  # Sort to group duplicate characters together
    n = len(chars)
    results = []
    used = [False] * n

    def backtrack(current_path: list[str]):
        # Base Case: word is complete
        if len(current_path) == n:
            results.append("".join(current_path))
            return

        for i in range(n):
            # Skip if this specific index is already used in the current path
            if used[i]:
                continue

            # Skip duplicate characters at the same tree level
            if i > 0 and chars[i] == chars[i - 1] and not used[i - 1]:
                continue

            # 1. CHOOSE
            used[i] = True
            current_path.append(chars[i])

            # 2. EXPLORE
            backtrack(current_path)

            # 3. UN-CHOOSE
            current_path.pop()
            used[i] = False

    backtrack([])
    return results


# Verification
assert get_permutations("AB") == ["AB", "BA"]
# "AAB" has 3 unique permutations: AAB, ABA, BAA
assert get_permutations("AAB") == ["AAB", "ABA", "BAA"]
print("Permutations with boolean position tracking passed all assertions!")
```

---

## 4. Worked Example 3: N-Queens-Lite (4-Queens on a 4x4 Board)

### Problem Statement
Place 4 non-attacking queens on a $4 \times 4$ chessboard such that no two queens share the same row, column, or diagonal.

```text
    0   1   2   3
  ┌───┬───┬───┬───┐
0 │ . │ Q │ . │ . │  (Queen at row 0, col 1)
  ├───┼───┼───┼───┤
1 │ . │ . │ . │ Q │  (Queen at row 1, col 3)
  ├───┼───┼───┼───┤
2 │ Q │ . │ . │ . │  (Queen at row 2, col 0)
  ├───┼───┼───┼───┤
3 │ . │ . │ Q │ . │  (Queen at row 3, col 2)
  └───┴───┴───┴───┘
```

### Algorithmic Strategy
Because every queen must occupy a distinct row, we place queens row by row (`r = 0, 1, 2, 3`):
1. For row `r`, iterate through columns `c = 0, 1, 2, 3`.
2. A square `(r, c)` is under attack if:
   - Column `c` is occupied: `c in cols`
   - Positive diagonal is occupied: `(r + c) in pos_diag` (along `/`, $r + c$ is constant)
   - Negative diagonal is occupied: `(r - c) in neg_diag` (along `\`, $r - c$ is constant)
3. If safe:
   - **Choose:** Add `c`, `r + c`, and `r - c` to their respective sets; record position.
   - **Explore:** Recurse to row `r + 1`.
   - **Un-choose:** Remove `c`, `r + c`, and `r - c` from sets; remove queen.
4. **Base Case:** When `r == 4`, all 4 queens are safely placed! Record board configuration.

```python
def solve_4_queens() -> list[list[str]]:
    """
    Finds all valid configurations for the 4-Queens problem on a 4x4 board.
    Returns board representations as lists of strings.
    """
    N = 4
    results = []
    cols = set()
    pos_diag = set()  # (row + col)
    neg_diag = set()  # (row - col)
    board = [["."] * N for _ in range(N)]

    def backtrack(r: int):
        # Base Case: all 4 queens placed successfully
        if r == N:
            results.append(["".join(row) for row in board])
            return

        for c in range(N):
            # Check attack constraints
            if c in cols or (r + c) in pos_diag or (r - c) in neg_diag:
                continue

            # 1. CHOOSE
            cols.add(c)
            pos_diag.add(r + c)
            neg_diag.add(r - c)
            board[r][c] = "Q"

            # 2. EXPLORE
            backtrack(r + 1)

            # 3. UN-CHOOSE
            board[r][c] = "."
            cols.remove(c)
            pos_diag.remove(r + c)
            neg_diag.remove(r - c)

    backtrack(0)
    return results


# Verification
solutions = solve_4_queens()
assert len(solutions) == 2  # The 4x4 board has exactly 2 distinct solutions
print(f"4-Queens solved successfully! Found {len(solutions)} distinct boards:")
for idx, sol in enumerate(solutions, 1):
    print(f"\nSolution {idx}:")
    for row in sol:
        print(row)
```
```text
4-Queens solved successfully! Found 2 distinct boards:

Solution 1:
.Q..
...Q
Q...
..Q.

Solution 2:
..Q.
Q...
...Q
.Q..
```

---

## Common Mistakes

- **Appending a Reference Instead of a Copy:** Writing `results.append(current_path)` in Python appends a mutable reference. When future backtracking calls run `.pop()`, the elements inside `results` will also be mutated and emptied! Always write `results.append(list(current_path))` or `results.append("".join(current_path))`.
- **Forgetting to Un-choose:** If you omit the cleanup step (`current_path.pop()` or resetting `used[i] = False`), residual choices from dead-end branches corrupt future search paths.
- **Using Value Checks Instead of Index Tracking:** Checking `if item in current_path` breaks on inputs with duplicate characters or identical values. Use boolean arrays or index sets to track visited positions unambiguously.

---

## Key Takeaway

**Backtracking** systematically traverses combinatorial search spaces using a three-phase loop: **Choose, Explore, and Un-choose**. By pruning invalid candidates early and cleanly reverting state modifications after recursive returns, backtracking efficiently solves permutations, subsets, and constraint satisfaction problems like N-Queens.

---

## References

- [GeeksforGeeks: Backtracking Algorithms](https://www.geeksforgeeks.org/backtracking-algorithms/)
- [LeetCode 78: Subsets](https://leetcode.com/problems/subsets/)
- [LeetCode 46: Permutations](https://leetcode.com/problems/permutations/)
- [LeetCode 51: N-Queens](https://leetcode.com/problems/n-queens/)
