# 15 — P1 Solutions: Questions 11–20

## 11. Evaluate Reverse Polish Notation — LC 150
**Pattern:** operand stack. Time O(n), space O(n).
~~~csharp
public int EvalRPN(string[] tokens)
{
    var stack = new Stack<int>();

    foreach (string token in tokens)
    {
        if (token == "+" || token == "-" ||
            token == "*" || token == "/")
        {
            int right = stack.Pop();
            int left = stack.Pop();

            switch (token)
            {
                case "+": stack.Push(left + right); break;
                case "-": stack.Push(left - right); break;
                case "*": stack.Push(left * right); break;
                case "/": stack.Push(left / right); break;
            }
        }
        else
        {
            stack.Push(int.Parse(token));
        }
    }

    return stack.Pop();
}
~~~
Remember: pop right operand first, then left operand. C# integer division truncates toward zero.

## 12. Simplify Path — LC 71
**Pattern:** stack of directory names. Time O(n), space O(n).
~~~csharp
public string SimplifyPath(string path)
{
    var stack = new Stack<string>();
    string[] parts = path.Split('/');

    foreach (string part in parts)
    {
        if (part == "" || part == ".")
            continue;

        if (part == "..")
        {
            if (stack.Count > 0)
                stack.Pop();
        }
        else
        {
            stack.Push(part);
        }
    }

    string[] folders = stack.ToArray();
    Array.Reverse(folders);
    return "/" + string.Join("/", folders);
}
~~~

## 13. Decode String — LC 394
**Pattern:** stack of previous string + repeat count. Time O(output length), auxiliary space depends on nesting and output.
~~~csharp
public string DecodeString(string s)
{
    var stack = new Stack<(string Previous, int Count)>();
    var current = new System.Text.StringBuilder();
    int count = 0;

    foreach (char ch in s)
    {
        if (char.IsDigit(ch))
        {
            count = count * 10 + (ch - '0');
        }
        else if (ch == '[')
        {
            stack.Push((current.ToString(), count));
            current.Clear();
            count = 0;
        }
        else if (ch == ']')
        {
            var item = stack.Pop();
            string segment = current.ToString();
            current.Clear();
            current.Append(item.Previous);

            for (int i = 0; i < item.Count; i++)
                current.Append(segment);
        }
        else
        {
            current.Append(ch);
        }
    }

    return current.ToString();
}
~~~

## 14. Asteroid Collision — LC 735
**Pattern:** stack simulation. Time O(n), space O(n).
~~~csharp
public int[] AsteroidCollision(int[] asteroids)
{
    var stack = new Stack<int>();

    foreach (int asteroid in asteroids)
    {
        bool alive = true;

        while (alive && asteroid < 0 &&
               stack.Count > 0 && stack.Peek() > 0)
        {
            int top = stack.Peek();

            if (top < -asteroid)
            {
                stack.Pop();
            }
            else if (top == -asteroid)
            {
                stack.Pop();
                alive = false;
            }
            else
            {
                alive = false;
            }
        }

        if (alive)
            stack.Push(asteroid);
    }

    int[] answer = stack.ToArray();
    Array.Reverse(answer);
    return answer;
}
~~~

## 15. Online Stock Span — LC 901
**Pattern:** decreasing stack of (price, span). Each previous price no greater than current is absorbed into the current span. Amortized O(1) per call.
~~~csharp
public class StockSpanner
{
    private readonly Stack<(int Price, int Span)> stack =
        new Stack<(int Price, int Span)>();

    public int Next(int price)
    {
        int span = 1;

        while (stack.Count > 0 && stack.Peek().Price <= price)
            span += stack.Pop().Span;

        stack.Push((price, span));
        return span;
    }
}
~~~

## 16. Next Greater Element II — LC 503
**Pattern:** circular monotonic stack. Time O(n), space O(n).
~~~csharp
public int[] NextGreaterElements(int[] nums)
{
    int n = nums.Length;
    int[] answer = new int[n];
    Array.Fill(answer, -1);
    var stack = new Stack<int>();

    for (int i = 0; i < 2 * n; i++)
    {
        int index = i % n;

        while (stack.Count > 0 &&
               nums[stack.Peek()] < nums[index])
        {
            answer[stack.Pop()] = nums[index];
        }

        if (i < n)
            stack.Push(index);
    }

    return answer;
}
~~~

## 17. Remove K Digits — LC 402
**Pattern:** greedy increasing stack. Time O(n), space O(n).
~~~csharp
public string RemoveKdigits(string num, int k)
{
    var stack = new Stack<char>();

    foreach (char digit in num)
    {
        while (k > 0 && stack.Count > 0 &&
               stack.Peek() > digit)
        {
            stack.Pop();
            k--;
        }
        stack.Push(digit);
    }

    while (k > 0 && stack.Count > 0)
    {
        stack.Pop();
        k--;
    }

    char[] digits = stack.ToArray();
    Array.Reverse(digits);
    string result = new string(digits).TrimStart('0');

    return result.Length == 0 ? "0" : result;
}
~~~

## 18. Largest Rectangle in Histogram — LC 84
**Pattern:** increasing stack of indices. Time O(n), space O(n).
~~~csharp
public int LargestRectangleArea(int[] heights)
{
    int n = heights.Length;
    var stack = new Stack<int>();
    long best = 0;

    for (int i = 0; i <= n; i++)
    {
        int currentHeight = i == n ? 0 : heights[i];

        while (stack.Count > 0 &&
               heights[stack.Peek()] > currentHeight)
        {
            int height = heights[stack.Pop()];
            int leftBoundary = stack.Count == 0
                ? 0
                : stack.Peek() + 1;

            int width = i - leftBoundary;
            best = Math.Max(best, (long)height * width);
        }

        if (i < n)
            stack.Push(i);
    }

    return (int)best;
}
~~~

## 19. Number of Recent Calls — LC 933
**Pattern:** queue of timestamps. Each timestamp is enqueued once and removed once, so O(1) amortized per call.
~~~csharp
public class RecentCounter
{
    private readonly Queue<int> requests = new Queue<int>();

    public int Ping(int t)
    {
        requests.Enqueue(t);

        while (requests.Count > 0 &&
               requests.Peek() < t - 3000)
        {
            requests.Dequeue();
        }

        return requests.Count;
    }
}
~~~

## 20. Design Circular Queue — LC 622
**Pattern:** fixed array + front + count. All operations O(1).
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

    public int Front() => IsEmpty() ? -1 : data[front];

    public int Rear()
    {
        if (IsEmpty()) return -1;
        return data[(front + count - 1) % data.Length];
    }

    public bool IsEmpty() => count == 0;
    public bool IsFull() => count == data.Length;
}
~~~
The problem constraints use a positive capacity.
