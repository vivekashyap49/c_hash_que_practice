# 01 — Interval Fundamentals

## 1. What is an interval?

An interval represents a continuous range between two endpoints. In coding problems it is commonly stored as an integer pair:

~~~csharp
int[] interval = { start, end };
~~~

Examples:
- [2, 7] means every point from 2 through 7 when endpoints are inclusive.
- [2, 7) includes 2 but excludes 7.
- [2, 7] and [5, 9] overlap.
- [2, 4] and [5, 8] are disjoint.

The problem statement determines the endpoint convention.

## 2. Common interval tasks

| Task | Goal |
|---|---|
| Merge | Combine overlapping intervals |
| Insert | Insert a new interval into a sorted, disjoint list |
| Scheduling | Select the maximum number of compatible intervals |
| Removal | Remove the minimum number of intervals to eliminate overlaps |
| Meeting rooms | Find the minimum resources needed for all intervals |
| Intersection | Find common portions of two interval lists |
| Coverage | Find whether a range is fully covered |
| Query | Find the shortest / longest interval containing a point |
| Calendar | Accept or reject bookings under overlap constraints |

## 3. Why sorting is important

Sorting transforms a global comparison problem into a local scan.

### Sort by start
Useful when:
- Merging intervals.
- Inserting a new interval.
- Finding overlap groups.
- Processing meetings in arrival order.

~~~csharp
Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
~~~

### Sort by end
Useful when:
- Selecting the maximum number of non-overlapping intervals.
- Minimizing removals.
- Choosing the earliest finishing activity.

~~~csharp
Array.Sort(intervals, (a, b) => a[1].CompareTo(b[1]));
~~~

### Sort by length
Useful when:
- Processing shortest intervals first.
- Answering minimum-interval queries with a heap.

~~~csharp
Array.Sort(intervals, (a, b) =>
    ((long)a[1] - a[0]).CompareTo((long)b[1] - b[0]));
~~~

For potentially large endpoint values, prefer CompareTo over subtraction in comparators to avoid integer overflow.

## 4. Closed vs half-open intervals

- Closed: [start, end]; both endpoints belong to the interval.
- Half-open: [start, end); start belongs, end does not.

Common examples:
- Geometry / coverage problems often use closed intervals.
- Calendar bookings often use half-open time intervals.
- LeetCode problem statements may define their own convention.

See the next chapter before deciding the overlap condition.

## 5. Complexity vocabulary

Let N be the number of intervals.
- Sorting: O(N log N).
- One scan after sorting: O(N).
- Heap insertion/removal: O(log N).
- Binary search in a sorted array: O(log N).
- Sorting plus scanning is usually O(N log N) overall.

## 6. A reusable C# input pattern

~~~csharp
int[][] intervals =
{
    new int[] { 1, 3 },
    new int[] { 2, 6 },
    new int[] { 8, 10 }
};

Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

foreach (int[] interval in intervals)
{
    Console.WriteLine(interval[0] + " " + interval[1]);
}
~~~

## 7. Questions to ask before coding

1. Are endpoints inclusive?
2. Are intervals already sorted?
3. Are input intervals guaranteed to be valid (start <= end)?
4. Can intervals be empty or have equal endpoints?
5. Can duplicate intervals occur?
6. Must the original input order be preserved?
7. Is the answer a count, merged list, boolean, or schedule?
