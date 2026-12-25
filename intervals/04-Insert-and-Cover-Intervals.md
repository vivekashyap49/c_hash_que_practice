# 04 — Insert, Remove and Cover Intervals

## 1. Insert Interval — LeetCode #57

The input is already sorted and contains non-overlapping intervals. Insert the new interval and return a sorted, non-overlapping result.

Three phases:
1. Add every interval that finishes before the new interval starts.
2. Merge every interval that overlaps the new interval.
3. Add the merged interval and all remaining intervals.

~~~csharp
public int[][] Insert(int[][] intervals, int[] newInterval)
{
    var result = new List<int[]>();
    int i = 0;

    // Intervals strictly before the new interval.
    while (i < intervals.Length &&
           intervals[i][1] < newInterval[0])
    {
        result.Add(intervals[i]);
        i++;
    }

    // Merge every overlapping closed interval.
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

    // Intervals strictly after the merged interval.
    while (i < intervals.Length)
    {
        result.Add(intervals[i]);
        i++;
    }

    return result.ToArray();
}
~~~

Time O(N), auxiliary space O(N) for the returned list. The method may modify newInterval; clone it first if the caller's input must remain unchanged.

## 2. Remove Covered Intervals — LeetCode #1288

An interval is covered if another interval starts no later and ends no earlier.

Sort by:
1. Start ascending.
2. End descending when starts are equal.

Then track the largest end seen so far.

~~~csharp
public int RemoveCoveredIntervals(int[][] intervals)
{
    Array.Sort(intervals, (a, b) =>
    {
        int byStart = a[0].CompareTo(b[0]);

        if (byStart != 0)
            return byStart;

        return b[1].CompareTo(a[1]);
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

Why sort end descending for equal starts? The widest interval comes first, so later intervals with the same start are correctly recognized as covered.

Time O(N log N), space O(1) extra apart from sorting implementation.

## 3. Covered vs overlapping

These are different:
- Overlap means two intervals share at least one point under the chosen endpoint convention.
- Covered means one interval is completely contained inside another.

Example:
- [1, 10] covers [2, 4].
- [1, 5] overlaps [4, 8], but neither covers the other.

## 4. Useful pattern

When a question asks whether an interval is covered, sort by start ascending and, for equal starts, by end descending. Then a single maximum-end variable often solves the problem.
