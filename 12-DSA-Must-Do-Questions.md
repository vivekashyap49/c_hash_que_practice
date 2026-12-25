# 12 — Must-Do Array DSA Roadmap (Placement + HackerRank)

This file extends the fundamentals in the repository into common interview and DSA patterns. The LeetCode numbers are included so you can locate the exact problem. Solve in C#.

**Priority guide**
- **P0 — Must do:** Highest-return problems. Complete these first.
- **P1 — Strong coverage:** Build fluency across the major patterns.
- **P2 — Advanced/stretch:** Attempt after P0 and P1; useful for stronger product-company preparation.

Difficulty is the platform's usual label and can vary by experience. This is a curated preparation list, not an official TCS question bank.

## Solutions for this roadmap
- [P0 solutions — Questions 1–25](14-P0-Array-DSA-Solutions.md)
- [P1 solutions — Questions 26–50](15-P1-Array-DSA-Solutions.md)
- [P2 + GFG solutions — Questions 51–60 and 7 extras](16-P2-and-GFG-Array-DSA-Solutions.md)

Try each problem independently before opening its solution. Each solution is a LeetCode-style C# method; use the exact signature expected by the platform.

## A. P0 — Must-do problems

| # | Problem | Platform | Pattern | Difficulty |
|---:|---|---|---|---|
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) (1) | LeetCode | Hash map | Easy |
| 2 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) (121) | LeetCode | Greedy / running minimum | Easy |
| 3 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) (53) | LeetCode | Kadane | Medium |
| 4 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) (217) | LeetCode | Hash set | Easy |
| 5 | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) (283) | LeetCode | Two pointers | Easy |
| 6 | [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) (26) | LeetCode | Read/write pointer | Easy |
| 7 | [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) (88) | LeetCode | Two pointers | Easy |
| 8 | [Rotate Array](https://leetcode.com/problems/rotate-array/) (189) | LeetCode | Reversal / rotation | Medium |
| 9 | [Majority Element](https://leetcode.com/problems/majority-element/) (169) | LeetCode | Boyer–Moore voting | Easy |
| 10 | [Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) (724) | LeetCode | Prefix sum | Easy |
| 11 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) (238) | LeetCode | Prefix/suffix product | Medium |
| 12 | [3Sum](https://leetcode.com/problems/3sum/) (15) | LeetCode | Sorting + two pointers | Medium |
| 13 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) (11) | LeetCode | Two pointers / greedy | Medium |
| 14 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) (42) | LeetCode | Two pointers / prefix max | Hard |
| 15 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) (560) | LeetCode | Prefix sum + hash map | Medium |
| 16 | [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) (209) | LeetCode | Sliding window | Medium |
| 17 | [Binary Search](https://leetcode.com/problems/binary-search/) (704) | LeetCode | Binary search | Easy |
| 18 | [Search Insert Position](https://leetcode.com/problems/search-insert-position/) (35) | LeetCode | Lower bound | Easy |
| 19 | [Find First and Last Position](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) (34) | LeetCode | Binary-search boundaries | Medium |
| 20 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) (33) | LeetCode | Modified binary search | Medium |
| 21 | [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) (153) | LeetCode | Modified binary search | Medium |
| 22 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) (54) | LeetCode | Matrix boundaries | Medium |
| 23 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) (73) | LeetCode | Matrix / in-place marking | Medium |
| 24 | [Rotate Image](https://leetcode.com/problems/rotate-image/) (48) | LeetCode | Matrix / transpose | Medium |
| 25 | [Jump Game](https://leetcode.com/problems/jump-game/) (55) | LeetCode | Greedy | Medium |

## B. P1 — Strong coverage

| # | Problem | Platform | Pattern | Difficulty |
|---:|---|---|---|---|
| 26 | [Running Sum of 1D Array](https://leetcode.com/problems/running-sum-of-1d-array/) (1480) | LeetCode | Prefix sum | Easy |
| 27 | [Concatenation of Array](https://leetcode.com/problems/concatenation-of-array/) (1929) | LeetCode | Index mapping | Easy |
| 28 | [Maximum Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/) (485) | LeetCode | Linear scan | Easy |
| 29 | [Single Number](https://leetcode.com/problems/single-number/) (136) | LeetCode | XOR | Easy |
| 30 | [Missing Number](https://leetcode.com/problems/missing-number/) (268) | LeetCode | Math / XOR | Easy |
| 31 | [Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) (448) | LeetCode | Index marking | Easy |
| 32 | [Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/) (442) | LeetCode | Index marking | Medium |
| 33 | [Sort Colors](https://leetcode.com/problems/sort-colors/) (75) | LeetCode | Dutch National Flag | Medium |
| 34 | [Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) (122) | LeetCode | Greedy | Medium |
| 35 | [Gas Station](https://leetcode.com/problems/gas-station/) (134) | LeetCode | Greedy / prefix balance | Medium |
| 36 | [Next Permutation](https://leetcode.com/problems/next-permutation/) (31) | LeetCode | Array transformation | Medium |
| 37 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) (41) | LeetCode | Index placement | Hard |
| 38 | [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) (287) | LeetCode | Binary search / cycle detection | Medium |
| 39 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) (56) | LeetCode | Sorting + intervals | Medium |
| 40 | [Insert Interval](https://leetcode.com/problems/insert-interval/) (57) | LeetCode | Intervals | Medium |
| 41 | [Increasing Triplet Subsequence](https://leetcode.com/problems/increasing-triplet-subsequence/) (334) | LeetCode | Greedy / subsequence | Medium |
| 42 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) (152) | LeetCode | Dynamic tracking | Medium |
| 43 | [Contiguous Array](https://leetcode.com/problems/contiguous-array/) (525) | LeetCode | Prefix balance + hash map | Medium |
| 44 | [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) (643) | LeetCode | Fixed sliding window | Easy |
| 45 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) (74) | LeetCode | Binary search / matrix | Medium |
| 46 | [Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) (240) | LeetCode | Matrix staircase search | Medium |
| 47 | [Find Peak Element](https://leetcode.com/problems/find-peak-element/) (162) | LeetCode | Binary search | Medium |
| 48 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) (875) | LeetCode | Binary search on answer | Medium |
| 49 | [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) (1011) | LeetCode | Binary search on answer | Medium |
| 50 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) (45) | LeetCode | Greedy / range expansion | Medium |

## C. P2 — Advanced / stretch

| # | Problem | Platform | Pattern | Difficulty |
|---:|---|---|---|---|
| 51 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) (239) | LeetCode | Monotonic deque | Hard |
| 52 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) (4) | LeetCode | Binary search / partition | Hard |
| 53 | [Game of Life](https://leetcode.com/problems/game-of-life/) (289) | LeetCode | In-place matrix state | Medium |
| 54 | [Diagonal Traverse](https://leetcode.com/problems/diagonal-traverse/) (498) | LeetCode | Matrix traversal | Medium |
| 55 | [Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/) (907) | LeetCode | Monotonic stack | Medium |
| 56 | [Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) (493) | LeetCode | Merge sort / counting | Hard |
| 57 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) (315) | LeetCode | Merge sort / Fenwick tree | Hard |
| 58 | [Largest Number](https://leetcode.com/problems/largest-number/) (179) | LeetCode | Custom sorting | Medium |
| 59 | [Candy](https://leetcode.com/problems/candy/) (135) | LeetCode | Greedy / two passes | Hard |
| 60 | [Third Maximum Number](https://leetcode.com/problems/third-maximum-number/) (414) | LeetCode | Distinct tracking | Easy |

## D. Important GFG-style array questions

These are also common in Indian placement preparation. Search by exact title on GeeksforGeeks:
1. Leaders in an Array.
2. Longest Sub-Array with Sum K.
3. Count Inversions in an Array.
4. Equilibrium Point.
5. Maximum Product Subarray.
6. Union of Two Sorted Arrays.
7. Subarrays with Sum K / Count Subarrays with Given XOR.

## E. Additional high-value questions (61–83)

The original 60-question list is retained. These 25 additions cover useful patterns that were missing from that first list. Complete the original P0 questions before spending significant time on the advanced additions.

**Complete C# solutions:** [17 — Additional Array DSA Solutions](17-Additional-Array-DSA-Solutions.md)

### Core additions — attempt early

| # | Problem | Platform | Pattern | Difficulty |
|---:|---|---|---|---|
| 61 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) (128) | LeetCode | Hash set | Medium |
| 62 | [Majority Element II](https://leetcode.com/problems/majority-element-ii/) (229) | LeetCode | Extended Boyer–Moore | Medium |
| 63 | [Two Sum II — Sorted Input](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) (167) | LeetCode | Two pointers | Medium |
| 68 | [Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/) (713) | LeetCode | Sliding window | Medium |
| 69 | [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) (1004) | LeetCode | Variable sliding window | Medium |
| 73 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) (739) | LeetCode | Monotonic stack | Medium |
| 74 | [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) (496) | LeetCode | Monotonic stack + map | Easy |

### Extended / advanced additions

| # | Problem | Platform | Pattern | Difficulty |
|---:|---|---|---|---|
| 64 | [3Sum Closest](https://leetcode.com/problems/3sum-closest/) (16) | LeetCode | Sorting + two pointers | Medium |
| 65 | [4Sum](https://leetcode.com/problems/4sum/) (18) | LeetCode | Sorting + two pointers | Medium |
| 66 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (215) | LeetCode | Quickselect | Medium |
| 67 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) (347) | LeetCode | Frequency map + sorting | Medium |
| 70 | [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) (974) | LeetCode | Prefix remainder | Medium |
| 71 | [Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) (523) | LeetCode | Prefix remainder + earliest index | Medium |
| 72 | [Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) (918) | LeetCode | Kadane variants | Medium |
| 75 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) (84) | LeetCode | Monotonic stack | Hard |
| 76 | [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) (410) | LeetCode | Binary search on answer | Hard |
| 77 | [Find Minimum in Rotated Sorted Array II](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/) (154) | LeetCode | Binary search with duplicates | Hard |
| 78 | [Sort an Array](https://leetcode.com/problems/sort-an-array/) (912) | LeetCode | Merge sort | Medium |
| 79 | [Range Sum Query — Immutable](https://leetcode.com/problems/range-sum-query-immutable/) (303) | LeetCode | Prefix sum / class design | Easy |

### GFG placement additions

| # | Problem | Pattern |
|---:|---|---|
| 80 | Chocolate Distribution Problem | Sorting + fixed window |
| 81 | Allocate Minimum Number of Pages | Binary search on answer |
| 82 | Maximum Sum Such That No Two Elements Are Adjacent | Dynamic programming |
| 83 | Minimum Platforms | Sorting + two pointers |
| 84 | Merge Two Sorted Arrays Without Extra Space | Gap method / Shell-sort idea |
| 85 | Subarray with 0 Sum | Prefix sum + hash set |

## F. Pattern-to-problem map

| If the question says… | Think of… | Start with |
|---|---|---|
| Pair / triplet sum in unsorted input | Hash map / set | Two Sum |
| Pair / triplet sum in sorted input | Two pointers | 3Sum |
| Contiguous subarray, fixed length | Fixed sliding window | Maximum Average Subarray I |
| Contiguous subarray, positive values | Variable sliding window | Minimum Size Subarray Sum |
| Count subarrays with sum K; negatives allowed | Prefix sum + frequency map | Subarray Sum Equals K |
| Longest subarray with sum K; negatives allowed | Prefix sum + first index map | GFG Longest Sub-Array with Sum K |
| Maximum contiguous sum | Kadane | Maximum Subarray |
| Sorted array / first or last position | Binary search | Find First and Last Position |
| Minimum feasible capacity / speed | Binary search on answer | Koko Eating Bananas |
| Next greater / subarray minimum | Monotonic stack | Sum of Subarray Minimums |
| Maximum in every window | Monotonic deque | Sliding Window Maximum |
| Rows and columns / spiral | Matrix boundary simulation | Spiral Matrix |
| Merge overlapping ranges | Sort + interval sweep | Merge Intervals |

## F. Recommended solving order

Do not solve randomly. Follow this order:
1. P0 questions 1–11: scanning, hashing, prefix/suffix and in-place operations.
2. P0 questions 12–16: two pointers, greedy and subarray counting.
3. P0 questions 17–21: binary search fundamentals.
4. P0 questions 22–25: matrix and greedy.
5. P1: complete by pattern, not by problem number.
6. P2: attempt only after you can solve P0/P1 without hints.

## G. Rules for every problem

Before coding, write:
1. Input and output in your own words.
2. Brute-force approach first.
3. Optimized pattern and why it works.
4. Time complexity and auxiliary space.
5. At least three edge cases.

After coding in C#, test empty/single-element arrays where allowed, duplicates, negative values, all-equal values, sorted/reverse-sorted input, and maximum constraints. For in-place problems, check whether the question expects mutation or a returned new array.

**Goal:** Finish P0 independently first. Do not claim mastery just because you recognize an editorial; mastery means you can reproduce the solution from a blank editor and explain its correctness.
