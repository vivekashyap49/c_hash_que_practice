# Stacks and Queues — C# DSA Practice

## C# collections
Stack<T>: Push/Pop/Peek. Queue<T>: Enqueue/Dequeue/Peek. LinkedList<T> can support deque operations. PriorityQueue requires .NET 6+.

## P0
[Valid Parentheses #20](https://leetcode.com/problems/valid-parentheses/), [Queue using Stacks #232](https://leetcode.com/problems/implement-queue-using-stacks/), [Stack using Queues #225](https://leetcode.com/problems/implement-stack-using-queues/), [Min Stack #155](https://leetcode.com/problems/min-stack/), [Next Greater I #496](https://leetcode.com/problems/next-greater-element-i/), [Daily Temperatures #739](https://leetcode.com/problems/daily-temperatures/), [Evaluate RPN #150](https://leetcode.com/problems/evaluate-reverse-polish-notation/).

## P1
[Next Greater II #503](https://leetcode.com/problems/next-greater-element-ii/), [Asteroid Collision #735](https://leetcode.com/problems/asteroid-collision/), [Stock Span #901](https://leetcode.com/problems/online-stock-span/), [Decode String #394](https://leetcode.com/problems/decode-string/), [Simplify Path #71](https://leetcode.com/problems/simplify-path/), [Sliding Window Maximum #239](https://leetcode.com/problems/sliding-window-maximum/).

## P2
[Largest Rectangle #84](https://leetcode.com/problems/largest-rectangle-in-histogram/), [Maximal Rectangle #85](https://leetcode.com/problems/maximal-rectangle/), [Basic Calculator #224](https://leetcode.com/problems/basic-calculator/), [Circular Queue #622](https://leetcode.com/problems/design-circular-queue/), [Median from Stream #295](https://leetcode.com/problems/find-median-from-data-stream/).

## C# valid parentheses — O(n)
~~~csharp
public bool IsValid(string s)
{
    var stack = new Stack<char>();
    foreach (char c in s)
    {
        if (c == '(' || c == '[' || c == '{') stack.Push(c);
        else
        {
            if (stack.Count == 0) return false;
            char open = stack.Pop();
            if ((c == ')' && open != '(') ||
                (c == ']' && open != '[') ||
                (c == '}' && open != '{')) return false;
        }
    }
    return stack.Count == 0;
}
~~~

## C# next greater element pattern — O(n)
~~~csharp
public int[] NextGreaterToRight(int[] nums)
{
    int[] answer = new int[nums.Length];
    Array.Fill(answer, -1);
    var stack = new Stack<int>();
    for (int i = 0; i < nums.Length; i++)
    {
        while (stack.Count > 0 && nums[stack.Peek()] < nums[i])
            answer[stack.Pop()] = nums[i];
        stack.Push(i);
    }
    return answer;
}
~~~
