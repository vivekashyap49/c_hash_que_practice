# 06 — Meeting Rooms and Sweep Line

## 1. Meeting Rooms — LeetCode #252

Return false if any two meetings overlap. Sort by start and compare each start with the previous end.

~~~csharp
public bool CanAttendMeetings(int[][] intervals)
{
    Array.Sort(intervals,
        (a, b) => a[0].CompareTo(b[0]));

    for (int i = 1; i < intervals.Length; i++)
    {
        if (intervals[i][0] < intervals[i - 1][1])
            return false;
    }

    return true;
}
~~~

The strict less-than comparison treats meetings as half-open: a meeting may start exactly when another ends.

Time O(N log N), space O(1) extra apart from sorting.

## 2. Meeting Rooms II — LeetCode #253

Find the minimum number of rooms needed.

Use a min-heap containing the end time of each currently allocated room:
1. Sort meetings by start.
2. If the earliest room end is <= the next start, reuse that room.
3. Otherwise allocate another room.
4. Push the current meeting's end.

~~~csharp
public int MinMeetingRooms(int[][] intervals)
{
    if (intervals.Length == 0)
        return 0;

    Array.Sort(intervals,
        (a, b) => a[0].CompareTo(b[0]));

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

## 3. Sweep-line alternative

For half-open intervals, create:
- +1 at every start.
- -1 at every end.

Sort events by coordinate and process end events before start events at the same coordinate. The maximum active count is the minimum number of rooms.

~~~csharp
public int MinMeetingRoomsSweep(int[][] intervals)
{
    var events = new List<(int Time, int Delta)>();

    foreach (int[] meeting in intervals)
    {
        events.Add((meeting[0], 1));
        events.Add((meeting[1], -1));
    }

    events.Sort((a, b) =>
    {
        int byTime = a.Time.CompareTo(b.Time);

        if (byTime != 0)
            return byTime;

        return a.Delta.CompareTo(b.Delta);
    });

    int active = 0;
    int maximum = 0;

    foreach (var e in events)
    {
        active += e.Delta;
        maximum = Math.Max(maximum, active);
    }

    return maximum;
}
~~~

At equal time, -1 is processed before +1 because it sorts first. This is correct for half-open meeting intervals.

## 4. Divide Intervals Into Minimum Number of Groups — #2406

This is the same resource-allocation pattern as Meeting Rooms II, but the intervals are inclusive. An interval ending at 5 conflicts with another starting at 5. Therefore, a group can be reused only when the smallest end is strictly less than the next start.

~~~csharp
public int MinGroups(int[][] intervals)
{
    Array.Sort(intervals,
        (a, b) => a[0].CompareTo(b[0]));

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

The key difference from #253 is <= versus <, because the interval endpoint convention differs.

## 5. When to use a sweep line

Use sweep line when:
- You need the maximum number of active intervals at any point.
- There are many start and end events.
- You need counts over time.
- A heap is not needed to identify a specific matching interval.

## 6. Why does the heap code dequeue only once?

In the common #253 / #2406 implementation, the heap stores one last end time per allocated room or group, not only currently active meetings. Each new meeting can reuse at most one allocated resource, so one if and one dequeue are intentional. The heap size is the number of resources allocated so far.

If you instead store only currently active meetings, remove all expired entries with while and maintain the maximum active count separately. These are two different heap invariants; do not mix them.

## 7. Common mistakes

- Do not confuse the room-allocation heap with a heap of only currently active meetings. The one-dequeue pattern above keeps one end time per allocated room; its size tracks the number of rooms required. A sweep-line active count instead processes every start and end event.
- Releasing at end <= start for inclusive interval grouping.
- Processing start before end at equal times for half-open meetings.
- Returning the total number of meetings instead of the maximum simultaneous room count.
