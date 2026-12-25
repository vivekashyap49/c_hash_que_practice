# 14 — P0 Solutions: Questions 1–10

These are the first ten problems to master. Code uses common LeetCode C# signatures.

## 1. Valid Parentheses — LC 20
**Pattern:** stack of opening brackets. Time O(n), space O(n).
~~~csharp
public bool IsValid(string s)
{
    var stack = new Stack<char>();

    foreach (char ch in s)
    {
        if (ch == '(' || ch == '[' || ch == '{')
        {
            stack.Push(ch);
            continue;
        }

        if (stack.Count == 0) return false;
        char open = stack.Pop();

        if ((ch == ')' && open != '(') ||
            (ch == ']' && open != '[') ||
            (ch == '}' && open != '{'))
            return false;
    }

    return stack.Count == 0;
}
~~~

## 2. Min Stack — LC 155
**Pattern:** store value and minimum-so-far together. All operations O(1), space O(n).
~~~csharp
public class MinStack
{
    private readonly Stack<(int Value, int Min)> stack =
        new Stack<(int Value, int Min)>();

    public void Push(int val)
    {
        int currentMin = stack.Count == 0
            ? val
            : Math.Min(val, stack.Peek().Min);

        stack.Push((val, currentMin));
    }

    public void Pop() => stack.Pop();

    public int Top() => stack.Peek().Value;

    public int GetMin() => stack.Peek().Min;
}
~~~
The problem guarantees calls are valid. For a general API, add empty-stack validation.

## 3. Implement Queue using Stacks — LC 232
**Pattern:** input stack + output stack. O(1) amortized per operation.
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

    public bool Empty() =>
        input.Count == 0 && output.Count == 0;

    private void MoveIfNeeded()
    {
        if (output.Count == 0)
            while (input.Count > 0)
                output.Push(input.Pop());
    }
}
~~~

## 4. Implement Stack using Queues — LC 225
**Pattern:** rotate the queue after each push so the newest value is at the front. Push O(n), Pop/Top O(1).
~~~csharp
public class MyStack
{
    private readonly Queue<int> queue = new Queue<int>();

    public void Push(int x)
    {
        queue.Enqueue(x);
        int count = queue.Count;

        for (int i = 0; i < count - 1; i++)
            queue.Enqueue(queue.Dequeue());
    }

    public int Pop() => queue.Dequeue();

    public int Top() => queue.Peek();

    public bool Empty() => queue.Count == 0;
}
~~~

## 5. Remove All Adjacent Duplicates In String — LC 1047
**Pattern:** character stack. Time O(n), space O(n).
~~~csharp
public string RemoveDuplicates(string s)
{
    var stack = new Stack<char>();

    foreach (char ch in s)
    {
        if (stack.Count > 0 && stack.Peek() == ch)
            stack.Pop();
        else
            stack.Push(ch);
    }

    char[] result = stack.ToArray();
    Array.Reverse(result);
    return new string(result);
}
~~~

## 6. Baseball Game — LC 682
**Pattern:** stack simulation. Time O(n), space O(n).
~~~csharp
public int CalPoints(string[] operations)
{
    var scores = new Stack<int>();

    foreach (string op in operations)
    {
        if (op == "C")
        {
            scores.Pop();
        }
        else if (op == "D")
        {
            scores.Push(scores.Peek() * 2);
        }
        else if (op == "+")
        {
            int first = scores.Pop();
            int second = scores.Peek();
            scores.Push(first);
            scores.Push(first + second);
        }
        else
        {
            scores.Push(int.Parse(op));
        }
    }

    int total = 0;
    foreach (int score in scores)
        total += score;

    return total;
}
~~~
The input guarantees each operation is valid.

## 7. Next Greater Element I — LC 496
**Pattern:** monotonic stack + dictionary. Time O(n+m), space O(n).
~~~csharp
public int[] NextGreaterElement(int[] nums1, int[] nums2)
{
    var nextGreater = new Dictionary<int, int>();
    var stack = new Stack<int>();

    foreach (int value in nums2)
    {
        while (stack.Count > 0 && stack.Peek() < value)
            nextGreater[stack.Pop()] = value;

        stack.Push(value);
    }

    while (stack.Count > 0)
        nextGreater[stack.Pop()] = -1;

    int[] answer = new int[nums1.Length];
    for (int i = 0; i < nums1.Length; i++)
        answer[i] = nextGreater[nums1[i]];

    return answer;
}
~~~
The problem guarantees values in nums2 are unique.

## 8. Daily Temperatures — LC 739
**Pattern:** decreasing stack of unresolved indices. Time O(n), space O(n).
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

## 9. Backspace String Compare — LC 844
**Pattern:** stack simulation. Time O(n+m), space O(n+m).
~~~csharp
private string BuildAfterBackspaces(string s)
{
    var stack = new Stack<char>();

    foreach (char ch in s)
    {
        if (ch == '#')
        {
            if (stack.Count > 0)
                stack.Pop();
        }
        else
        {
            stack.Push(ch);
        }
    }

    char[] chars = stack.ToArray();
    Array.Reverse(chars);
    return new string(chars);
}

public bool BackspaceCompare(string s, string t)
{
    return BuildAfterBackspaces(s) == BuildAfterBackspaces(t);
}
~~~
An O(1)-space two-pointer solution is also possible, but this version is easier to learn first.

## 10. Remove Outermost Parentheses — LC 1021
**Pattern:** track nesting depth. Time O(n), extra space O(n) for the result.
~~~csharp
public string RemoveOuterParentheses(string s)
{
    var result = new System.Text.StringBuilder();
    int depth = 0;

    foreach (char ch in s)
    {
        if (ch == '(')
        {
            if (depth > 0) result.Append(ch);
            depth++;
        }
        else
        {
            depth--;
            if (depth > 0) result.Append(ch);
        }
    }

    return result.ToString();
}
~~~

## P0 mastery checklist
- Can implement stack and queue simulations.
- Can explain lazy transfer in queue using stacks.
- Can use a monotonic stack of indices.
- Can handle nested brackets and adjacent duplicates.
- Can state why each solution is O(n) where applicable.
