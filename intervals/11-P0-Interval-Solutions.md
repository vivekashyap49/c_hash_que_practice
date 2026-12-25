# 11 — P0 Interval Solutions (Questions 1–10)

Each section is an independent LeetCode-style method. Use the exact class and method signature required by the platform.

## 1. Merge Intervals — #56

**Idea:** Sort by start and extend the current range whenever the next interval overlaps it.
~~~csharp
public int[][] Merge(int[][] intervals)
{
    if (intervals.Length == 0)
        return Array.Empty<int[]>();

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
            result.Add(new int[] { start, end });
            start = intervals[i][0];
            end = intervals[i][1];
        }
    }

    result.Add(new int[] { start, end });
    return result.ToArray();
}
~~~
Time O(N log N), output space O(N).

## 2. Insert Interval — #57

**Idea:** Add intervals before the new one, merge overlaps, then append the remaining intervals.
~~~csharp
public int[][] Insert(int[][] intervals, int[] newInterval)
{
    var result = new List<int[]>();
    int i = 0;

    while (i < intervals.Length &&
           intervals[i][1] < newInterval[0])
        result.Add(intervals[i++]);

    while (i < intervals.Length &&
           intervals[i][0] <= newInterval[1])
    {
        newInterval[0] = Math.Min(
            newInterval[0], intervals[i][0]);

        newInterval[1] = Math.Max(
            newInterval[1], intervals[i][1]);

        i++;
    }

    result.Add(newInterval);

    while (i < intervals.Length)
        result.Add(intervals[i++]);

    return result.ToArray();
}
~~~
Time O(N), output space O(N). Input intervals are already sorted and pairwise disjoint.

## 3. Non-overlapping Intervals — #435

**Idea:** Keep the interval that finishes earliest. This maximizes the room left for future intervals.
~~~csharp
public int EraseOverlapIntervals(int[][] intervals)
{
    if (intervals.Length == 0)
        return 0;

    Array.Sort(intervals, (a, b) => a[1].CompareTo(b[1]));

    int kept = 1;
    int lastEnd = intervals[0][1];

    for (int i = 1; i < intervals.Length; i++)
    {
        if (intervals[i][0] >= lastEnd)
        {
            kept++;
            lastEnd = intervals[i][1];
        }
    }

    return intervals.Length - kept;
}
~~~
Time O(N log N), O(1) extra space apart from sorting.

## 4. Meeting Rooms — #252

**Idea:** Sort by start. If a meeting starts before the previous meeting ends, a person cannot attend both.
~~~csharp
public bool CanAttendMeetings(int[][] intervals)
{
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

    for (int i = 1; i < intervals.Length; i++)
    {
        if (intervals[i][0] < intervals[i - 1][1])
            return false;
    }

    return true;
}
~~~
Time O(N log N), O(1) extra space apart from sorting. Touching meetings are compatible.

## 5. Meeting Rooms II — #253

**Idea:** The min-heap stores the end time of each allocated room. Reuse the room that becomes free earliest.
~~~csharp
public int MinMeetingRooms(int[][] intervals)
{
    if (intervals.Length == 0)
        return 0;

    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

    var ends = new PriorityQueue<int, int>();

    foreach (int[] meeting in intervals)
    {
        if (ends.Count > 0 && ends.Peek() <= meeting[0])
            ends.Dequeue();

        ends.Enqueue(meeting[1], meeting[1]);
    }

    return ends.Count;
}
~~~
Time O(N log N), space O(N). PriorityQueue requires .NET 6+.

## 6. Minimum Number of Arrows to Burst Balloons — #452

**Idea:** Sort balloons by end. Shoot an arrow at the end of the first balloon; reuse it for every balloon whose start is at or before that point.
~~~csharp
public int FindMinArrowShots(int[][] points)
{
    if (points.Length == 0)
        return 0;

    Array.Sort(points, (a, b) => a[1].CompareTo(b[1]));

    int arrows = 1;
    int arrowPosition = points[0][1];

    for (int i = 1; i < points.Length; i++)
    {
        if (points[i][0] > arrowPosition)
        {
            arrows++;
            arrowPosition = points[i][1];
        }
    }

    return arrows;
}
~~~
Time O(N log N), O(1) extra space apart from sorting. Balloon endpoints are inclusive.

## 7. Interval List Intersections — #986

**Idea:** Intersect the current pair and advance whichever interval ends first.
~~~csharp
public int[][] IntervalIntersection(
    int[][] firstList, int[][] secondList)
{
    var result = new List<int[]>();
    int i = 0;
    int j = 0;

    while (i < firstList.Length && j < secondList.Length)
    {
        int start = Math.Max(
            firstList[i][0], secondList[j][0]);

        int end = Math.Min(
            firstList[i][1], secondList[j][1]);

        if (start <= end)
            result.Add(new int[] { start, end });

        if (firstList[i][1] < secondList[j][1])
            i++;
        else
            j++;
    }

    return result.ToArray();
}
~~~
Time O(N + M), output space O(K).

## 8. Remove Covered Intervals — #1288

**Idea:** Sort start ascending and end descending. Count only intervals that extend the maximum end seen so far.
~~~csharp
public int RemoveCoveredIntervals(int[][] intervals)
{
    Array.Sort(intervals, (a, b) =>
    {
        int byStart = a[0].CompareTo(b[0]);

        return byStart != 0
            ? byStart
            : b[1].CompareTo(a[1]);
    });

    int count = 0;
    int maximumEnd = int.MinValue;

    foreach (int[] interval in intervals)
    {
        if (interval[1] > maximumEnd)
        {
            count++;
            maximumEnd = interval[1];
        }
    }

    return count;
}
~~~
Time O(N log N), O(1) extra space apart from sorting.

## 9. Divide Intervals Into Minimum Number of Groups — #2406

**Idea:** Sort by start. Reuse a group only if its previous interval ends strictly before the new interval starts. Endpoints are inclusive.
~~~csharp
public int MinGroups(int[][] intervals)
{
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

    var ends = new PriorityQueue<int, int>();

    foreach (int[] interval in intervals)
    {
        if (ends.Count > 0 && ends.Peek() < interval[0])
            ends.Dequeue();

        ends.Enqueue(interval[1], interval[1]);
    }

    return ends.Count;
}
~~~
Time O(N log N), space O(N). The strict less-than is different from Meeting Rooms II.

## 10. Car Pooling — #1094

**Idea:** Passenger count increases at pickup and decreases at drop-off. Scan the location deltas and check capacity.
~~~csharp
public bool CarPooling(int[][] trips, int capacity)
{
    int[] change = new int[1001];

    foreach (int[] trip in trips)
    {
        int passengers = trip[0];
        int from = trip[1];
        int to = trip[2];

        change[from] += passengers;
        change[to] -= passengers;
    }

    int current = 0;

    for (int location = 0; location <= 1000; location++)
    {
        current += change[location];

        if (current > capacity)
            return false;
    }

    return true;
}
~~~
Time O(N + 1001), space O(1001). This uses the location constraints from the problem.

## P0 pattern recap

- #56: sort by start, merge.
- #57: three-phase insertion.
- #435: sort by end, keep earliest finish.
- #252: adjacent overlap check.
- #253: min-heap of room end times.
- #452: sort by end, place arrows greedily.
- #986: two pointers.
- #1288: start ascending, end descending.
- #2406: min-heap with inclusive endpoint rule.
- #1094: difference array.
