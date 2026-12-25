# 12 — P1 Interval Solutions (Questions 11–20)

These solutions cover calendars, online intervals, offline queries, weighted scheduling and greedy coverage.

## 11. My Calendar I — #729

**Idea:** Bookings are half-open. Reject if start < existingEnd and existingStart < end.
~~~csharp
public class MyCalendar
{
    private readonly List<int[]> bookings =
        new List<int[]>();

    public bool Book(int start, int end)
    {
        foreach (int[] booking in bookings)
        {
            if (start < booking[1] && booking[0] < end)
                return false;
        }

        bookings.Add(new int[] { start, end });
        return true;
    }
}
~~~
Time O(N) per booking, space O(N).

## 12. My Calendar II — #731

**Idea:** Track all bookings and all pairwise double-booked intersections. Reject if a new booking intersects an existing double-booked range.
~~~csharp
public class MyCalendarTwo
{
    private readonly List<int[]> bookings =
        new List<int[]>();

    private readonly List<int[]> overlaps =
        new List<int[]>();

    public bool Book(int start, int end)
    {
        foreach (int[] range in overlaps)
        {
            if (start < range[1] && range[0] < end)
                return false;
        }

        foreach (int[] booking in bookings)
        {
            int left = Math.Max(start, booking[0]);
            int right = Math.Min(end, booking[1]);

            if (left < right)
                overlaps.Add(new int[] { left, right });
        }

        bookings.Add(new int[] { start, end });
        return true;
    }
}
~~~
Time O(N) per booking, space O(N²) worst case for stored intersections.

## 13. My Calendar III — #732

**Idea:** Store +1 at each start and -1 at each end in an ordered map. The prefix sum is the number of active bookings.
~~~csharp
public class MyCalendarThree
{
    private readonly SortedDictionary<int, int> delta =
        new SortedDictionary<int, int>();

    public int Book(int start, int end)
    {
        if (!delta.ContainsKey(start))
            delta[start] = 0;

        if (!delta.ContainsKey(end))
            delta[end] = 0;

        delta[start]++;
        delta[end]--;

        int active = 0;
        int maximum = 0;

        foreach (var item in delta)
        {
            active += item.Value;
            maximum = Math.Max(maximum, active);
        }

        return maximum;
    }
}
~~~
Time O(K log K) for updates plus O(K) scan per booking, where K is the number of distinct event coordinates. This is a simple implementation for the original constraints.

## 14. Data Stream as Disjoint Intervals — #352

**Idea:** Store unique numbers in a SortedSet, then combine consecutive values when producing the answer.
~~~csharp
public class SummaryRanges
{
    private readonly SortedSet<int> values =
        new SortedSet<int>();

    public void AddNum(int value)
    {
        values.Add(value);
    }

    public int[][] GetIntervals()
    {
        var result = new List<int[]>();
        int start = 0;
        int end = 0;
        bool first = true;

        foreach (int value in values)
        {
            if (first)
            {
                start = end = value;
                first = false;
            }
            else if ((long)value == (long)end + 1)
            {
                end = value;
            }
            else
            {
                result.Add(new int[] { start, end });
                start = end = value;
            }
        }

        if (!first)
            result.Add(new int[] { start, end });

        return result.ToArray();
    }
}
~~~
AddNum O(log N); GetIntervals O(N).

## 15. Minimum Interval to Include Each Query — #1851

**Idea:** Sort intervals by start and queries by value. A min-heap stores candidate intervals by length; remove candidates that ended before the query.
~~~csharp
public int[] MinInterval(int[][] intervals, int[] queries)
{
    Array.Sort(intervals,
        (a, b) => a[0].CompareTo(b[0]));

    var ordered = new (int Value, int Index)[queries.Length];

    for (int i = 0; i < queries.Length; i++)
        ordered[i] = (queries[i], i);

    Array.Sort(ordered,
        (a, b) => a.Value.CompareTo(b.Value));

    var heap =
        new PriorityQueue<(int Length, int End), int>();

    int[] answer = new int[queries.Length];
    int index = 0;

    foreach (var query in ordered)
    {
        int point = query.Value;

        while (index < intervals.Length &&
               intervals[index][0] <= point)
        {
            int start = intervals[index][0];
            int end = intervals[index][1];
            int length = end - start + 1;

            heap.Enqueue((length, end), length);
            index++;
        }

        while (heap.Count > 0 && heap.Peek().End < point)
            heap.Dequeue();

        answer[query.Index] =
            heap.Count == 0 ? -1 : heap.Peek().Length;
    }

    return answer;
}
~~~
Time O((N + Q) log(N + Q)), space O(N + Q). Intervals are inclusive, so end == query is still valid.

## 16. Two Best Non-Overlapping Events — #2054

**Idea:** Keep completed events in a min-heap by end time. Before each event, update the best value among events that have already ended.
~~~csharp
public int MaxTwoEvents(int[][] events)
{
    Array.Sort(events,
        (a, b) => a[0].CompareTo(b[0]));

    var heap =
        new PriorityQueue<(int End, int Value), int>();

    int bestPrevious = 0;
    int answer = 0;

    foreach (int[] e in events)
    {
        int start = e[0];
        int end = e[1];
        int value = e[2];

        // Event endpoints are inclusive: previous end < start.
        while (heap.Count > 0 && heap.Peek().End < start)
        {
            var finished = heap.Dequeue();
            bestPrevious = Math.Max(
                bestPrevious, finished.Value);
        }

        answer = Math.Max(answer, bestPrevious + value);
        heap.Enqueue((end, value), end);
    }

    return answer;
}
~~~
Time O(N log N), space O(N).

## 17. Maximum Profit in Job Scheduling — #1235

**Idea:** Sort jobs by start. At each job, choose between skipping it and taking it plus the best compatible job found by binary search.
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

    Array.Sort(jobs,
        (a, b) => a[0].CompareTo(b[0]));

    int[] starts = new int[n];

    for (int i = 0; i < n; i++)
        starts[i] = jobs[i][0];

    int[] dp = new int[n + 1];

    int LowerBound(int target)
    {
        int left = 0;
        int right = n;

        while (left < right)
        {
            int mid = left + (right - left) / 2;

            if (starts[mid] < target)
                left = mid + 1;
            else
                right = mid;
        }

        return left;
    }

    for (int i = n - 1; i >= 0; i--)
    {
        int next = LowerBound(jobs[i][1]);
        int take = jobs[i][2] + dp[next];
        int skip = dp[i + 1];
        dp[i] = Math.Max(take, skip);
    }

    return dp[0];
}
~~~
Time O(N log N), space O(N). This assumes a job ending at time t can be followed by one starting at t.

## 18. Video Stitching — #1024

**Idea:** At every step, consider all clips starting at or before the current covered end. Extend coverage as far as possible.
~~~csharp
public int VideoStitching(int[][] clips, int time)
{
    if (time == 0)
        return 0;

    Array.Sort(clips, (a, b) =>
    {
        int byStart = a[0].CompareTo(b[0]);

        if (byStart != 0)
            return byStart;

        return b[1].CompareTo(a[1]);
    });

    int count = 0;
    int currentEnd = 0;
    int farthest = 0;
    int i = 0;

    while (currentEnd < time)
    {
        while (i < clips.Length &&
               clips[i][0] <= currentEnd)
        {
            farthest = Math.Max(farthest, clips[i][1]);
            i++;
        }

        if (farthest == currentEnd)
            return -1;

        count++;
        currentEnd = farthest;
    }

    return count;
}
~~~
Time O(N log N), space O(1) extra apart from sorting.

## 19. Minimum Number of Taps to Open to Water a Garden — #1326

**Idea:** Convert each tap into a coverage interval. Store the farthest reach for each possible left endpoint, then use the same greedy range-extension idea as Jump Game II.
~~~csharp
public int MinTaps(int n, int[] ranges)
{
    if (n == 0)
        return 0;

    int[] farthestFrom = new int[n + 1];

    for (int i = 0; i <= n; i++)
    {
        int left = Math.Max(0, i - ranges[i]);
        int right = Math.Min(n, i + ranges[i]);

        farthestFrom[left] =
            Math.Max(farthestFrom[left], right);
    }

    int taps = 0;
    int currentEnd = 0;
    int farthest = 0;

    for (int i = 0; i <= n; i++)
    {
        if (i > farthest)
            return -1;

        farthest = Math.Max(farthest, farthestFrom[i]);

        if (i == currentEnd && i < n)
        {
            if (farthest == currentEnd)
                return -1;

            taps++;
            currentEnd = farthest;
        }
    }

    return taps;
}
~~~
Time O(N), space O(N).

## 20. Maximum Number of Events That Can Be Attended — #1353

**Idea:** Move day by day. Add events that have started to a min-heap of end days, discard expired events, and attend the event ending earliest.
~~~csharp
public int MaxEvents(int[][] events)
{
    Array.Sort(events,
        (a, b) => a[0].CompareTo(b[0]));

    var ends = new PriorityQueue<int, int>();

    int i = 0;
    int day = 0;
    int attended = 0;

    while (i < events.Length || ends.Count > 0)
    {
        if (ends.Count == 0 && i < events.Length)
            day = Math.Max(day, events[i][0]);

        while (i < events.Length && events[i][0] <= day)
        {
            ends.Enqueue(events[i][1], events[i][1]);
            i++;
        }

        while (ends.Count > 0 && ends.Peek() < day)
            ends.Dequeue();

        if (ends.Count > 0)
        {
            ends.Dequeue();
            attended++;
            day++;
        }
    }

    return attended;
}
~~~
Time O(N log N), space O(N).

## P1 pattern recap

- Calendar I: overlap test.
- Calendar II: intersections of double bookings.
- Calendar III: ordered event deltas.
- SummaryRanges: SortedSet + consecutive scan.
- Minimum Interval: offline queries + min-heap.
- Two Best Events: heap of completed events.
- Job Scheduling: DP + binary search.
- Video Stitching / Taps: greedy range extension.
- Max Events: min-heap by end day.
