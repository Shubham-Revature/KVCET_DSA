# Core Array Techniques

---

## Learning Objectives

By the end of this topic, you will be able to:

- Evaluate **in-place vs. out-of-place algorithms** as an engineering trade-off between memory conservation ($O(1)$) and data immutability ($O(N)$).
- Implement array rotation using two distinct techniques: **out-of-place slicing** ($O(N)$ space) and **in-place three reversals** ($O(1)$ space).
- Remove duplicates from a sorted array in-place using a single scan write-index loop in $O(N)$ time and $O(1)$ space.
- Merge two sorted arrays into a new combined sorted array using simple index tracking loops in $O(N + M)$ time.
- Construct a **Prefix Sum array with a leading zero** and implement an $O(1)$ `range_sum` query function that cleanly handles range queries starting at index 0.

---

## Overview

Mastering arrays requires more than knowing how to loop through them or calling built-in library methods. In technical interviews and real-world system design, engineers must manipulate arrays directly to achieve strict performance targets.

In this lesson, we master foundational array problem-solving patterns: comparing in-place versus out-of-place trade-offs, rotating arrays, deduplicating sorted lists, merging sorted collections, and answering range queries in instant $O(1)$ time using zero-padded prefix sums.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **In-Place Modification** | Transforming the input collection directly using $O(1)$ auxiliary memory, without allocating duplicate arrays. |
| **Out-of-Place Modification** | Creating and returning a brand new collection, preserving the original input unchanged while consuming $O(N)$ memory. |
| **Prefix Sum Array** | An auxiliary array where each index $i$ stores the cumulative sum of elements up to that point. |
| **Leading Zero Padding** | Initializing a prefix array with `prefix[0] = 0` (length $N + 1$) to eliminate edge-case checks when querying ranges starting at index 0. |

---

## 1. In-Place vs. Out-of-Place: An Engineering Trade-Off

Beginners often ask whether in-place algorithms are "better" than out-of-place algorithms. The answer is that neither is universally superior; they represent an **engineering trade-off**:

| Dimension | In-Place Modification | Out-of-Place Allocation |
|---|---|---|
| **Memory Footprint** | Minimal: runs in **$O(1)$ Auxiliary Space**. | Higher: requires **$O(N)$ Auxiliary Space**. |
| **Data Safety** | Mutates original data; side effects can cause bugs if other parts of the system are using the original array. | Pure: original array remains immutable and unaltered; prevents side effects. |
| **Concurrency** | Dangerous in multi-threaded systems (race conditions). | Thread-safe: threads read immutable copies. |
| **Best Used When** | Working in embedded/memory-constrained environments or with massive arrays ($N = 10^7$). | Writing functional pipelines where data immutability and predictability are prioritized. |

---

## 2. Lab Worked Example 1: Array Rotation by $k$ Positions

> **Problem:** Given an array `nums`, rotate the array to the right by $k$ steps. 
> For example, rotating `[1, 2, 3, 4, 5]` by $k = 2$ yields `[4, 5, 1, 2, 3]`.

### Approach A: Out-of-Place Slicing
We take the last $k$ elements and concatenate them in front of the remaining elements:

```python
def rotate_slicing(nums, k):
    if not nums:
        return nums
    k = k % len(nums)
    # Slices create copies in memory
    return nums[-k:] + nums[:-k] if k != 0 else nums[:]

assert rotate_slicing([1, 2, 3, 4, 5], 2) == [4, 5, 1, 2, 3]
```
* **Time Complexity:** $O(N)$
* **Auxiliary Space:** $O(N)$ (Allocates new lists for the slices and the concatenated result).

### Approach B: In-Place with Three Reversals
We can achieve the exact same rotation in **$O(1)$ auxiliary space** using the famous **Three Reversals Algorithm**:
1. Reverse the entire array.
2. Reverse the first $k$ elements.
3. Reverse the remaining $N - k$ elements.

```text
Original:             [1, 2, 3, 4, 5], k = 2
1. Reverse All:       [5, 4, 3, 2, 1]
2. Reverse First k:   [4, 5, 3, 2, 1]   (Reversed indices 0 to 1)
3. Reverse Remaining: [4, 5, 1, 2, 3]   (Reversed indices 2 to 4) -> DONE!
```

```python
def reverse_range(arr, start, end):
    while start < end:
        arr[start], arr[end] = arr[end], arr[start]
        start += 1
        end -= 1

def rotate_in_place(nums, k):
    n = len(nums)
    if n == 0:
        return nums
    k = k % n
    
    # Step 1: Reverse entire list
    reverse_range(nums, 0, n - 1)
    # Step 2: Reverse first k elements
    reverse_range(nums, 0, k - 1)
    # Step 3: Reverse the remaining n - k elements
    reverse_range(nums, k, n - 1)
    return nums

sample = [1, 2, 3, 4, 5]
rotate_in_place(sample, 2)
assert sample == [4, 5, 1, 2, 3]
print("In-place rotation verified!")
```
* **Time Complexity:** $O(N)$
* **Auxiliary Space:** Strictly **$O(1)$** (Zero new lists allocated).

---

## 3. Lab Worked Example 2: Remove Duplicates from Sorted Array In-Place

> **Problem:** Given an array sorted in non-decreasing order, remove duplicates **in-place** such that each unique element appears only once. Return the number of unique elements.

Because the array is already sorted, all duplicates are grouped adjacently. We use a `write_index` to overwrite duplicates as we scan:

```python
def remove_duplicates(nums):
    if not nums:
        return 0
        
    write_index = 1  # Index where the next unique item should be placed
    
    for i in range(1, len(nums)):
        # If current element differs from the last unique element recorded
        if nums[i] != nums[write_index - 1]:
            nums[write_index] = nums[i]
            write_index += 1
            
    return write_index

# Test
nums = [1, 1, 2, 2, 2, 3, 4, 4]
k = remove_duplicates(nums)
assert k == 4
assert nums[:k] == [1, 2, 3, 4]
print("Deduplication in-place verified!")
```
* **Time Complexity:** $O(N)$ (Single linear scan).
* **Auxiliary Space:** $O(1)$ (Direct in-place array mutation).

---

## 4. Lab Worked Example 3: Merge Two Sorted Arrays

> **Problem:** Given two sorted lists `arr1` and `arr2`, merge them into a single sorted list.

Instead of concatenating and sorting ($O((N + M) \log(N + M))$), we take advantage of the fact that both lists are already sorted. We maintain two index counters and advance the smaller value on each step:

```python
def merge_sorted_arrays(arr1, arr2):
    merged = []
    i = 0
    j = 0
    
    # Compare elements from both lists
    while i < len(arr1) and j < len(arr2):
        if arr1[i] <= arr2[j]:
            merged.append(arr1[i])
            i += 1
        else:
            merged.append(arr2[j])
            j += 1
            
    # Append any remaining elements
    while i < len(arr1):
        merged.append(arr1[i])
        i += 1
    while j < len(arr2):
        merged.append(arr2[j])
        j += 1
        
    return merged

# Test
assert merge_sorted_arrays([1, 3, 5], [2, 4, 6, 7]) == [1, 2, 3, 4, 5, 6, 7]
print("Sorted merge verified!")
```
* **Time Complexity:** $O(N + M)$ (Each element is visited exactly once).
* **Auxiliary Space:** $O(N + M)$ (Allocating the merged list).

---

## 5. Prefix Sums with a Leading Zero

A common task is computing the sum of elements within an index range `[left, right]` across thousands of repeated queries.

Calculating the sum with a loop takes $O(N)$ per query ($O(Q \times N)$ total). Using a **Prefix Sum Array**, we pre-calculate cumulative totals in $O(N)$ time once, allowing every subsequent range query to finish in **$O(1)$ instant time**.

### The Pitfall Without a Leading Zero
If your prefix array does not include a leading zero, querying a range where `left = 0` requires a special condition because accessing `prefix[left - 1]` tries to access `prefix[-1]` (the last element in Python!), yielding a completely incorrect result!

### The Robust Solution: Prefix Array of Length $N + 1$ with Leading 0
We define `prefix` such that `prefix[0] = 0` and `prefix[i + 1] = prefix[i] + nums[i]`:

```text
Original nums:         [ 2,   4,   1,   5,   3 ]
Prefix Array (P):   [0,  2,   6,   7,  12,  15 ]
Index:               0   1    2    3    4    5
```

With this padding, the sum of any inclusive range `[left, right]` is uniformly:
$$\text{Sum}(left, right) = \text{prefix}[right + 1] - \text{prefix}[left]$$

```python
class PrefixSumArray:
    def __init__(self, nums):
        # Create array of size N + 1 with leading 0
        self.prefix = [0] * (len(nums) + 1)
        for i in range(len(nums)):
            self.prefix[i + 1] = self.prefix[i] + nums[i]
            
    def range_sum(self, left: int, right: int) -> int:
        """Returns the sum of nums[left ... right] inclusive in O(1) time."""
        return self.prefix[right + 1] - self.prefix[left]

# Test
data = [2, 4, 1, 5, 3]
psa = PrefixSumArray(data)

# Query range [0, 2] -> 2 + 4 + 1 = 7 (Notice left = 0 works cleanly!)
assert psa.range_sum(0, 2) == 7

# Query range [1, 3] -> 4 + 1 + 5 = 10
assert psa.range_sum(1, 3) == 10

# Query range [0, 4] -> 2 + 4 + 1 + 5 + 3 = 15
assert psa.range_sum(0, 4) == 15

print("Prefix sum with leading zero verified!")
```
```text
Prefix sum with leading zero verified!
```

---

## Try it Yourself

**Scenario:** You are given the array `scores = [10, 20, 30, 40, 50]`.
1. Construct the zero-padded prefix sum array manually.
2. Use the range sum formula to calculate the sum from index $0$ to index $3$ inclusive.

*Answer:*
1. Leading zero prefix array of length 6:
   $$\text{prefix} = [0, 10, 30, 60, 100, 150]$$
2. For range $[0, 3]$:
   $$\text{range\_sum}(0, 3) = \text{prefix}[3 + 1] - \text{prefix}[0] = \text{prefix}[4] - \text{prefix}[0] = 100 - 0 = \mathbf{100}$$
   Verification: $10 + 20 + 30 + 40 = 100$.

---

## Common Mistakes

- **Forgetting the Modulo in Array Rotation:** If $k > N$ (e.g. rotating 5 elements by $k = 12$), failing to compute `k = k % len(nums)` will cause index errors or wasted cycles.
- **Forgetting the Leading Zero in Prefix Sums:** Building a prefix array without `prefix[0] = 0` creates index out-of-range errors or requires messy `if left == 0:` branch checks.
- **Calling `.sort()` on Already-Sorted Lists:** Merging two sorted arrays by doing `arr1 + arr2` and calling `.sort()` takes $O((N+M) \log(N+M))$. Using linear merge takes $O(N + M)$.

---

## Key Takeaway

Core array manipulations emphasize algorithmic control over built-in convenience. Choosing between in-place and out-of-place execution is a deliberate trade-off between memory footprint ($O(1)$ vs $O(N)$) and data mutability. Techniques like the three-reversal rotation and write-index deduplication illustrate the power of in-place pointer manipulation. For query-heavy workloads, pre-computing a prefix sum array with a leading zero transforms repetitive range sums into instantaneous $O(1)$ operations.

---

## References

- [LeetCode 189: Rotate Array](https://leetcode.com/problems/rotate-array/)
- [LeetCode 26: Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
- [LeetCode 303: Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/)
