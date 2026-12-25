# 13 — P2 and Advanced Interval Solutions

These are stretch problems. Complete the P0 and P1 patterns first.

## 21. Maximum Population Year — #1854

**Idea:** Birth adds one person; death removes one person in the death year. Use a difference array. The death year is exclusive.
~~~csharp
public int MaximumPopulation(int[][] logs)
{
    int[] change = new int[101];

    foreach (int[] log in logs)
    {
        change[log[0] - 1950]++;
        change[log[1] - 1950]--;
    }

    int population = 0;
    int maximum = 0;
    int answer = 1950;

    for (int i = 0; i < 100; i++)
    {
        population += change[i];

        if (population > maximum)
        {
            maximum = population;
            answer = 1950 + i;
        }
    }

    return answer;
}
~~~
Time O(N + 100), space O(100). Strict greater-than preserves the earliest year when the maximum is tied.

## 22. Number of Flowers in Full Bloom — #2251

**Idea:** Sort all flower start times and end times separately. For a person at time t, count starts <= t and subtract ends < t. Flower intervals are inclusive.
~~~csharp
public int[] FullBloomFlowers(int[][] flowers, int[] people)
{
    int n = flowers.Length;
    int[] starts = new int[n];
    int[] ends = new int[n];

    for (int i = 0; i < n; i++)
    {
        starts[i] = flowers[i][0];
        ends[i] = flowers[i][1];
    }

    Array.Sort(starts);
    Array.Sort(ends);

    int[] answer = new int[people.Length];

    for (int i = 0; i < people.Length; i++)
    {
        int started = UpperBound(starts, people[i]);
        int endedBefore = LowerBound(ends, people[i]);

        answer[i] = started - endedBefore;
    }

    return answer;
}

private int UpperBound(int[] values, int target)
{
    int left = 0;
    int right = values.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (values[mid] <= target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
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
Time O((N + P) log N), space O(N + P), where P is the number of people.

## 23. Count Ways to Group Overlapping Ranges — #2580

**Idea:** Merge overlapping inclusive ranges. If there are G separate groups, each group can be assigned to either of two sides, giving 2^G choices modulo 1,000,000,007.
~~~csharp
public int CountWays(int[][] ranges)
{
    const long MOD = 1000000007;

    Array.Sort(ranges,
        (a, b) => a[0].CompareTo(b[0]));

    int groups = 0;
    int currentEnd = int.MinValue;

    foreach (int[] range in ranges)
    {
        if (groups == 0 || range[0] > currentEnd)
        {
            groups++;
            currentEnd = range[1];
        }
        else
        {
            currentEnd = Math.Max(currentEnd, range[1]);
        }
    }

    long answer = 1;

    for (int i = 0; i < groups; i++)
        answer = (answer * 2) % MOD;

    return (int)answer;
}
~~~
Time O(N log N), space O(1) extra apart from sorting.

## 24. Count Days Without Meetings — #3169

**Idea:** Merge overlapping meeting ranges and subtract the total number of busy days from the full number of days. Meeting ranges are inclusive.
~~~csharp
public int CountDays(int days, int[][] meetings)
{
    Array.Sort(meetings,
        (a, b) => a[0].CompareTo(b[0]));

    long busyDays = 0;

    if (meetings.Length == 0)
        return days;

    int start = meetings[0][0];
    int end = meetings[0][1];

    for (int i = 1; i < meetings.Length; i++)
    {
        if (meetings[i][0] <= end)
        {
            end = Math.Max(end, meetings[i][1]);
        }
        else
        {
            busyDays += (long)end - start + 1;
            start = meetings[i][0];
            end = meetings[i][1];
        }
    }

    busyDays += (long)end - start + 1;

    return (int)(days - busyDays);
}
~~~
Time O(N log N), space O(1) extra apart from sorting.

## 25. Meeting Rooms III — #2402

**Idea:** Keep free room numbers in a min-heap and busy rooms ordered by (end time, room number). If all rooms are busy, delay the meeting.
~~~csharp
public int MostBooked(int n, int[][] meetings)
{
    Array.Sort(meetings,
        (a, b) => a[0].CompareTo(b[0]));

    var free = new PriorityQueue<int, int>();
    var busy =
        new PriorityQueue<(long End, int Room), (long End, int Room)>();

    for (int room = 0; room < n; room++)
        free.Enqueue(room, room);

    long[] count = new long[n];

    foreach (int[] meeting in meetings)
    {
        long start = meeting[0];
        long duration = (long)meeting[1] - meeting[0];

        while (busy.Count > 0 && busy.Peek().End <= start)
        {
            var finished = busy.Dequeue();
            free.Enqueue(finished.Room, finished.Room);
        }

        int roomToUse;
        long actualStart;

        if (free.Count > 0)
        {
            roomToUse = free.Dequeue();
            actualStart = start;
        }
        else
        {
            var earliest = busy.Dequeue();
            roomToUse = earliest.Room;
            actualStart = earliest.End;
        }

        long actualEnd = actualStart + duration;
        count[roomToUse]++;

        busy.Enqueue(
            (actualEnd, roomToUse),
            (actualEnd, roomToUse));
    }

    int answer = 0;

    for (int room = 1; room < n; room++)
    {
        if (count[room] > count[answer])
            answer = room;
    }

    return answer;
}
~~~
Time O(M log M + M log N), space O(M + N).

## 26. Check if Grid Can Be Cut into Sections — #3394

**Idea:** A valid vertical or horizontal cut cannot pass through a rectangle. Project rectangles onto one axis, sort the projected intervals and count separated groups. Two cuts are possible when at least three groups exist on either axis.
~~~csharp
public bool CheckValidCuts(int n, int[][] rectangles)
{
    return HasThreeGroups(rectangles, true) ||
           HasThreeGroups(rectangles, false);
}

private bool HasThreeGroups(int[][] rectangles, bool vertical)
{
    var ranges = new List<int[]>();

    foreach (int[] rectangle in rectangles)
    {
        int start = vertical ? rectangle[0] : rectangle[1];
        int end = vertical ? rectangle[2] : rectangle[3];

        ranges.Add(new int[] { start, end });
    }

    ranges.Sort((a, b) => a[0].CompareTo(b[0]));

    int groups = 0;
    int maximumEnd = int.MinValue;

    foreach (int[] range in ranges)
    {
        // A cut may be placed at a shared rectangle boundary.
        if (groups == 0 || range[0] >= maximumEnd)
            groups++;

        maximumEnd = Math.Max(maximumEnd, range[1]);
    }

    return groups >= 3;
}
~~~
Time O(N log N), space O(N). The n parameter is not needed by this projection-based check.

## 27. Points That Intersect With Cars — #2848

**Idea:** The coordinate range is small. Mark every integer point covered by each inclusive car interval, then count marked points.
~~~csharp
public int NumberOfPoints(IList<IList<int>> nums)
{
    bool[] covered = new bool[101];

    foreach (IList<int> interval in nums)
    {
        for (int point = interval[0]; point <= interval[1]; point++)
            covered[point] = true;
    }

    int answer = 0;

    foreach (bool isCovered in covered)
    {
        if (isCovered)
            answer++;
    }

    return answer;
}
~~~
Time O(total covered coordinate range + 101), space O(101). This is appropriate because the problem constrains coordinates to a small range.

## Advanced pattern recap

- Difference array: population and passenger counts.
- Two binary searches: number of active flowers at a query time.
- Merge + combinatorics: count independent groups.
- Merge + total length: free days.
- Two heaps: meeting room scheduling with delays.
- Projection + merge groups: cuts through rectangles.
