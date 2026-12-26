# 07 — 45 Must-Do Greedy DSA Questions in C#

A pattern-oriented list for placement preparation and interviews. Priority is a study recommendation, not a claim that any company or TCS assessment will ask these exact questions.

## P0 — Fundamentals (1–10)

| # | Problem | Pattern |
|---:|---|---|
| 1 | [Assign Cookies #455](https://leetcode.com/problems/assign-cookies/) | Sorting + two pointers |
| 2 | [Lemonade Change #860](https://leetcode.com/problems/lemonade-change/) | Resource allocation |
| 3 | [Jump Game #55](https://leetcode.com/problems/jump-game/) | Reachability |
| 4 | [Jump Game II #45](https://leetcode.com/problems/jump-game-ii/) | Greedy range expansion |
| 5 | [Gas Station #134](https://leetcode.com/problems/gas-station/) | Prefix balance / elimination |
| 6 | [Best Time to Buy and Sell Stock II #122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | Positive differences |
| 7 | [Can Place Flowers #605](https://leetcode.com/problems/can-place-flowers/) | Local feasibility |
| 8 | [Maximum Units on a Truck #1710](https://leetcode.com/problems/maximum-units-on-a-truck/) | Sort by value |
| 9 | [Largest Sum After K Negations #1005](https://leetcode.com/problems/maximize-sum-of-array-after-k-negations/) | Sort / smallest absolute value |
| 10 | [Maximum Ice Cream Bars #1833](https://leetcode.com/problems/maximum-ice-cream-bars/) | Cheapest-first selection |

## P1 — Core interview patterns (11–25)

| # | Problem | Pattern |
|---:|---|---|
| 11 | [Non-overlapping Intervals #435](https://leetcode.com/problems/non-overlapping-intervals/) | Earliest finish |
| 12 | [Minimum Number of Arrows #452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Interval stabbing |
| 13 | [Partition Labels #763](https://leetcode.com/problems/partition-labels/) | Last occurrence |
| 14 | [Boats to Save People #881](https://leetcode.com/problems/boats-to-save-people/) | Two pointers |
| 15 | [Candy #135](https://leetcode.com/problems/candy/) | Two directional passes |
| 16 | [Queue Reconstruction by Height #406](https://leetcode.com/problems/queue-reconstruction-by-height/) | Sorting + insertion |
| 17 | [Two City Scheduling #1029](https://leetcode.com/problems/two-city-scheduling/) | Cost difference |
| 18 | [Monotone Increasing Digits #738](https://leetcode.com/problems/monotone-increasing-digits/) | Right-to-left digit greedy |
| 19 | [Longest Palindrome #409](https://leetcode.com/problems/longest-palindrome/) | Frequency parity |
| 20 | [Bag of Tokens #948](https://leetcode.com/problems/bag-of-tokens/) | Two pointers / trade-off |
| 21 | [Hand of Straights #846](https://leetcode.com/problems/hand-of-straights/) | Ordered frequency map |
| 22 | [Minimum Deletions to Make Character Frequencies Unique #1647](https://leetcode.com/problems/minimum-deletions-to-make-character-frequencies-unique/) | Frequency allocation |
| 23 | [Partition String #2405](https://leetcode.com/problems/optimal-partition-of-string/) | Greedy set reset |
| 24 | [Maximum Score From Removing Substrings #1717](https://leetcode.com/problems/maximum-score-from-removing-substrings/) | Higher-value removal first |
| 25 | [Merge Intervals #56](https://leetcode.com/problems/merge-intervals/) | Sort + sweep |

## P2 — Heap and advanced patterns (26–45; #40 is a DP contrast)

| # | Problem | Pattern |
|---:|---|---|
| 26 | [Task Scheduler #621](https://leetcode.com/problems/task-scheduler/) | Frequency / cooldown |
| 27 | [Course Schedule III #630](https://leetcode.com/problems/course-schedule-iii/) | Deadline + max-heap |
| 28 | [Minimum Cost to Connect Sticks #1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks/) | Repeated minimum |
| 29 | [Reorganize String #767](https://leetcode.com/problems/reorganize-string/) | Max-heap frequency |
| 30 | [Maximum Number of Events That Can Be Attended #1353](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/) | Min-heap by end |
| 31 | [IPO #502](https://leetcode.com/problems/ipo/) | Affordable projects + max-heap |
| 32 | [Minimum Cost to Hire K Workers #857](https://leetcode.com/problems/minimum-cost-to-hire-k-workers/) | Ratio + max-heap |
| 33 | [Furthest Building You Can Reach #1642](https://leetcode.com/problems/furthest-building-you-can-reach/) | Min-heap ladders |
| 34 | [Total Cost to Hire K Workers #2462](https://leetcode.com/problems/total-cost-to-hire-k-workers/) | Two min-heaps |
| 35 | [Maximum Bags With Full Capacity #2279](https://leetcode.com/problems/maximum-bags-with-full-capacity-of-rocks/) | Smallest deficit |
| 36 | [Maximum Length of Pair Chain #646](https://leetcode.com/problems/maximum-length-of-pair-chain/) | Sort by pair end |
| 37 | [Minimum Number of Refueling Stops #871](https://leetcode.com/problems/minimum-number-of-refueling-stops/) | Max-heap fuel |
| 38 | [Maximum Performance of a Team #1383](https://leetcode.com/problems/maximum-performance-of-a-team/) | Sort efficiency + heap |
| 39 | [Maximum Subsequence Score #2542](https://leetcode.com/problems/maximum-subsequence-score/) | Sort minimum factor + heap |
| 40 | [Maximum Events II #1751](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended-ii/) | DP / interval scheduling (greedy contrast) |
| 41 | [Minimum Number of Taps to Open to Water a Garden #1326](https://leetcode.com/problems/minimum-number-of-taps-to-open-to-water-a-garden/) | Interval reach |
| 42 | [Patching Array #330](https://leetcode.com/problems/patching-array/) | Coverage invariant |
| 43 | [Create Maximum Number #321](https://leetcode.com/problems/create-maximum-number/) | Monotonic stack + merge |
| 44 | [Remove Duplicate Letters #316](https://leetcode.com/problems/remove-duplicate-letters/) | Monotonic stack |
| 45 | [Maximum Number of Weeks for Which You Can Work #1953](https://leetcode.com/problems/maximum-number-of-weeks-for-which-you-can-work/) | Dominant-count bound |

## Recommended order
- Week 1: 1–10. Learn sorting, resource allocation and reachability.
- Week 2: 11–20. Learn intervals, two pointers and frequency greedy.
- Week 3: 21–35. Learn ordered maps and heap-based choices.
- Stretch: 36–45. Learn advanced greedy, heaps and monotonic structures; treat #40 as a DP + binary-search contrast, not a greedy problem.

## Important distinction
Question 40 is primarily a dynamic-programming problem; it is included to teach when a tempting greedy scheduling rule is insufficient. Greedy is a technique, not a label to force onto every problem.
