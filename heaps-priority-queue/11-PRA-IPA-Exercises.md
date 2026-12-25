# 11 — Beginner Heap Exercises for PRA / IPA

Start with the basic C# PriorityQueue API. Confirm the runtime supports .NET 6+ before using these examples.

## 1. Remove values in ascending order
~~~csharp
public int[] SortUsingMinHeap(int[] nums)
{
    var heap = new PriorityQueue<int, int>();
    foreach (int x in nums) heap.Enqueue(x, x);

    int[] answer = new int[nums.Length];
    for (int i = 0; i < nums.Length; i++)
        answer[i] = heap.Dequeue();

    return answer;
}
~~~

## 2. Find the smallest K values
~~~csharp
public int[] KSmallest(int[] nums, int k)
{
    var heap = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    foreach (int x in nums)
    {
        heap.Enqueue(x, x);
        if (heap.Count > k) heap.Dequeue();
    }

    var answer = new List<int>();
    while (heap.Count > 0) answer.Add(heap.Dequeue());
    return answer.ToArray();
}
~~~

## 3. Find the Kth largest
~~~csharp
public int KthLargest(int[] nums, int k)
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

## 4. Find the Kth smallest
~~~csharp
public int KthSmallest(int[] nums, int k)
{
    var heap = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));
    foreach (int x in nums)
    {
        heap.Enqueue(x, x);
        if (heap.Count > k) heap.Dequeue();
    }
    return heap.Peek();
}
~~~

## 5. Connect two smallest ropes
~~~csharp
public long ConnectRopes(int[] ropes)
{
    var heap = new PriorityQueue<long, long>();
    foreach (int x in ropes) heap.Enqueue(x, x);

    long cost = 0;
    while (heap.Count > 1)
    {
        long a = heap.Dequeue();
        long b = heap.Dequeue();
        long sum = a + b;
        cost += sum;
        heap.Enqueue(sum, sum);
    }
    return cost;
}
~~~

## 6. Find the Kth largest value after each insertion
Maintain a size-K min-heap. After each new number, the root is the current kth largest once at least K values have been seen.

## 7. Find the smallest meeting-room end time
Insert meeting end times into a min-heap. Before processing a meeting starting at start, remove all end times <= start.

## 8. PRA practice checklist
- Declare PriorityQueue<TElement,TPriority>.
- Enqueue an element with its priority.
- Peek without removing.
- Dequeue the best-priority item.
- Use a comparer to reverse ordering.
- Check Count before Peek/Dequeue.
- Explain why the heap size is capped at K.
- State O(log n) insertion/removal and O(1) peek.
