# 14 — PRA / IPA-Style Interval Practice

These are original practice exercises designed around common interval patterns. They are not verified questions from a particular TCS assessment.

## P0 — Implement the core patterns

1. Given a list of ranges, merge all overlapping intervals.
2. Insert a new range into a sorted, non-overlapping list.
3. Find the minimum number of intervals to remove to eliminate overlaps.
4. Check whether one person can attend every meeting.
5. Find the minimum number of meeting rooms.
6. Find the minimum arrows needed to burst all balloons.
7. Find intersections of two sorted interval lists.
8. Remove intervals fully covered by another interval.
9. Find the minimum number of groups for inclusive intervals.
10. Check whether a car-pooling capacity is exceeded.

## P1 — Combine intervals with other data structures

11. Implement a calendar that rejects double bookings.
12. Extend it to allow double booking but reject triple booking.
13. Return the maximum number of simultaneous bookings after each insertion.
14. Maintain a stream of numbers as disjoint consecutive intervals.
15. For each query point, find the shortest interval containing it.
16. Select at most two non-overlapping events for maximum value.
17. Find maximum profit from non-overlapping jobs.
18. Cover a target time range with the minimum number of clips.
19. Water a garden using the minimum number of taps.
20. Attend the maximum number of events when only one event can be attended per day.

## P2 — Stretch exercises

21. Find the employee common free time from multiple schedules.
22. Find the year with maximum population.
23. For each person, count how many flowers are in bloom.
24. Count ways to group overlapping ranges.
25. Count days without meetings.
26. Simulate meeting room allocation with delayed meetings.
27. Determine whether two cuts can divide a rectangle grid into three sections.
28. Count integer points covered by at least one car interval.
29. Maximize free time by rescheduling meetings.
30. Compare a heap-based solution with a sweep-line solution for the same room-allocation problem.

## Viva / theory questions

1. What is an interval?
2. What is the difference between closed and half-open intervals?
3. When do two intervals overlap?
4. Why is sorting by start useful for merging?
5. Why is sorting by end useful for activity selection?
6. Why does earliest-finish greedy maximize the number of compatible activities?
7. What does a min-heap store in Meeting Rooms II?
8. Why can a meeting start exactly when another meeting ends?
9. What is a sweep-line algorithm?
10. What is a difference array?
11. How do you count active intervals at a point?
12. Why are interval intersections solved with two pointers?
13. When is interval scheduling greedy insufficient?
14. How does weighted interval scheduling use DP?
15. Why should an interval query preserve the original query index after sorting?

## Coding answer checklist

For every solution, explain:
- **Endpoint convention:** closed or half-open?
- **Sort key:** start, end, length or query?
- **Invariant:** what does the current range, heap or active count represent?
- **Transition:** when do you merge, remove, reuse or add?
- **Correctness:** why is the greedy or sweep-line decision safe?
- **Complexity:** time and auxiliary space.
- **Edge cases:** empty list, nested ranges, duplicates, touching endpoints and one interval.

## Suggested timed practice

- Merge + insert: 25 minutes.
- Greedy scheduling + removal: 25 minutes.
- Meeting rooms + heap: 30 minutes.
- Intersection + two pointers: 20 minutes.
- Calendar + sweep line: 35 minutes.
- Query + offline heap: 35 minutes.

Use C# for every submission. First type the solution yourself, then compare with the reference.


## P3 — Advanced implementation exercises

31. Remove a half-open interval from a sorted, disjoint list.
32. Find the earliest common available slot between two sorted schedules.
33. Maintain the count of covered integers after dynamic interval additions.
34. Implement a Range Module supporting add, query and remove.
35. Schedule required active time points for a list of tasks.
36. For every interval, find the interval with the smallest start at least its end.
37. Return all missing ranges between lower and upper.
38. Check whether every integer in a small target range is covered.
39. Combine segment colors over overlapping ranges using a weighted sweep line.
40. Simulate falling squares using coordinate compression and range maximum queries.

Reference implementations: [P3 Additional Interval Solutions](17-P3-Additional-Interval-Solutions.md).

## Extra viva questions

16. Why does a heap with one end time per allocated room need only one dequeue for each new meeting?
17. How is that different from a heap containing only active meetings?
18. Why does Reschedule Meetings I use a window of k+1 gaps?
19. Why must Reschedule Meetings II check a non-adjacent gap?
20. What does a dynamic segment-tree node store in CountIntervals?
21. How do half-open intervals map to unit-segment indices in Range Module?
22. Why does weighted interval scheduling need DP rather than earliest-finish greedy?
23. What is the difference between a difference array and a dynamic segment tree?
