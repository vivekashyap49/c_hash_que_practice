# 15 — P1 Strong-Coverage Array DSA Solutions (C#)

Paste each method into the LeetCode Solution class. Jagged matrices use int[][].

~~~csharp
using System;
using System.Collections.Generic;
~~~

## 26. Running Sum of 1D Array — #1480 | O(n), O(1) extra

~~~csharp
public int[] RunningSum(int[] nums)
{
    for (int i = 1; i < nums.Length; i++)
        nums[i] += nums[i - 1];
    return nums;
}
~~~

## 27. Concatenation of Array — #1929 | O(n), O(n) output

~~~csharp
public int[] GetConcatenation(int[] nums)
{
    int n = nums.Length;
    int[] answer = new int[2 * n];
    for (int i = 0; i < n; i++)
    {
        answer[i] = nums[i];
        answer[i + n] = nums[i];
    }
    return answer;
}
~~~

## 28. Maximum Consecutive Ones — #485 | O(n), O(1)

~~~csharp
public int FindMaxConsecutiveOnes(int[] nums)
{
    int current = 0, best = 0;
    foreach (int x in nums)
    {
        if (x == 1) current++;
        else current = 0;
        best = Math.Max(best, current);
    }
    return best;
}
~~~

## 29. Single Number — #136 | XOR | O(n), O(1)

~~~csharp
public int SingleNumber(int[] nums)
{
    int answer = 0;
    foreach (int x in nums) answer ^= x;
    return answer;
}
~~~
Assumes exactly one value appears once and every other value appears twice.

## 30. Missing Number — #268 | XOR | O(n), O(1)

~~~csharp
public int MissingNumber(int[] nums)
{
    int answer = nums.Length;
    for (int i = 0; i < nums.Length; i++)
        answer ^= i ^ nums[i];
    return answer;
}
~~~

## 31. Find All Numbers Disappeared in an Array — #448 | Index marking | O(n), O(1) extra

~~~csharp
public IList<int> FindDisappearedNumbers(int[] nums)
{
    for (int i = 0; i < nums.Length; i++)
    {
        int index = Math.Abs(nums[i]) - 1;
        if (nums[index] > 0) nums[index] = -nums[index];
    }

    var answer = new List<int>();
    for (int i = 0; i < nums.Length; i++)
        if (nums[i] > 0) answer.Add(i + 1);

    return answer;
}
~~~
This in-place approach modifies input. Values must be in the range 1..n.

## 32. Find All Duplicates in an Array — #442 | Index marking | O(n), O(1) extra

~~~csharp
public IList<int> FindDuplicates(int[] nums)
{
    var answer = new List<int>();
    for (int i = 0; i < nums.Length; i++)
    {
        int index = Math.Abs(nums[i]) - 1;
        if (nums[index] < 0) answer.Add(index + 1);
        else nums[index] = -nums[index];
    }
    return answer;
}
~~~
Assumes each value occurs once or twice and lies in 1..n. It mutates input.

## 33. Sort Colors — #75 | Dutch National Flag | O(n), O(1)

~~~csharp
public void SortColors(int[] nums)
{
    int low = 0, mid = 0, high = nums.Length - 1;
    while (mid <= high)
    {
        if (nums[mid] == 0)
        {
            (nums[low], nums[mid]) = (nums[mid], nums[low]);
            low++;
            mid++;
        }
        else if (nums[mid] == 1) mid++;
        else
        {
            (nums[mid], nums[high]) = (nums[high], nums[mid]);
            high--;
        }
    }
}
~~~

## 34. Best Time to Buy and Sell Stock II — #122 | Greedy | O(n), O(1)

~~~csharp
public int MaxProfit(int[] prices)
{
    int profit = 0;
    for (int i = 1; i < prices.Length; i++)
        if (prices[i] > prices[i - 1])
            profit += prices[i] - prices[i - 1];
    return profit;
}
~~~

## 35. Gas Station — #134 | Greedy | O(n), O(1)

~~~csharp
public int CanCompleteCircuit(int[] gas, int[] cost)
{
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.Length; i++)
    {
        int gain = gas[i] - cost[i];
        total += gain;
        tank += gain;
        if (tank < 0)
        {
            start = i + 1;
            tank = 0;
        }
    }
    return total >= 0 ? start : -1;
}
~~~

## 36. Next Permutation — #31 | Pivot + successor + reverse | O(n), O(1)

~~~csharp
public void NextPermutation(int[] nums)
{
    int i = nums.Length - 2;
    while (i >= 0 && nums[i] >= nums[i + 1]) i--;

    if (i >= 0)
    {
        int j = nums.Length - 1;
        while (nums[j] <= nums[i]) j--;
        (nums[i], nums[j]) = (nums[j], nums[i]);
    }

    int left = i + 1, right = nums.Length - 1;
    while (left < right)
    {
        (nums[left], nums[right]) = (nums[right], nums[left]);
        left++;
        right--;
    }
}
~~~

## 37. First Missing Positive — #41 | Cyclic placement | O(n), O(1)

~~~csharp
public int FirstMissingPositive(int[] nums)
{
    int n = nums.Length;
    for (int i = 0; i < n; i++)
    {
        while (nums[i] >= 1 && nums[i] <= n &&
               nums[nums[i] - 1] != nums[i])
        {
            int correct = nums[i] - 1;
            (nums[i], nums[correct]) = (nums[correct], nums[i]);
        }
    }

    for (int i = 0; i < n; i++)
        if (nums[i] != i + 1) return i + 1;

    return n + 1;
}
~~~

## 38. Find the Duplicate Number — #287 | Floyd cycle detection | O(n), O(1)

~~~csharp
public int FindDuplicate(int[] nums)
{
    int slow = nums[0], fast = nums[0];

    do
    {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);

    slow = nums[0];
    while (slow != fast)
    {
        slow = nums[slow];
        fast = nums[fast];
    }
    return slow;
}
~~~
Uses the problem constraints: n+1 values in 1..n and one duplicated value.

## 39. Merge Intervals — #56 | Sort + sweep | O(n log n), O(n) output

~~~csharp
public int[][] Merge(int[][] intervals)
{
    if (intervals.Length == 0) return Array.Empty<int[]>();
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

    var result = new List<int[]>();
    int start = intervals[0][0], end = intervals[0][1];

    for (int i = 1; i < intervals.Length; i++)
    {
        if (intervals[i][0] <= end)
            end = Math.Max(end, intervals[i][1]);
        else
        {
            result.Add(new int[] { start, end });
            start = intervals[i][0];
            end = intervals[i][1];
        }
    }
    result.Add(new int[] { start, end });
    return result.ToArray();
}
~~~

## 40. Insert Interval — #57 | Interval sweep | O(n), O(n) output

~~~csharp
public int[][] Insert(int[][] intervals, int[] newInterval)
{
    var result = new List<int[]>();
    int i = 0;

    while (i < intervals.Length && intervals[i][1] < newInterval[0])
        result.Add(intervals[i++]);

    int start = newInterval[0], end = newInterval[1];
    while (i < intervals.Length && intervals[i][0] <= end)
    {
        start = Math.Min(start, intervals[i][0]);
        end = Math.Max(end, intervals[i][1]);
        i++;
    }
    result.Add(new int[] { start, end });

    while (i < intervals.Length) result.Add(intervals[i++]);
    return result.ToArray();
}
~~~
Input intervals are assumed sorted and non-overlapping.

## 41. Increasing Triplet Subsequence — #334 | Greedy | O(n), O(1)

~~~csharp
public bool IncreasingTriplet(int[] nums)
{
    int first = int.MaxValue, second = int.MaxValue;
    foreach (int x in nums)
    {
        if (x <= first) first = x;
        else if (x <= second) second = x;
        else return true;
    }
    return false;
}
~~~

## 42. Maximum Product Subarray — #152 | Track max and min | O(n), O(1)

~~~csharp
public int MaxProduct(int[] nums)
{
    int maxEnding = nums[0], minEnding = nums[0], answer = nums[0];
    for (int i = 1; i < nums.Length; i++)
    {
        int x = nums[i];
        if (x < 0) (maxEnding, minEnding) = (minEnding, maxEnding);

        maxEnding = Math.Max(x, maxEnding * x);
        minEnding = Math.Min(x, minEnding * x);
        answer = Math.Max(answer, maxEnding);
    }
    return answer;
}
~~~

## 43. Contiguous Array — #525 | Prefix balance + hash map | O(n), O(n)

~~~csharp
public int FindMaxLength(int[] nums)
{
    var firstIndex = new Dictionary<int, int>();
    firstIndex[0] = -1;
    int balance = 0, best = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        balance += nums[i] == 1 ? 1 : -1;
        if (firstIndex.TryGetValue(balance, out int first))
            best = Math.Max(best, i - first);
        else
            firstIndex[balance] = i;
    }
    return best;
}
~~~
Input contains only 0 and 1.

## 44. Maximum Average Subarray I — #643 | Fixed window | O(n), O(1)

~~~csharp
public double FindMaxAverage(int[] nums, int k)
{
    long sum = 0;
    for (int i = 0; i < k; i++) sum += nums[i];

    long best = sum;
    for (int i = k; i < nums.Length; i++)
    {
        sum += nums[i] - nums[i - k];
        best = Math.Max(best, sum);
    }
    return (double)best / k;
}
~~~

## 45. Search a 2D Matrix — #74 | Flattened binary search | O(log(mn)), O(1)

~~~csharp
public bool SearchMatrix(int[][] matrix, int target)
{
    int rows = matrix.Length, cols = matrix[0].Length;
    int left = 0, right = rows * cols - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;
        int value = matrix[mid / cols][mid % cols];

        if (value == target) return true;
        if (value < target) left = mid + 1;
        else right = mid - 1;
    }
    return false;
}
~~~
Assumes rows are sorted and each row's first value is greater than the previous row's last value.

## 46. Search a 2D Matrix II — #240 | Staircase search | O(m+n), O(1)

~~~csharp
public bool SearchMatrix(int[][] matrix, int target)
{
    int rows = matrix.Length, cols = matrix[0].Length;
    int r = 0, c = cols - 1;

    while (r < rows && c >= 0)
    {
        if (matrix[r][c] == target) return true;
        if (matrix[r][c] > target) c--;
        else r++;
    }
    return false;
}
~~~
Assumes each row and each column is sorted ascending.

## 47. Find Peak Element — #162 | Binary search | O(log n), O(1)

~~~csharp
public int FindPeakElement(int[] nums)
{
    int left = 0, right = nums.Length - 1;
    while (left < right)
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[mid + 1]) right = mid;
        else left = mid + 1;
    }
    return left;
}
~~~

## 48. Koko Eating Bananas — #875 | Binary search on answer | O(n log M), O(1)

~~~csharp
public int MinEatingSpeed(int[] piles, int h)
{
    int left = 1, right = 0;
    foreach (int pile in piles) right = Math.Max(right, pile);

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        long hours = 0;
        foreach (int pile in piles)
            hours += (pile + (long)mid - 1) / mid;

        if (hours <= h) right = mid;
        else left = mid + 1;
    }
    return left;
}
~~~

## 49. Capacity To Ship Packages Within D Days — #1011 | Binary search on answer | O(n log S), O(1)

~~~csharp
public int ShipWithinDays(int[] weights, int days)
{
    int left = 0, right = 0;
    foreach (int w in weights)
    {
        left = Math.Max(left, w);
        right += w;
    }

    while (left < right)
    {
        int capacity = left + (right - left) / 2;
        int usedDays = 1, load = 0;

        foreach (int w in weights)
        {
            if (load + w > capacity)
            {
                usedDays++;
                load = 0;
            }
            load += w;
        }

        if (usedDays <= days) right = capacity;
        else left = capacity + 1;
    }
    return left;
}
~~~

## 50. Jump Game II — #45 | Greedy range expansion | O(n), O(1)

~~~csharp
public int Jump(int[] nums)
{
    if (nums.Length <= 1) return 0;

    int jumps = 0, currentEnd = 0, farthest = 0;
    for (int i = 0; i < nums.Length - 1; i++)
    {
        farthest = Math.Max(farthest, i + nums[i]);

        if (i == currentEnd)
        {
            if (farthest == currentEnd) return -1;
            jumps++;
            currentEnd = farthest;
            if (currentEnd >= nums.Length - 1) break;
        }
    }
    return jumps;
}
~~~
LeetCode guarantees the last index is reachable; -1 is a defensive extension.

## P1 revision checklist

- Cyclic placement and index marking rely on strict value-range constraints.
- Sliding window requires the right input properties; do not apply it blindly to negative values.
- Distinguish a matrix flattened into one sorted sequence (#74) from a matrix with independently sorted rows and columns (#240).
- For intervals, sort first unless the problem guarantees sorted input.
