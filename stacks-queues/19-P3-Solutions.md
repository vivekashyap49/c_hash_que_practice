# 19 — P3 Solutions: Questions 31–45

These complete the 45-question roadmap. The snippets use common LeetCode C# method signatures. Treat each problem as a separate submission: do not combine multiple LeetCode classes or duplicate method names into one file.

Use System.Collections.Generic for Stack<T>, Queue<T>, LinkedList<T>, Dictionary<TKey,TValue> and HashSet<T>. Some snippets also use System.Text.

## 31. Final Prices With a Special Discount in a Shop — LC 1475

**Pattern:** next smaller-or-equal element using a monotonic stack of indices. Time O(n), extra space O(n).

~~~csharp
public int[] FinalPrices(int[] prices)
{
    int n = prices.Length;
    int[] answer = (int[])prices.Clone();
    var stack = new Stack<int>();

    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 &&
               prices[stack.Peek()] >= prices[i])
        {
            int index = stack.Pop();
            answer[index] = prices[index] - prices[i];
        }

        stack.Push(i);
    }

    return answer;
}
~~~

The discount is the first later price that is less than or equal to the current price. Unresolved indices keep their original price.

## 32. Sum of Subarray Minimums — LC 907

**Pattern:** contribution counting with asymmetric duplicate handling. Time O(n), extra space O(n).

~~~csharp
public int SumSubarrayMins(int[] arr)
{
    const long MOD = 1000000007;
    int n = arr.Length;
    int[] left = new int[n];
    int[] right = new int[n];
    var stack = new Stack<int>();

    // Previous strictly smaller element.
    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 && arr[stack.Peek()] >= arr[i])
            stack.Pop();

        left[i] = i - (stack.Count == 0 ? -1 : stack.Peek());
        stack.Push(i);
    }

    stack.Clear();

    // Next smaller-or-equal element.
    for (int i = n - 1; i >= 0; i--)
    {
        while (stack.Count > 0 && arr[stack.Peek()] > arr[i])
            stack.Pop();

        right[i] = (stack.Count == 0 ? n : stack.Peek()) - i;
        stack.Push(i);
    }

    long answer = 0;

    for (int i = 0; i < n; i++)
    {
        long contribution = (long)arr[i] * left[i] * right[i];
        answer = (answer + contribution) % MOD;
    }

    return (int)answer;
}
~~~

Why asymmetric comparisons? Equal values can be the minimum of the same subarray. Assigning previous strictly smaller and next smaller-or-equal gives every subarray exactly one owner.

## 33. Sum of Subarray Ranges — LC 2104

**Pattern:** sum of maximum contributions minus minimum contributions. Time O(n), extra space O(n).

~~~csharp
public long SubArrayRanges(int[] nums)
{
    int n = nums.Length;
    int[] minLeft = new int[n];
    int[] minRight = new int[n];
    int[] maxLeft = new int[n];
    int[] maxRight = new int[n];
    var stack = new Stack<int>();

    // Minimum: previous strictly smaller.
    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 && nums[stack.Peek()] >= nums[i])
            stack.Pop();

        minLeft[i] = i - (stack.Count == 0 ? -1 : stack.Peek());
        stack.Push(i);
    }

    stack.Clear();

    // Minimum: next smaller-or-equal.
    for (int i = n - 1; i >= 0; i--)
    {
        while (stack.Count > 0 && nums[stack.Peek()] > nums[i])
            stack.Pop();

        minRight[i] = (stack.Count == 0 ? n : stack.Peek()) - i;
        stack.Push(i);
    }

    stack.Clear();

    // Maximum: previous strictly greater.
    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 && nums[stack.Peek()] <= nums[i])
            stack.Pop();

        maxLeft[i] = i - (stack.Count == 0 ? -1 : stack.Peek());
        stack.Push(i);
    }

    stack.Clear();

    // Maximum: next greater-or-equal.
    for (int i = n - 1; i >= 0; i--)
    {
        while (stack.Count > 0 && nums[stack.Peek()] < nums[i])
            stack.Pop();

        maxRight[i] = (stack.Count == 0 ? n : stack.Peek()) - i;
        stack.Push(i);
    }

    long minimumSum = 0;
    long maximumSum = 0;

    for (int i = 0; i < n; i++)
    {
        minimumSum += (long)nums[i] * minLeft[i] * minRight[i];
        maximumSum += (long)nums[i] * maxLeft[i] * maxRight[i];
    }

    return maximumSum - minimumSum;
}
~~~

Use long for contribution totals; the sum can exceed the int range.

## 34. 132 Pattern — LC 456

**Pattern:** scan right to left while maintaining a decreasing stack and the best middle value (the 3 in 1-3-2). Time O(n), extra space O(n).

~~~csharp
public bool Find132pattern(int[] nums)
{
    var stack = new Stack<int>();
    int middle = 0;
    bool hasMiddle = false;

    for (int i = nums.Length - 1; i >= 0; i--)
    {
        if (hasMiddle && nums[i] < middle)
            return true;

        while (stack.Count > 0 && nums[i] > stack.Peek())
        {
            middle = stack.Pop();
            hasMiddle = true;
        }

        stack.Push(nums[i]);
    }

    return false;
}
~~~

The candidate middle value is always smaller than the previously selected right-side value and larger than a possible left-side value.

## 35. Maximal Rectangle — LC 85

**Pattern:** convert each matrix row into histogram heights and solve Largest Rectangle in Histogram. Time O(rows × columns), extra space O(columns).

~~~csharp
public int MaximalRectangle(char[][] matrix)
{
    if (matrix == null || matrix.Length == 0)
        return 0;

    int columns = matrix[0].Length;
    int[] heights = new int[columns];
    int best = 0;

    foreach (char[] row in matrix)
    {
        for (int col = 0; col < columns; col++)
        {
            heights[col] = row[col] == '1'
                ? heights[col] + 1
                : 0;
        }

        best = Math.Max(best, LargestHistogramRectangle(heights));
    }

    return best;
}

private int LargestHistogramRectangle(int[] heights)
{
    var stack = new Stack<int>();
    int best = 0;

    for (int i = 0; i <= heights.Length; i++)
    {
        int currentHeight = i == heights.Length ? 0 : heights[i];

        while (stack.Count > 0 &&
               heights[stack.Peek()] > currentHeight)
        {
            int height = heights[stack.Pop()];
            int left = stack.Count == 0 ? 0 : stack.Peek() + 1;
            int width = i - left;

            best = Math.Max(best, height * width);
        }

        if (i < heights.Length)
            stack.Push(i);
    }

    return best;
}
~~~

The helper is included in the same LeetCode Solution class as MaximalRectangle.

## 36. Trapping Rain Water — LC 42

**Pattern:** decreasing stack of bar indices. When a taller right boundary arrives, pop the basin bottom and calculate bounded water. Time O(n), extra space O(n).

~~~csharp
public int Trap(int[] height)
{
    var stack = new Stack<int>();
    long water = 0;

    for (int i = 0; i < height.Length; i++)
    {
        while (stack.Count > 0 &&
               height[i] > height[stack.Peek()])
        {
            int bottom = stack.Pop();

            if (stack.Count == 0)
                break;

            int left = stack.Peek();
            int width = i - left - 1;
            int boundedHeight =
                Math.Min(height[left], height[i]) - height[bottom];

            water += (long)width * boundedHeight;
        }

        stack.Push(i);
    }

    return (int)water;
}
~~~

A two-pointer O(1)-space solution also exists. This stack version reinforces the monotonic-stack pattern.

## 37. Number of Visible People in a Queue — LC 1944

**Pattern:** scan from right to left with a decreasing stack. Each person can see all shorter people popped before the first taller person, and that taller person if one remains. Time O(n), extra space O(n).

~~~csharp
public int[] CanSeePersonsCount(int[] heights)
{
    int n = heights.Length;
    int[] answer = new int[n];
    var stack = new Stack<int>();

    for (int i = n - 1; i >= 0; i--)
    {
        while (stack.Count > 0 && stack.Peek() < heights[i])
        {
            stack.Pop();
            answer[i]++;
        }

        if (stack.Count > 0)
            answer[i]++;

        stack.Push(heights[i]);
    }

    return answer;
}
~~~

The problem guarantees distinct heights. The first remaining person is taller and blocks everyone behind them.

## 38. Design Browser History — LC 1472

**Pattern:** two stacks for backward and forward navigation. Visit, Back and Forward take O(steps) in the worst case; each moved page is transferred once per navigation. Space O(number of retained pages).

~~~csharp
public class BrowserHistory
{
    private readonly Stack<string> back = new Stack<string>();
    private readonly Stack<string> forward = new Stack<string>();
    private string current;

    public BrowserHistory(string homepage)
    {
        current = homepage;
    }

    public void Visit(string url)
    {
        back.Push(current);
        current = url;
        forward.Clear();
    }

    public string Back(int steps)
    {
        while (steps > 0 && back.Count > 0)
        {
            forward.Push(current);
            current = back.Pop();
            steps--;
        }

        return current;
    }

    public string Forward(int steps)
    {
        while (steps > 0 && forward.Count > 0)
        {
            back.Push(current);
            current = forward.Pop();
            steps--;
        }

        return current;
    }
}
~~~

Visiting a new page must clear forward history.

## 39. Dota2 Senate — LC 649

**Pattern:** two queues of original indices. The senator with the earlier index acts first; the surviving senator is re-enqueued at index + n for the next round. Time O(n): each round eliminates one senator, so there are at most n - 1 rounds. Space O(n).

~~~csharp
public string PredictPartyVictory(string senate)
{
    int n = senate.Length;
    var radiant = new Queue<int>();
    var dire = new Queue<int>();

    for (int i = 0; i < n; i++)
    {
        if (senate[i] == 'R')
            radiant.Enqueue(i);
        else
            dire.Enqueue(i);
    }

    while (radiant.Count > 0 && dire.Count > 0)
    {
        int r = radiant.Dequeue();
        int d = dire.Dequeue();

        if (r < d)
            radiant.Enqueue(r + n);
        else
            dire.Enqueue(d + n);
    }

    return radiant.Count > 0 ? "Radiant" : "Dire";
}
~~~

## 40. Number of Students Unable to Eat Lunch — LC 1700

**Pattern:** queue behavior can be reduced to preference counts. If nobody remaining wants the top sandwich, the process stops. Time O(n), extra space O(1).

~~~csharp
public int CountStudents(int[] students, int[] sandwiches)
{
    int[] count = new int[2];

    foreach (int preference in students)
        count[preference]++;

    for (int i = 0; i < sandwiches.Length; i++)
    {
        int sandwich = sandwiches[i];

        if (count[sandwich] == 0)
            return sandwiches.Length - i;

        count[sandwich]--;
    }

    return 0;
}
~~~

The problem uses only preference values 0 and 1.

## 41. Time Needed to Buy Tickets — LC 2073

**Pattern:** calculate each person's contribution without simulating the queue. Time O(n), extra space O(1).

~~~csharp
public int TimeRequiredToBuy(int[] tickets, int k)
{
    int time = 0;
    int target = tickets[k];

    for (int i = 0; i < tickets.Length; i++)
    {
        if (i <= k)
            time += Math.Min(tickets[i], target);
        else
            time += Math.Min(tickets[i], target - 1);
    }

    return time;
}
~~~

People before or at k can buy at most target tickets; people after k can buy at most target - 1 before person k finishes.

## 42. Reveal Cards In Increasing Order — LC 950

**Pattern:** deque simulation using indices. Sort the deck, then simulate where each next-smallest card is placed. Time O(n log n), extra space O(n).

~~~csharp
public int[] DeckRevealedIncreasing(int[] deck)
{
    int n = deck.Length;
    int[] sorted = (int[])deck.Clone();
    Array.Sort(sorted);

    var indices = new Queue<int>();
    for (int i = 0; i < n; i++)
        indices.Enqueue(i);

    int[] answer = new int[n];

    foreach (int card in sorted)
    {
        int position = indices.Dequeue();
        answer[position] = card;

        if (indices.Count > 0)
            indices.Enqueue(indices.Dequeue());
    }

    return answer;
}
~~~

Using indices makes the simulation easier: the queue models the positions, not the card values.

## 43. Build an Array With Stack Operations — LC 1441

**Pattern:** simulate reading values from 1 through n and use Push/Pop to construct target. Time O(n), extra space O(n) for the output.

~~~csharp
public IList<string> BuildArray(int[] target, int n)
{
    var operations = new List<string>();
    int targetIndex = 0;

    for (int value = 1;
         value <= n && targetIndex < target.Length;
         value++)
    {
        operations.Add("Push");

        if (value == target[targetIndex])
        {
            targetIndex++;
        }
        else
        {
            operations.Add("Pop");
        }
    }

    return operations;
}
~~~

The input target is strictly increasing, as guaranteed by the problem.

## 44. Exclusive Time of Functions — LC 636

**Pattern:** call stack + previous timestamp. When a function starts, charge elapsed time to the current top. When it ends, include the ending timestamp and resume at time + 1. Time O(L), where L is the number of log entries; extra space O(n) for the call stack and result.

~~~csharp
public int[] ExclusiveTime(int n, IList<string> logs)
{
    int[] answer = new int[n];
    var stack = new Stack<int>();
    int previousTime = 0;

    foreach (string log in logs)
    {
        string[] parts = log.Split(':');
        int id = int.Parse(parts[0]);
        string action = parts[1];
        int time = int.Parse(parts[2]);

        if (action == "start")
        {
            if (stack.Count > 0)
                answer[stack.Peek()] += time - previousTime;

            stack.Push(id);
            previousTime = time;
        }
        else
        {
            answer[stack.Pop()] += time - previousTime + 1;
            previousTime = time + 1;
        }
    }

    return answer;
}
~~~

The problem guarantees valid, properly nested logs and timestamps.

## 45. Design a Text Editor — LC 2296

**Pattern:** two stacks around the cursor. The left stack stores text before the cursor; the right stack stores text after it. Time O(length moved or edited), output construction O(10), space O(total text).

~~~csharp
using System.Text;

public class TextEditor
{
    private readonly Stack<char> left = new Stack<char>();
    private readonly Stack<char> right = new Stack<char>();

    public void AddText(string text)
    {
        foreach (char ch in text)
            left.Push(ch);
    }

    public int DeleteText(int k)
    {
        int deleted = 0;

        while (deleted < k && left.Count > 0)
        {
            left.Pop();
            deleted++;
        }

        return deleted;
    }

    public string CursorLeft(int k)
    {
        while (k > 0 && left.Count > 0)
        {
            right.Push(left.Pop());
            k--;
        }

        return LastTenCharacters();
    }

    public string CursorRight(int k)
    {
        while (k > 0 && right.Count > 0)
        {
            left.Push(right.Pop());
            k--;
        }

        return LastTenCharacters();
    }

    private string LastTenCharacters()
    {
        char[] characters = left.ToArray();
        int count = Math.Min(10, characters.Length);
        var result = new StringBuilder();

        for (int i = count - 1; i >= 0; i--)
            result.Append(characters[i]);

        return result.ToString();
    }
}
~~~

The top of left is the character immediately before the cursor. The top of right is the next character after the cursor.

## P3 mastery checklist

- [ ] I can use a monotonic stack to find next smaller-or-equal values.
- [ ] I understand duplicate ownership in subarray contribution problems.
- [ ] I can recognize a 132 pattern from right to left.
- [ ] I can reduce maximal rectangle to histogram problems.
- [ ] I can calculate trapped water using a stack.
- [ ] I can simulate queues with indices.
- [ ] I can implement Browser History with two stacks.
- [ ] I can maintain a call stack and timestamps.
- [ ] I can implement a cursor using two stacks.
- [ ] I can explain time and auxiliary-space complexity.
