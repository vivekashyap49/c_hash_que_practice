# 16 — PRA / IPA Practice and Mock Tests

These are original practice exercises built around common sorting and searching patterns. They are not claimed to be exact questions from a particular TCS assessment.

## Part A — Coding exercises

### P0: solve without looking at solutions

1. Implement bubble sort, selection sort and insertion sort.
2. Implement merge sort.
3. Implement binary search in an ascending array.
4. Return the insertion position of a target.
5. Find the first and last occurrence of a target.
6. Merge two sorted arrays.
7. Square a sorted array and return sorted squares.
8. Sort an array containing only 0, 1 and 2.
9. Find the kth largest element.
10. Count how many times a target appears in a sorted array.

### P1: strengthen your binary search

11. Search in a rotated sorted array.
12. Find the minimum in a rotated sorted array.
13. Find a peak element.
14. Search in a sorted matrix.
15. Search in a matrix whose rows and columns are sorted.
16. Find the minimum eating speed.
17. Find the minimum ship capacity.
18. Find the smallest divisor under a threshold.
19. Find the minimum days to make bouquets.
20. Split an array while minimizing its largest partition sum.

### P2: advanced practice

21. Find the median of two sorted arrays.
22. Find the kth smallest value in a sorted matrix.
23. Count inversions using merge sort.
24. Count reverse pairs.
25. Count smaller numbers after self.
26. Find maximum gap using buckets.
27. Find the kth smallest pair distance.
28. Find the maximum minimum distance for placing objects.
29. Find the kth smallest fraction.
30. Implement quickselect and compare it with sorting.

## Part B — Viva / theory questions

1. What is a stable sorting algorithm?
2. What does in-place sorting mean?
3. Why is insertion sort useful for nearly sorted input?
4. Why is selection sort generally not stable?
5. Why is merge sort O(N log N)?
6. What is the worst-case time complexity of quicksort?
7. What is quickselect used for?
8. What is the difference between lower bound and upper bound?
9. Why should binary search use a safe midpoint formula?
10. What is a monotonic predicate?
11. What does binary search on the answer mean?
12. Why can duplicates make rotated-array search O(N)?
13. How does staircase matrix search work?
14. Why does merge sort help count inversions?
15. Why is long needed in some pair comparisons?
16. What is coordinate compression?
17. What is a Fenwick tree?
18. Why does the median-of-two-arrays algorithm search the smaller array?
19. When is counting sort better than comparison sorting?
20. Why must each radix-sort digit pass be stable?

## Part C — MCQ mock test

**1. Binary search on a sorted array takes:**
- A. O(1)
- B. O(log N)
- C. O(N)
- D. O(N²)

**2. Lower bound returns:**
- A. Last index equal to target
- B. First index with value >= target
- C. First index with value > target
- D. Any matching index

**3. Upper bound returns:**
- A. First index with value > target
- B. First index with value >= target
- C. Last index in the array
- D. The target value

**4. Which sort is stable in the standard implementation taught here?**
- A. Selection sort
- B. Quick sort
- C. Merge sort
- D. Heap sort

**5. Worst-case quicksort time is:**
- A. O(1)
- B. O(log N)
- C. O(N log N)
- D. O(N²)

**6. Best-case insertion sort time on already sorted input is:**
- A. O(1)
- B. O(N)
- C. O(N log N)
- D. O(N²)

**7. Which sorting method is appropriate for a small bounded integer range?**
- A. Counting sort
- B. Binary search
- C. DFS
- D. Heap traversal

**8. In Merge Sorted Array, why do we fill from the back?**
- A. It makes sorting stable
- B. It avoids overwriting unprocessed values in the first array
- C. It reduces the array length
- D. It avoids comparisons

**9. In Search in Rotated Sorted Array with distinct values:**
- A. Both halves are always unsorted
- B. At least one half is sorted
- C. The array must be reversed first
- D. Binary search is impossible

**10. Binary search on the answer requires:**
- A. A hash table
- B. A monotonic feasibility predicate
- C. A linked list
- D. A random pivot

**11. In Koko Eating Bananas, the feasibility check asks whether:**
- A. The speed is prime
- B. Total hours at that speed are within h
- C. Every pile has equal size
- D. The piles are sorted

**12. When all three values nums[left], nums[mid] and nums[right] are equal in rotated-array search:**
- A. Return immediately
- B. Shrink the search boundaries
- C. Sort the array
- D. Multiply the values

**13. The median-of-two-sorted-arrays algorithm searches:**
- A. The larger array
- B. The smaller array
- C. Both arrays with nested loops
- D. Neither array

**14. An inversion is a pair i < j where:**
- A. nums[i] < nums[j]
- B. nums[i] == nums[j]
- C. nums[i] > nums[j]
- D. i == j

**15. Quickselect has expected time:**
- A. O(N)
- B. O(N log N)
- C. O(N²) always
- D. O(log N)

## Answer key

1. B
2. B
3. A
4. C
5. D
6. B
7. A
8. B
9. B
10. B
11. B
12. B
13. B
14. C
15. A

## Part D — 60-minute coding mock

| Section | Task | Time |
|---|---|---:|
| 1 | Binary search + insertion position | 10 min |
| 2 | First and last occurrence | 10 min |
| 3 | Merge two sorted arrays | 10 min |
| 4 | Search in rotated array | 10 min |
| 5 | Koko / ship capacity feasibility search | 15 min |
| 6 | Explain complexity and edge cases | 5 min |

## Self-evaluation

For each coding question, score yourself:
- 1 point: correct interpretation.
- 1 point: correct algorithm / invariant.
- 1 point: compiles and passes normal cases.
- 1 point: handles edge cases.
- 1 point: correct complexity explanation.

A solution copied from notes does not count as independent practice. Close the solution and reproduce it from memory.
