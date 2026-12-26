# 06 — Heap-Based Greedy Algorithms

Use a heap when the next decision repeatedly needs the smallest or largest item among a changing set.

## 1. Min-heap and max-heap in C#
C#'s PriorityQueue is a min-priority queue: the smallest priority is dequeued first. For a max-heap over integers, use negative priorities or a reversed comparer.

~~~csharp
var minHeap = new PriorityQueue<int, int>();
minHeap.Enqueue(8, 8);
minHeap.Enqueue(3, 3);
int smallest = minHeap.Dequeue(); // 3

var maxHeap = new PriorityQueue<int, int>();
maxHeap.Enqueue(8, -8);
maxHeap.Enqueue(3, -3);
int largest = maxHeap.Dequeue(); // 8
~~~

PriorityQueue<TElement,TPriority> is available in .NET 6+.

## 2. Connect Sticks
Repeatedly combine the two shortest sticks. The new combined stick participates in future combinations.

~~~csharp
public int ConnectSticks(int[] sticks)
{
    var pq = new PriorityQueue<long, long>();

    foreach (int stick in sticks)
        pq.Enqueue(stick, stick);

    long total = 0;

    while (pq.Count > 1)
    {
        long a = pq.Dequeue();
        long b = pq.Dequeue();
        long combined = a + b;

        total += combined;
        pq.Enqueue(combined, combined);
    }

    // LeetCode #1167 guarantees the final answer fits in int.
    return (int)total;
}
~~~

Use long for intermediate sums; the standard LeetCode #1167 constraints guarantee that the final int result fits. This is the same repeated-minimum structure used in Huffman coding.

## 3. Course Schedule III
Sort by deadline, push selected durations into a max-heap, and remove the longest duration whenever total time exceeds the current deadline.

## 4. Task Scheduler
For tasks with a cooldown n, the most frequent task determines the minimum number of slots. The formula is:

max(totalTasks, (maxFrequency - 1) * (n + 1) + countOfMaxFrequency)

A max-heap simulation is another approach. Use the formula for the standard problem.

## 5. Reorganize String
Always take the two currently most frequent different characters, append both, decrease their frequencies and put any remaining counts back into the heap. If one character remains with frequency greater than one at the end, arrangement is impossible.

## 6. Hire Workers / Maximize Capital
- Minimum Cost to Hire K Workers: sort by wage/quality ratio and keep the k smallest quality values in a max-heap.
- IPO: sort projects by required capital, move currently affordable projects into a max-heap by profit, and select the best profit each round.

## 7. Why a heap?
Sorting once is insufficient when new combined items or newly eligible choices enter the candidate set after every decision. A heap keeps the next extreme item available efficiently.

## 8. Complexity
- Enqueue/dequeue: O(log n).
- Peek: O(1).
- Building a heap by repeated enqueue: O(n log n).
- Repeatedly combining n items: O(n log n).
