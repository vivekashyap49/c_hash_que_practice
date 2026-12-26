# 17 — P3 Additional Interval Solutions (Questions 31–40)

These are independent LeetCode-style C# solutions. Add the namespaces required by the judge. The Employee Free Time and Reschedule Meetings implementations below also complete solution gaps for problems already listed in P2; they are not counted as new questions in the 40-question list.

## 31. Remove Interval — #1272

**Idea:** The intervals and removal range are half-open. Keep disjoint intervals; for an overlap, retain the left and/or right remainder.

~~~csharp
public IList<IList<int>> RemoveInterval(
    IList<IList<int>> intervals,
    IList<int> toBeRemoved)
{
    int removeStart = toBeRemoved[0];
    int removeEnd = toBeRemoved[1];

    var answer = new List<IList<int>>();

    foreach (IList<int> interval in intervals)
    {
        int start = interval[0];
        int end = interval[1];

        if (end <= removeStart || start >= removeEnd)
        {
            answer.Add(new List<int> { start, end });
            continue;
        }

        if (start < removeStart)
            answer.Add(new List<int> { start, removeStart });

        if (end > removeEnd)
            answer.Add(new List<int> { removeEnd, end });
    }

    return answer;
}
~~~

Time O(N), output space O(N). The input intervals are sorted and pairwise disjoint.

## 32. Meeting Scheduler — #1229

**Idea:** Both slot lists are sorted. Intersect the current slots; if the overlap is long enough, return the earliest required-duration window. Otherwise advance the slot that ends first.

~~~csharp
public IList<int> MinAvailableDuration(
    int[][] slots1, int[][] slots2, int duration)
{
    Array.Sort(slots1, (a, b) => a[0].CompareTo(b[0]));
    Array.Sort(slots2, (a, b) => a[0].CompareTo(b[0]));

    int i = 0;
    int j = 0;

    while (i < slots1.Length && j < slots2.Length)
    {
        int start = Math.Max(slots1[i][0], slots2[j][0]);
        int end = Math.Min(slots1[i][1], slots2[j][1]);

        if (end - start >= duration)
            return new List<int> { start, start + duration };

        if (slots1[i][1] < slots2[j][1])
            i++;
        else
            j++;
    }

    return new List<int>();
}
~~~

Time O(N log N + M log M), space O(1) extra apart from sorting.

## 33. Count Integers in Intervals — #2276

**Idea:** Maintain the union of inclusive integer ranges using a dynamic segment tree over [1, 1,000,000,000]. Each node stores whether its entire segment is covered and the number of covered integers below it.

~~~csharp
public class CountIntervals
{
    private const int MIN = 1;
    private const int MAX = 1000000000;

    private class Node
    {
        public bool Full;
        public long CoveredLength;
        public Node Left;
        public Node Right;
    }

    private readonly Node root = new Node();

    public void Add(int left, int right)
    {
        Add(root, MIN, MAX, left, right);
    }

    public int Count()
    {
        return (int)root.CoveredLength;
    }

    private void Add(
        Node node, int low, int high,
        int queryLeft, int queryRight)
    {
        if (node.Full)
            return;

        if (queryLeft <= low && high <= queryRight)
        {
            node.Full = true;
            node.CoveredLength = (long)high - low + 1;
            node.Left = null;
            node.Right = null;
            return;
        }

        int mid = low + (high - low) / 2;

        if (queryLeft <= mid)
        {
            if (node.Left == null)
                node.Left = new Node();

            Add(node.Left, low, mid, queryLeft, queryRight);
        }

        if (queryRight > mid)
        {
            if (node.Right == null)
                node.Right = new Node();

            Add(node.Right, mid + 1, high, queryLeft, queryRight);
        }

        long leftCount = node.Left == null
            ? 0
            : node.Left.CoveredLength;

        long rightCount = node.Right == null
            ? 0
            : node.Right.CoveredLength;

        node.CoveredLength = leftCount + rightCount;

        long segmentLength = (long)high - low + 1;

        if (node.CoveredLength == segmentLength)
        {
            node.Full = true;
            node.Left = null;
            node.Right = null;
        }
    }
}
~~~

Time O(log C) per Add for coordinate domain size C; Count is O(1). Dynamic nodes use O(number of visited segment-tree nodes) space. There is no remove operation in this problem.

## 34. Range Module — #715

**Idea:** The module uses half-open ranges. Represent each unit segment [x,x+1) by integer index x, so [left,right) becomes the inclusive index range [left,right-1]. A dynamic segment tree stores 0 = uncovered, 1 = covered and -1 = mixed.

~~~csharp
public class RangeModule
{
    private const int MIN = 0;
    private const int MAX = 999999999;

    private class Node
    {
        // 0 = all uncovered, 1 = all covered, -1 = mixed.
        public int State;
        public Node Left;
        public Node Right;
    }

    private readonly Node root = new Node();

    public void AddRange(int left, int right)
    {
        if (left < right)
            Update(root, MIN, MAX, left, right - 1, 1);
    }

    public bool QueryRange(int left, int right)
    {
        if (left >= right)
            return true;

        return Query(root, MIN, MAX, left, right - 1);
    }

    public void RemoveRange(int left, int right)
    {
        if (left < right)
            Update(root, MIN, MAX, left, right - 1, 0);
    }

    private void Update(
        Node node, int low, int high,
        int queryLeft, int queryRight, int value)
    {
        if (queryLeft <= low && high <= queryRight)
        {
            node.State = value;
            node.Left = null;
            node.Right = null;
            return;
        }

        if (node.State == value)
            return;

        int mid = low + (high - low) / 2;

        if (node.State != -1)
        {
            node.Left = new Node { State = node.State };
            node.Right = new Node { State = node.State };
            node.State = -1;
        }

        if (queryLeft <= mid)
            Update(node.Left, low, mid,
                queryLeft, queryRight, value);

        if (queryRight > mid)
            Update(node.Right, mid + 1, high,
                queryLeft, queryRight, value);

        if (node.Left.State == node.Right.State &&
            node.Left.State != -1)
        {
            node.State = node.Left.State;
            node.Left = null;
            node.Right = null;
        }
        else
        {
            node.State = -1;
        }
    }

    private bool Query(
        Node node, int low, int high,
        int queryLeft, int queryRight)
    {
        if (node.State == 1)
            return true;

        if (node.State == 0)
            return false;

        int mid = low + (high - low) / 2;

        if (queryLeft <= mid &&
            !Query(node.Left, low, mid, queryLeft, queryRight))
            return false;

        if (queryRight > mid &&
            !Query(node.Right, mid + 1, high,
                queryLeft, queryRight))
            return false;

        return true;
    }
}
~~~

Time O(log C) per operation for coordinate domain size C; dynamic nodes use O(number of visited segment-tree nodes) space. The implementation assumes the problem's non-empty query ranges and coordinate bounds.

## 35. Minimum Time to Complete All Tasks — #2589

**Idea:** Each task is [start,end,duration]. Process tasks by end time. Reuse already-on time points; if more are needed, turn on the latest available points first. The coordinate bound is small in this problem.

~~~csharp
public int FindMinimumTime(int[][] tasks)
{
    Array.Sort(tasks, (a, b) => a[1].CompareTo(b[1]));

    bool[] on = new bool[2001];
    int answer = 0;

    foreach (int[] task in tasks)
    {
        int start = task[0];
        int end = task[1];
        int duration = task[2];

        int alreadyOn = 0;

        for (int time = start; time <= end; time++)
        {
            if (on[time])
                alreadyOn++;
        }

        for (int time = end;
             alreadyOn < duration;
             time--)
        {
            if (!on[time])
            {
                on[time] = true;
                alreadyOn++;
                answer++;
            }
        }
    }

    return answer;
}
~~~

Time O(N × U), space O(U), where U is the maximum time coordinate (2,000 in the problem constraints). Selecting the latest available time points preserves the most flexibility for future tasks.

## 36. Find Right Interval — #436

**Idea:** Sort interval starts while retaining original indices. For each interval, binary-search the first start that is at least its end.

~~~csharp
public int[] FindRightInterval(int[][] intervals)
{
    int n = intervals.Length;

    var starts = new (int Start, int Index)[n];

    for (int i = 0; i < n; i++)
        starts[i] = (intervals[i][0], i);

    Array.Sort(starts, (a, b) =>
    {
        int byStart = a.Start.CompareTo(b.Start);

        return byStart != 0
            ? byStart
            : a.Index.CompareTo(b.Index);
    });

    int[] answer = new int[n];

    for (int i = 0; i < n; i++)
    {
        int target = intervals[i][1];
        int left = 0;
        int right = n;

        while (left < right)
        {
            int mid = left + (right - left) / 2;

            if (starts[mid].Start < target)
                left = mid + 1;
            else
                right = mid;
        }

        answer[i] = left == n ? -1 : starts[left].Index;
    }

    return answer;
}
~~~

Time O(N log N), space O(N). Sorting by original index for equal starts makes the result deterministic and selects the smallest original index if duplicate starts are allowed.

## 37. Missing Ranges — #163

**Idea:** Maintain the next missing value. When the next array value is larger, output the gap before it. Use long for boundary arithmetic so incrementing an int endpoint cannot overflow.

~~~csharp
public IList<string> FindMissingRanges(
    int[] nums, int lower, int upper)
{
    var answer = new List<string>();
    long next = lower;

    void AddRange(long start, long end)
    {
        if (start > end)
            return;

        if (start == end)
            answer.Add(start.ToString());
        else
            answer.Add(start.ToString() + "->" + end.ToString());
    }

    foreach (int value in nums)
    {
        long current = value;

        if (current < next)
            continue;

        if (current > upper)
            break;

        if (current > next)
            AddRange(next, current - 1);

        next = current + 1;

        if (next > upper)
            break;
    }

    if (next <= upper)
        AddRange(next, upper);

    return answer;
}
~~~

Time O(N + K), where K is the number of returned ranges; auxiliary space O(K) for the result.

## 38. Check if All the Integers in a Range Are Covered — #1893

**Idea:** The value domain is tiny (1 to 50). Mark every covered integer, then check the requested range.

~~~csharp
public bool IsCovered(int[][] ranges, int left, int right)
{
    bool[] covered = new bool[51];

    foreach (int[] range in ranges)
    {
        for (int value = range[0]; value <= range[1]; value++)
            covered[value] = true;
    }

    for (int value = left; value <= right; value++)
    {
        if (!covered[value])
            return false;
    }

    return true;
}
~~~

Time O(total covered coordinates + range length), space O(51). This direct solution is appropriate because the problem explicitly bounds coordinates.

## 39. Describe the Painting — #1943

**Idea:** Add each segment's color at its start and subtract it at its end. A sorted sweep over event coordinates gives the combined color on each elementary interval.

~~~csharp
public IList<IList<long>> SplitPainting(int[][] segments)
{
    var changes = new SortedDictionary<int, long>();

    foreach (int[] segment in segments)
    {
        int start = segment[0];
        int end = segment[1];
        long color = segment[2];

        if (!changes.ContainsKey(start))
            changes[start] = 0;

        if (!changes.ContainsKey(end))
            changes[end] = 0;

        changes[start] += color;
        changes[end] -= color;
    }

    var answer = new List<IList<long>>();
    long currentColor = 0;
    int previous = 0;
    bool hasPrevious = false;

    foreach (var item in changes)
    {
        int point = item.Key;

        if (hasPrevious && previous < point && currentColor > 0)
        {
            if (answer.Count > 0 &&
                answer[answer.Count - 1][1] == previous &&
                answer[answer.Count - 1][2] == currentColor)
            {
                answer[answer.Count - 1][1] = point;
            }
            else
            {
                answer.Add(new List<long>
                {
                    previous, point, currentColor
                });
            }
        }

        currentColor += item.Value;
        previous = point;
        hasPrevious = true;
    }

    return answer;
}
~~~

Time O(N log N), space O(N). Use long for the accumulated color because many overlapping segments can make the sum exceed Int32.

## 40. Falling Squares — #699

**Idea:** Coordinate-compress every square's left and right boundary. Each elementary compressed span stores its current height. A range-maximum query finds the landing height; a range assignment updates the square's footprint.

~~~csharp
public IList<int> FallingSquares(int[][] positions)
{
    if (positions.Length == 0)
        return new List<int>();

    var coordinateSet = new SortedSet<int>();

    foreach (int[] square in positions)
    {
        coordinateSet.Add(square[0]);
        coordinateSet.Add(square[0] + square[1]);
    }

    int[] coordinates = new int[coordinateSet.Count];
    coordinateSet.CopyTo(coordinates);

    var indexOf = new Dictionary<int, int>();

    for (int i = 0; i < coordinates.Length; i++)
        indexOf[coordinates[i]] = i;

    int spanCount = coordinates.Length - 1;
    var tree = new SegmentTree(spanCount);

    var answer = new List<int>();
    int maximumHeight = 0;

    foreach (int[] square in positions)
    {
        int left = indexOf[square[0]];
        int right = indexOf[square[0] + square[1]] - 1;

        int baseHeight = tree.Query(left, right);
        int newHeight = baseHeight + square[1];

        tree.Assign(left, right, newHeight);

        maximumHeight = Math.Max(maximumHeight, newHeight);
        answer.Add(maximumHeight);
    }

    return answer;
}

private class SegmentTree
{
    private readonly int n;
    private readonly int[] maximum;
    private readonly int[] lazy;
    private readonly bool[] hasLazy;

    public SegmentTree(int size)
    {
        n = size;
        maximum = new int[4 * Math.Max(1, n)];
        lazy = new int[4 * Math.Max(1, n)];
        hasLazy = new bool[4 * Math.Max(1, n)];
    }

    public int Query(int left, int right)
    {
        return Query(1, 0, n - 1, left, right);
    }

    public void Assign(int left, int right, int value)
    {
        Assign(1, 0, n - 1, left, right, value);
    }

    private void Apply(int node, int value)
    {
        maximum[node] = value;
        lazy[node] = value;
        hasLazy[node] = true;
    }

    private void Push(int node)
    {
        if (!hasLazy[node])
            return;

        Apply(node * 2, lazy[node]);
        Apply(node * 2 + 1, lazy[node]);
        hasLazy[node] = false;
    }

    private int Query(
        int node, int low, int high,
        int queryLeft, int queryRight)
    {
        if (queryLeft <= low && high <= queryRight)
            return maximum[node];

        Push(node);

        int mid = low + (high - low) / 2;
        int result = 0;

        if (queryLeft <= mid)
            result = Math.Max(result,
                Query(node * 2, low, mid, queryLeft, queryRight));

        if (queryRight > mid)
            result = Math.Max(result,
                Query(node * 2 + 1, mid + 1, high,
                    queryLeft, queryRight));

        return result;
    }

    private void Assign(
        int node, int low, int high,
        int queryLeft, int queryRight, int value)
    {
        if (queryLeft <= low && high <= queryRight)
        {
            Apply(node, value);
            return;
        }

        Push(node);

        int mid = low + (high - low) / 2;

        if (queryLeft <= mid)
            Assign(node * 2, low, mid,
                queryLeft, queryRight, value);

        if (queryRight > mid)
            Assign(node * 2 + 1, mid + 1, high,
                queryLeft, queryRight, value);

        maximum[node] = Math.Max(
            maximum[node * 2],
            maximum[node * 2 + 1]);
    }
}
~~~

Time O(N log N) after coordinate compression, space O(N). Coordinates represent half-open spans [x[i], x[i+1]); a square [left,right) maps to compressed span indices [index(left), index(right)-1].

## Additional P2 implementations — already included in Questions 21, 29 and 30

### Employee Free Time — #759

**Idea:** Flatten every employee's busy intervals, sort by start and merge the busy ranges. Gaps between merged busy ranges are common free time. The judge supplies the Interval class; do not redeclare it if already present.

~~~csharp
public IList<Interval> EmployeeFreeTime(
    IList<IList<Interval>> schedule)
{
    var busy = new List<Interval>();

    foreach (IList<Interval> employee in schedule)
    {
        foreach (Interval interval in employee)
            busy.Add(interval);
    }

    if (busy.Count == 0)
        return new List<Interval>();

    busy.Sort((a, b) => a.start.CompareTo(b.start));

    var answer = new List<Interval>();
    int currentEnd = busy[0].end;

    for (int i = 1; i < busy.Count; i++)
    {
        if (busy[i].start > currentEnd)
            answer.Add(new Interval(currentEnd, busy[i].start));

        currentEnd = Math.Max(currentEnd, busy[i].end);
    }

    return answer;
}
~~~

Time O(T log T), space O(T), where T is the total number of busy intervals.

### Reschedule Meetings for Maximum Free Time I — #3439

**Idea:** Rescheduling at most k meetings can combine k+1 consecutive gaps. Use a sliding window over the n+1 gaps.

~~~csharp
public int MaxFreeTime(
    int eventTime, int k,
    int[] startTime, int[] endTime)
{
    int n = startTime.Length;

    if (n == 0)
        return eventTime;

    int[] gaps = new int[n + 1];
    gaps[0] = startTime[0];

    for (int i = 1; i < n; i++)
        gaps[i] = startTime[i] - endTime[i - 1];

    gaps[n] = eventTime - endTime[n - 1];

    int windowSize = Math.Min(k + 1, n + 1);
    long windowSum = 0;
    long answer = 0;

    for (int i = 0; i < gaps.Length; i++)
    {
        windowSum += gaps[i];

        if (i >= windowSize)
            windowSum -= gaps[i - windowSize];

        if (i >= windowSize - 1)
            answer = Math.Max(answer, windowSum);
    }

    return (int)answer;
}
~~~

Time O(N), space O(N).

### Reschedule Meetings for Maximum Free Time II — #3440

**Idea:** For each meeting, combine its adjacent gaps. Add the meeting duration only if a non-adjacent gap can hold the moved meeting.

~~~csharp
public int MaxFreeTime(
    int eventTime,
    int[] startTime,
    int[] endTime)
{
    int n = startTime.Length;

    if (n == 0)
        return eventTime;

    int[] gaps = new int[n + 1];
    gaps[0] = startTime[0];

    for (int i = 1; i < n; i++)
        gaps[i] = startTime[i] - endTime[i - 1];

    gaps[n] = eventTime - endTime[n - 1];

    int[] prefixMax = new int[n + 1];
    int[] suffixMax = new int[n + 1];

    prefixMax[0] = gaps[0];

    for (int i = 1; i <= n; i++)
        prefixMax[i] = Math.Max(prefixMax[i - 1], gaps[i]);

    suffixMax[n] = gaps[n];

    for (int i = n - 1; i >= 0; i--)
        suffixMax[i] = Math.Max(suffixMax[i + 1], gaps[i]);

    int answer = 0;

    foreach (int gap in gaps)
        answer = Math.Max(answer, gap);

    for (int i = 0; i < n; i++)
    {
        int duration = endTime[i] - startTime[i];
        int candidate = gaps[i] + gaps[i + 1];
        int largestOtherGap = 0;

        if (i > 0)
            largestOtherGap = Math.Max(
                largestOtherGap, prefixMax[i - 1]);

        if (i + 2 <= n)
            largestOtherGap = Math.Max(
                largestOtherGap, suffixMax[i + 2]);

        if (largestOtherGap >= duration)
            candidate += duration;

        answer = Math.Max(answer, candidate);
    }

    return answer;
}
~~~

Time O(N), space O(N).

## P3 pattern recap

| Question | Main pattern |
|---:|---|
| 31 | Half-open interval subtraction |
| 32 | Two-pointer slot intersection |
| 33 | Dynamic segment tree + union length |
| 34 | Lazy assignment segment tree |
| 35 | Greedy by end + latest time points |
| 36 | Sort + lower-bound binary search |
| 37 | Long-safe missing-range scan |
| 38 | Small-domain coverage array |
| 39 | Sweep line + accumulated weights |
| 40 | Coordinate compression + range max/assign |
