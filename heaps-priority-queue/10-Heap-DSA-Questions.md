# 10 — 45 Must-Do Heap and Priority Queue Questions

Priority is a study recommendation, not a prediction of exact assessment questions.

## P0 — Core placement patterns

| # | Problem | Source | Pattern | Difficulty |
|---:|---|---|---|---|
| 1 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | LC 215 | Size-K min-heap | Medium |
| 2 | [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) | LC 1046 | Max-heap | Easy |
| 3 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | LC 973 | Size-K max-heap | Medium |
| 4 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | LC 347 | Frequency + heap | Medium |
| 5 | [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | LC 703 | Streaming heap | Easy |
| 6 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) | LC 253 | Min-heap of end times | Medium |
| 7 | [Minimum Cost to Connect Sticks](https://leetcode.com/problems/minimum-cost-to-connect-sticks/) | LC 1167 | Repeated two minima | Medium |
| 8 | [Sort an Almost Sorted Array](https://www.geeksforgeeks.org/problems/nearly-sorted-1587115620/1) | GFG | Size K+1 min-heap | Medium |
| 9 | [Furthest Building You Can Reach](https://leetcode.com/problems/furthest-building-you-can-reach/) | LC 1642 | Min-heap + greedy | Medium |
| 10 | [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | LC 378 | Multiway merge | Medium |

## P1 — Intermediate patterns

| # | Problem | Source | Pattern | Difficulty |
|---:|---|---|---|---|
| 11 | [Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | LC 23 | Min-heap of list heads | Hard |
| 12 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | LC 295 | Two heaps | Hard |
| 13 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | LC 621 | Max-heap + cycles | Medium |
| 14 | [Reorganize String](https://leetcode.com/problems/reorganize-string/) | LC 767 | Max frequency heap | Medium |
| 15 | [Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) | LC 632 | K-way merge | Hard |
| 16 | [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) | LC 373 | Min-heap + visited | Medium |
| 17 | [IPO](https://leetcode.com/problems/ipo/) | LC 502 | Sort + max-heap | Hard |
| 18 | [Maximum Number of Events That Can Be Attended](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/) | LC 1353 | Min-heap + greedy | Medium |
| 19 | [Minimum Number of Refueling Stops](https://leetcode.com/problems/minimum-number-of-refueling-stops/) | LC 871 | Max-heap + greedy | Hard |
| 20 | [Minimum Cost to Hire K Workers](https://leetcode.com/problems/minimum-cost-to-hire-k-workers/) | LC 857 | Ratio sort + max-heap | Hard |

## P2 — Advanced combinations

| # | Problem | Source | Pattern | Difficulty |
|---:|---|---|---|---|
| 21 | [Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/) | LC 778 | Minimax Dijkstra | Hard |
| 22 | [Network Delay Time](https://leetcode.com/problems/network-delay-time/) | LC 743 | Dijkstra | Medium |
| 23 | [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/) | LC 1631 | Dijkstra + minimax | Medium |
| 24 | [The Skyline Problem](https://leetcode.com/problems/the-skyline-problem/) | LC 218 | Sweep line + max-heap | Hard |
| 25 | [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) | LC 480 | Two heaps + lazy deletion | Hard |
| 26 | [Maximum Performance of a Team](https://leetcode.com/problems/maximum-performance-of-a-team/) | LC 1383 | Sort + min-heap | Hard |
| 27 | [Kth Smallest Prime Fraction](https://leetcode.com/problems/k-th-smallest-prime-fraction/) | LC 786 | Min-heap over sorted streams | Hard |
| 28 | [Trapping Rain Water II](https://leetcode.com/problems/trapping-rain-water-ii/) | LC 407 | Boundary min-heap | Hard |
| 29 | [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) | LC 1584 | Prim + min-heap | Medium |
| 30 | [Find the City With the Smallest Number of Neighbors at a Threshold Distance](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) | LC 1334 | Repeated Dijkstra | Medium |

## Extra practice — 31 to 45
31. Implement a binary min-heap from scratch.
32. Implement a binary max-heap from scratch.
33. Find the kth smallest value in an unsorted array.
34. Find the k most frequent words.
35. Find the k closest numbers to a target in a sorted array.
36. Connect ropes with minimum total cost.
37. Find the smallest element in a running stream.
38. Maintain the median of an incoming stream.
39. Schedule jobs by deadline and priority.
40. Find the top K scores from a large file/stream.
41. Merge K sorted arrays.
42. Find the Kth smallest value across K sorted lists.
43. Reorganize a string so adjacent characters differ.
44. Find the minimum number of rooms for intervals.
45. Use Dijkstra to find shortest paths in a weighted graph.

## Solution files
- [P0 solutions](15-P0-Solutions.md)
- [P1 solutions](16-P1-Solutions.md)
- [P2 solutions](17-P2-Solutions.md)
