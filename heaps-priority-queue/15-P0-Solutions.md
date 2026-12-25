# 15 — P0 Heap DSA Solutions in C#

Each method is intended for the corresponding coding-platform Solution class unless a design class is shown. Add the required using directives. These examples use .NET 6+ PriorityQueue.

## 1. Kth Largest Element in an Array — #215
Pattern: size-K min-heap. Time O(n log k), space O(k).
~~~csharp
public int FindKthLargest(int[] nums, int k)
{
    var heap = new PriorityQueue<int, int>();
    foreach (int x in nums)
    {
        heap.Enqueue(x, x);
        if (heap.Count > k) heap.Dequeue();
    }
    return heap.Peek();
}
~~~

## 2. Last Stone Weight — #1046
Pattern: max-heap. Time O(n log n).
~~~csharp
public int LastStoneWeight(int[] stones)
{
    var heap = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    foreach (int stone in stones) heap.Enqueue(stone, stone);

    while (heap.Count > 1)
    {
        int first = heap.Dequeue();
        int second = heap.Dequeue();
        if (first != second)
        {
            int remaining = first - second;
            heap.Enqueue(remaining, remaining);
        }
    }
    return heap.Count == 0 ? 0 : heap.Dequeue();
}
~~~

## 3. K Closest Points to Origin — #973
Pattern: size-K max-heap by squared distance. Time O(n log k), space O(k).
~~~csharp
public int[][] KClosest(int[][] points, int k)
{
    var heap = new PriorityQueue<int, long>(
        Comparer<long>.Create((a, b) => b.CompareTo(a)));

    for (int i = 0; i < points.Length; i++)
    {
        long x = points[i][0], y = points[i][1];
        long distance = x * x + y * y;
        heap.Enqueue(i, distance);
        if (heap.Count > k) heap.Dequeue();
    }

    var answer = new int[k][];
    for (int i = 0; i < k; i++)
        answer[i] = points[heap.Dequeue()];
    return answer;
}
~~~
Any valid order is accepted. Casting coordinates to long before multiplication prevents overflow.

## 4. Top K Frequent Elements — #347
Pattern: frequency map + size-K min-heap. Time O(n + u log k).
~~~csharp
public int[] TopKFrequent(int[] nums, int k)
{
    var frequency = new Dictionary<int, int>();
    foreach (int x in nums)
        frequency[x] = frequency.TryGetValue(x, out int old) ? old + 1 : 1;

    var heap = new PriorityQueue<int, int>();
    foreach (var pair in frequency)
    {
        heap.Enqueue(pair.Key, pair.Value);
        if (heap.Count > k) heap.Dequeue();
    }

    var answer = new int[heap.Count];
    for (int i = 0; i < answer.Length; i++)
        answer[i] = heap.Dequeue();
    return answer;
}
~~~
The output order is arbitrary unless the problem specifies tie-breaking.

## 5. Kth Largest Element in a Stream — #703
~~~csharp
public class KthLargest
{
    private readonly int k;
    private readonly PriorityQueue<int, int> heap =
        new PriorityQueue<int, int>();

    public KthLargest(int k, int[] nums)
    {
        this.k = k;
        foreach (int x in nums) Add(x);
    }

    public int Add(int val)
    {
        heap.Enqueue(val, val);
        if (heap.Count > k) heap.Dequeue();
        return heap.Peek();
    }
}
~~~
The platform's constraints guarantee that Add can return the kth largest after the required number of values has been seen.

## 6. Meeting Rooms II — #253
Pattern: min-heap of active meeting end times. Time O(n log n).
~~~csharp
public int MinMeetingRooms(int[][] intervals)
{
    if (intervals.Length == 0) return 0;

    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
    var ends = new PriorityQueue<int, int>();
    int maximumRooms = 0;

    foreach (int[] meeting in intervals)
    {
        while (ends.Count > 0 && ends.Peek() <= meeting[0])
            ends.Dequeue();

        ends.Enqueue(meeting[1], meeting[1]);
        maximumRooms = Math.Max(maximumRooms, ends.Count);
    }
    return maximumRooms;
}
~~~

## 7. Minimum Cost to Connect Sticks — #1167
Pattern: repeatedly combine the two smallest. Time O(n log n).
~~~csharp
public int ConnectSticks(int[] sticks)
{
    var heap = new PriorityQueue<long, long>();
    foreach (int x in sticks) heap.Enqueue(x, x);

    long totalCost = 0;
    while (heap.Count > 1)
    {
        long a = heap.Dequeue();
        long b = heap.Dequeue();
        long combined = a + b;
        totalCost += combined;
        heap.Enqueue(combined, combined);
    }
    return (int)totalCost;
}
~~~
The LeetCode constraints keep the answer within int. For unrestricted input, return long.

## 8. Sort an Almost Sorted Array — GFG
Each element is at most k positions from its sorted position. A heap of at most k+1 values is sufficient.
~~~csharp
public int[] SortNearlySorted(int[] arr, int k)
{
    var heap = new PriorityQueue<int, int>();
    int write = 0;

    foreach (int x in arr)
    {
        heap.Enqueue(x, x);
        if (heap.Count > k)
            arr[write++] = heap.Dequeue();
    }

    while (heap.Count > 0)
        arr[write++] = heap.Dequeue();

    return arr;
}
~~~

## 9. Furthest Building You Can Reach — #1642
Use ladders for the largest climbs; spend bricks on the smallest climb when the heap exceeds the ladder count.
~~~csharp
public int FurthestBuilding(int[] heights, int bricks, int ladders)
{
    var climbs = new PriorityQueue<int, int>();

    for (int i = 0; i < heights.Length - 1; i++)
    {
        int climb = heights[i + 1] - heights[i];
        if (climb <= 0) continue;

        climbs.Enqueue(climb, climb);
        if (climbs.Count > ladders)
            bricks -= climbs.Dequeue();

        if (bricks < 0) return i;
    }
    return heights.Length - 1;
}
~~~

## 10. Kth Smallest Element in a Sorted Matrix — #378
Insert the first element of each row. Each removal adds the next element from the same row.
~~~csharp
public int KthSmallest(int[][] matrix, int k)
{
    int rows = matrix.Length;
    int columns = matrix[0].Length;
    var heap = new PriorityQueue<(int value, int row, int col), int>();

    for (int r = 0; r < rows; r++)
        heap.Enqueue((matrix[r][0], r, 0), matrix[r][0]);

    int answer = 0;
    for (int count = 0; count < k; count++)
    {
        var current = heap.Dequeue();
        answer = current.value;

        int nextCol = current.col + 1;
        if (nextCol < columns)
        {
            int nextValue = matrix[current.row][nextCol];
            heap.Enqueue((nextValue, current.row, nextCol), nextValue);
        }
    }
    return answer;
}
~~~
Assumes a non-empty rectangular matrix and valid k.
