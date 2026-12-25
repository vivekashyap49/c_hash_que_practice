# 17 — Additional Must-Do Array DSA Solutions (C#)

This is an audited extension to the original 60-question roadmap. It adds 23 distinct problems and patterns that are useful for placements and general DSA interviews. These are curated practice recommendations, not a prediction of exact TCS PRA questions.

Paste each LeetCode method into its own Solution submission. Some problems intentionally reuse method names; do not paste every snippet into one class.

~~~csharp
using System;
using System.Collections.Generic;
~~~

## 61. Longest Consecutive Sequence — LeetCode #128 | Hash set | O(n) average, O(n)

~~~csharp
public int LongestConsecutive(int[] nums)
{
    var values = new HashSet<int>(nums);
    int best = 0;

    foreach (int x in values)
    {
        // Start only at the beginning of a consecutive run.
        if (x != int.MinValue && values.Contains(x - 1))
            continue;

        long current = x;
        int length = 0;

        while (current <= int.MaxValue && values.Contains((int)current))
        {
            length++;
            current++;
        }

        best = Math.Max(best, length);
    }

    return best;
}
~~~
The long cursor avoids integer overflow when a sequence contains int.MaxValue.

## 62. Majority Element II — LeetCode #229 | Extended Boyer–Moore | O(n), O(1)

Find all values appearing more than n/3 times.

~~~csharp
public IList<int> MajorityElement(int[] nums)
{
    int candidate1 = 0, candidate2 = 1;
    int count1 = 0, count2 = 0;

    foreach (int x in nums)
    {
        if (x == candidate1) count1++;
        else if (x == candidate2) count2++;
        else if (count1 == 0)
        {
            candidate1 = x;
            count1 = 1;
        }
        else if (count2 == 0)
        {
            candidate2 = x;
            count2 = 1;
        }
        else
        {
            count1--;
            count2--;
        }
    }

    count1 = 0;
    count2 = 0;
    foreach (int x in nums)
    {
        if (x == candidate1) count1++;
        else if (x == candidate2) count2++;
    }

    var answer = new List<int>();
    if (count1 > nums.Length / 3) answer.Add(candidate1);
    if (count2 > nums.Length / 3) answer.Add(candidate2);
    return answer;
}
~~~
A second pass is essential: the candidates are not automatically valid majorities.

## 63. Two Sum II — Input Array Is Sorted — LeetCode #167 | Two pointers | O(n), O(1)

Returns 1-based indices as required by the problem.

~~~csharp
public int[] TwoSum(int[] numbers, int target)
{
    int left = 0, right = numbers.Length - 1;

    while (left < right)
    {
        long sum = (long)numbers[left] + numbers[right];

        if (sum == target)
            return new int[] { left + 1, right + 1 };

        if (sum < target) left++;
        else right--;
    }

    return Array.Empty<int>();
}
~~~

## 64. 3Sum Closest — LeetCode #16 | Sorting + two pointers | O(n²), O(1) extra

~~~csharp
public int ThreeSumClosest(int[] nums, int target)
{
    Array.Sort(nums);
    long best = (long)nums[0] + nums[1] + nums[2];

    for (int i = 0; i < nums.Length - 2; i++)
    {
        int left = i + 1, right = nums.Length - 1;

        while (left < right)
        {
            long sum = (long)nums[i] + nums[left] + nums[right];

            if (Math.Abs(sum - target) < Math.Abs(best - target))
                best = sum;

            if (sum < target) left++;
            else if (sum > target) right--;
            else return target;
        }
    }

    return (int)best;
}
~~~
The problem guarantees at least three values and an answer within the int range.

## 65. 4Sum — LeetCode #18 | Sorting + two pointers | O(n³), O(1) extra excluding output

~~~csharp
public IList<IList<int>> FourSum(int[] nums, int target)
{
    Array.Sort(nums);
    var answer = new List<IList<int>>();
    int n = nums.Length;

    for (int i = 0; i < n - 3; i++)
    {
        if (i > 0 && nums[i] == nums[i - 1]) continue;

        for (int j = i + 1; j < n - 2; j++)
        {
            if (j > i + 1 && nums[j] == nums[j - 1]) continue;

            int left = j + 1, right = n - 1;
            while (left < right)
            {
                long sum = (long)nums[i] + nums[j] + nums[left] + nums[right];

                if (sum < target) left++;
                else if (sum > target) right--;
                else
                {
                    answer.Add(new List<int> { nums[i], nums[j], nums[left], nums[right] });

                    int leftValue = nums[left], rightValue = nums[right];
                    while (left < right && nums[left] == leftValue) left++;
                    while (left < right && nums[right] == rightValue) right--;
                }
            }
        }
    }

    return answer;
}
~~~
Use long for the sum to prevent integer overflow.

## 66. Kth Largest Element in an Array — LeetCode #215 | Quickselect | O(n) average, O(n²) worst case

This version uses three-way partitioning, so duplicate values are handled correctly. It modifies the input array.

~~~csharp
public int FindKthLargest(int[] nums, int k)
{
    if (k < 1 || k > nums.Length)
        throw new ArgumentOutOfRangeException(nameof(k));

    int target = nums.Length - k;
    int left = 0, right = nums.Length - 1;

    while (left <= right)
    {
        int pivot = nums[left + (right - left) / 2];
        int less = left, current = left, greater = right;

        while (current <= greater)
        {
            if (nums[current] < pivot)
            {
                (nums[less], nums[current]) = (nums[current], nums[less]);
                less++;
                current++;
            }
            else if (nums[current] > pivot)
            {
                (nums[current], nums[greater]) = (nums[greater], nums[current]);
                greater--;
            }
            else current++;
        }

        if (target < less) right = less - 1;
        else if (target > greater) left = greater + 1;
        else return nums[target];
    }

    throw new InvalidOperationException("The requested rank was not found.");
}
~~~

## 67. Top K Frequent Elements — LeetCode #347 | Frequency map + sorting | O(n log n), O(n)

~~~csharp
public int[] TopKFrequent(int[] nums, int k)
{
    var frequency = new Dictionary<int, int>();

    foreach (int x in nums)
    {
        if (frequency.ContainsKey(x)) frequency[x]++;
        else frequency[x] = 1;
    }

    var values = new List<int>(frequency.Keys);
    values.Sort((a, b) =>
    {
        int byFrequency = frequency[b].CompareTo(frequency[a]);
        return byFrequency != 0 ? byFrequency : a.CompareTo(b);
    });

    int count = Math.Min(k, values.Count);
    int[] answer = new int[count];

    for (int i = 0; i < count; i++)
        answer[i] = values[i];

    return answer;
}
~~~
The tie-breaker makes the output deterministic; the problem accepts any valid order.

## 68. Subarray Product Less Than K — LeetCode #713 | Sliding window | O(n), O(1)

~~~csharp
public int NumSubarrayProductLessThanK(int[] nums, int k)
{
    if (k <= 1) return 0;

    int left = 0, answer = 0;
    long product = 1;

    for (int right = 0; right < nums.Length; right++)
    {
        product *= nums[right];

        while (product >= k && left <= right)
            product /= nums[left++];

        answer += right - left + 1;
    }

    return answer;
}
~~~
This window relies on strictly positive array elements. It is not valid for arbitrary negative values.

## 69. Max Consecutive Ones III — LeetCode #1004 | Variable sliding window | O(n), O(1)

~~~csharp
public int LongestOnes(int[] nums, int k)
{
    int left = 0, zeroes = 0, best = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        if (nums[right] == 0) zeroes++;

        while (zeroes > k)
        {
            if (nums[left] == 0) zeroes--;
            left++;
        }

        best = Math.Max(best, right - left + 1);
    }

    return best;
}
~~~
Input contains only 0 and 1.

## 70. Subarray Sums Divisible by K — LeetCode #974 | Prefix remainder frequency | O(n), O(k) or O(n)

~~~csharp
public int SubarraysDivByK(int[] nums, int k)
{
    var frequency = new Dictionary<long, int>();
    frequency[0] = 1;

    long prefix = 0;
    int answer = 0;
    long divisor = Math.Abs((long)k);

    foreach (int x in nums)
    {
        prefix += x;
        long remainder = prefix % divisor;
        if (remainder < 0) remainder += divisor;

        if (frequency.TryGetValue(remainder, out int count))
            answer += count;

        if (frequency.ContainsKey(remainder))
            frequency[remainder]++;
        else
            frequency[remainder] = 1;
    }

    return answer;
}
~~~
LeetCode guarantees k is non-zero. Remainders must be normalized because C# can produce negative remainders.

## 71. Continuous Subarray Sum — LeetCode #523 | Prefix remainder + earliest index | O(n), O(n)

~~~csharp
public bool CheckSubarraySum(int[] nums, int k)
{
    var firstIndex = new Dictionary<long, int>();
    firstIndex[0] = -1;

    long prefix = 0;
    long divisor = Math.Abs((long)k);

    for (int i = 0; i < nums.Length; i++)
    {
        prefix += nums[i];

        long key;
        if (k == 0)
            key = prefix;
        else
        {
            key = prefix % divisor;
            if (key < 0) key += divisor;
        }

        if (firstIndex.TryGetValue(key, out int first))
        {
            if (i - first >= 2) return true;
        }
        else
            firstIndex[key] = i;
    }

    return false;
}
~~~
The subarray must contain at least two elements. The k == 0 case checks for a zero-sum subarray.

## 72. Maximum Sum Circular Subarray — LeetCode #918 | Kadane variants | O(n), O(1)

~~~csharp
public int MaxSubarraySumCircular(int[] nums)
{
    int total = 0;
    int maxEnding = nums[0], maxSum = nums[0];
    int minEnding = nums[0], minSum = nums[0];

    total = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        int x = nums[i];
        total += x;

        maxEnding = Math.Max(x, maxEnding + x);
        maxSum = Math.Max(maxSum, maxEnding);

        minEnding = Math.Min(x, minEnding + x);
        minSum = Math.Min(minSum, minEnding);
    }

    // If every value is negative, total - minSum would incorrectly produce zero.
    if (maxSum < 0) return maxSum;

    return Math.Max(maxSum, total - minSum);
}
~~~
Assumes a non-empty array.

## 73. Daily Temperatures — LeetCode #739 | Monotonic decreasing stack | O(n), O(n)

~~~csharp
public int[] DailyTemperatures(int[] temperatures)
{
    int n = temperatures.Length;
    int[] answer = new int[n];
    var stack = new Stack<int>(); // indices

    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 &&
               temperatures[stack.Peek()] < temperatures[i])
        {
            int previous = stack.Pop();
            answer[previous] = i - previous;
        }

        stack.Push(i);
    }

    return answer;
}
~~~
Indices left in the stack have no warmer future day, so their answer remains zero.

## 74. Next Greater Element I — LeetCode #496 | Monotonic stack + hash map | O(n+m), O(n)

~~~csharp
public int[] NextGreaterElement(int[] nums1, int[] nums2)
{
    var nextGreater = new Dictionary<int, int>();
    var stack = new Stack<int>();

    foreach (int x in nums2)
    {
        while (stack.Count > 0 && stack.Peek() < x)
            nextGreater[stack.Pop()] = x;

        stack.Push(x);
    }

    int[] answer = new int[nums1.Length];

    for (int i = 0; i < nums1.Length; i++)
        answer[i] = nextGreater.TryGetValue(nums1[i], out int value) ? value : -1;

    return answer;
}
~~~
The problem guarantees distinct values in nums2.

## 75. Largest Rectangle in Histogram — LeetCode #84 | Monotonic stack | O(n), O(n)

~~~csharp
public int LargestRectangleArea(int[] heights)
{
    var stack = new Stack<int>(); // indices
    int best = 0;

    for (int i = 0; i <= heights.Length; i++)
    {
        int currentHeight = i == heights.Length ? 0 : heights[i];

        while (stack.Count > 0 && heights[stack.Peek()] > currentHeight)
        {
            int height = heights[stack.Pop()];
            int width = stack.Count == 0 ? i : i - stack.Peek() - 1;
            best = Math.Max(best, height * width);
        }

        if (i < heights.Length) stack.Push(i);
    }

    return best;
}
~~~

## 76. Split Array Largest Sum — LeetCode #410 | Binary search on answer | O(n log S), O(1)

~~~csharp
public int SplitArray(int[] nums, int k)
{
    long low = 0, high = 0;

    foreach (int x in nums)
    {
        low = Math.Max(low, x);
        high += x;
    }

    while (low < high)
    {
        long capacity = low + (high - low) / 2;
        int groups = 1;
        long currentSum = 0;

        foreach (int x in nums)
        {
            if (currentSum + x > capacity)
            {
                groups++;
                currentSum = x;
            }
            else
                currentSum += x;
        }

        if (groups <= k) high = capacity;
        else low = capacity + 1;
    }

    return (int)low;
}
~~~
The standard solution assumes non-negative values, as in the problem.

## 77. Find Minimum in Rotated Sorted Array II — LeetCode #154 | Binary search with duplicates | O(log n) average, O(n) worst

~~~csharp
public int FindMin(int[] nums)
{
    int left = 0, right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] > nums[right])
            left = mid + 1;
        else if (nums[mid] < nums[right])
            right = mid;
        else
            right--; // Duplicate values prevent choosing a side safely.
    }

    return nums[left];
}
~~~

## 78. Sort an Array — LeetCode #912 | Merge sort | O(n log n), O(n)

~~~csharp
public int[] SortArray(int[] nums)
{
    if (nums.Length <= 1) return nums;

    int[] temp = new int[nums.Length];
    MergeSort(0, nums.Length - 1);
    return nums;

    void MergeSort(int left, int right)
    {
        if (left >= right) return;

        int mid = left + (right - left) / 2;
        MergeSort(left, mid);
        MergeSort(mid + 1, right);

        int i = left, j = mid + 1, write = left;

        while (i <= mid && j <= right)
        {
            if (nums[i] <= nums[j]) temp[write++] = nums[i++];
            else temp[write++] = nums[j++];
        }

        while (i <= mid) temp[write++] = nums[i++];
        while (j <= right) temp[write++] = nums[j++];

        for (int p = left; p <= right; p++)
            nums[p] = temp[p];
    }
}
~~~

## 79. Range Sum Query — Immutable — LeetCode #303 | Prefix sum | O(n) build, O(1) query

This is a class-based problem. Submit the class rather than a Solution method.

~~~csharp
public class NumArray
{
    private readonly long[] prefix;

    public NumArray(int[] nums)
    {
        prefix = new long[nums.Length + 1];

        for (int i = 0; i < nums.Length; i++)
            prefix[i + 1] = prefix[i] + nums[i];
    }

    public int SumRange(int left, int right)
    {
        return (int)(prefix[right + 1] - prefix[left]);
    }
}
~~~
The problem's constraints keep the requested range sum within int. Prefix storage uses long for safer accumulation.

---

# GFG-Style Additional Questions

GFG driver signatures may vary. Match the method name, parameter type and return type shown by the platform.

## 80. Chocolate Distribution Problem | Sorting + fixed window | O(n log n), O(1) extra

~~~csharp
public int FindMinDiff(int[] arr, int m)
{
    if (m <= 0 || m > arr.Length) return -1;

    Array.Sort(arr);
    int best = int.MaxValue;

    for (int i = 0; i + m - 1 < arr.Length; i++)
    {
        int difference = arr[i + m - 1] - arr[i];
        best = Math.Min(best, difference);
    }

    return best;
}
~~~
Sorts the input array. The window contains the packet counts assigned to m students.

## 81. Allocate Minimum Number of Pages | Binary search on answer | O(n log S), O(1)

~~~csharp
public long FindPages(int[] arr, int n, int m)
{
    if (m <= 0 || m > n) return -1;

    long low = 0, high = 0;
    for (int i = 0; i < n; i++)
    {
        low = Math.Max(low, arr[i]);
        high += arr[i];
    }

    while (low < high)
    {
        long limit = low + (high - low) / 2;
        int students = 1;
        long pages = 0;

        for (int i = 0; i < n; i++)
        {
            if (pages + arr[i] > limit)
            {
                students++;
                pages = arr[i];
            }
            else
                pages += arr[i];
        }

        if (students <= m) high = limit;
        else low = limit + 1;
    }

    return low;
}
~~~
Assumes non-negative page counts and contiguous allocation. Each student receives at least one book when m <= n.

## 82. Maximum Sum Such That No Two Elements Are Adjacent | DP | O(n), O(1)

~~~csharp
public long FindMaxSum(int[] arr, int n)
{
    // This version allows choosing no element, so the answer is never negative.
    long twoBack = 0, oneBack = 0;

    for (int i = 0; i < n; i++)
    {
        long take = twoBack + arr[i];
        long skip = oneBack;
        long current = Math.Max(take, skip);

        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
~~~
If your platform requires selecting at least one element, the all-negative case needs a different initialization.

## 83. Minimum Platforms | Sorting + two pointers | O(n log n), O(1) extra

~~~csharp
public int FindPlatform(int[] arrival, int[] departure, int n)
{
    if (n == 0) return 0;

    Array.Sort(arrival);
    Array.Sort(departure);

    int i = 1, j = 0;
    int platforms = 1, best = 1;

    while (i < n && j < n)
    {
        // A train arriving at the exact departure time needs another platform.
        if (arrival[i] <= departure[j])
        {
            platforms++;
            best = Math.Max(best, platforms);
            i++;
        }
        else
        {
            platforms--;
            j++;
        }
    }

    return best;
}
~~~
This follows the common GFG convention that an arrival at the same time as a departure requires a separate platform. It sorts both input arrays.

---

## New-pattern revision checklist

- Hash set: start a sequence only when its predecessor is absent.
- Boyer–Moore II: find at most two candidates, then verify them.
- Two pointers: sorted input is the key precondition for Two Sum II / 3Sum / 4Sum.
- Quickselect: partition around a pivot; three-way partition handles duplicates.
- Positive sliding window: product/sum windows depend on non-negative or positive input constraints.
- Prefix remainder: normalize negative remainders in C#.
- Monotonic stack: store indices when the answer depends on distance or width.
- Binary search on answer: define a monotonic feasibility check before coding.
- Merge sort: use a temporary array and merge two sorted halves.
- DP on arrays: clearly define what the previous one or two states represent.

## Recommended order for these additions

1. 61–63: hashing, voting and two pointers.
2. 64–69: sum patterns, selection and sliding windows.
3. 70–74: prefix remainder and monotonic stack.
4. 75–79: histogram, binary search, sorting and prefix-query class.
5. 80–83: GFG placement patterns.

Do not treat all 23 as equally urgent for a short assessment. Complete the original P0 list first, then prioritize 61, 62, 63, 68, 69, 73, 74, 76, 80 and 81.


## 84. Merge Two Sorted Arrays Without Extra Space — GFG | Gap method | O((n+m) log(n+m)), O(1)

The first array has n elements and the second has m elements. After merging, both arrays together must contain all values in sorted order. This version uses the Shell-sort gap technique and does not allocate another array.

~~~csharp
public void Merge(long[] a, long[] b, int n, int m)
{
    int total = n + m;

    for (int gap = NextGap(total); gap > 0; gap = NextGap(gap))
    {
        int i = 0, j = gap;

        while (j < total)
        {
            long leftValue = i < n ? a[i] : b[i - n];
            long rightValue = j < n ? a[j] : b[j - n];

            if (leftValue > rightValue)
            {
                if (i < n && j < n)
                    (a[i], a[j]) = (a[j], a[i]);
                else if (i < n)
                    (a[i], b[j - n]) = (b[j - n], a[i]);
                else
                    (b[i - n], b[j - n]) = (b[j - n], b[i - n]);
            }

            i++;
            j++;
        }
    }
}

private int NextGap(int gap)
{
    if (gap <= 1) return 0;
    return (gap / 2) + (gap % 2);
}
~~~
The arrays are modified in place. If the platform supplies a different parameter order or element type, adapt the signature.

## 85. Subarray with 0 Sum — GFG | Prefix sum + hash set | O(n), O(n)

~~~csharp
public bool SubArrayExists(int[] arr)
{
    var seenPrefixSums = new HashSet<long>();
    seenPrefixSums.Add(0);

    long prefix = 0;

    foreach (int x in arr)
    {
        prefix += x;

        // A repeated prefix sum means the elements between the two
        // occurrences have a sum of zero.
        if (!seenPrefixSums.Add(prefix))
            return true;
    }

    return false;
}
~~~
Using long for the prefix sum reduces overflow risk. Adapt bool to the integer return convention if the GFG driver expects 1 or 0.
