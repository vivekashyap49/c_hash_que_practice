# 13 — C# Array DSA Pattern Templates

Use these as reusable starting points, not as code to paste blindly. Match the exact method signature and constraints of each question. Add these namespaces when compiling the snippets in a standalone program:

~~~csharp
using System;
using System.Collections.Generic;
~~~

## 1. Frequency map

Use when values are arbitrary or the range is large.

~~~csharp
static Dictionary<int, int> BuildFrequency(int[] nums)
{
    var frequency = new Dictionary<int, int>();

    foreach (int value in nums)
    {
        if (frequency.TryGetValue(value, out int count))
            frequency[value] = count + 1;
        else
            frequency[value] = 1;
    }

    return frequency;
}
~~~

Expected time O(n), extra space O(u), where u is the number of distinct values.

## 2. Two Sum — hash map

~~~csharp
static int[] TwoSum(int[] nums, int target)
{
    var seen = new Dictionary<int, int>();

    for (int i = 0; i < nums.Length; i++)
    {
        int needed = target - nums[i];

        if (seen.TryGetValue(needed, out int previousIndex))
            return new int[] { previousIndex, i };

        // Store after lookup so one element is not reused as its own pair.
        seen[nums[i]] = i;
    }

    return new int[] { -1, -1 };
}
~~~

Expected time O(n), extra space O(n). If the platform guarantees a solution, follow its required return contract.

## 3. Two pointers — pair sum in a sorted array

~~~csharp
static bool HasPairSum(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left < right)
    {
        long sum = (long)nums[left] + nums[right];

        if (sum == target) return true;
        if (sum < target) left++;
        else right--;
    }

    return false;
}
~~~

Time O(n), extra space O(1). Sorting is a precondition; this method does not work as written on arbitrary unsorted input.

## 4. Reverse in-place

~~~csharp
static void Reverse(int[] nums)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left < right)
    {
        (nums[left], nums[right]) = (nums[right], nums[left]);
        left++;
        right--;
    }
}
~~~

Time O(n), extra space O(1).

## 5. Prefix sum — count subarrays with sum K

~~~csharp
static long CountSubarraysWithSumK(int[] nums, long k)
{
    var frequency = new Dictionary<long, long>();
    frequency[0] = 1;

    long prefix = 0;
    long answer = 0;

    foreach (int value in nums)
    {
        prefix += value;

        if (frequency.TryGetValue(prefix - k, out long count))
            answer += count;

        if (frequency.TryGetValue(prefix, out long oldCount))
            frequency[prefix] = oldCount + 1;
        else
            frequency[prefix] = 1;
    }

    return answer;
}
~~~

Expected time O(n), extra space O(n). This handles negative values; a simple shrinking sliding window generally does not.

## 6. Longest subarray with sum K — negatives allowed

~~~csharp
static int LongestSubarraySumK(int[] nums, long k)
{
    var firstIndex = new Dictionary<long, int>();
    firstIndex[0] = -1;

    long prefix = 0;
    int best = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        prefix += nums[i];

        if (firstIndex.TryGetValue(prefix - k, out int start))
            best = Math.Max(best, i - start);

        // Keep the earliest index to maximize the length.
        if (!firstIndex.ContainsKey(prefix))
            firstIndex[prefix] = i;
    }

    return best;
}
~~~

Expected time O(n), extra space O(n).

## 7. Fixed-size sliding window — maximum sum of k elements

~~~csharp
static long MaxWindowSum(int[] nums, int k)
{
    if (k <= 0 || k > nums.Length)
        throw new ArgumentOutOfRangeException(nameof(k));

    long window = 0;

    for (int i = 0; i < k; i++)
        window += nums[i];

    long best = window;

    for (int right = k; right < nums.Length; right++)
    {
        window += nums[right] - nums[right - k];
        best = Math.Max(best, window);
    }

    return best;
}
~~~

Time O(n), extra space O(1).

## 8. Variable-size sliding window — positive/non-negative values

Example: minimum length of a subarray whose sum is at least target.

~~~csharp
static int MinLengthAtLeastTarget(int[] nums, long target)
{
    int left = 0;
    int best = nums.Length + 1;
    long sum = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        sum += nums[right];

        while (sum >= target)
        {
            best = Math.Min(best, right - left + 1);
            sum -= nums[left];
            left++;
        }
    }

    return best == nums.Length + 1 ? 0 : best;
}
~~~

This shrinking-window logic requires non-negative array values and a positive target. For arrays containing negative values, use a different technique.

## 9. Kadane — maximum subarray sum

~~~csharp
static long MaxSubarraySum(int[] nums)
{
    if (nums.Length == 0)
        throw new ArgumentException("Array must not be empty.");

    long current = nums[0];
    long best = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        current = Math.Max(nums[i], current + nums[i]);
        best = Math.Max(best, current);
    }

    return best;
}
~~~

Time O(n), extra space O(1). Initializing from the first element correctly handles all-negative arrays.

## 10. Binary search — lower bound

Returns the first index whose value is greater than or equal to target; returns Length if no such index exists.

~~~csharp
static int LowerBound(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(log n), extra space O(1). Input must be sorted in ascending order.

## 11. Next greater element — monotonic stack

Returns the next strictly greater value to the right, or -1 if none exists.

~~~csharp
static int[] NextGreaterToRight(int[] nums)
{
    int n = nums.Length;
    int[] answer = new int[n];
    for (int i = 0; i < n; i++) answer[i] = -1;

    var stack = new Stack<int>(); // indices

    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 && nums[stack.Peek()] < nums[i])
        {
            int index = stack.Pop();
            answer[index] = nums[i];
        }

        stack.Push(i);
    }

    return answer;
}
~~~

Time O(n), extra space O(n). Each index is pushed and popped at most once.

## 12. Matrix traversal — rectangular array

~~~csharp
static void PrintMatrix(int[,] matrix)
{
    int rows = matrix.GetLength(0);
    int cols = matrix.GetLength(1);

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
            Console.Write(matrix[r, c] + " ");

        Console.WriteLine();
    }
}
~~~

Time O(rows × columns), extra space O(1).

## C# reminders

- Array length is nums.Length; rectangular matrix dimensions use GetLength(0) and GetLength(1).
- Use Dictionary<TKey,TValue> for key-to-count/index mapping and HashSet<T> for membership.
- Use long for prefix sums and products when constraints can exceed Int32.
- Use Stack<int> for monotonic-stack patterns.
- Use Queue<T> or a deque implementation for sliding-window maximum; a normal Stack is not a deque.
- Do not use a sliding window for arbitrary negative numbers unless the problem has a proof that makes it valid.
- Read the required return type carefully. Some platforms ask you to mutate the input array and return a length; others ask for a new array.
