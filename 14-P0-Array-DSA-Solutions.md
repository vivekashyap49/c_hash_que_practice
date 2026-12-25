# 14 — P0 Must-Do Array DSA Solutions (C#)

LeetCode-style method implementations. Paste each method into the platform's Solution class; do not add Main unless the platform asks for it.

~~~csharp
using System;
using System.Collections.Generic;
~~~

## 1. Two Sum — #1 | Hash map | O(n) time, O(n) space

~~~csharp
public int[] TwoSum(int[] nums, int target)
{
    var seen = new Dictionary<int, int>();
    for (int i = 0; i < nums.Length; i++)
    {
        int need = target - nums[i];
        if (seen.TryGetValue(need, out int j)) return new int[] { j, i };
        seen[nums[i]] = i;
    }
    return Array.Empty<int>();
}
~~~

## 2. Best Time to Buy and Sell Stock — #121 | Greedy | O(n), O(1)

~~~csharp
public int MaxProfit(int[] prices)
{
    int minPrice = int.MaxValue, best = 0;
    foreach (int price in prices)
    {
        minPrice = Math.Min(minPrice, price);
        best = Math.Max(best, price - minPrice);
    }
    return best;
}
~~~

## 3. Maximum Subarray — #53 | Kadane | O(n), O(1)

~~~csharp
public int MaxSubArray(int[] nums)
{
    int current = nums[0], best = nums[0];
    for (int i = 1; i < nums.Length; i++)
    {
        current = Math.Max(nums[i], current + nums[i]);
        best = Math.Max(best, current);
    }
    return best;
}
~~~
Assumes the problem's non-empty-array constraint.

## 4. Contains Duplicate — #217 | Hash set | O(n), O(n)

~~~csharp
public bool ContainsDuplicate(int[] nums)
{
    var seen = new HashSet<int>();
    foreach (int x in nums)
        if (!seen.Add(x)) return true;
    return false;
}
~~~

## 5. Move Zeroes — #283 | Read/write pointers | O(n), O(1)

~~~csharp
public void MoveZeroes(int[] nums)
{
    int write = 0;
    for (int read = 0; read < nums.Length; read++)
        if (nums[read] != 0) nums[write++] = nums[read];

    while (write < nums.Length) nums[write++] = 0;
}
~~~

## 6. Remove Duplicates from Sorted Array — #26 | Two pointers | O(n), O(1)

~~~csharp
public int RemoveDuplicates(int[] nums)
{
    if (nums.Length == 0) return 0;
    int write = 1;
    for (int read = 1; read < nums.Length; read++)
        if (nums[read] != nums[write - 1])
            nums[write++] = nums[read];
    return write;
}
~~~
The first write elements are unique; ignore the remaining tail.

## 7. Merge Sorted Array — #88 | Three pointers | O(m+n), O(1)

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

## 8. Rotate Array — #189 | Reversal | O(n), O(1)

~~~csharp
public void Rotate(int[] nums, int k)
{
    if (nums.Length == 0) return;
    k %= nums.Length;
    Reverse(nums, 0, nums.Length - 1);
    Reverse(nums, 0, k - 1);
    Reverse(nums, k, nums.Length - 1);
}

private void Reverse(int[] a, int left, int right)
{
    while (left < right)
    {
        (a[left], a[right]) = (a[right], a[left]);
        left++;
        right--;
    }
}
~~~

## 9. Majority Element — #169 | Boyer–Moore | O(n), O(1)

~~~csharp
public int MajorityElement(int[] nums)
{
    int candidate = 0, count = 0;
    foreach (int x in nums)
    {
        if (count == 0) candidate = x;
        count += (x == candidate) ? 1 : -1;
    }
    return candidate;
}
~~~
LeetCode guarantees a majority element. Without that guarantee, verify its frequency in a second pass.

## 10. Find Pivot Index — #724 | Prefix sum | O(n), O(1)

~~~csharp
public int PivotIndex(int[] nums)
{
    int total = 0;
    foreach (int x in nums) total += x;
    int left = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        if (left == total - left - nums[i]) return i;
        left += nums[i];
    }
    return -1;
}
~~~

## 11. Product of Array Except Self — #238 | Prefix/suffix | O(n), O(1) extra

~~~csharp
public int[] ProductExceptSelf(int[] nums)
{
    int n = nums.Length;
    int[] answer = new int[n];
    int prefix = 1;

    for (int i = 0; i < n; i++)
    {
        answer[i] = prefix;
        prefix *= nums[i];
    }

    int suffix = 1;
    for (int i = n - 1; i >= 0; i--)
    {
        answer[i] *= suffix;
        suffix *= nums[i];
    }
    return answer;
}
~~~
Output array is not counted as auxiliary space. Follow the platform's numeric constraints.

## 12. 3Sum — #15 | Sort + two pointers | O(n²)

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
                int lv = nums[left], rv = nums[right];
                while (left < right && nums[left] == lv) left++;
                while (left < right && nums[right] == rv) right--;
            }
        }
    }
    return result;
}
~~~

## 13. Container With Most Water — #11 | Two pointers | O(n), O(1)

~~~csharp
public int MaxArea(int[] height)
{
    int left = 0, right = height.Length - 1, best = 0;
    while (left < right)
    {
        int area = Math.Min(height[left], height[right]) * (right - left);
        best = Math.Max(best, area);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return best;
}
~~~

## 14. Trapping Rain Water — #42 | Two pointers | O(n), O(1)

~~~csharp
public int Trap(int[] height)
{
    int left = 0, right = height.Length - 1;
    int leftMax = 0, rightMax = 0, water = 0;

    while (left < right)
    {
        if (height[left] < height[right])
        {
            leftMax = Math.Max(leftMax, height[left]);
            water += leftMax - height[left];
            left++;
        }
        else
        {
            rightMax = Math.Max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
~~~

## 15. Subarray Sum Equals K — #560 | Prefix sum + frequency | O(n), O(n)

~~~csharp
public int SubarraySum(int[] nums, int k)
{
    var frequency = new Dictionary<int, int>();
    frequency[0] = 1;
    int prefix = 0, answer = 0;

    foreach (int x in nums)
    {
        prefix += x;
        if (frequency.TryGetValue(prefix - k, out int count))
            answer += count;

        if (frequency.ContainsKey(prefix)) frequency[prefix]++;
        else frequency[prefix] = 1;
    }
    return answer;
}
~~~

## 16. Minimum Size Subarray Sum — #209 | Sliding window | O(n), O(1)

~~~csharp
public int MinSubArrayLen(int target, int[] nums)
{
    int left = 0, best = nums.Length + 1, sum = 0;
    for (int right = 0; right < nums.Length; right++)
    {
        sum += nums[right];
        while (sum >= target)
        {
            best = Math.Min(best, right - left + 1);
            sum -= nums[left++];
        }
    }
    return best == nums.Length + 1 ? 0 : best;
}
~~~
This shrinking-window solution relies on the problem's positive-number constraint.

## 17. Binary Search — #704 | O(log n), O(1)

~~~csharp
public int Search(int[] nums, int target)
{
    int left = 0, right = nums.Length - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
~~~

## 18. Search Insert Position — #35 | Lower bound | O(log n), O(1)

~~~csharp
public int SearchInsert(int[] nums, int target)
{
    int left = 0, right = nums.Length;
    while (left < right)
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) left = mid + 1;
        else right = mid;
    }
    return left;
}
~~~

## 19. Find First and Last Position — #34 | Boundary binary search | O(log n), O(1)

~~~csharp
public int[] SearchRange(int[] nums, int target)
{
    int First(int t)
    {
        int l = 0, r = nums.Length - 1, answer = -1;
        while (l <= r)
        {
            int mid = l + (r - l) / 2;
            if (nums[mid] >= t)
            {
                if (nums[mid] == t) answer = mid;
                r = mid - 1;
            }
            else l = mid + 1;
        }
        return answer;
    }

    int first = First(target);
    if (first == -1) return new int[] { -1, -1 };

    int l = first, r = nums.Length - 1, last = first;
    while (l <= r)
    {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) { last = mid; l = mid + 1; }
        else if (nums[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return new int[] { first, last };
}
~~~

## 20. Search in Rotated Sorted Array — #33 | Modified binary search | O(log n), O(1)

~~~csharp
public int Search(int[] nums, int target)
{
    int left = 0, right = nums.Length - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;

        if (nums[left] <= nums[mid])
        {
            if (nums[left] <= target && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        }
        else
        {
            if (nums[mid] < target && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    return -1;
}
~~~
Assumes distinct values, as in LeetCode 33.

## 21. Find Minimum in Rotated Sorted Array — #153 | Binary search | O(log n), O(1)

~~~csharp
public int FindMin(int[] nums)
{
    int left = 0, right = nums.Length - 1;
    while (left < right)
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right]) left = mid + 1;
        else right = mid;
    }
    return nums[left];
}
~~~
Assumes a non-empty array with distinct values.

## 22. Spiral Matrix — #54 | Boundary simulation | O(mn)

~~~csharp
public IList<int> SpiralOrder(int[][] matrix)
{
    var result = new List<int>();
    if (matrix.Length == 0 || matrix[0].Length == 0) return result;

    int top = 0, bottom = matrix.Length - 1;
    int left = 0, right = matrix[0].Length - 1;

    while (top <= bottom && left <= right)
    {
        for (int c = left; c <= right; c++) result.Add(matrix[top][c]);
        top++;

        for (int r = top; r <= bottom; r++) result.Add(matrix[r][right]);
        right--;

        if (top <= bottom)
        {
            for (int c = right; c >= left; c--) result.Add(matrix[bottom][c]);
            bottom--;
        }

        if (left <= right)
        {
            for (int r = bottom; r >= top; r--) result.Add(matrix[r][left]);
            left++;
        }
    }
    return result;
}
~~~

## 23. Set Matrix Zeroes — #73 | In-place markers | O(mn), O(1)

~~~csharp
public void SetZeroes(int[][] matrix)
{
    int m = matrix.Length, n = matrix[0].Length;
    bool firstRowZero = false, firstColZero = false;

    for (int c = 0; c < n; c++)
        if (matrix[0][c] == 0) firstRowZero = true;
    for (int r = 0; r < m; r++)
        if (matrix[r][0] == 0) firstColZero = true;

    for (int r = 1; r < m; r++)
        for (int c = 1; c < n; c++)
            if (matrix[r][c] == 0)
            {
                matrix[r][0] = 0;
                matrix[0][c] = 0;
            }

    for (int r = 1; r < m; r++)
        for (int c = 1; c < n; c++)
            if (matrix[r][0] == 0 || matrix[0][c] == 0)
                matrix[r][c] = 0;

    if (firstRowZero)
        for (int c = 0; c < n; c++) matrix[0][c] = 0;
    if (firstColZero)
        for (int r = 0; r < m; r++) matrix[r][0] = 0;
}
~~~
LeetCode supplies a non-empty matrix.

## 24. Rotate Image — #48 | Transpose + reverse rows | O(n²), O(1)

~~~csharp
public void Rotate(int[][] matrix)
{
    int n = matrix.Length;
    for (int r = 0; r < n; r++)
        for (int c = r + 1; c < n; c++)
            (matrix[r][c], matrix[c][r]) = (matrix[c][r], matrix[r][c]);

    for (int r = 0; r < n; r++)
    {
        int left = 0, right = n - 1;
        while (left < right)
        {
            (matrix[r][left], matrix[r][right]) = (matrix[r][right], matrix[r][left]);
            left++;
            right--;
        }
    }
}
~~~

## 25. Jump Game — #55 | Greedy reach | O(n), O(1)

~~~csharp
public bool CanJump(int[] nums)
{
    int farthest = 0;
    for (int i = 0; i < nums.Length; i++)
    {
        if (i > farthest) return false;
        farthest = Math.Max(farthest, i + nums[i]);
        if (farthest >= nums.Length - 1) return true;
    }
    return nums.Length <= 1;
}
~~~

## P0 revision checklist

- Explain why the pattern works, not just reproduce the code.
- Test duplicates, all-negative input, zeroes and single-element input where valid.
- Check whether the task requires in-place mutation.
- State time and auxiliary-space complexity.
- Match the exact method name, parameters and return type.
