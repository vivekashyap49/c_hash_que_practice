# 20 — Implement a Binary Heap from Scratch in C#

Use this when the assessment runtime does not support the built-in PriorityQueue, or when you need to understand heap operations internally.

## 1. Heap properties
A binary heap is a complete binary tree stored in an array/list.

For zero-based index i:
- Parent: (i - 1) / 2
- Left child: 2 * i + 1
- Right child: 2 * i + 2

The comparer defines which item has higher priority. With Comparer<int>.Default, smaller integers have higher priority (min-heap). Reverse the comparer for a max-heap.

## 2. Reusable BinaryHeap<T>
~~~csharp
using System;
using System.Collections.Generic;

public class BinaryHeap<T>
{
    private readonly List<T> data;
    private readonly IComparer<T> comparer;

    public int Count => data.Count;

    public BinaryHeap(IComparer<T> comparer)
    {
        this.comparer = comparer ?? Comparer<T>.Default;
        data = new List<T>();
    }

    // Build a heap in O(n) using bottom-up heapify.
    public BinaryHeap(IEnumerable<T> items, IComparer<T> comparer)
    {
        this.comparer = comparer ?? Comparer<T>.Default;
        data = new List<T>(items);

        for (int i = data.Count / 2 - 1; i >= 0; i--)
            SiftDown(i);
    }

    public T Peek()
    {
        if (data.Count == 0)
            throw new InvalidOperationException("Heap is empty.");

        return data[0];
    }

    public void Push(T value)
    {
        data.Add(value);
        SiftUp(data.Count - 1);
    }

    public T Pop()
    {
        if (data.Count == 0)
            throw new InvalidOperationException("Heap is empty.");

        T answer = data[0];
        int lastIndex = data.Count - 1;
        T last = data[lastIndex];
        data.RemoveAt(lastIndex);

        if (data.Count > 0)
        {
            data[0] = last;
            SiftDown(0);
        }

        return answer;
    }

    private void SiftUp(int index)
    {
        while (index > 0)
        {
            int parent = (index - 1) / 2;
            if (comparer.Compare(data[index], data[parent]) >= 0)
                break;

            Swap(index, parent);
            index = parent;
        }
    }

    private void SiftDown(int index)
    {
        while (true)
        {
            int left = 2 * index + 1;
            int right = 2 * index + 2;
            int best = index;

            if (left < data.Count &&
                comparer.Compare(data[left], data[best]) < 0)
                best = left;

            if (right < data.Count &&
                comparer.Compare(data[right], data[best]) < 0)
                best = right;

            if (best == index)
                break;

            Swap(index, best);
            index = best;
        }
    }

    private void Swap(int i, int j)
    {
        T temp = data[i];
        data[i] = data[j];
        data[j] = temp;
    }
}
~~~

## 3. Create a min-heap
~~~csharp
var minHeap = new BinaryHeap<int>(Comparer<int>.Default);
minHeap.Push(7);
minHeap.Push(2);
minHeap.Push(9);

Console.WriteLine(minHeap.Peek()); // 2
Console.WriteLine(minHeap.Pop());  // 2
~~~

## 4. Create a max-heap
~~~csharp
var maxComparer = Comparer<int>.Create(
    (a, b) => b.CompareTo(a));

var maxHeap = new BinaryHeap<int>(maxComparer);
maxHeap.Push(7);
maxHeap.Push(2);
maxHeap.Push(9);

Console.WriteLine(maxHeap.Peek()); // 9
~~~

## 5. Build from an existing collection
~~~csharp
int[] values = { 9, 4, 7, 1, 3, 6 };
var heap = new BinaryHeap<int>(values, Comparer<int>.Default);
~~~
Bottom-up heapify is O(n), more efficient than pushing all n values individually (O(n log n)).

## 6. Complexity

| Operation | Time |
|---|---:|
| Peek | O(1) |
| Push | O(log n) |
| Pop | O(log n) |
| Build from collection | O(n) |
| Search arbitrary item | O(n) |

## 7. Common implementation mistakes
1. Mixing one-based child formulas with zero-based storage.
2. Sifting up before appending the new value.
3. Forgetting to move the last item to root after Pop.
4. Forgetting to sift down after replacing root.
5. Comparing only one child instead of the best of both.
6. Accessing root when heap is empty.
7. Using subtraction in a comparer, which can overflow.
8. Assuming the backing list is globally sorted.

## 8. Dry run
Insert 5, 2, 8, 1 into a min-heap:
- Push 5: [5]
- Push 2: [2, 5]
- Push 8: [2, 5, 8]
- Push 1: [1, 2, 8, 5]
- Pop returns 1; after restoring heap order, root is 2.

## 9. Assessment task
Implement Push, Peek and Pop without looking at the code. Explain why each operation takes O(log n), except Peek which is O(1).
