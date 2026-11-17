# 2D Arrays and Matrices

---

## Learning Objectives

By the end of this topic, you will be able to:

- Recap the structure of **2D arrays (matrices)** in Python as lists of list references.
- Diagnose and avoid the **`[[0] * cols] * rows` shallow-copy trap** where every row references the exact same list in memory.
- Safely initialize rectangular matrices of arbitrary dimensions using list comprehensions.
- Execute systematic **row-major matrix traversals** to compute row sums and column sums in $O(R \times C)$ time.
- Implement **matrix transposition** to convert an $R \times C$ matrix into a $C \times R$ matrix.

---

## Overview

In Semester 1 (Week 6), you were introduced to 2D lists for storing grid data like tables and game boards. Now in DSA, we treat the 2D array (or **Matrix**) through the lens of memory allocation, pointer aliasing, and asymptotic traversal complexity.

Working with multidimensional data introduces subtle traps in Python—most notably, unintentional reference sharing during grid creation that can cause difficult bugs. 

In this lesson, we conduct a focused recap of matrix mechanics, dismantle the classic list multiplication trap, and implement core matrix operations including row/column reductions and transposition.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Matrix (2D Array)** | A rectangular grid of data elements arranged in $R$ rows and $C$ columns, represented in Python as a list of lists. |
| **Row-Major Order** | Traversing a matrix row by row: visiting all columns of row 0, then all columns of row 1, and so on. |
| **Reference Sharing (Aliasing)** | A bug where multiple outer list indices point to the exact same list object in memory. |
| **Matrix Transposition** | Flipping a matrix over its main diagonal, switching row and column indices ($M^T[c][r] = M[r][c]$). |

---

## 1. Quick Recap: 2D Lists in Python

A matrix is an outer list containing $R$ inner lists, where each inner list represents a row of length $C$:

```python
grid = [
    [10, 20, 30],
    [40, 50, 60]
]

rows = len(grid)        # 2 rows
cols = len(grid[0])     # 3 columns
```

* Elements are accessed using **`matrix[row][col]`** (row index vertical first, column index horizontal second).
* Both rows and columns are 0-indexed: `grid[1][2]` accesses row 1, column 2 (value `60`).

---

## 2. The Critical Trap: `[[0] * cols] * rows`

A very common bug in Python occurs when students attempt to create an empty $R \times C$ matrix using the multiplication operator:

```python
# THE DANGEROUS TRAP:
rows, cols = 3, 3
bad_matrix = [[0] * cols] * rows

# Now let's modify only the top-left corner:
bad_matrix[0][0] = 99
print(bad_matrix)
```
### What Prints:
```text
[[99, 0, 0], [99, 0, 0], [99, 0, 0]]
```

### Why Did All Three Rows Change?
The inner `[0] * cols` creates **one single list** in memory: `[0, 0, 0]`.
When you multiply that list by `* rows`, Python **does not create 3 independent rows**. Instead, it creates an outer list that holds **3 references pointing to the exact same inner list**:

```text
bad_matrix:
[ row 0 ] ──┐
[ row 1 ] ──┼──► [ 0, 0, 0 ]  (A single shared list in RAM!)
[ row 2 ] ──┘
```
Modifying `bad_matrix[0][0]` mutates the single shared list, which reflects across every single row!

### The Correct Fix: Use a List Comprehension
To guarantee that each row is an independent, distinct list allocated separately in memory, use a list comprehension:

```python
# THE CORRECT PATTERN:
rows, cols = 3, 3
good_matrix = [[0] * cols for _ in range(rows)]

good_matrix[0][0] = 99
print(good_matrix)
```
```text
[[99, 0, 0], [0, 0, 0], [0, 0, 0]]
```

---

## 3. Matrix Traversal: Row Sums and Column Sums

To process a matrix containing $R$ rows and $C$ columns, we use a nested loop running in **$O(R \times C)$ Time Complexity**:

```python
def compute_matrix_sums(matrix):
    rows = len(matrix)
    cols = len(matrix[0])
    
    # 1. Row Sums: Iterate row by row
    row_sums = []
    for r in range(rows):
        current_sum = 0
        for c in range(cols):
            current_sum += matrix[r][c]
        row_sums.append(current_sum)
        
    # 2. Column Sums: Iterate column by column
    col_sums = []
    for c in range(cols):
        current_sum = 0
        for r in range(rows):
            current_sum += matrix[r][c]
        col_sums.append(current_sum)
        
    return row_sums, col_sums

# Verification
sample = [
    [1, 2, 3],
    [4, 5, 6]
]
r_sums, c_sums = compute_matrix_sums(sample)
assert r_sums == [6, 15]      # [1+2+3, 4+5+6]
assert c_sums == [5, 7, 9]     # [1+4, 2+5, 3+6]
print("Row and Column sums verified!")
```
```text
Row and Column sums verified!
```

---

## 4. Matrix Transposition ($R \times C \to C \times R$)

**Transposing** a matrix interchanges its rows and columns: element at row $r$, column $c$ moves to row $c$, column $r$:

```text
Original (2 x 3):         Transposed (3 x 2):
[ 1,  2,  3 ]             [ 1,  4 ]
[ 4,  5,  6 ]     ──►     [ 2,  5 ]
                          [ 3,  6 ]
```

```python
def transpose_matrix(matrix):
    rows = len(matrix)
    cols = len(matrix[0])
    
    # Initialize a new matrix with dimensions C x R
    transposed = [[0] * rows for _ in range(cols)]
    
    for r in range(rows):
        for c in range(cols):
            transposed[c][r] = matrix[r][c]
            
    return transposed

# Verification
original = [
    [1, 2, 3],
    [4, 5, 6]
]
expected = [
    [1, 4],
    [2, 5],
    [3, 6]
]
assert transpose_matrix(original) == expected
print("Matrix transposition verified!")
```
```text
Matrix transposition verified!
```
* **Time Complexity:** $O(R \times C)$ (Visits all cells once).
* **Auxiliary Space:** $O(R \times C)$ (Allocates the transposed result matrix).

---

## Try it Yourself

**Scenario:** Given an $N \times N$ square matrix, compute the sum of the **main diagonal** (elements where `r == c`).

```python
def main_diagonal_sum(matrix):
    n = len(matrix)
    total = 0
    # Optimize: A single loop is sufficient!
    for i in range(n):
        total += matrix[i][i]
    return total

square = [
    [5, 1, 9],
    [3, 7, 2],
    [8, 4, 6]
]

# 5 + 7 + 6 = 18
assert main_diagonal_sum(square) == 18
print("Main diagonal sum verified!")
```
```text
Main diagonal sum verified!
```

*Note:* Because the main diagonal only has $N$ elements, scanning `matrix[i][i]` with a single loop takes **$O(N)$ time**, rather than a full nested $O(N^2)$ traversal!

---

## Common Mistakes

- **Using `[[0] * C] * R` to Initialize Grids:** This copies the reference to the same row $R$ times. Always use a list comprehension `[[0] * C for _ in range(R)]`.
- **Mixing Up Row and Column Dimensions:** Writing `rows = len(matrix[0])` and `cols = len(matrix)`. The outer list length is the number of rows; the inner list length is the number of columns.
- **Transposing Non-Square Matrices In-Place:** You cannot transpose a non-square matrix ($2 \times 3 \to 3 \times 2$) in-place within the same list because its outer and inner dimensions must change.

---

## Key Takeaway

In Python, a 2D matrix is an array of list references. Initializing grids with `[[0] * cols] * rows` creates a dangerous reference aliasing bug; grids must always be allocated using list comprehensions. Traversing an $R \times C$ matrix runs in $O(R \times C)$ time, while operations like transposition systematically swap row and column indices ($M^T[c][r] = M[r][c]$).

---

## References

- [Python Documentation: Nested List Comprehensions](https://docs.python.org/3/tutorial/datastructures.html#nested-list-comprehensions)
- [GeeksforGeeks: Matrix Transposition](https://www.geeksforgeeks.org/program-to-find-transpose-of-a-matrix/)
