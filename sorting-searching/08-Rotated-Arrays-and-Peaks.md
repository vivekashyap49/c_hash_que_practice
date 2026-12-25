# 08 — Rotated Sorted Arrays and Peak Search

## 1. Search in Rotated Sorted Array — #33

A sorted array may be rotated, for example:

[0, 1, 2, 4, 5, 6, 7] → [4, 5, 6, 7, 0, 1, 2]

At least one half around mid is sorted. Identify that half and decide whether target belongs to it.

~~~csharp
public int Search(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target)
            return mid;

        if (nums[left] <= nums[mid])
        {
            if (nums[left] <= target &&
                target < nums[mid])
                right = mid - 1;
            else
                left = mid + 1;
        }
        else
        {
            if (nums[mid] < target &&
                target <= nums[right])
                left = mid + 1;
            else
                right = mid - 1;
        }
    }

    return -1;
}
~~~

Time O(log N), space O(1). Assumes distinct values.

## 2. Find Minimum in Rotated Sorted Array — #153

~~~csharp
public int FindMin(int[] nums)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] > nums[right])
            left = mid + 1;
        else
            right = mid;
    }

    return nums[left];
}
~~~

Time O(log N), space O(1). Assumes non-empty array and distinct values.

## 3. Find Minimum in Rotated Sorted Array II — #154

Duplicates make it harder to determine which half is sorted. When nums[mid] == nums[right], safely reduce right by one.

~~~csharp
public int FindMin(int[] nums)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < nums[right])
            right = mid;
        else if (nums[mid] > nums[right])
            left = mid + 1;
        else
            right--;
    }

    return nums[left];
}
~~~

Average often O(log N), worst O(N) with many duplicates.

## 4. Find Peak Element — #162

A peak is greater than its neighbours. Compare mid with mid+1:
- If nums[mid] < nums[mid+1], a peak exists to the right.
- Otherwise, a peak exists at mid or to the left.

~~~csharp
public int FindPeakElement(int[] nums)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < nums[mid + 1])
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(log N), space O(1). Assumes the array is non-empty and adjacent values are unequal, as in the standard problem.

## 5. Search in rotated array with duplicates — #81

When nums[left] == nums[mid] == nums[right], the sorted half cannot be identified. Shrink both ends and continue.

~~~csharp
public bool SearchWithDuplicates(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target)
            return true;

        if (nums[left] == nums[mid] &&
            nums[mid] == nums[right])
        {
            left++;
            right--;
        }
        else if (nums[left] <= nums[mid])
        {
            if (nums[left] <= target &&
                target < nums[mid])
                right = mid - 1;
            else
                left = mid + 1;
        }
        else
        {
            if (nums[mid] < target &&
                target <= nums[right])
                left = mid + 1;
            else
                right = mid - 1;
        }
    }

    return false;
}
~~~

Worst-case O(N) due to duplicates.

## 6. Common mistakes

- Using the distinct-element algorithm for #154 or #81.
- Forgetting that mid+1 must be valid in peak search; loop condition left < right ensures this.
- Using nums[left] < nums[mid] where equality is needed to identify a sorted half.
- Assuming rotated arrays always contain distinct values.
