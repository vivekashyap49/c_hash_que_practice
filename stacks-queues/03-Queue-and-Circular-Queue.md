# 03 — Queue and Circular Queue

## 1. Standard queue
Queue<T> follows FIFO. Enqueue at rear; Dequeue from front. Both are efficient.

~~~csharp
var queue = new Queue<int>();
queue.Enqueue(5);
queue.Enqueue(8);

int first = queue.Dequeue(); // 5
~~~

## 2. Queue using two stacks — LC 232
Use an input stack for enqueue and an output stack for dequeue. Transfer input to output only when output is empty.

~~~csharp
public class MyQueue
{
    private readonly Stack<int> input = new Stack<int>();
    private readonly Stack<int> output = new Stack<int>();

    public void Push(int x) => input.Push(x);

    public int Pop()
    {
        MoveIfNeeded();
        return output.Pop();
    }

    public int Peek()
    {
        MoveIfNeeded();
        return output.Peek();
    }

    public bool Empty()
    {
        return input.Count == 0 && output.Count == 0;
    }

    private void MoveIfNeeded()
    {
        if (output.Count == 0)
            while (input.Count > 0)
                output.Push(input.Pop());
    }
}
~~~
Each element moves between stacks at most once, so operations are O(1) amortized.

## 3. Circular queue
A fixed-size queue can reuse array positions by wrapping indices with modulo.

For capacity C:
- next index = (index + 1) % C.
- Maintain front and count (or a rear index).
- Empty when count == 0.
- Full when count == C.

## 4. Circular queue implementation
~~~csharp
public class MyCircularQueue
{
    private readonly int[] data;
    private int front;
    private int count;

    public MyCircularQueue(int k)
    {
        data = new int[k];
        front = 0;
        count = 0;
    }

    public bool EnQueue(int value)
    {
        if (IsFull()) return false;
        int rear = (front + count) % data.Length;
        data[rear] = value;
        count++;
        return true;
    }

    public bool DeQueue()
    {
        if (IsEmpty()) return false;
        front = (front + 1) % data.Length;
        count--;
        return true;
    }

    public int Front()
    {
        return IsEmpty() ? -1 : data[front];
    }

    public int Rear()
    {
        if (IsEmpty()) return -1;
        int index = (front + count - 1) % data.Length;
        return data[index];
    }

    public bool IsEmpty() => count == 0;
    public bool IsFull() => count == data.Length;
}
~~~
The usual problem constraints require k > 0. For a general-purpose implementation, validate capacity in the constructor.

## 5. Recent counter
Keep timestamps in a queue. For a new timestamp t, enqueue it and remove all timestamps less than t - 3000. The remaining queue is the active time window.

## 6. BFS
Queue is the standard data structure for breadth-first traversal because it processes nodes in discovery order.

## 7. Common mistakes
- Forgetting modulo when moving circular indices.
- Confusing full and empty states when using only front/rear.
- Using array index 0 removal for a queue.
- Moving input stack to output on every dequeue instead of only when output is empty.
