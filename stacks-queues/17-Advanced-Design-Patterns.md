# 17 — Advanced Stack & Queue Design Patterns

## 1. Reverse first K elements of a queue
Use a stack for the first K dequeued elements, push them back in reverse order, then rotate the remaining elements to the rear.

~~~csharp
public Queue<int> ReverseFirstK(Queue<int> queue, int k)
{
    if (queue == null || k < 0 || k > queue.Count)
        throw new ArgumentOutOfRangeException(nameof(k));

    var stack = new Stack<int>();

    for (int i = 0; i < k; i++)
        stack.Push(queue.Dequeue());

    while (stack.Count > 0)
        queue.Enqueue(stack.Pop());

    int remaining = queue.Count - k;
    for (int i = 0; i < remaining; i++)
        queue.Enqueue(queue.Dequeue());

    return queue;
}
~~~
Time O(n), extra space O(k).

## 2. Implement stack using two queues
A common approach makes Push O(n) and Pop O(1):
1. Enqueue the new value into an empty helper queue.
2. Move all values from the main queue behind it.
3. Swap the queue references.
4. The newest value is always at the front.

~~~csharp
public class StackUsingTwoQueues
{
    private Queue<int> main = new Queue<int>();
    private Queue<int> helper = new Queue<int>();

    public void Push(int x)
    {
        helper.Enqueue(x);
        while (main.Count > 0)
            helper.Enqueue(main.Dequeue());

        Queue<int> temp = main;
        main = helper;
        helper = temp;
    }

    public int Pop() => main.Dequeue();
    public int Top() => main.Peek();
    public bool Empty() => main.Count == 0;
}
~~~

## 3. Implement stack using an array
Maintain an integer top initialized to -1:
- Push: increment top, then assign.
- Pop: read array[top], then decrement.
- Empty: top == -1.
- Full: top == capacity - 1.

## 4. Implement queue using a circular array
Maintain front and count:
- Rear insertion index = (front + count) % capacity.
- Front removal: front = (front + 1) % capacity; count--.
- Empty: count == 0.
- Full: count == capacity.

## 5. Two stacks in one array
Use one array:
- Stack 1 grows from the left: top1 starts at -1.
- Stack 2 grows from the right: top2 starts at capacity.
- Overflow occurs when top1 + 1 == top2.
This shares unused capacity between both stacks.

## 6. Min Stack alternatives
Two standard designs:
- Store (value, minimum-so-far) at every stack position: simple, O(n) storage.
- Keep a second stack of minimums: push a new minimum when value <= current minimum; when popping, pop minimum stack if equal.

The pair approach is often easiest to explain and implement.

## 7. Monotonic stack: histogram boundary derivation
When a bar at index i is popped:
- Current i is the first index to its right with a strictly smaller height.
- New stack top + 1 is the first index to its left after the previous smaller bar.
- Width = right boundary - left boundary.
- Area = popped height × width.

## 8. Monotonic deque: why remove dominated values?
For a maximum window, if a newer value is >= an older value, the older value can never be the maximum while the newer value remains in the window. Remove the older candidate from the back.

## 9. Queue vs deque vs priority queue
- Queue: FIFO.
- Deque: insert/remove at both ends.
- Priority queue: remove the element with highest/lowest priority, not necessarily the oldest.
Do not substitute one for another unless its ordering matches the problem.
