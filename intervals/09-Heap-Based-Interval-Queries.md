# 09 — Heap-Based Interval Queries

## 1. Minimum Interval to Include Each Query — LeetCode #1851

For every query point, return the length of the smallest interval containing it, or -1 if no interval contains it.

Pattern:
1. Sort intervals by start.
2. Sort queries while preserving their original indices.
3. For each query, add every interval whose start is <= the query.
4. Keep candidate intervals in a min-heap ordered by length.
5. Remove heap entries whose end is before the query.
6. The heap top is the smallest valid interval.

~~~csharp
public int[] MinInterval(int[][] intervals, int[] queries)
{
    Array.Sort(intervals,
        (a, b) => a[0].CompareTo(b[0]));

    var orderedQueries = new (int Value, int Index)[queries.Length];

    for (int i = 0; i < queries.Length; i++)
        orderedQueries[i] = (queries[i], i);

    Array.Sort(orderedQueries,
        (a, b) => a.Value.CompareTo(b.Value));

    var heap = new PriorityQueue<(int Length, int End), int>();

    int[] answer = new int[queries.Length];
    int intervalIndex = 0;

    foreach (var query in orderedQueries)
    {
        int point = query.Value;

        while (intervalIndex < intervals.Length &&
               intervals[intervalIndex][0] <= point)
        {
            int start = intervals[intervalIndex][0];
            int end = intervals[intervalIndex][1];
            int length = end - start + 1;

            heap.Enqueue((length, end), length);
            intervalIndex++;
        }

        while (heap.Count > 0 && heap.Peek().End < point)
            heap.Dequeue();

        answer[query.Index] =
            heap.Count == 0 ? -1 : heap.Peek().Length;
    }

    return answer;
}
~~~

The intervals are inclusive, so an interval is expired only when end < query. Length is end - start + 1.

Time O((N + Q) log(N + Q)), space O(N + Q).

## 2. Meeting Rooms III — LeetCode #2402

There are N rooms. Assign each meeting to the unused room with the smallest index. If none is free, delay the meeting until the earliest room becomes free. Count meetings per room.

Use two priority queues:
- Free rooms: priority by room number.
- Busy rooms: priority by end time, then room number.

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

Time O(M log M + M log N), where M is the number of meetings. Long is used for delayed end times to avoid overflow.

## 3. Two Best Non-Overlapping Events — LeetCode #2054

Each event is [start, end, value]. Select at most two non-overlapping events.

Sort by start and keep completed events in a min-heap ordered by end:
- Before considering a new event, remove every event with end < current start.
- Track the maximum value among completed events.
- Candidate answer = best completed value + current value.

The strict comparison is important because event endpoints are inclusive in this problem.

## 4. Why heap ordering matters

A priority queue removes the element with the smallest priority. For interval tasks, choose the priority based on the question:
- Earliest end: meeting-room allocation.
- Shortest length: minimum interval query.
- Earliest end plus room index: deterministic meeting-room assignment.

## 5. Pitfalls

- Remove expired intervals before reading the heap top.
- For inclusive intervals, end == query still contains the query.
- For half-open meetings, end == nextStart means the room is free.
- Preserve original query indices when sorting queries.
- Use long for accumulated delayed meeting times.
