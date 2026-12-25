# 16 — Interval Revision Sheet and C# Templates

## 1. Pattern recognition

| Problem clue | Pattern |
|---|---|
| Merge overlapping intervals | Sort by start + scan |
| Insert into sorted disjoint intervals | Three-phase scan |
| Remove minimum intervals for no overlap | Sort by end + greedy |
| Maximum compatible activities | Earliest finish time |
| Minimum rooms / groups | Min-heap of end times |
| Count simultaneous intervals | Sweep line / difference array |
| Intersections of two sorted lists | Two pointers |
| Shortest interval containing each query | Offline sorting + min-heap |
| Maximum weighted schedule | DP + binary search |
| Calendar booking | Overlap check / ordered deltas |
| Disjoint consecutive numbers | SortedSet + scan |

## 2. Endpoint comparison cheat sheet

| Use case | Condition |
|---|---|
| Closed intervals overlap | aStart <= bEnd && bStart <= aEnd |
| Half-open intervals overlap | aStart < bEnd && bStart < aEnd |
| Half-open meeting room can be reused | oldEnd <= newStart |
| Inclusive interval group can be reused | oldEnd < newStart |
| Closed balloon can share arrow point | nextStart <= arrowPosition |
| Inclusive interval contains query | start <= query && query <= end |

## 3. Sort templates

~~~csharp
// Sort by start ascending.
Array.Sort(intervals,
    (a, b) => a[0].CompareTo(b[0]));

// Sort by end ascending.
Array.Sort(intervals,
    (a, b) => a[1].CompareTo(b[1]));

// Start ascending, end descending.
Array.Sort(intervals, (a, b) =>
{
    int byStart = a[0].CompareTo(b[0]);

    return byStart != 0
        ? byStart
        : b[1].CompareTo(a[1]);
});
~~~

## 4. Merge template

~~~csharp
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
~~~

Change <= according to the required endpoint semantics.

## 5. Greedy by earliest finish

~~~csharp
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
~~~

## 6. Meeting-room min-heap

~~~csharp
var ends = new PriorityQueue<int, int>();

foreach (int[] meeting in sortedMeetings)
{
    if (ends.Count > 0 && ends.Peek() <= meeting[0])
        ends.Dequeue();

    ends.Enqueue(meeting[1], meeting[1]);
}

int rooms = ends.Count;
~~~

This version follows half-open meeting semantics and the standard Meeting Rooms II approach.

## 7. Two-pointer intersection

~~~csharp
int start = Math.Max(a[i][0], b[j][0]);
int end = Math.Min(a[i][1], b[j][1]);

if (start <= end)
    result.Add(new int[] { start, end });

if (a[i][1] < b[j][1])
    i++;
else
    j++;
~~~

## 8. Difference-array template

~~~csharp
int[] change = new int[maxCoordinate + 1];

foreach (int[] interval in intervals)
{
    change[interval[0]]++;
    change[interval[1]]--;
}

int active = 0;

for (int point = 0; point <= maxCoordinate; point++)
{
    active += change[point];
}
~~~

The exact end update depends on whether the interval is inclusive or half-open. For inclusive integer ranges, the decrement often belongs at end + 1.

## 9. Complexity

Let N be number of intervals and Q number of queries.

| Technique | Typical complexity |
|---|---|
| Sort + merge | O(N log N) |
| Greedy after sorting | O(N log N) |
| Min-heap room allocation | O(N log N) |
| Two-pointer intersection | O(N + M) |
| Difference array | O(N + coordinate range) |
| Offline query + heap | O((N + Q) log(N + Q)) |
| Weighted interval scheduling | O(N log N) |

## 10. C# pitfalls

1. Use CompareTo in sort comparators instead of subtracting endpoints.
2. Check the endpoint convention before selecting < or <=.
3. For half-open meetings, release a room when end <= start.
4. For inclusive interval groups, reuse only when end < start.
5. Preserve original query indices when sorting queries.
6. Use long for delayed end times and large accumulated sums.
7. A PriorityQueue is a min-heap by priority; choose the priority carefully.
8. Remove expired heap entries before reading the top.
9. For inclusive integer ranges, length is end - start + 1.
10. Do not use earliest-finish greedy when job values / profits differ.
11. If the platform runtime is older than .NET 6, PriorityQueue may not exist.
12. Check empty arrays and single-interval inputs.

## 11. Last-minute revision

- Start sort = merge.
- End sort = select maximum compatible activities.
- Heap = allocate / reuse resources.
- Sweep line = count active intervals.
- Two pointers = intersection.
- DP + binary search = weighted scheduling.
- Difference array = event count changes.
- Endpoint convention decides the comparison operator.
