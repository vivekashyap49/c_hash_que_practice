# 02 — Overlap and Endpoint Semantics

This chapter is essential. Many interval bugs are caused by choosing < where <= is required, or the reverse.

## 1. Closed intervals [start, end]

Two closed intervals A and B overlap when:

~~~text
A.start <= B.end AND B.start <= A.end
~~~

C#:
~~~csharp
bool overlaps =
    a[0] <= b[1] && b[0] <= a[1];
~~~

Example:
- [1, 3] and [3, 5] overlap at point 3.
- [1, 3] and [4, 5] do not overlap.

When merging closed intervals, merge when nextStart <= currentEnd.

## 2. Half-open intervals [start, end)

Two half-open intervals A and B overlap when:

~~~text
A.start < B.end AND B.start < A.end
~~~

C#:
~~~csharp
bool overlaps =
    a[0] < b[1] && b[0] < a[1];
~~~

Example:
- [1, 3) and [3, 5) do not overlap.
- [1, 3) and [2, 5) overlap.

For meeting rooms, a meeting ending at 10 can be followed by a meeting starting at 10.

## 3. Comparison cheat sheet

| Situation | Closed intervals | Half-open intervals |
|---|---|---|
| Do A and B overlap? | aStart <= bEnd && bStart <= aEnd | aStart < bEnd && bStart < aEnd |
| Reuse a room when old meeting ends at E | New start must be > E | New start may be >= E |
| Merge touching endpoints | Usually merge with <= | Touching ranges are not overlapping |
| Remove active interval in sweep line | End event after start at same point | End event before start at same point |

Important: A problem may ask for the union of continuous coverage ranges. In that case, adjacent half-open intervals may be merged for presentation even though they do not overlap. Follow the requested output convention.

## 4. Sweep-line event ordering

At the same coordinate:
- For closed intervals, process a start before an end if a shared endpoint counts as overlap.
- For half-open intervals, process an end before a start if a meeting can begin exactly when another ends.

An event representation may use a coordinate and a type, where type indicates start or end. Sort by coordinate first, then by the correct tie-breaking rule.

## 5. Example: minimum meeting rooms

Meetings:
- [1, 5)
- [5, 8)
- [3, 6)

At time 5, the first meeting has ended and the second can begin. But the third meeting is still active. The maximum simultaneous count is 2.

For a min-heap of end times, remove every end time <= nextStart.

## 6. Example: minimum arrows for balloons

Balloons are closed intervals. If one balloon ends at 5 and another starts at 5, an arrow at 5 can burst both. Therefore, when sorting by end, start a new arrow only when:

~~~csharp
if (nextStart > arrowPosition)
{
    // Need another arrow.
}
~~~

## 7. A safe habit

Write one explicit test before coding:
- Does [1, 2] conflict with [2, 3]?
- Does [1, 2) conflict with [2, 3)?

If you cannot answer from the statement, do not guess. Re-read the problem definition.
