# 12 — 40 Must-Do Sorting & Searching Questions

A curated placement roadmap. P0 first; P1 next; P2 only after the core patterns are clear. All 40 entries below are distinct problem IDs.

## P0 — Fundamentals (1–15)

| # | Problem | Pattern |
|---:|---|---|
| 1 | [Binary Search #704](https://leetcode.com/problems/binary-search/) | Exact binary search |
| 2 | [Search Insert Position #35](https://leetcode.com/problems/search-insert-position/) | Lower bound |
| 3 | [Find First and Last Position #34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | Lower + upper bound |
| 4 | [Merge Sorted Array #88](https://leetcode.com/problems/merge-sorted-array/) | Merge from the back |
| 5 | [Squares of a Sorted Array #977](https://leetcode.com/problems/squares-of-a-sorted-array/) | Two pointers |
| 6 | [Sort Colors #75](https://leetcode.com/problems/sort-colors/) | Dutch National Flag |
| 7 | [Sort an Array #912](https://leetcode.com/problems/sort-an-array/) | Sorting implementation |
| 8 | [Kth Largest Element #215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Quickselect / heap |
| 9 | [Intersection of Two Arrays #349](https://leetcode.com/problems/intersection-of-two-arrays/) | Sorting + two pointers / set |
| 10 | [Intersection of Two Arrays II #350](https://leetcode.com/problems/intersection-of-two-arrays-ii/) | Frequency / two pointers |
| 11 | [Find Smallest Letter Greater Than Target #744](https://leetcode.com/problems/find-smallest-letter-greater-than-target/) | Upper bound + wrap |
| 12 | [Peak Index in a Mountain Array #852](https://leetcode.com/problems/peak-index-in-a-mountain-array/) | Binary search on slope |
| 13 | [First Bad Version #278](https://leetcode.com/problems/first-bad-version/) | First true predicate |
| 14 | [Kth Missing Positive Number #1539](https://leetcode.com/problems/kth-missing-positive-number/) | Binary search on missing count |
| 15 | [Count Negative Numbers in a Sorted Matrix #1351](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/) | Staircase / binary search |

## P1 — Common placement patterns (16–30)

| # | Problem | Pattern |
|---:|---|---|
| 16 | [Search in Rotated Sorted Array #33](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Identify sorted half |
| 17 | [Search in Rotated Sorted Array II #81](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/) | Duplicates + rotated search |
| 18 | [Find Minimum in Rotated Sorted Array #153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Binary search minimum |
| 19 | [Find Peak Element #162](https://leetcode.com/problems/find-peak-element/) | Binary search on slope |
| 20 | [Search a 2D Matrix #74](https://leetcode.com/problems/search-a-2d-matrix/) | Flattened binary search |
| 21 | [Search a 2D Matrix II #240](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Staircase search |
| 22 | [Kth Smallest Element in a Sorted Matrix #378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | Value binary search / heap |
| 23 | [Koko Eating Bananas #875](https://leetcode.com/problems/koko-eating-bananas/) | Minimum feasible speed |
| 24 | [Capacity to Ship Packages #1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | Minimum feasible capacity |
| 25 | [Smallest Divisor Given a Threshold #1283](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/) | Answer-space binary search |
| 26 | [Minimum Days to Make Bouquets #1482](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/) | Monotonic feasibility |
| 27 | [Split Array Largest Sum #410](https://leetcode.com/problems/split-array-largest-sum/) | Minimize maximum partition sum |
| 28 | [Find K Closest Elements #658](https://leetcode.com/problems/find-k-closest-elements/) | Binary search window |
| 29 | [Aggressive Cows — GFG](https://www.geeksforgeeks.org/problems/aggressive-cows/1) | Maximize minimum distance |
| 30 | [Allocate Minimum Pages — GFG](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1) | Minimize maximum allocation |

## P2 — Advanced (31–40)

| # | Problem | Pattern |
|---:|---|---|
| 31 | [Median of Two Sorted Arrays #4](https://leetcode.com/problems/median-of-two-sorted-arrays/) | Binary partition |
| 32 | [Find Minimum in Rotated Sorted Array II #154](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/) | Duplicates |
| 33 | [Reverse Pairs #493](https://leetcode.com/problems/reverse-pairs/) | Merge-sort counting |
| 34 | [Count of Smaller Numbers After Self #315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | Coordinate compression + Fenwick tree |
| 35 | [Maximum Gap #164](https://leetcode.com/problems/maximum-gap/) | Buckets / pigeonhole principle |
| 36 | [Largest Number #179](https://leetcode.com/problems/largest-number/) | Custom comparator |
| 37 | [Kth Smallest Pair Distance #719](https://leetcode.com/problems/find-k-th-smallest-pair-distance/) | Binary search on distance |
| 38 | [K-th Smallest Prime Fraction #786](https://leetcode.com/problems/k-th-smallest-prime-fraction/) | Heap / value binary search |
| 39 | [Wiggle Sort II #324](https://leetcode.com/problems/wiggle-sort-ii/) | Partitioning + median |
| 40 | [Find the Duplicate Number #287](https://leetcode.com/problems/find-the-duplicate-number/) | Binary search on value / cycle detection |

## How to use this roadmap

For every problem:
1. State input, output and constraints.
2. Write a brute-force approach.
3. Identify the sorted property or monotonic predicate.
4. State the loop invariant.
5. Prove why the discarded half cannot contain the answer.
6. Test duplicates, boundaries and empty/single-element inputs.
7. Code in C# and state time / space complexity.

## Recommended order

- Days 1–2: P0 binary search and sort basics.
- Days 3–4: P0 two-pointer and merge problems.
- Days 5–7: P1 rotated arrays and matrix search.
- Days 8–10: P1 answer-space binary search.
- Days 11–14: P2 merge counting, quickselect and median partition.
