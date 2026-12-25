# 03 — Min-Heap, Max-Heap and Heap Operations

## 1. Min-heap
The smallest priority is always available at the root.
~~~csharp
var minHeap = new PriorityQueue<int, int>();
foreach (int x in nums)
    minHeap.Enqueue(x, x);

while (minHeap.Count > 0)
    Console.WriteLine(minHeap.Dequeue());
~~~
This prints values in ascending order because each minimum is removed in turn.

## 2. Max-heap
~~~csharp
var maxHeap = new PriorityQueue<int, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));
foreach (int x in nums)
    maxHeap.Enqueue(x, x);
~~~
This removes values in descending order.

## 3. Custom priority from an object
~~~csharp
var jobs = new PriorityQueue<Job, int>();
jobs.Enqueue(job, job.Deadline);
~~~
The element may be an object while its priority is a field of that object.

## 4. Keep only K elements
For K largest, maintain a min-heap of size K. For K smallest, maintain a max-heap of size K.
- Insert each value.
- If heap size exceeds K, remove its root.
- At the end, the heap contains the required K values.

Time: O(n log k), extra space: O(k).

## 5. Heapify vs repeated insertion
Building a heap from an existing collection can take O(n) with a heapify operation. Inserting n elements one by one takes O(n log n). C# PriorityQueue has constructors that accept an enumerable of element-priority pairs; check the exact overload supported by the target runtime.

## 6. When priorities are composite
A problem may need order by:
1. Smaller distance.
2. Then smaller index.
Use a tuple priority (distance, index) or a custom comparer. Make the tie rule explicit.

## 7. Heap is not sorted
The root is guaranteed to be the best-priority item. Other nodes are only constrained relative to their parents. Do not use heap storage order as a sorted answer.

## 8. Manual binary heap
If the runtime does not provide PriorityQueue, implement an array-backed binary heap:
- Enqueue: append, then sift up.
- Dequeue: save root, move last item to root, then sift down.
- Compare using the problem's min/max ordering.
See the reusable implementation in [Pattern Templates](14-Pattern-Templates.md).
