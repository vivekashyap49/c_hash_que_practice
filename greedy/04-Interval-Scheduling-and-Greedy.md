# 04 — Interval Scheduling and Greedy

Interval problems commonly ask for the maximum number of compatible intervals, the minimum number to remove, or the minimum number of points needed to hit every interval.

## 1. Activity selection / maximum compatible intervals
Rule: sort by finish time and repeatedly choose the next interval whose start is at or after the last selected finish (for half-open intervals [start, end)).

~~~csharp
public int MaxActivities(int[][] activities)
{
    Array.Sort(activities, (a, b) => a[1].CompareTo(b[1]));

    int count = 0;
    int lastEnd = int.MinValue;

    foreach (int[] activity in activities)
    {
        if (activity[0] >= lastEnd)
        {
            count++;
            lastEnd = activity[1];
        }
    }

    return count;
}
~~~

Check the problem's interval convention. If touching endpoints overlap, use a strict comparison instead.

## 2. Non-overlapping Intervals
To remove the minimum number of intervals, maximize the number kept. Sort by end and keep an interval when it is compatible with the last kept interval.

For the standard LeetCode problem, intervals that touch at an endpoint do not overlap: start >= previousEnd is compatible.

## 3. Minimum Arrows to Burst Balloons
Each balloon is a closed interval [start, end]. Sort by end. Place an arrow at the earliest end of the first uncovered balloon. This arrow also covers every later balloon whose start is <= that end.

Closed interval detail: start <= arrowPosition means the balloon is hit.

## 4. Merge Intervals is related but not identical
Merge Intervals sorts by start and combines overlapping ranges. It is an interval-processing problem, but the objective is not a classic greedy maximization of a count.

~~~csharp
public int[][] Merge(int[][] intervals)
{
    if (intervals.Length == 0) return Array.Empty<int[]>();

    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
    var result = new List<int[]>();

    int start = intervals[0][0];
    int end = intervals[0][1];

    for (int i = 1; i < intervals.Length; i++)
    {
        if (intervals[i][0] <= end)
        {
            end = Math.Max(end, intervals[i][1]);
        }
        else
        {
            result.Add(new[] { start, end });
            start = intervals[i][0];
            end = intervals[i][1];
        }
    }

    result.Add(new[] { start, end });
    return result.ToArray();
}
~~~

## 5. Course Schedule III
Sort courses by deadline. Add each duration to a max-heap. If total duration exceeds the current deadline, remove the longest course selected so far.

Why the replacement works: among the selected courses, removing the longest frees the most time while keeping the number of courses reduced by only one. This preserves the greatest chance of fitting future courses.

## 6. Event attendance
Sort events by start day. For each day, add all events that have started to a min-heap by end day. Attend the event that ends earliest, skipping expired events.

## 7. Common interval mistakes
- Using start-time sorting for a maximum-compatible-interval problem.
- Mixing closed and half-open interval semantics.
- Forgetting equal end points.
- Treating touching intervals as overlapping when the problem says otherwise.
- Failing to handle negative coordinates.
- Using int when endpoint arithmetic can overflow.
