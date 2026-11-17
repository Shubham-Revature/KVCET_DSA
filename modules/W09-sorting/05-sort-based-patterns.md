# Sort-Based Algorithmic Patterns

---

## Learning Objectives

By the end of this topic, you will be able to:

- Recognize when sorting transforms an intractable combinatorial problem into an efficient $O(N \log N)$ linear-scan problem.
- Implement the classic **Merge Intervals** algorithm by sorting by start times.
- Explain why sorting by start time allows each new interval to be compared solely against the **last merged interval** in the output list.
- Implement the **Meeting Rooms / Minimum Conference Rooms** pattern using event sorting and two-pointer sweeps.
- Analyze the time and auxiliary space complexities of interval sorting techniques.

---

## Overview

In algorithmic problem solving, sorting is often not the end goal itself, but rather a powerful preprocessing step that simplifies problem structure.

When unsorted intervals, meetings, or coordinate pairs arrive in random order, checking for overlaps naively requires comparing every pair against every other pair, taking slow $O(N^2)$ time. 

By sorting the collection first (typically in $O(N \log N)$ time), we impose a sequential order. In this lesson, we study the two most pervasive sort-based patterns: **Merge Intervals** and **Meeting Room Scheduling**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Interval** | A range represented by start and end coordinates `[start, end]` where `start <= end`. |
| **Overlapping Intervals** | Two intervals `A` and `B` where `B.start <= A.end` (assuming `A.start <= B.start`). |
| **Sweep-Line Algorithm** | An algorithmic technique that conceptualizes events along a timeline and processes them in sorted chronological order. |
| **Last Merged Invariant** | In interval merging, the guarantee that a newly examined interval only needs comparison with the most recently added interval in the result list. |

---

## 1. Pattern 1: Merge Intervals

### Problem Statement
Given an array of intervals where $\text{intervals}[i] = [\text{start}_i, \text{end}_i]$, merge all overlapping intervals and return an array of the non-overlapping intervals that cover all the intervals in the input.

**Example 1:**
- Input: `[[1, 3], [2, 6], [8, 10], [15, 18]]`
- Output: `[[1, 6], [8, 10], [15, 18]]` (since `[1, 3]` and `[2, 6]` overlap into `[1, 6]`).

**Example 2 (Enclosure / Non-Adjacent Overlaps):**
- Input: `[[1, 10], [2, 3], [4, 8]]`
- Output: `[[1, 10]]` (both `[2, 3]` and `[4, 8]` fall completely inside `[1, 10]`).

---

### The Algorithmic Strategy

1. **Sort by Start Time:** Sort the intervals so that $\text{start}_0 \le \text{start}_1 \le \dots \le \text{start}_{N-1}$.
2. **Initialize Output:** Add the first interval to a `merged` list.
3. **Iterate Through the Rest:** For each interval `current = [start, end]`:
   - Inspect the **last merged interval** in our result: `last = merged[-1]`.
   - **Do they overlap?** Because intervals are sorted by start time, `current.start >= last.start`. Therefore, they overlap if and only if:
     $$\text{current.start} \le \text{last.end}$$
   - **If Overlapping:** Merge them by updating the end boundary:
     $$\text{last.end} = \max(\text{last.end}, \text{current.end})$$
   - **If Non-Overlapping:** Append `current` as a new independent interval to `merged`.

```text
Sorted Intervals:  [1, 10],  [2, 3],  [4, 8],  [12, 16]

Step 1: merged = [[1, 10]]
Step 2: Compare [2, 3] with last [1, 10]:
        2 <= 10 (Overlap!) -> last.end = max(10, 3) = 10 -> merged = [[1, 10]]
Step 3: Compare [4, 8] with last [1, 10]:
        4 <= 10 (Overlap!) -> last.end = max(10, 8) = 10 -> merged = [[1, 10]]
Step 4: Compare [12, 16] with last [1, 10]:
        12 > 10 (No overlap!) -> append -> merged = [[1, 10], [12, 16]]
```

> **Key Rule of Comparison:** It is not true that overlapping intervals only appear adjacent in the input list. As shown in Example 2, multiple subsequent intervals may be enclosed within one large preceding interval. However, because the list is sorted by start time, each interval **only needs to be compared against the last merged interval** in the output list.

### Python Implementation

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    """
    Merges all overlapping intervals.
    Time Complexity: O(N log N) due to initial sort.
    Space Complexity: O(N) auxiliary space for output and Timsort buffers.
    """
    if not intervals:
        return []

    # 1. Sort by start coordinate
    intervals.sort(key=lambda x: x[0])

    merged = [intervals[0]]

    for current in intervals[1:]:
        last = merged[-1]

        # Check if current interval overlaps with the last merged interval
        if current[0] <= last[1]:
            # Merge by extending the end to the maximum of both ends
            last[1] = max(last[1], current[1])
        else:
            # Disjoint interval; start a new merged segment
            merged.append(current)

    return merged


# Verification
assert merge_intervals([[1, 3], [2, 6], [8, 10], [15, 18]]) == [[1, 6], [8, 10], [15, 18]]
assert merge_intervals([[1, 10], [2, 3], [4, 8]]) == [[1, 10]]
assert merge_intervals([[1, 4], [4, 5]]) == [[1, 5]]  # Touching boundaries count as overlap
assert merge_intervals([]) == []
print("Merge Intervals assertions passed successfully!")
```

---

## 2. Pattern 2: Meeting Rooms (Sweep-Line Event Counting)

### Problem Statement
Given an array of meeting time intervals consisting of start and end times `[[s1, e1], [s2, e2], ...]`, find the **minimum number of conference rooms** required to host all meetings without conflicts.

**Example:**
- Input: `[[0, 30], [5, 10], [15, 20]]`
- Output: `2` (Meeting `[0, 30]` conflicts with both `[5, 10]` and `[15, 20]`, but `[5, 10]` and `[15, 20]` do not conflict with each other).

---

### The Chronological Sweep Strategy

Imagine standing at the door of the conference center with a clicker tracking occupied rooms:
- Whenever a meeting **starts**, room count increases by `+1`.
- Whenever a meeting **ends**, room count decreases by `-1`.
- The maximum count observed at any point in time is the minimum number of rooms needed!

1. Extract all `start` times into a sorted list `start_times`.
2. Extract all `end` times into a sorted list `end_times`.
3. Use two pointers (`s_ptr`, `e_ptr`) to simulate the passage of time:
   - If `start_times[s_ptr] < end_times[e_ptr]`: a new meeting started before the earliest meeting ended. Increment `active_rooms += 1` and advance `s_ptr += 1`.
   - Otherwise: a meeting finished. Decrement `active_rooms -= 1` and advance `e_ptr += 1`.
   - Track `max_rooms = max(max_rooms, active_rooms)`.

```python
def min_meeting_rooms(intervals: list[list[int]]) -> int:
    """
    Finds minimum conference rooms required using sorted chronological pointers.
    Time Complexity: O(N log N)
    Space Complexity: O(N)
    """
    if not intervals:
        return 0

    start_times = sorted([i[0] for i in intervals])
    end_times = sorted([i[1] for i in intervals])

    s_ptr = 0
    e_ptr = 0
    active_rooms = 0
    max_rooms = 0

    while s_ptr < len(intervals):
        if start_times[s_ptr] < end_times[e_ptr]:
            # A meeting started
            active_rooms += 1
            max_rooms = max(max_rooms, active_rooms)
            s_ptr += 1
        else:
            # A meeting ended
            active_rooms -= 1
            e_ptr += 1

    return max_rooms


# Verification
assert min_meeting_rooms([[0, 30], [5, 10], [15, 20]]) == 2
assert min_meeting_rooms([[7, 10], [2, 4]]) == 1
assert min_meeting_rooms([[1, 5], [2, 6], [3, 7], [4, 8]]) == 4
print("Meeting Rooms assertions passed successfully!")
```

---

## Common Mistakes

- **Assuming Overlaps Are Only Consecutive in the Raw List:** Trying to merge intervals without sorting first leads to undetected overlaps. Sorting by start time guarantees that any potential overlap must involve the most recently merged segment.
- **Forgetting `max(last.end, current.end)`:** If interval $B$ is completely enclosed inside interval $A$ (e.g. `[1, 10]` and `[2, 3]`), setting `last.end = current.end` would shrink the merged interval to `[1, 3]`. Always use `max(last[1], current[1])`.
- **Handling Simultaneous End and Start:** If meeting $A$ ends at time 10 and meeting $B$ starts at time 10, they can share the same room. Ensure the condition checks `start < end` rather than `start <= end` when advancing room counters.

---

## Key Takeaway

Sort-based patterns convert complex $O(N^2)$ interval pairing problems into **$O(N \log N)$ linear sweeps**. 
- In **Merge Intervals**, sorting by start time ensures that new intervals only need comparison against the **last merged interval** in the result list.
- In **Meeting Rooms**, sorting start and end boundaries chronologically allows a two-pointer sweep to calculate peak concurrent usage.

---

## References

- [LeetCode 56: Merge Intervals](https://leetcode.com/problems/merge-intervals/)
- [LeetCode 253: Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/)
- [GeeksforGeeks: Merge Overlapping Intervals](https://www.geeksforgeeks.org/merging-intervals/)
