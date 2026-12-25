# 12 — Stack & Queue Cheat Sheet

## Stack
~~~csharp
var stack = new Stack<int>();
stack.Push(10);
int top = stack.Peek();
int removed = stack.Pop();
~~~

## Queue
~~~csharp
var queue = new Queue<int>();
queue.Enqueue(10);
int front = queue.Peek();
int removed = queue.Dequeue();
~~~

## Balanced parentheses
~~~csharp
var stack = new Stack<char>();
foreach (char ch in s)
{
    if (ch == '(') stack.Push(ch);
    else if (ch == ')')
    {
        if (stack.Count == 0) return false;
        stack.Pop();
    }
}
return stack.Count == 0;
~~~

## Next greater element to right
~~~csharp
var stack = new Stack<int>();
int[] answer = new int[nums.Length];
for (int i = nums.Length - 1; i >= 0; i--)
{
    while (stack.Count > 0 && stack.Peek() <= nums[i])
        stack.Pop();
    answer[i] = stack.Count == 0 ? -1 : stack.Peek();
    stack.Push(nums[i]);
}
~~~

## Daily temperatures
Store unresolved indices. When current temperature is greater than the temperature at the top index, pop and record the distance.

## Sliding-window maximum
Use LinkedList<int> as a deque of indices:
- Remove expired indices from front.
- Remove dominated values from back.
- Add current index.
- Front is the window maximum.

## Circular queue
nextIndex = (index + 1) % capacity.

## Pattern map

| Clue | Technique |
|---|---|
| Brackets / nested syntax | Stack |
| Undo last action | Stack |
| FIFO processing | Queue |
| Next greater/smaller | Monotonic stack |
| Histogram | Increasing index stack |
| Sliding max/min | Monotonic deque |
| Recent timestamps | Queue |
| Postfix expression | Operand stack |
| Queue via stacks | Two stacks |
| Stack via queue | Queue rotation |

## Always remember
- Check empty before Pop/Peek/Dequeue when required.
- For subtraction/division, pop right then left.
- Store indices for distances and windows.
- Decide strict vs non-strict comparison.
- Prove the monotonic invariant.
