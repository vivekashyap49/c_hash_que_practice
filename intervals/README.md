# Intervals — C# DSA Mastery

A structured C# guide to interval problems for placement coding rounds, PRA/HackerRank-style assessments and technical interviews.

## Learning path

1. [Complete interval study guide](00-Complete-Study-Guide.md)
2. [Interval fundamentals](01-Interval-Fundamentals.md)
3. [Overlap and endpoint semantics](02-Overlap-and-Endpoint-Semantics.md)
4. [Sorting and merging](03-Sorting-and-Merging.md)
5. [Insert, remove and cover intervals](04-Insert-and-Cover-Intervals.md)
6. [Interval scheduling and greedy](05-Interval-Scheduling-and-Greedy.md)
7. [Meeting Rooms and sweep line](06-Meeting-Rooms-and-Sweep-Line.md)
8. [Interval intersections and two pointers](07-Interval-Intersections.md)
9. [Calendar booking and disjoint intervals](08-Calendar-and-Disjoint-Intervals.md)
10. [Heap-based interval queries](09-Heap-Based-Interval-Queries.md)
11. [40 must-do interval questions](10-40-Must-Do-Interval-Questions.md)
12. [P0 C# solutions](11-P0-Interval-Solutions.md)
13. [P1 C# solutions](12-P1-Interval-Solutions.md)
14. [P2 and advanced interval solutions](13-P2-Advanced-Interval-Solutions.md)
15. [PRA / IPA-style practice](14-PRA-IPA-Interval-Practice.md)
16. [Mock tests and MCQs](15-Interval-Mock-Tests.md)
17. [Revision sheet and C# templates](16-Interval-Revision-and-Templates.md)
18. [P3 additional interval solutions](17-P3-Additional-Interval-Solutions.md)

## Five core patterns

| Problem clue | First technique to consider |
|---|---|
| Combine overlapping ranges | Sort by start, then merge |
| Keep maximum compatible intervals | Sort by end, greedy |
| Minimum rooms / groups | Min-heap of end times |
| Common portions of sorted lists | Two pointers |
| Many range queries | Sweep line, binary search or heap |
| Dynamic range add / remove / count | Dynamic segment tree |

## Endpoint rule — do not skip this

Always determine whether intervals are closed [start, end] or half-open [start, end).

- Closed [1, 3] and [3, 5] overlap.
- Half-open [1, 3) and [3, 5) do not overlap.
- Meeting-room and calendar problems commonly use half-open ranges.
- Several LeetCode problems use inclusive endpoints.

The correct less-than versus less-than-or-equal comparison depends on the problem statement.

## Priority levels

- **P0:** Merge, insert, scheduling, meeting rooms and intersections.
- **P1:** Calendars, heaps, weighted scheduling and event selection.
- **P2:** Sweep-line, query, population and geometry patterns.
- **P3:** Dynamic segment trees, range subtraction, time-point scheduling and coordinate compression.

## C# runtime note

The built-in .NET PriorityQueue is available in .NET 6+. Confirm the HackerRank / assessment runtime before using it. The dynamic segment tree examples use ordinary classes and recursion.

## How to practise

For every problem:
1. Identify whether endpoints are inclusive or exclusive.
2. Decide which ordering is useful: start, end, length or query value.
3. State the invariant maintained by the scan or heap.
4. Explain why the greedy choice is safe.
5. Test touching intervals, nested intervals, duplicates and empty input.
6. State time and auxiliary-space complexity.
7. Implement in C# using the exact method signature.

## Scope

This is curated placement-oriented study material, not an official TCS question bank or a guarantee of exact assessment questions. The 40-question list is a progression from core patterns to advanced extensions.
