# 16 — P2 Solutions: Questions 21–30

These problems combine stacks/queues with prefix sums, deques and design.

## 21. Sliding Window Maximum — LC 239
**Pattern:** decreasing deque of indices. Time O(n), space O(k).
~~~csharp
public int[] MaxSlidingWindow(int[] nums, int k)
{
    int n = nums.Length;
    if (n == 0 || k <= 0 || k > n)
        return Array.Empty<int>();

    int[] answer = new int[n - k + 1];
    var deque = new LinkedList<int>();

    for (int i = 0; i < n; i++)
    {
        while (deque.Count > 0 && deque.First.Value <= i - k)
            deque.RemoveFirst();

        while (deque.Count > 0 &&
               nums[deque.Last.Value] <= nums[i])
            deque.RemoveLast();

        deque.AddLast(i);

        if (i >= k - 1)
            answer[i - k + 1] = nums[deque.First.Value];
    }

    return answer;
}
~~~

## 22. Shortest Subarray with Sum at Least K — LC 862
**Pattern:** prefix sums + monotonic deque. Works with negative numbers. Time O(n), space O(n).
~~~csharp
public int ShortestSubarray(int[] nums, int k)
{
    int n = nums.Length;
    long[] prefix = new long[n + 1];

    for (int i = 0; i < n; i++)
        prefix[i + 1] = prefix[i] + nums[i];

    var deque = new LinkedList<int>();
    int best = n + 1;

    for (int i = 0; i <= n; i++)
    {
        while (deque.Count > 0 &&
               prefix[i] - prefix[deque.First.Value] >= k)
        {
            best = Math.Min(best, i - deque.First.Value);
            deque.RemoveFirst();
        }

        while (deque.Count > 0 &&
               prefix[i] <= prefix[deque.Last.Value])
        {
            deque.RemoveLast();
        }

        deque.AddLast(i);
    }

    return best == n + 1 ? -1 : best;
}
~~~

## 23. Remove Duplicate Letters — LC 316
**Pattern:** greedy monotonic character stack. Time O(n), space O(Σ) for character alphabet.
~~~csharp
public string RemoveDuplicateLetters(string s)
{
    var lastIndex = new Dictionary<char, int>();
    for (int i = 0; i < s.Length; i++)
        lastIndex[s[i]] = i;

    var stack = new Stack<char>();
    var used = new HashSet<char>();

    for (int i = 0; i < s.Length; i++)
    {
        char ch = s[i];
        if (used.Contains(ch)) continue;

        while (stack.Count > 0 &&
               stack.Peek() > ch &&
               lastIndex[stack.Peek()] > i)
        {
            used.Remove(stack.Pop());
        }

        stack.Push(ch);
        used.Add(ch);
    }

    char[] result = stack.ToArray();
    Array.Reverse(result);
    return new string(result);
}
~~~

## 24. Remove All Adjacent Duplicates in String II — LC 1209
**Pattern:** stack of (character, consecutive count). Time O(n), space O(n).
~~~csharp
public string RemoveDuplicates(string s, int k)
{
    var stack = new Stack<(char Ch, int Count)>();

    foreach (char ch in s)
    {
        if (stack.Count > 0 && stack.Peek().Ch == ch)
        {
            var top = stack.Pop();
            top.Count++;

            if (top.Count < k)
                stack.Push(top);
        }
        else
        {
            stack.Push((ch, 1));
        }
    }

    var result = new System.Text.StringBuilder();
    var items = stack.ToArray();
    Array.Reverse(items);

    foreach (var item in items)
        result.Append(item.Ch, item.Count);

    return result.ToString();
}
~~~

## 25. Minimum Remove to Make Valid Parentheses — LC 1249
**Pattern:** stack of opening-parenthesis indices. Time O(n), space O(n).
~~~csharp
public string MinRemoveToMakeValid(string s)
{
    var opens = new Stack<int>();
    var remove = new bool[s.Length];

    for (int i = 0; i < s.Length; i++)
    {
        if (s[i] == '(')
        {
            opens.Push(i);
        }
        else if (s[i] == ')')
        {
            if (opens.Count == 0)
                remove[i] = true;
            else
                opens.Pop();
        }
    }

    while (opens.Count > 0)
        remove[opens.Pop()] = true;

    var result = new System.Text.StringBuilder();
    for (int i = 0; i < s.Length; i++)
        if (!remove[i])
            result.Append(s[i]);

    return result.ToString();
}
~~~

## 26. Score of Parentheses — LC 856
**Pattern:** stack of nested scores. Time O(n), space O(n).
~~~csharp
public int ScoreOfParentheses(string s)
{
    var stack = new Stack<int>();
    stack.Push(0);

    foreach (char ch in s)
    {
        if (ch == '(')
        {
            stack.Push(0);
        }
        else
        {
            int inner = stack.Pop();
            int outer = stack.Pop();
            stack.Push(outer + Math.Max(2 * inner, 1));
        }
    }

    return stack.Pop();
}
~~~
The input is guaranteed to be a balanced parentheses string.

## 27. Longest Continuous Subarray With Absolute Diff Limit — LC 1438
**Pattern:** decreasing max deque + increasing min deque. Time O(n), space O(n).
~~~csharp
public int LongestSubarray(int[] nums, int limit)
{
    var maxDeque = new LinkedList<int>();
    var minDeque = new LinkedList<int>();
    int left = 0, best = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        while (maxDeque.Count > 0 &&
               nums[maxDeque.Last.Value] < nums[right])
            maxDeque.RemoveLast();

        while (minDeque.Count > 0 &&
               nums[minDeque.Last.Value] > nums[right])
            minDeque.RemoveLast();

        maxDeque.AddLast(right);
        minDeque.AddLast(right);

        while ((long)nums[maxDeque.First.Value] -
               nums[minDeque.First.Value] > limit)
        {
            if (maxDeque.First.Value == left)
                maxDeque.RemoveFirst();

            if (minDeque.First.Value == left)
                minDeque.RemoveFirst();

            left++;
        }

        best = Math.Max(best, right - left + 1);
    }

    return best;
}
~~~

## 28. Maximum Frequency Stack — LC 895
**Pattern:** frequency map + stack per frequency. Push/Pop O(1) expected.
~~~csharp
public class FreqStack
{
    private readonly Dictionary<int, int> frequency =
        new Dictionary<int, int>();

    private readonly Dictionary<int, Stack<int>> groups =
        new Dictionary<int, Stack<int>>();

    private int maxFrequency = 0;

    public void Push(int val)
    {
        int freq = frequency.ContainsKey(val)
            ? frequency[val] + 1
            : 1;

        frequency[val] = freq;
        maxFrequency = Math.Max(maxFrequency, freq);

        if (!groups.ContainsKey(freq))
            groups[freq] = new Stack<int>();

        groups[freq].Push(val);
    }

    public int Pop()
    {
        int value = groups[maxFrequency].Pop();
        frequency[value]--;

        if (groups[maxFrequency].Count == 0)
            maxFrequency--;

        return value;
    }
}
~~~
The problem guarantees Pop is called only when the structure is non-empty.

## 29. Design Circular Deque — LC 641
**Pattern:** fixed array + front + count. All operations O(1).
~~~csharp
public class MyCircularDeque
{
    private readonly int[] data;
    private int front;
    private int count;

    public MyCircularDeque(int k)
    {
        data = new int[k];
        front = 0;
        count = 0;
    }

    public bool InsertFront(int value)
    {
        if (IsFull()) return false;
        front = (front - 1 + data.Length) % data.Length;
        data[front] = value;
        count++;
        return true;
    }

    public bool InsertLast(int value)
    {
        if (IsFull()) return false;
        int rear = (front + count) % data.Length;
        data[rear] = value;
        count++;
        return true;
    }

    public bool DeleteFront()
    {
        if (IsEmpty()) return false;
        front = (front + 1) % data.Length;
        count--;
        return true;
    }

    public bool DeleteLast()
    {
        if (IsEmpty()) return false;
        count--;
        return true;
    }

    public int GetFront() => IsEmpty() ? -1 : data[front];

    public int GetRear()
    {
        if (IsEmpty()) return -1;
        return data[(front + count - 1) % data.Length];
    }

    public bool IsEmpty() => count == 0;
    public bool IsFull() => count == data.Length;
}
~~~
The problem constraints use k > 0.

## 30. Design Front Middle Back Queue — LC 1670
**Pattern:** two linked-list deques. Keep left.Count equal to right.Count or exactly one greater. All operations O(1).
~~~csharp
public class FrontMiddleBackQueue
{
    private readonly LinkedList<int> left = new LinkedList<int>();
    private readonly LinkedList<int> right = new LinkedList<int>();

    private void Balance()
    {
        if (left.Count > right.Count + 1)
        {
            int value = left.Last.Value;
            left.RemoveLast();
            right.AddFirst(value);
        }
        else if (left.Count < right.Count)
        {
            int value = right.First.Value;
            right.RemoveFirst();
            left.AddLast(value);
        }
    }

    public void PushFront(int val)
    {
        left.AddFirst(val);
        Balance();
    }

    public void PushMiddle(int val)
    {
        // Insert at index floor(currentCount / 2).
        // If the left half is longer, move its last item right first.
        if (left.Count > right.Count)
        {
            right.AddFirst(left.Last.Value);
            left.RemoveLast();
        }

        left.AddLast(val);
    }

    public void PushBack(int val)
    {
        right.AddLast(val);
        Balance();
    }

    public int PopFront()
    {
        if (left.Count == 0) return -1;
        int value = left.First.Value;
        left.RemoveFirst();
        Balance();
        return value;
    }

    public int PopMiddle()
    {
        if (left.Count == 0) return -1;

        // left stores the first ceil(count / 2) elements.
        // Its last element is the front-most middle element.
        int value = left.Last.Value;
        left.RemoveLast();
        Balance();
        return value;
    }

    public int PopBack()
    {
        if (right.Count > 0)
        {
            int value = right.Last.Value;
            right.RemoveLast();
            Balance();
            return value;
        }

        if (left.Count == 0) return -1;

        int last = left.Last.Value;
        left.RemoveLast();
        return last;
    }
}
~~~
