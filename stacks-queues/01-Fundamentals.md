# 01 — Stack and Queue Fundamentals

## 1. Stack
A stack follows LIFO: Last In, First Out. The last inserted element is removed first.

Main operations:
- Push(x): insert at the top.
- Pop(): remove and return the top.
- Peek(): read the top without removing it.
- Count: number of stored elements.

All standard Stack<T> operations above are O(1) time.

~~~csharp
using System.Collections.Generic;

Stack<int> stack = new Stack<int>();
stack.Push(10);
stack.Push(20);

int top = stack.Peek(); // 20
int removed = stack.Pop(); // 20
~~~

## 2. Queue
A queue follows FIFO: First In, First Out. The first inserted element is removed first.

Main operations:
- Enqueue(x): insert at the rear.
- Dequeue(): remove and return the front.
- Peek(): read the front.
- Count: number of stored elements.

Standard Queue<T> enqueue/dequeue/peek operations are O(1) amortized.

~~~csharp
Queue<int> queue = new Queue<int>();
queue.Enqueue(10);
queue.Enqueue(20);

int front = queue.Peek(); // 10
int removed = queue.Dequeue(); // 10
~~~

## 3. Stack vs Queue

| Feature | Stack | Queue |
|---|---|---|
| Order | LIFO | FIFO |
| Insert | Push | Enqueue |
| Remove | Pop | Dequeue |
| Inspect next | Peek top | Peek front |
| Common use | Undo, parsing, next greater | BFS, scheduling, buffering |

## 4. Why arrays/lists are not always ideal
Removing index 0 from a List<T> shifts the remaining elements and costs O(n). Queue<T> is designed for efficient FIFO operations.

## 5. Empty collection safety
Stack.Pop, Stack.Peek, Queue.Dequeue and Queue.Peek throw if the collection is empty. Use Count checks or TryPop/TryPeek/TryDequeue where supported by the target runtime.

~~~csharp
if (stack.Count > 0)
{
    int value = stack.Pop();
}
~~~

## 6. System.Collections.Generic
Common types:
- Stack<T>
- Queue<T>
- LinkedList<T>
- Dictionary<TKey,TValue>
- HashSet<T>

## 7. Array-based implementation idea
A stack can use an array and a top index. A circular queue uses an array, front index, rear/next-insert index and count. Circular indexing avoids shifting elements.

## 8. Where these structures appear
- Matching brackets.
- Undo/redo.
- Browser history.
- Function calls and recursion.
- BFS traversal.
- Monotonic next-greater/smaller problems.
- Sliding-window maximum.
- Expression conversion/evaluation.
