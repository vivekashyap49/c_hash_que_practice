# 14 — Reusable Heap Pattern Templates in C#

## 1. Min-heap
~~~csharp
var minHeap = new PriorityQueue<int, int>();
foreach (int x in nums)
    minHeap.Enqueue(x, x);
~~~

## 2. Max-heap
~~~csharp
var maxHeap = new PriorityQueue<int, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));
foreach (int x in nums)
    maxHeap.Enqueue(x, x);
~~~

## 3. K largest — size-K min-heap
~~~csharp
var heap = new PriorityQueue<int, int>();
foreach (int x in nums)
{
    heap.Enqueue(x, x);
    if (heap.Count > k) heap.Dequeue();
}
int kthLargest = heap.Peek();
~~~

## 4. K smallest — size-K max-heap
~~~csharp
var heap = new PriorityQueue<int, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));
foreach (int x in nums)
{
    heap.Enqueue(x, x);
    if (heap.Count > k) heap.Dequeue();
}
~~~

## 5. Top K frequent
~~~csharp
var frequency = new Dictionary<int, int>();
foreach (int x in nums)
    frequency[x] = frequency.TryGetValue(x, out int old) ? old + 1 : 1;

var heap = new PriorityQueue<int, int>();
foreach (var pair in frequency)
{
    heap.Enqueue(pair.Key, pair.Value);
    if (heap.Count > k) heap.Dequeue();
}
~~~

## 6. Two heaps for median
~~~csharp
var lower = new PriorityQueue<int, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));
var upper = new PriorityQueue<int, int>();

void AddNumber(int x)
{
    lower.Enqueue(x, x);
    int moved = lower.Dequeue();
    upper.Enqueue(moved, moved);

    if (upper.Count > lower.Count)
    {
        moved = upper.Dequeue();
        lower.Enqueue(moved, moved);
    }
}
~~~

## 7. Dijkstra priority queue
~~~csharp
var pq = new PriorityQueue<int, int>();
var distance = new int[n];
Array.Fill(distance, int.MaxValue);
distance[source] = 0;
pq.Enqueue(source, 0);

while (pq.Count > 0)
{
    pq.TryDequeue(out int node, out int currentDistance);
    if (currentDistance != distance[node]) continue;

    // Relax each outgoing edge (next, weight).
}
~~~

## 8. Custom binary min-heap for older runtimes
This small integer heap can be used when PriorityQueue is unavailable. It is a min-heap; adapt the comparison for a max-heap.

~~~csharp
public class IntMinHeap
{
    private readonly List<int> data = new List<int>();
    public int Count => data.Count;

    public void Push(int value)
    {
        data.Add(value);
        int i = data.Count - 1;

        while (i > 0)
        {
            int parent = (i - 1) / 2;
            if (data[parent] <= data[i]) break;
            (data[parent], data[i]) = (data[i], data[parent]);
            i = parent;
        }
    }

    public int Peek()
    {
        if (data.Count == 0) throw new InvalidOperationException();
        return data[0];
    }

    public int Pop()
    {
        if (data.Count == 0) throw new InvalidOperationException();
        int answer = data[0];
        int last = data[data.Count - 1];
        data.RemoveAt(data.Count - 1);

        if (data.Count == 0) return answer;
        data[0] = last;

        int i = 0;
        while (true)
        {
            int left = 2 * i + 1;
            int right = 2 * i + 2;
            int smallest = i;

            if (left < data.Count && data[left] < data[smallest])
                smallest = left;
            if (right < data.Count && data[right] < data[smallest])
                smallest = right;
            if (smallest == i) break;

            (data[i], data[smallest]) = (data[smallest], data[i]);
            i = smallest;
        }
        return answer;
    }
}
~~~

## 9. Important
The custom heap above stores only integers. For objects, store an object and compare the required priority. Always test empty, one-element, duplicate and already-sorted input.
