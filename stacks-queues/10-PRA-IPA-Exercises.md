# 10 — PRA / IPA Practice Exercises

Solve these in C# without looking at the answer files first.

## Beginner implementation drills
1. Implement a stack using an array.
2. Implement a queue using an array.
3. Implement a circular queue.
4. Reverse a string using a stack.
5. Check balanced parentheses.
6. Remove adjacent duplicate characters.
7. Implement a queue using two stacks.
8. Implement a stack using one queue.
9. Find the next greater element for every array position.
10. Find the number of days until a warmer temperature.

## PRA-style coding prompts
### Exercise A — Balanced Brackets
Given a string containing brackets (), [] and {}, return true if brackets are correctly matched and nested; otherwise false.

### Exercise B — Reverse First K Queue Elements
Given a queue and integer k, reverse only its first k elements and preserve the order of the remaining elements.

### Exercise C — Next Greater Element
For each element in an array, return the first greater element to its right, or -1 if none exists.

### Exercise D — Minimum Stack
Design a stack supporting Push, Pop, Top and GetMin, each in O(1) time.

### Exercise E — Sliding Window Maximum
Given an integer array and window size k, return the maximum in every contiguous window of size k.

## Reverse first K queue elements — C# solution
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

## Assessment checklist
- [ ] I know Push, Pop, Peek, Enqueue and Dequeue.
- [ ] I check Count before removing/peeking if emptiness is possible.
- [ ] I can implement queue using two stacks.
- [ ] I can implement stack using a queue.
- [ ] I can explain a monotonic stack invariant.
- [ ] I can solve next greater element and daily temperatures.
- [ ] I can implement a circular queue using modulo.
- [ ] I know when to store indices instead of values.
- [ ] I can solve a sliding-window maximum with a deque.
- [ ] I can state time and auxiliary-space complexity.

## 35-minute revision drill
- 5 minutes: stack/queue operations and edge cases.
- 10 minutes: valid parentheses + queue using stacks.
- 10 minutes: next greater element + daily temperatures.
- 10 minutes: circular queue or sliding-window maximum.
