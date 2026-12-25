# 09 — Custom Priorities, Comparers and Tie-Breaking

## 1. Priority is separate from element
~~~csharp
var pq = new PriorityQueue<string, int>();
pq.Enqueue("write report", 3);
pq.Enqueue("fix production issue", 1);
~~~
The element is a string; the integer controls ordering.

## 2. Reverse comparer for a max-heap
~~~csharp
var maxHeap = new PriorityQueue<int, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));
~~~
This avoids using negative priorities, which can overflow for the minimum signed integer.

## 3. Tuple priority
~~~csharp
var pq = new PriorityQueue<string, (int Rank, int Sequence)>();
pq.Enqueue("task B", (1, 2));
pq.Enqueue("task A", (1, 1));
~~~
Tuple comparison is lexicographic: Rank first, then Sequence.

## 4. Custom object priority
~~~csharp
class Job
{
    public string Name { get; set; }
    public int Deadline { get; set; }
}

var jobs = new PriorityQueue<Job, int>();
jobs.Enqueue(job, job.Deadline);
~~~

## 5. Distance priorities
For points, use squared distance:
~~~csharp
long distance = (long)x * x + (long)y * y;
~~~
Cast before multiplication. x*x as int can overflow before assignment to long.

## 6. Stable ordering
A priority queue does not promise FIFO ordering among equal priorities. If stable order is required, use a monotonically increasing sequence number as a secondary priority.

## 7. Comparer correctness
A comparer must define a consistent ordering. Avoid comparers that use subtraction such as b - a, because subtraction can overflow. Prefer b.CompareTo(a).

## 8. Common pitfalls
- Priority type does not match the required ranking.
- Reversing element comparison instead of priority comparison.
- Negating int.MinValue.
- Forgetting tie-breaking requirements.
- Mutating priority-related data after enqueue. Enqueue again if its priority changes.
