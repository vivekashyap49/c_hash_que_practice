# 04 — Monotonic Stack

## 1. What is it?
A monotonic stack stores values or indices in increasing or decreasing order. When a new element violates the required order, pop elements until the invariant is restored.

## 2. Next greater element to the right
For each index, find the first later element that is strictly greater. Scan from right to left:
- Pop values less than or equal to current.
- If stack remains, top is the next greater value.
- Push current.

~~~csharp
public int[] NextGreaterToRight(int[] nums)
{
    int n = nums.Length;
    int[] answer = new int[n];
    var stack = new Stack<int>();

    for (int i = n - 1; i >= 0; i--)
    {
        while (stack.Count > 0 && stack.Peek() <= nums[i])
            stack.Pop();

        answer[i] = stack.Count == 0 ? -1 : stack.Peek();
        stack.Push(nums[i]);
    }
    return answer;
}
~~~
Time O(n), because each value is pushed and popped at most once.

## 3. Store indices, not values
For daily temperatures, store indices. The answer is the difference between current index and the unresolved index at the top.

~~~csharp
public int[] DailyTemperatures(int[] temperatures)
{
    int n = temperatures.Length;
    int[] answer = new int[n];
    var stack = new Stack<int>();

    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 &&
               temperatures[i] > temperatures[stack.Peek()])
        {
            int previous = stack.Pop();
            answer[previous] = i - previous;
        }
        stack.Push(i);
    }
    return answer;
}
~~~

## 4. Next smaller element
Change the comparison direction to maintain an increasing/decreasing invariant appropriate to the requested smaller element. Carefully decide whether equal values should be popped; wording such as strictly smaller vs smaller-or-equal changes the condition.

## 5. Largest Rectangle in Histogram
Maintain indices of increasing bar heights. When a shorter bar arrives, pop a bar; its maximal right boundary is current index - 1 and its left boundary is the new stack top + 1 (or zero). Add a sentinel iteration to flush the stack.

## 6. Circular next greater element
Scan 2n positions using index modulo n, but push indices only during the first pass. This lets elements near the end see values at the beginning without duplicating stack entries.

## 7. Amortized analysis
A nested while loop can still be O(n): each index enters the stack once and leaves at most once. Do not multiply the loop counts blindly.

## 8. Recognition clues
- "Next greater/smaller".
- "First greater element to the right".
- "How many days until warmer".
- "Nearest smaller bar".
- "Largest rectangle".
- "Resolve previous elements when current is larger".
