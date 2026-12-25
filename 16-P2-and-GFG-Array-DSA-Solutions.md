# 16 — P2 Advanced Array DSA Solutions + GFG Extras (C#)

These are stretch problems. Understand the invariant and test boundary cases carefully.

~~~csharp
using System;
using System.Collections.Generic;
using System.Text;
~~~

## 51. Sliding Window Maximum — LeetCode #239 | Monotonic deque | O(n), O(k)

~~~csharp
public int[] MaxSlidingWindow(int[] nums, int k)
{
    if (nums.Length == 0 || k <= 0 || k > nums.Length)
        return Array.Empty<int>();

    var deque = new LinkedList<int>(); // indices
    int[] answer = new int[nums.Length - k + 1];

    for (int i = 0; i < nums.Length; i++)
    {
        while (deque.Count > 0 && deque.First.Value <= i - k)
            deque.RemoveFirst();

        while (deque.Count > 0 && nums[deque.Last.Value] <= nums[i])
            deque.RemoveLast();

        deque.AddLast(i);
        if (i >= k - 1)
            answer[i - k + 1] = nums[deque.First.Value];
    }
    return answer;
}
~~~

## 52. Median of Two Sorted Arrays — LeetCode #4 | Binary partition | O(log(min(m,n))), O(1)

~~~csharp
public double FindMedianSortedArrays(int[] nums1, int[] nums2)
{
    if (nums1.Length > nums2.Length)
        return FindMedianSortedArrays(nums2, nums1);

    int m = nums1.Length, n = nums2.Length;
    int low = 0, high = m;

    while (low <= high)
    {
        int cut1 = low + (high - low) / 2;
        int cut2 = (m + n + 1) / 2 - cut1;

        int left1 = cut1 == 0 ? int.MinValue : nums1[cut1 - 1];
        int right1 = cut1 == m ? int.MaxValue : nums1[cut1];
        int left2 = cut2 == 0 ? int.MinValue : nums2[cut2 - 1];
        int right2 = cut2 == n ? int.MaxValue : nums2[cut2];

        if (left1 <= right2 && left2 <= right1)
        {
            int leftMax = Math.Max(left1, left2);
            if ((m + n) % 2 == 1) return leftMax;

            int rightMin = Math.Min(right1, right2);
            return ((long)leftMax + rightMin) / 2.0;
        }

        if (left1 > right2) high = cut1 - 1;
        else low = cut1 + 1;
    }

    throw new ArgumentException("Inputs must be sorted.");
}
~~~
At least one input must be non-empty.

## 53. Game of Life — LeetCode #289 | In-place state encoding | O(mn), O(1)

~~~csharp
public void GameOfLife(int[][] board)
{
    int m = board.Length, n = board[0].Length;
    int[] dr = { -1, -1, -1, 0, 0, 1, 1, 1 };
    int[] dc = { -1, 0, 1, -1, 1, -1, 0, 1 };

    for (int r = 0; r < m; r++)
    {
        for (int c = 0; c < n; c++)
        {
            int live = 0;
            for (int d = 0; d < 8; d++)
            {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n &&
                    (board[nr][nc] == 1 || board[nr][nc] == 3))
                    live++;
            }

            if (board[r][c] == 1 && (live < 2 || live > 3))
                board[r][c] = 3; // live -> dead
            else if (board[r][c] == 0 && live == 3)
                board[r][c] = 2; // dead -> live
        }
    }

    for (int r = 0; r < m; r++)
        for (int c = 0; c < n; c++)
            board[r][c] %= 2;
}
~~~

## 54. Diagonal Traverse — LeetCode #498 | Matrix traversal | O(mn), O(mn) output

~~~csharp
public int[] FindDiagonalOrder(int[][] mat)
{
    int m = mat.Length, n = mat[0].Length;
    int[] answer = new int[m * n];
    int index = 0;

    for (int d = 0; d < m + n - 1; d++)
    {
        if (d % 2 == 0)
        {
            int r = Math.Min(d, m - 1);
            int c = d - r;
            while (r >= 0 && c < n)
            {
                answer[index++] = mat[r][c];
                r--;
                c++;
            }
        }
        else
        {
            int c = Math.Min(d, n - 1);
            int r = d - c;
            while (c >= 0 && r < m)
            {
                answer[index++] = mat[r][c];
                r++;
                c--;
            }
        }
    }
    return answer;
}
~~~

## 55. Sum of Subarray Minimums — LeetCode #907 | Monotonic stack | O(n), O(n)

~~~csharp
public int SumSubarrayMins(int[] arr)
{
    const long MOD = 1_000_000_007;
    int n = arr.Length;
    int[] left = new int[n], right = new int[n];
    var stack = new Stack<int>();

    // Previous strictly smaller element.
    for (int i = 0; i < n; i++)
    {
        while (stack.Count > 0 && arr[stack.Peek()] >= arr[i])
            stack.Pop();
        left[i] = stack.Count == 0 ? i + 1 : i - stack.Peek();
        stack.Push(i);
    }

    stack.Clear();

    // Next smaller-or-equal element handles duplicate minima without double counting.
    for (int i = n - 1; i >= 0; i--)
    {
        while (stack.Count > 0 && arr[stack.Peek()] > arr[i])
            stack.Pop();
        right[i] = stack.Count == 0 ? n - i : stack.Peek() - i;
        stack.Push(i);
    }

    long answer = 0;
    for (int i = 0; i < n; i++)
        answer = (answer + (long)arr[i] * left[i] * right[i]) % MOD;

    return (int)answer;
}
~~~

## 56. Reverse Pairs — LeetCode #493 | Merge sort counting | O(n log n), O(n)

~~~csharp
public int ReversePairs(int[] nums)
{
    int[] temp = new int[nums.Length];
    return SortCount(0, nums.Length - 1);

    int SortCount(int left, int right)
    {
        if (left >= right) return 0;

        int mid = left + (right - left) / 2;
        int count = SortCount(left, mid) + SortCount(mid + 1, right);

        int j = mid + 1;
        for (int i = left; i <= mid; i++)
        {
            while (j <= right && (long)nums[i] > 2L * nums[j]) j++;
            count += j - (mid + 1);
        }

        int p = left, q = mid + 1, write = left;
        while (p <= mid && q <= right)
            temp[write++] = nums[p] <= nums[q] ? nums[p++] : nums[q++];

        while (p <= mid) temp[write++] = nums[p++];
        while (q <= right) temp[write++] = nums[q++];

        for (int i = left; i <= right; i++) nums[i] = temp[i];
        return count;
    }
}
~~~
Sorts the input array as a side effect. Long is essential in the comparison.

## 57. Count of Smaller Numbers After Self — LeetCode #315 | Merge sort | O(n log n), O(n)

~~~csharp
public IList<int> CountSmaller(int[] nums)
{
    int n = nums.Length;
    int[] indexes = new int[n], temp = new int[n], counts = new int[n];
    for (int i = 0; i < n; i++) indexes[i] = i;

    Sort(0, n);
    var answer = new List<int>(n);
    for (int i = 0; i < n; i++) answer.Add(counts[i]);
    return answer;

    void Sort(int left, int right)
    {
        if (right - left <= 1) return;
        int mid = left + (right - left) / 2;
        Sort(left, mid);
        Sort(mid, right);

        int i = left, j = mid, write = left;
        while (i < mid && j < right)
        {
            if (nums[indexes[i]] <= nums[indexes[j]])
            {
                counts[indexes[i]] += j - mid;
                temp[write++] = indexes[i++];
            }
            else
                temp[write++] = indexes[j++];
        }

        while (i < mid)
        {
            counts[indexes[i]] += j - mid;
            temp[write++] = indexes[i++];
        }
        while (j < right) temp[write++] = indexes[j++];

        for (int p = left; p < right; p++) indexes[p] = temp[p];
    }
}
~~~

## 58. Largest Number — LeetCode #179 | Custom sort | O(n log n), O(n)

~~~csharp
public string LargestNumber(int[] nums)
{
    string[] values = new string[nums.Length];
    for (int i = 0; i < nums.Length; i++)
        values[i] = nums[i].ToString();

    Array.Sort(values, (a, b) =>
        string.Compare(b + a, a + b, StringComparison.Ordinal));

    if (values.Length == 0 || values[0] == "0") return "0";

    var result = new StringBuilder();
    foreach (string value in values) result.Append(value);
    return result.ToString();
}
~~~

## 59. Candy — LeetCode #135 | Greedy two passes | O(n), O(n)

~~~csharp
public int Candy(int[] ratings)
{
    int n = ratings.Length;
    int[] candies = new int[n];
    for (int i = 0; i < n; i++) candies[i] = 1;

    for (int i = 1; i < n; i++)
        if (ratings[i] > ratings[i - 1])
            candies[i] = candies[i - 1] + 1;

    for (int i = n - 2; i >= 0; i--)
        if (ratings[i] > ratings[i + 1])
            candies[i] = Math.Max(candies[i], candies[i + 1] + 1);

    int total = 0;
    foreach (int count in candies) total += count;
    return total;
}
~~~

## 60. Third Maximum Number — LeetCode #414 | Distinct tracking | O(n), O(1)

~~~csharp
public int ThirdMax(int[] nums)
{
    long first = long.MinValue, second = long.MinValue, third = long.MinValue;

    foreach (int x in nums)
    {
        if (x == first || x == second || x == third) continue;

        if (x > first)
        {
            third = second;
            second = first;
            first = x;
        }
        else if (x > second)
        {
            third = second;
            second = x;
        }
        else if (x > third)
            third = x;
    }

    return third == long.MinValue ? (int)first : (int)third;
}
~~~

---

# GFG-Style Extra Array Problems

GFG signatures can differ by language version; adapt the method signature to the platform's supplied driver.

## G1. Leaders in an Array | O(n), O(n) output

A leader is an element greater than or equal to every element to its right.

~~~csharp
public List<int> Leaders(int[] arr, int n)
{
    var leaders = new List<int>();
    int maxRight = int.MinValue;

    for (int i = n - 1; i >= 0; i--)
    {
        if (arr[i] >= maxRight)
        {
            leaders.Add(arr[i]);
            maxRight = arr[i];
        }
    }
    leaders.Reverse();
    return leaders;
}
~~~

## G2. Longest Subarray with Sum K (negative values allowed) | O(n), O(n)

~~~csharp
public int LongestSubarrayWithSumK(int[] arr, long k)
{
    var firstIndex = new Dictionary<long, int>();
    firstIndex[0] = -1;
    long prefix = 0;
    int best = 0;

    for (int i = 0; i < arr.Length; i++)
    {
        prefix += arr[i];
        if (firstIndex.TryGetValue(prefix - k, out int start))
            best = Math.Max(best, i - start);
        if (!firstIndex.ContainsKey(prefix))
            firstIndex[prefix] = i;
    }
    return best;
}
~~~
Handles negative values. A simple shrinking sliding window does not.

## G3. Count Inversions | Merge sort | O(n log n), O(n)

~~~csharp
public long InversionCount(long[] arr, int n)
{
    long[] temp = new long[n];
    return SortCount(0, n - 1);

    long SortCount(int left, int right)
    {
        if (left >= right) return 0;

        int mid = left + (right - left) / 2;
        long count = SortCount(left, mid) + SortCount(mid + 1, right);

        int i = left, j = mid + 1, write = left;
        while (i <= mid && j <= right)
        {
            if (arr[i] <= arr[j])
                temp[write++] = arr[i++];
            else
            {
                temp[write++] = arr[j++];
                count += mid - i + 1;
            }
        }

        while (i <= mid) temp[write++] = arr[i++];
        while (j <= right) temp[write++] = arr[j++];

        for (int p = left; p <= right; p++) arr[p] = temp[p];
        return count;
    }
}
~~~
Sorts the input array.

## G4. Equilibrium Point | O(n), O(1)

Returns a 1-based position, or -1 if none exists. Adapt the return type if the GFG driver expects a different signature.

~~~csharp
public int EquilibriumPoint(long[] arr, int n)
{
    long total = 0;
    for (int i = 0; i < n; i++) total += arr[i];

    long left = 0;
    for (int i = 0; i < n; i++)
    {
        total -= arr[i];
        if (left == total) return i + 1;
        left += arr[i];
    }
    return -1;
}
~~~

## G5. Union of Two Sorted Arrays | O(n+m), O(n+m) output

Returns unique values in sorted order.

~~~csharp
public List<int> FindUnion(int[] a, int[] b)
{
    var result = new List<int>();
    int i = 0, j = 0;

    while (i < a.Length || j < b.Length)
    {
        int value;
        if (j >= b.Length || (i < a.Length && a[i] < b[j]))
            value = a[i++];
        else if (i >= a.Length || b[j] < a[i])
            value = b[j++];
        else
        {
            value = a[i];
            i++;
            j++;
        }

        if (result.Count == 0 || result[result.Count - 1] != value)
            result.Add(value);
    }
    return result;
}
~~~

## G6. Count Subarrays with Given XOR K | O(n), O(n)

~~~csharp
public long CountSubarraysWithXorK(int[] arr, int k)
{
    var frequency = new Dictionary<int, long>();
    frequency[0] = 1;
    int prefixXor = 0;
    long answer = 0;

    foreach (int x in arr)
    {
        prefixXor ^= x;
        if (frequency.TryGetValue(prefixXor ^ k, out long count))
            answer += count;

        if (frequency.ContainsKey(prefixXor))
            frequency[prefixXor]++;
        else
            frequency[prefixXor] = 1;
    }
    return answer;
}
~~~

## G7. Maximum Product Subarray

Use the LeetCode #152 solution in section 42 of the P1 solutions. It tracks both the maximum and minimum product ending at each index because a negative value can turn the minimum into the maximum.

## GFG extra revision checklist

- Leaders: scan from right and maintain the maximum seen.
- Longest subarray sum K with negatives: earliest prefix-sum index.
- Inversions: merge-sort counting; add remaining left-half count when a right value is smaller.
- Equilibrium: total sum minus left prefix and current element.
- Union: two pointers and skip duplicates.
- XOR subarrays: prefix XOR frequency map.
