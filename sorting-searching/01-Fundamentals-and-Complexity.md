# 01 — Sorting and Searching Foundations

## 1. Sorting

Sorting rearranges elements according to an ordering rule, commonly ascending or descending.

Example: [5, 2, 8, 1] becomes [1, 2, 5, 8] in ascending order.

Sorting is often a preparation step for binary search, two pointers, greedy algorithms, duplicate removal, interval processing and kth-element problems.

## 2. Important sorting properties

| Property | Meaning |
|---|---|
| Stable | Equal-key elements preserve their original relative order |
| In-place | Uses O(1) or small auxiliary storage, depending on definition |
| Adaptive | Runs faster on some partially sorted inputs |
| Comparison sort | Uses comparisons to determine order |
| Non-comparison sort | Uses value range, digits or buckets instead of pairwise comparisons |

Examples:
- Insertion sort is stable and adaptive.
- Merge sort is stable but normally uses O(N) extra space for arrays.
- Heap sort is in-place and O(N log N), but not stable.
- Counting sort is non-comparison based and depends on the value range.

## 3. Sorting complexity

| Algorithm | Best | Average | Worst | Extra space |
|---|---:|---:|---:|---:|
| Bubble sort (optimized) | O(N) | O(N²) | O(N²) | O(1) |
| Selection sort | O(N²) | O(N²) | O(N²) | O(1) |
| Insertion sort | O(N) | O(N²) | O(N²) | O(1) |
| Merge sort | O(N log N) | O(N log N) | O(N log N) | O(N) |
| Quick sort | O(N log N) | O(N log N) expected | O(N²) | O(log N) expected recursion |
| Heap sort | O(N log N) | O(N log N) | O(N log N) | O(1) iterative |
| Counting sort | O(N + K) | O(N + K) | O(N + K) | O(N + K) |

K is the value-range size, not the number of input elements.

## 4. C# built-in sorting

~~~csharp
int[] nums = { 5, 2, 8, 1 };

Array.Sort(nums);
// nums = [1, 2, 5, 8]

Array.Sort(nums);
Array.Reverse(nums);
// nums = [8, 5, 2, 1]
~~~

For descending order with a comparer:

~~~csharp
Array.Sort(nums, (a, b) => b.CompareTo(a));
~~~

Do not write b - a as a general comparator: subtraction can overflow for extreme integer values.

Sort an array of objects by a key:

~~~csharp
Array.Sort(intervals, (a, b) =>
    a[0].CompareTo(b[0]));
~~~

## 5. Searching

- Linear search: works on unsorted data; O(N).
- Binary search: requires sorted data or a monotonic predicate; O(log N).
- Hash lookup: average O(1) for membership, but does not preserve sorted order.
- Two pointers: useful when data is sorted and the answer depends on a pair or range.

## 6. Binary search prerequisites

Before applying binary search, ask:
1. Is the array sorted in the required direction?
2. If not an array, is the feasibility condition monotonic?
3. What exactly is being searched: an index, a value, or the smallest feasible answer?
4. What is the loop invariant?
5. How do the pointers move while guaranteeing progress?

## 7. Core invariants

- Exact search: if target exists, it remains inside [left, right].
- Lower bound: answer remains in [left, right), and all indices before left are smaller than target.
- First feasible answer: answer remains in [left, right), with a monotonic feasibility predicate.

## 8. Practice prompt

Given a sorted array, return the index of target if present. Otherwise, return the index where target should be inserted to maintain sorted order.

This is Search Insert Position (#35). Solve it using both a linear scan and binary search, then compare complexity.
