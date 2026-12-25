# Intervals — C# DSA Mastery

A structured guide to interval problems for C# placement preparation, PRA/HackerRank-style assessments and technical interviews.

## Learning path

1. [Interval fundamentals](01-Interval-Fundamentals.md)
2. [Overlap and endpoint semantics](02-Overlap-and-Endpoint-Semantics.md)
3. [Sorting and merging](03-Sorting-and-Merging.md)
4. [Insert, remove and cover intervals](04-Insert-and-Cover-Intervals.md)
5. [Interval scheduling and greedy](05-Interval-Scheduling-and-Greedy.md)
6. [Meeting Rooms and sweep line](06-Meeting-Rooms-and-Sweep-Line.md)
7. [Interval intersections and two pointers](07-Interval-Intersections.md)
8. [Calendar booking and disjoint intervals](08-Calendar-and-Disjoint-Intervals.md)
9. [Heap-based interval queries](09-Heap-Based-Interval-Queries.md)
10. [30 must-do interval questions](10-30-Must-Do-Interval-Questions.md)
11. [P0 C# solutions](11-P0-Interval-Solutions.md)
12. [P1 C# solutions](12-P1-Interval-Solutions.md)
13. [P2 and advanced C# solutions](13-P2-Advanced-Interval-Solutions.md)
14. [PRA / IPA-style practice](14-PRA-IPA-Interval-Practice.md)
15. [Mock tests and MCQs](15-Interval-Mock-Tests.md)
16. [Revision sheet and C# templates](16-Interval-Revision-and-Templates.md)

## The five core patterns

| Problem clue | First technique to consider |
|---|---|
| Combine overlapping ranges | Sort by start, then merge |
| Keep maximum number of non-overlapping ranges | Sort by end, greedy |
| Need minimum number of resources / rooms | Min-heap of end times or sweep line |
| Find common portions of two sorted lists | Two pointers |
| Answer many range queries | Sweep line, prefix counts, binary search or heap |

## Endpoint rule — do not skip this

Always determine whether intervals are closed [start, end] or half-open [start, end).

- For closed intervals, [1, 3] and [3, 5] share point 3 and overlap.
- For half-open intervals, [1, 3) and [3, 5) do not overlap.
- Meeting-room and calendar problems commonly use half-open time ranges.
- Several LeetCode interval problems use inclusive endpoints.

The correct less-than versus less-than-or-equal comparison depends on the problem statement.

## Priority levels

- **P0:** Core merge, insert, scheduling, meeting-room and intersection patterns.
- **P1:** Calendars, heaps, weighted scheduling and event selection.
- **P2:** Advanced sweep-line, query and geometry-style interval problems.

## C# runtime note

The built-in .NET PriorityQueue is available in .NET 6+. Confirm the HackerRank / assessment runtime before using it. If unavailable, implement a binary heap or use a sorted structure.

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

This is curated placement-oriented study material, not an official TCS question bank or a guarantee of exact assessment questions.
