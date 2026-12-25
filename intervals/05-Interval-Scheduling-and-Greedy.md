# 05 — Interval Scheduling and Greedy

## 1. Maximum number of non-overlapping intervals

To select as many compatible intervals as possible:
1. Sort by end time ascending.
2. Select the first interval.
3. Select the next interval whose start is at least the selected end, under half-open scheduling semantics.
4. Continue.

Why earliest finish? It leaves the largest possible remaining time for future activities.

~~~csharp
public int MaxNonOverlapping(int[][] intervals)
{
    if (intervals.Length == 0)
        return 0;

    Array.Sort(intervals,
        (a, b) => a[1].CompareTo(b[1]));

    int count = 0;
    int lastEnd = int.MinValue;

    foreach (int[] interval in intervals)
    {
        if (interval[0] >= lastEnd)
        {
            count++;
            lastEnd = interval[1];
        }
    }

    return count;
}
~~~

This uses the common meeting-scheduling convention that one activity may start exactly when another ends. If the problem treats closed endpoints as conflicting, change the compatibility test to start > lastEnd.

## 2. Non-overlapping Intervals — LeetCode #435

The goal is to remove the fewest intervals so the remaining intervals are non-overlapping. This is equivalent to keeping the maximum number of compatible intervals.

~~~csharp
public int EraseOverlapIntervals(int[][] intervals)
{
    if (intervals.Length == 0)
        return 0;

    Array.Sort(intervals,
        (a, b) => a[1].CompareTo(b[1]));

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

For LeetCode #435, touching endpoints are compatible in the standard formulation.

## 3. Weighted interval scheduling

When each interval has a profit or weight, choosing the earliest finish is not enough. A short low-profit interval might block a long high-profit one.

Use dynamic programming:
- Sort jobs by start time.
- For each job, binary-search the first job whose start is at least the current job's end.
- Either skip the current job or take its profit plus the best compatible suffix.

~~~csharp
public int JobScheduling(
    int[] startTime, int[] endTime, int[] profit)
{
    int n = startTime.Length;
    var jobs = new int[n][];

    for (int i = 0; i < n; i++)
        jobs[i] = new int[] {
            startTime[i], endTime[i], profit[i]
        };

    Array.Sort(jobs, (a, b) =>
        a[0].CompareTo(b[0]));

    int[] starts = new int[n];

    for (int i = 0; i < n; i++)
        starts[i] = jobs[i][0];

    int[] memo = new int[n];
    Array.Fill(memo, -1);

    int Dfs(int index)
    {
        if (index == n)
            return 0;

        if (memo[index] != -1)
            return memo[index];

        int next = LowerBound(starts, jobs[index][1]);

        int take = jobs[index][2] + Dfs(next);
        int skip = Dfs(index + 1);

        memo[index] = Math.Max(take, skip);
        return memo[index];
    }

    return Dfs(0);
}

private int LowerBound(int[] values, int target)
{
    int left = 0;
    int right = values.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (values[mid] < target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(N log N), space O(N). This assumes jobs that end at time t may be followed by jobs starting at t, as in the standard problem.

## 4. Greedy or DP?

| Problem | Best first approach |
|---|---|
| Max number of compatible activities | Greedy by end |
| Minimum removals for no overlap | Greedy by end |
| Maximum total profit from jobs | DP + binary search |
| Select up to two non-overlapping events | Sort + heap or DP |
| Attend maximum number of events | Sort + min-heap |

## 5. Proof idea: exchange argument

Suppose an optimal schedule starts with an interval that ends later than the earliest-finishing interval. Replace that first interval with the earliest-finishing one. The replacement cannot reduce the time available for later intervals. Therefore, there exists an optimal schedule that begins with the greedy choice.

## 6. Common mistake

Do not use earliest-finish greedy when intervals have different profits and the objective is maximum total profit. That is a weighted scheduling problem and needs DP.
