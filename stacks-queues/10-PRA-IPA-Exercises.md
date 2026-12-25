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


## Intermediate / advanced PRA-style drills

### Exercise F — Sum of Subarray Minimums

Given an integer array, return the sum of the minimum value of every contiguous subarray, modulo 1,000,000,007.

Example: nums = [3, 1, 2, 4] → output 17.

Hint: contribution of nums[i] = nums[i] × number of valid left choices × number of valid right choices. Handle equal values with asymmetric comparisons.

### Exercise G — Trapping Rain Water

Given bar heights, return how much water can be trapped.

Example: height = [4, 2, 0, 3, 2, 5] → output 9.

Hint: use a decreasing stack of indices or two pointers.

### Exercise H — Exclusive Time of Functions

Given function start/end logs, calculate the exclusive execution time for each function.

Hint: use a call stack and a previous timestamp. End timestamps are inclusive.

### Exercise I — Dota2 Senate

Given a string containing R and D, simulate banning the next opposing senator.

Hint: maintain two queues of indices and re-enqueue the winner at index + n.

### Exercise J — Build an Array With Stack Operations

Given a strictly increasing target array and n, return the Push/Pop operations needed to build it from the stream 1..n.

Hint: simulate each incoming number and discard values not in target.

## Seven-day assessment plan

- Day 1: Stack, queue, array implementation and empty-state handling.
- Day 2: Valid Parentheses, Min Stack, queue using stacks.
- Day 3: Next Greater Element, Daily Temperatures, Stock Span.
- Day 4: Circular Queue, Recent Counter, Reverse First K.
- Day 5: Sliding Window Maximum, Histogram, Trapping Rain Water.
- Day 6: RPN, Decode String, Asteroid Collision, Remove K Digits.
- Day 7: One timed mock; review every failed edge case.

## Solution navigation

- Questions 1–10: 14-P0-Solutions.md
- Questions 11–20: 15-P1-Solutions.md
- Questions 21–30: 16-P2-Solutions.md
- Questions 31–45: 19-P3-Solutions.md
