# 15 — P0 Solutions: Questions 1–10

These are the first ten problems to master. Each solution uses a common LeetCode C# signature. Add `using System;`, `using System.Collections.Generic;` and any additional namespace shown where needed.

## 1. Two Sum II — #167
**Pattern:** opposite-direction pointers on a sorted array.

Time O(n), extra space O(1). LeetCode asks for 1-based indices.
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

## 2. Valid Palindrome — #125
**Pattern:** compare from both ends, skipping non-alphanumeric characters.

Time O(n), extra space O(1).
~~~csharp
public bool IsPalindrome(string s)
{
    int left = 0, right = s.Length - 1;

    while (left < right)
    {
        while (left < right && !char.IsLetterOrDigit(s[left]))
            left++;
        while (left < right && !char.IsLetterOrDigit(s[right]))
            right--;

        if (char.ToLowerInvariant(s[left]) !=
            char.ToLowerInvariant(s[right]))
            return false;

        left++;
        right--;
    }
    return true;
}
~~~

## 3. Move Zeroes — #283
**Pattern:** read/write pointers. Preserve non-zero order.

Time O(n), extra space O(1).
~~~csharp
public void MoveZeroes(int[] nums)
{
    int write = 0;

    for (int read = 0; read < nums.Length; read++)
    {
        if (nums[read] != 0)
        {
            (nums[write], nums[read]) = (nums[read], nums[write]);
            write++;
        }
    }
}
~~~

## 4. Remove Duplicates from Sorted Array — #26
**Pattern:** read pointer scans; write pointer marks the next unique position.

Time O(n), extra space O(1).
~~~csharp
public int RemoveDuplicates(int[] nums)
{
    if (nums.Length == 0) return 0;

    int write = 1;
    for (int read = 1; read < nums.Length; read++)
    {
        if (nums[read] != nums[write - 1])
            nums[write++] = nums[read];
    }
    return write;
}
~~~

## 5. Container With Most Water — #11
**Pattern:** opposite pointers. Move the shorter side because the shorter height limits the current area.

Time O(n), extra space O(1).
~~~csharp
public int MaxArea(int[] height)
{
    int left = 0, right = height.Length - 1;
    long best = 0;

    while (left < right)
    {
        long width = right - left;
        long area = width * Math.Min(height[left], height[right]);
        best = Math.Max(best, area);

        if (height[left] < height[right]) left++;
        else right--;
    }
    return (int)best;
}
~~~

## 6. 3Sum — #15
**Pattern:** sort, fix one value, then use two pointers.

Time O(n²), excluding sorting/output.
~~~csharp
public IList<IList<int>> ThreeSum(int[] nums)
{
    Array.Sort(nums);
    var result = new List<IList<int>>();

    for (int i = 0; i < nums.Length - 2; i++)
    {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        if (nums[i] > 0) break;

        int left = i + 1, right = nums.Length - 1;

        while (left < right)
        {
            long sum = (long)nums[i] + nums[left] + nums[right];

            if (sum < 0) left++;
            else if (sum > 0) right--;
            else
            {
                result.Add(new List<int> { nums[i], nums[left], nums[right] });
                left++;
                right--;

                while (left < right && nums[left] == nums[left - 1]) left++;
                while (left < right && nums[right] == nums[right + 1]) right--;
            }
        }
    }
    return result;
}
~~~

## 7. Merge Sorted Array — #88
**Pattern:** fill from the end so existing values are not overwritten.

Time O(m+n), extra space O(1).
~~~csharp
public void Merge(int[] nums1, int m, int[] nums2, int n)
{
    int i = m - 1, j = n - 1, write = m + n - 1;

    while (j >= 0)
    {
        if (i >= 0 && nums1[i] > nums2[j])
            nums1[write--] = nums1[i--];
        else
            nums1[write--] = nums2[j--];
    }
}
~~~

## 8. Maximum Average Subarray I — #643
**Pattern:** fixed window of size K.

Time O(n), extra space O(1).
~~~csharp
public double FindMaxAverage(int[] nums, int k)
{
    long sum = 0;
    for (int i = 0; i < k; i++)
        sum += nums[i];

    long best = sum;

    for (int right = k; right < nums.Length; right++)
    {
        sum += nums[right] - nums[right - k];
        best = Math.Max(best, sum);
    }

    return (double)best / k;
}
~~~

## 9. Minimum Size Subarray Sum — #209
**Pattern:** variable window. The problem guarantees positive numbers.

Time O(n), extra space O(1).
~~~csharp
public int MinSubArrayLen(int target, int[] nums)
{
    int left = 0, best = nums.Length + 1;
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

## 10. Longest Substring Without Repeating Characters — #3
**Pattern:** variable window + last-seen index map.

Time O(n) expected, extra space O(min(n, alphabet size)).
~~~csharp
public int LengthOfLongestSubstring(string s)
{
    var lastSeen = new Dictionary<char, int>();
    int left = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];

        if (lastSeen.TryGetValue(c, out int previous) &&
            previous >= left)
            left = previous + 1;

        lastSeen[c] = right;
        best = Math.Max(best, right - left + 1);
    }

    return best;
}
~~~

## What to remember from P0
- Sorted pair sum -> opposite pointers.
- In-place filtering -> read/write pointers.
- Exactly K consecutive -> fixed window.
- Longest valid substring -> variable window.
- Positive values make sum-window shrinking predictable.
