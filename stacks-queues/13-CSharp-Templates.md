# 13 — Reusable C# Stack & Queue Templates

## 1. Stack
~~~csharp
var stack = new Stack<int>();
stack.Push(value);
if (stack.Count > 0)
{
    int top = stack.Peek();
    int removed = stack.Pop();
}
~~~

## 2. Queue
~~~csharp
var queue = new Queue<int>();
queue.Enqueue(value);
if (queue.Count > 0)
{
    int front = queue.Peek();
    int removed = queue.Dequeue();
}
~~~

## 3. Queue using two stacks
~~~csharp
private readonly Stack<int> input = new Stack<int>();
private readonly Stack<int> output = new Stack<int>();

private void MoveIfNeeded()
{
    if (output.Count == 0)
        while (input.Count > 0)
            output.Push(input.Pop());
}
~~~

## 4. Monotonic stack of indices
~~~csharp
var stack = new Stack<int>();
for (int i = 0; i < nums.Length; i++)
{
    while (stack.Count > 0 && nums[i] > nums[stack.Peek()])
    {
        int index = stack.Pop();
        // Resolve answer for index using i.
    }
    stack.Push(i);
}
~~~

## 5. Deque using LinkedList<T>
~~~csharp
var deque = new LinkedList<int>();
deque.AddLast(index);
int first = deque.First.Value;
int last = deque.Last.Value;
deque.RemoveFirst();
deque.RemoveLast();
~~~

## 6. Circular index
~~~csharp
int next = (index + 1) % capacity;
int previous = (index - 1 + capacity) % capacity;
~~~

## 7. Assessment reminders
- Use System.Collections.Generic.
- Check Count before Pop, Peek or Dequeue if needed.
- Use indices when a result needs distance or window expiration.
- Confirm the platform's runtime before using newer APIs.
- Do not add a Main method if the platform expects only a class/method.


## 8. Two-stack cursor editor

~~~csharp
private readonly Stack<char> left = new Stack<char>();
private readonly Stack<char> right = new Stack<char>();

// Move cursor left by one:
if (left.Count > 0)
    right.Push(left.Pop());

// Move cursor right by one:
if (right.Count > 0)
    left.Push(right.Pop());
~~~

## 9. Subarray contribution boundaries

~~~csharp
// Previous strictly smaller:
while (stack.Count > 0 && arr[stack.Peek()] >= arr[i])
    stack.Pop();

// Next smaller-or-equal:
while (stack.Count > 0 && arr[stack.Peek()] > arr[i])
    stack.Pop();
~~~

For maximum contributions, reverse the comparison directions. Use asymmetric strictness consistently so duplicate values are not counted twice.

## 10. Circular queue index

~~~csharp
int rear = (front + count) % capacity;
int nextFront = (front + 1) % capacity;
~~~

Maintain count to distinguish empty and full states.
