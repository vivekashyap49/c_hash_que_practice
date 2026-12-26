# 00 — Complete Interval Study Guide (C#)

This guide teaches the reusable reasoning behind interval questions. Learn the endpoint rules first; most interval bugs come from using the wrong comparison.

## 1. What is an interval?

An interval represents a continuous range between two endpoints. In code it is often stored as:

~~~csharp
int[] interval = { start, end };
~~~

But the pair alone does not tell you whether the end is included. Always read the statement.

### Closed / inclusive interval

[ start, end ] includes both endpoints.

- [1, 3] and [3, 5] overlap at 3.
- Two closed intervals overlap when aStart <= bEnd && bStart <= aEnd.
- Integer length is end - start + 1.

### Half-open interval

[ start, end ) includes start but excludes end.

- [1, 3) and [3, 5) do not overlap.
- Two half-open intervals overlap when aStart < bEnd && bStart < aEnd.
- Duration is end - start.

Calendar bookings and meetings commonly use half-open intervals. Balloon, range-coverage and many array interval problems use inclusive endpoints.

## 2. The endpoint comparison cheat sheet

| Task | Closed / inclusive | Half-open |
|---|---|---|
| Two ranges overlap | aStart <= bEnd && bStart <= aEnd | aStart < bEnd && bStart < aEnd |
| Merge touching ranges | nextStart <= currentEnd | nextStart < currentEnd |
| Reuse a resource | oldEnd < newStart | oldEnd <= newStart |
| Remove an interval before a query range | end < left | end <= left |
| Integer length | end - start + 1 | Not generally a count of integer points |

Do not memorize a comparison without memorizing the endpoint convention that justifies it.

## 3. Sort by the right endpoint

### Sort by start ascending

Use for:
- Merge Intervals.
- Insert Interval.
- Remove Covered Intervals.
- Calendar and range union.
- Sweep-line processing.

~~~csharp
Array.Sort(intervals,
    (a, b) => a[0].CompareTo(b[0]));
~~~

### Sort by end ascending

Use for:
- Maximum number of non-overlapping activities.
- Minimum arrows for balloons.
- Greedy interval removal.

~~~csharp
Array.Sort(intervals,
    (a, b) => a[1].CompareTo(b[1]));
~~~

### Start ascending, end descending

Use for coverage questions where equal starts must put the widest interval first.

~~~csharp
Array.Sort(intervals, (a, b) =>
{
    int byStart = a[0].CompareTo(b[0]);
    return byStart != 0 ? byStart : b[1].CompareTo(a[1]);
});
~~~

Use CompareTo, not subtraction, to avoid comparator overflow.

## 4. Merge intervals

Invariant: start and end describe the current merged component.

1. Sort by start.
2. Initialize the current component from the first interval.
3. If the next interval overlaps the current component, extend end = Math.Max(end, nextEnd).
4. Otherwise, save the current component and begin another.
5. Save the final component after the loop.

For closed intervals, merge when nextStart <= end. For half-open intervals, merge only when nextStart < end if touching ranges must remain separate.

## 5. Insert and remove intervals

For Insert Interval, when the existing intervals are already sorted and disjoint:
1. Copy intervals that finish before the new interval.
2. Merge every overlapping interval into the new interval.
3. Add the merged interval.
4. Copy the remaining intervals.

For removing a half-open range [x,y) from [a,b):
- Keep [a,b) if b <= x or a >= y.
- Keep [a,x) if a < x.
- Keep [y,b) if b > y.

## 6. Greedy interval scheduling

If the goal is to select the maximum number of compatible activities:
1. Sort by finish time.
2. Select the earliest-finishing activity.
3. Select the next activity that starts after the previous finish under the problem's endpoint rule.

Why it works: finishing earlier leaves at least as much room for every later choice. An exchange argument can replace the first activity of an optimal schedule with the earliest-finishing one without reducing the number of activities.

Do not apply this greedy rule to weighted jobs. When intervals have profits or values, use dynamic programming plus binary search.

## 7. Meeting rooms and minimum groups

Sort meetings by start and use a min-heap of end times.

There are two valid heap interpretations:

**One end time per allocated room (the common #253 / #2406 pattern):**
- The heap contains the latest assigned end time for each room/group.
- When a new meeting arrives, reuse at most one room: pop the earliest end if that room is reusable, then push the new end.
- The heap size remains the number of rooms/groups allocated so far.
- Therefore, a single if and one dequeue are intentional.

**Only currently active meetings:**
- If the heap stores active meetings rather than one entry per allocated room, remove every expired meeting with while.
- Track the maximum active count separately.

Do not mix the two interpretations. For half-open meetings, reuse when oldEnd <= newStart. For inclusive groups, reuse only when oldEnd < newStart.

## 8. Sweep line and event ordering

Represent each interval with a start event (+1) and end event (-1). Sort events by coordinate.

At equal coordinates:
- Half-open intervals: process end before start. A meeting can begin exactly when another ends.
- Closed intervals: process start before end if a shared endpoint counts as overlap.

The running sum is the number of active intervals. Its maximum gives the maximum overlap.

For inclusive integer ranges, a difference array commonly adds at left and subtracts at right + 1. For half-open ranges, add at left and subtract at right.

## 9. Two-pointer interval intersection

For two sorted, disjoint interval lists:
1. start = max(aStart, bStart).
2. end = min(aEnd, bEnd).
3. If start <= end, append the intersection for closed lists.
4. Advance whichever interval ends first.

Every pointer moves forward at most its list length, so the scan is O(N + M).

## 10. Calendars and disjoint ranges

- My Calendar I: reject a booking if it overlaps any existing half-open booking.
- My Calendar II: keep all bookings and the intersections that are already double-booked; reject a new booking if it intersects a double-booked range.
- My Calendar III: maintain ordered endpoint deltas and compute the maximum prefix sum.
- SummaryRanges: maintain sorted unique values and join consecutive integers.
- CountIntervals: maintain the union size of inclusive integer ranges.
- Range Module: support add, query and remove on half-open ranges.

For many dynamic range operations over a huge coordinate domain, a dynamic segment tree avoids allocating an array for every coordinate.

## 11. Heap-based offline interval queries

For Minimum Interval to Include Each Query:
1. Sort intervals by start.
2. Sort queries while retaining each original index.
3. Add every interval whose start is at most the query.
4. Use a min-heap ordered by interval length.
5. Remove expired intervals from the top.
6. The top is the shortest interval containing the query.

For inclusive ranges, an interval is expired when end < query. For half-open ranges, it is expired when end <= query.

## 12. Weighted scheduling

Sort jobs by start. Let dp[i] be the maximum profit obtainable from job i onward.

For each job:
- skip = dp[i + 1].
- Find the first compatible job with binary search.
- take = profit[i] + dp[next].
- dp[i] = Math.Max(skip, take).

Time is O(N log N), space O(N). The compatibility search uses start >= currentEnd for the common half-open scheduling convention.

## 13. Coverage and rescheduling

- Video Stitching / Minimum Taps: repeatedly extend the farthest reachable boundary.
- Maximum Number of Events: process days in order and attend the event with earliest end.
- Reschedule Meetings I: form the n+1 gaps around meetings; rescheduling k meetings can combine k+1 consecutive gaps.
- Reschedule Meetings II: for each meeting, combine its two adjacent gaps; add the meeting duration only if a non-adjacent gap can hold the relocated meeting.

## 14. Dynamic segment tree templates

Use a dynamic segment tree when coordinates are very large and only a small number of nodes are visited.

- CountIntervals (#2276): inclusive range-add coverage; each node stores whether its whole segment is covered and the covered length.
- RangeModule (#715): half-open range assign (covered/uncovered); each node stores 0 = uncovered, 1 = covered, -1 = mixed.

The exact domain and endpoint conversion must match the problem. For Range Module with integer endpoints, represent each unit segment [x,x+1) by index x and convert [left,right) to inclusive indices [left,right-1].

## 15. Complexity reference

| Pattern | Typical complexity |
|---|---:|
| Sort + merge | O(N log N) |
| Insert into sorted disjoint intervals | O(N) |
| Greedy scheduling | O(N log N) |
| Meeting-room heap | O(N log N) |
| Two-pointer intersection | O(N + M) |
| Sweep line | O(N log N) |
| Offline query + heap | O((N + Q) log(N + Q)) |
| Weighted scheduling | O(N log N) |
| Reschedule Meetings I / II | O(N) |
| Dynamic segment tree operation | O(log C) for coordinate domain size C |

## 16. C# pitfalls

1. Identify inclusive versus half-open endpoints before coding.
2. Use long for delayed meeting end times and accumulated sums when constraints require it.
3. Use CompareTo in sort comparators.
4. Preserve original query indices after sorting.
5. Know what a heap stores: active intervals or one last-end per allocated resource.
6. PriorityQueue<TElement,TPriority> is available in .NET 6+.
7. Do not use earliest-finish greedy for weighted jobs.
8. Use end + 1 only when inclusive integer ranges and coordinate bounds make it safe; cast to long if needed.
9. For a dynamic segment tree, avoid creating both children unless a partial update needs them.
10. Test touching endpoints, nested intervals, duplicates, empty input and single intervals.

## 17. Recommended learning order

- **P0:** #56, #57, #435, #252, #253, #452, #986, #1288, #2406, #1094.
- **P1:** calendars, query heaps, weighted scheduling, coverage greedy.
- **P2:** sweep-line, population, flowers, delayed meetings and geometry.
- **P3:** dynamic segment trees, range subtraction, time-point scheduling, binary-search interval lookup, weighted sweeps and coordinate compression.

For every solution, state the endpoint convention, sort key, invariant, transition, correctness argument, complexity and edge cases.
