# 02 — PriorityQueue in C#

## 1. Namespace and availability
~~~csharp
using System.Collections.Generic;
~~~
`PriorityQueue<TElement,TPriority>` is available in .NET 6+. It is a min-priority queue: the element with the smallest priority is dequeued first.

## 2. Basic operations
~~~csharp
var pq = new PriorityQueue<string, int>();
pq.Enqueue("low priority", 10);
pq.Enqueue("urgent", 1);
pq.Enqueue("normal", 5);

string first = pq.Dequeue(); // urgent
string next = pq.Peek();     // normal, does not remove it
int count = pq.Count;
bool empty = pq.Count == 0;
~~~

## 3. Enqueue and Dequeue
~~~csharp
pq.Enqueue(element, priority);
TElement item = pq.Dequeue();
TElement next = pq.Peek();
~~~
Calling Dequeue or Peek on an empty queue throws an exception. Check Count first or use TryDequeue/TryPeek.

## 4. Safe APIs
~~~csharp
if (pq.TryDequeue(out string item, out int priority))
{
    // Successfully removed an item.
}

if (pq.TryPeek(out string next, out int nextPriority))
{
    // Inspected the next item without removing it.
}
~~~

## 5. Kth largest using a min-heap of size K
~~~csharp
public int FindKthLargest(int[] nums, int k)
{
    var heap = new PriorityQueue<int, int>();
    foreach (int x in nums)
    {
        heap.Enqueue(x, x);
        if (heap.Count > k)
            heap.Dequeue();
    }
    return heap.Peek();
}
~~~
The heap retains the K largest values seen so far. Its root is the smallest among those K values: the kth largest overall.

## 6. Build a max-priority queue
~~~csharp
var maxHeap = new PriorityQueue<int, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));

maxHeap.Enqueue(10, 10);
maxHeap.Enqueue(30, 30);
maxHeap.Enqueue(20, 20);
int largest = maxHeap.Dequeue(); // 30
~~~
The comparer reverses priority ordering. Avoid negating arbitrary int priorities because -int.MinValue overflows.

## 7. Element vs priority
The element is the data returned by Dequeue. The priority decides its position. They may be the same value, but they do not have to be.

## 8. Tie-breaking with tuples
~~~csharp
var pq = new PriorityQueue<string, (int Priority, int Sequence)>();
pq.Enqueue("first inserted", (2, 0));
pq.Enqueue("second inserted", (2, 1));
~~~
ValueTuple priorities compare lexicographically. This provides an explicit secondary ordering when required.

## 9. Common mistakes
- Assuming PriorityQueue is a max-heap by default.
- Assuming all items are returned in sorted order by enumerating UnorderedItems.
- Forgetting to check empty before Peek/Dequeue.
- Using a priority type that can overflow.
- Assuming equal priorities have stable FIFO order. Add a sequence number if the problem requires a tie rule.
