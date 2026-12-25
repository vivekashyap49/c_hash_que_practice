# Heaps and Priority Queue — C# DSA Practice

A heap provides efficient access to a current minimum/maximum. For k largest values, maintain a min-heap of size k. For k smallest, maintain a max-heap of size k.

**Runtime:** PriorityQueue<TElement,TPriority> requires .NET 6+. Confirm the assessment runtime before using it.

## P0
[Kth Largest #215](https://leetcode.com/problems/kth-largest-element-in-an-array/), [Last Stone Weight #1046](https://leetcode.com/problems/last-stone-weight/), [K Closest Points #973](https://leetcode.com/problems/k-closest-points-to-origin/), [Top K Frequent #347](https://leetcode.com/problems/top-k-frequent-elements/).

## P1
[Kth Largest Stream #703](https://leetcode.com/problems/kth-largest-element-in-a-stream/), [Merge k Lists #23](https://leetcode.com/problems/merge-k-sorted-lists/), [Median from Stream #295](https://leetcode.com/problems/find-median-from-data-stream/), [Task Scheduler #621](https://leetcode.com/problems/task-scheduler/), [Reorganize String #767](https://leetcode.com/problems/reorganize-string/), [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/).

## P2
[Smallest Range K Lists #632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/), [K Pairs Smallest Sums #373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/), [IPO #502](https://leetcode.com/problems/ipo/).

## C# kth largest — O(n log k), .NET 6+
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
