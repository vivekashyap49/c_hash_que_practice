# 10 — 40 Must-Do Interval Questions

A curated progression for C# DSA practice. Priorities describe learning order, not guaranteed assessment questions.

## P0 — Core patterns (1–10)

| # | Problem | Main pattern |
|---:|---|---|
| 1 | [Merge Intervals #56](https://leetcode.com/problems/merge-intervals/) | Sort by start + merge |
| 2 | [Insert Interval #57](https://leetcode.com/problems/insert-interval/) | Three-phase scan |
| 3 | [Non-overlapping Intervals #435](https://leetcode.com/problems/non-overlapping-intervals/) | Greedy by end |
| 4 | [Meeting Rooms #252](https://leetcode.com/problems/meeting-rooms/) | Sort + adjacent overlap |
| 5 | [Meeting Rooms II #253](https://leetcode.com/problems/meeting-rooms-ii/) | Min-heap of allocated room ends |
| 6 | [Minimum Number of Arrows to Burst Balloons #452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Greedy by end |
| 7 | [Interval List Intersections #986](https://leetcode.com/problems/interval-list-intersections/) | Two pointers |
| 8 | [Remove Covered Intervals #1288](https://leetcode.com/problems/remove-covered-intervals/) | Sort by start/end |
| 9 | [Divide Intervals Into Minimum Number of Groups #2406](https://leetcode.com/problems/divide-intervals-into-minimum-number-of-groups/) | Min-heap + inclusive endpoints |
| 10 | [Car Pooling #1094](https://leetcode.com/problems/car-pooling/) | Difference array / sweep line |

## P1 — Calendars, queries and weighted scheduling (11–20)

| # | Problem | Main pattern |
|---:|---|---|
| 11 | [My Calendar I #729](https://leetcode.com/problems/my-calendar-i/) | Overlap detection |
| 12 | [My Calendar II #731](https://leetcode.com/problems/my-calendar-ii/) | Double-booked intersections |
| 13 | [My Calendar III #732](https://leetcode.com/problems/my-calendar-iii/) | Ordered event deltas |
| 14 | [Data Stream as Disjoint Intervals #352](https://leetcode.com/problems/data-stream-as-disjoint-intervals/) | Ordered set |
| 15 | [Minimum Interval to Include Each Query #1851](https://leetcode.com/problems/minimum-interval-to-include-each-query/) | Offline queries + heap |
| 16 | [Two Best Non-Overlapping Events #2054](https://leetcode.com/problems/two-best-non-overlapping-events/) | Sort + heap |
| 17 | [Maximum Profit in Job Scheduling #1235](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) | DP + binary search |
| 18 | [Video Stitching #1024](https://leetcode.com/problems/video-stitching/) | Greedy coverage |
| 19 | [Minimum Number of Taps to Open to Water a Garden #1326](https://leetcode.com/problems/minimum-number-of-taps-to-open-to-water-a-garden/) | Range conversion + greedy |
| 20 | [Maximum Number of Events That Can Be Attended #1353](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/) | Min-heap + sweep by day |

## P2 — Advanced interval patterns (21–30)

| # | Problem | Main pattern |
|---:|---|---|
| 21 | [Employee Free Time #759](https://leetcode.com/problems/employee-free-time/) | Merge schedules |
| 22 | [Maximum Population Year #1854](https://leetcode.com/problems/maximum-population-year/) | Difference array |
| 23 | [Number of Flowers in Full Bloom #2251](https://leetcode.com/problems/number-of-flowers-in-full-bloom/) | Two binary searches |
| 24 | [Count Ways to Group Overlapping Ranges #2580](https://leetcode.com/problems/count-ways-to-group-overlapping-ranges/) | Merge + powers of two |
| 25 | [Count Days Without Meetings #3169](https://leetcode.com/problems/count-days-without-meetings/) | Merge + coverage length |
| 26 | [Meeting Rooms III #2402](https://leetcode.com/problems/meeting-rooms-iii/) | Two priority queues |
| 27 | [Check if Grid Can Be Cut into Sections #3394](https://leetcode.com/problems/check-if-grid-can-be-cut-into-sections/) | Projection intervals |
| 28 | [Points That Intersect With Cars #2848](https://leetcode.com/problems/points-that-intersect-with-cars/) | Small-range coverage |
| 29 | [Reschedule Meetings for Maximum Free Time I #3439](https://leetcode.com/problems/reschedule-meetings-for-maximum-free-time-i/) | Sliding window on gaps |
| 30 | [Reschedule Meetings for Maximum Free Time II #3440](https://leetcode.com/problems/reschedule-meetings-for-maximum-free-time-ii/) | Gap analysis + relocation |

## P3 — Dynamic ranges and additional interval patterns (31–40)

| # | Problem | Main pattern |
|---:|---|---|
| 31 | [Remove Interval #1272](https://leetcode.com/problems/remove-interval/) | Half-open interval subtraction |
| 32 | [Meeting Scheduler #1229](https://leetcode.com/problems/meeting-scheduler/) | Two-pointer slot intersection |
| 33 | [Count Integers in Intervals #2276](https://leetcode.com/problems/count-integers-in-intervals/) | Dynamic segment tree |
| 34 | [Range Module #715](https://leetcode.com/problems/range-module/) | Lazy assignment segment tree |
| 35 | [Minimum Time to Complete All Tasks #2589](https://leetcode.com/problems/minimum-time-to-complete-all-tasks/) | Greedy by end + latest time points |
| 36 | [Find Right Interval #436](https://leetcode.com/problems/find-right-interval/) | Sort + lower-bound binary search |
| 37 | [Missing Ranges #163](https://leetcode.com/problems/missing-ranges/) | Long-safe boundary scan |
| 38 | [Check if All the Integers in a Range Are Covered #1893](https://leetcode.com/problems/check-if-all-the-integers-in-a-range-are-covered/) | Small-domain coverage |
| 39 | [Describe the Painting #1943](https://leetcode.com/problems/describe-the-painting/) | Weighted sweep line |
| 40 | [Falling Squares #699](https://leetcode.com/problems/falling-squares/) | Coordinate compression + range max/assign |

## Practice rules

1. Solve P0 before P1.
2. For each problem, state the endpoint convention.
3. Explain why sorting by start, end or length is appropriate.
4. For heap problems, state exactly what the heap stores and what its priority means.
5. Try a brute-force solution first, then optimize.
6. Code in C# and test touching, nested, duplicate and single-point intervals.
7. P3 dynamic segment trees are advanced; first understand the node invariant and coordinate domain.

## Time plan

- P0: 1–2 focused days.
- P1: 2–3 focused days.
- P2: select based on time and confidence.
- P3: solve after the core patterns are comfortable.

Do not confuse completing a large question count with mastering the pattern. Be able to reproduce the core templates without looking.
