# 03 — Sorting and Merging Intervals

## 1. Merge Intervals — LeetCode #56

**Pattern:** Sort by start. Keep the current merged range. If the next interval overlaps it, extend the end; otherwise, save the current range and start a new one.

~~~csharp
public int[][] Merge(int[][] intervals)
{
    if (intervals == null || intervals.Length == 0)
        return Array.Empty<int[]>();

    Array.Sort(intervals,
        (a, b) => a[0].CompareTo(b[0]));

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

The <= condition treats touching closed intervals as mergeable, matching the usual LeetCode #56 convention.

## 2. Dry run

Input:
~~~text
[1,3], [2,6], [8,10], [15,18]
~~~

- Start with [1,3].
- [2,6] overlaps, so current becomes [1,6].
- [8,10] is separate; save [1,6].
- [15,18] is separate; save [8,10].
- Save the final range.

Output:
~~~text
[1,6], [8,10], [15,18]
~~~

## 3. Complexity

- Sorting: O(N log N).
- Scan: O(N).
- Result storage: O(N).
- Overall: O(N log N) time and O(N) output space.

## 4. Common mistakes

- Sorting by end instead of start for the standard merge algorithm.
- Forgetting to add the final active interval after the loop.
- Updating the end with the next end directly instead of Math.Max.
- Using < when the problem treats touching closed endpoints as overlapping.
- Assuming input is sorted when the statement does not guarantee it.

## 5. Alternative: merge in-place

If modifying the input is allowed, a write pointer can store merged intervals at the beginning of the sorted array. This can reduce additional list storage, but returning a trimmed array may still allocate.

## 6. Recognition clues

Use this pattern when the task says:
- Merge overlapping ranges.
- Combine continuous coverage.
- Return disjoint ranges.
- Normalize a list of ranges.
