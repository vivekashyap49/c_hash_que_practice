# Intervals — C# DSA Practice

An interval is often [start,end]. Sort by start for merging; sort by end for selecting maximum non-overlapping intervals. Confirm whether touching endpoints count as overlap.

## P0
[Merge Intervals #56](https://leetcode.com/problems/merge-intervals/), [Insert Interval #57](https://leetcode.com/problems/insert-interval/), [Non-overlapping Intervals #435](https://leetcode.com/problems/non-overlapping-intervals/), [Meeting Rooms #252](https://leetcode.com/problems/meeting-rooms/), [Meeting Rooms II #253](https://leetcode.com/problems/meeting-rooms-ii/).

## P1
[Minimum Arrows #452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/), [Interval Intersections #986](https://leetcode.com/problems/interval-list-intersections/), [Employee Free Time #759](https://leetcode.com/problems/employee-free-time/), [My Calendar I #729](https://leetcode.com/problems/my-calendar-i/).

## P2
[My Calendar II #731](https://leetcode.com/problems/my-calendar-ii/), [Disjoint Intervals #352](https://leetcode.com/problems/data-stream-as-disjoint-intervals/), [Minimum Interval per Query #1851](https://leetcode.com/problems/minimum-interval-to-include-each-query/).

## C# Merge Intervals — O(n log n)
~~~csharp
public int[][] Merge(int[][] intervals)
{
    if (intervals.Length == 0) return Array.Empty<int[]>();
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
    var answer = new List<int[]>();
    int start = intervals[0][0], end = intervals[0][1];

    for (int i = 1; i < intervals.Length; i++)
    {
        if (intervals[i][0] <= end) end = Math.Max(end, intervals[i][1]);
        else
        {
            answer.Add(new int[] { start, end });
            start = intervals[i][0];
            end = intervals[i][1];
        }
    }
    answer.Add(new int[] { start, end });
    return answer.ToArray();
}
~~~
