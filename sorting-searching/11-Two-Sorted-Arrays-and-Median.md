# 11 — Kth Element and Median of Two Sorted Arrays

## 1. Merge-based approach

The simplest way to find the median of two sorted arrays is to merge them, then select the middle value.

Time O(N + M), space O(N + M).

This is easy to understand but not optimal for LeetCode #4.

## 2. Median of Two Sorted Arrays — #4

Use binary search on the smaller array. Partition both arrays so that:
- The left partition contains half the total elements.
- Every value on the left is <= every value on the right.

~~~csharp
public double FindMedianSortedArrays(int[] nums1, int[] nums2)
{
    if (nums1.Length > nums2.Length)
        return FindMedianSortedArrays(nums2, nums1);

    int m = nums1.Length;
    int n = nums2.Length;

    int leftSize = (m + n + 1) / 2;
    int left = 0;
    int right = m;

    while (left <= right)
    {
        int cut1 = left + (right - left) / 2;
        int cut2 = leftSize - cut1;

        int left1 = cut1 == 0
            ? int.MinValue
            : nums1[cut1 - 1];

        int right1 = cut1 == m
            ? int.MaxValue
            : nums1[cut1];

        int left2 = cut2 == 0
            ? int.MinValue
            : nums2[cut2 - 1];

        int right2 = cut2 == n
            ? int.MaxValue
            : nums2[cut2];

        if (left1 <= right2 && left2 <= right1)
        {
            int maxLeft = Math.Max(left1, left2);

            if ((m + n) % 2 == 1)
                return maxLeft;

            int minRight = Math.Min(right1, right2);

            return ((long)maxLeft + minRight) / 2.0;
        }

        if (left1 > right2)
            right = cut1 - 1;
        else
            left = cut1 + 1;
    }

    throw new ArgumentException("Input arrays must be sorted.");
}
~~~

Time O(log(min(N, M))), extra space O(1).

The smaller array is always searched, so cut2 remains valid. The problem guarantees that the two arrays are not both empty.

## 3. Kth element of two sorted arrays

The same partition method can return the kth smallest value, where k is 1-indexed.

~~~csharp
public int KthSmallestInTwoSortedArrays(
    int[] a, int[] b, int k)
{
    if (a.Length > b.Length)
        return KthSmallestInTwoSortedArrays(b, a, k);

    if (k < 1 || k > a.Length + b.Length)
        throw new ArgumentOutOfRangeException(nameof(k));

    int left = Math.Max(0, k - b.Length);
    int right = Math.Min(k, a.Length);

    while (left <= right)
    {
        int cutA = left + (right - left) / 2;
        int cutB = k - cutA;

        int aLeft = cutA == 0 ? int.MinValue : a[cutA - 1];
        int aRight = cutA == a.Length ? int.MaxValue : a[cutA];
        int bLeft = cutB == 0 ? int.MinValue : b[cutB - 1];
        int bRight = cutB == b.Length ? int.MaxValue : b[cutB];

        if (aLeft <= bRight && bLeft <= aRight)
            return Math.Max(aLeft, bLeft);

        if (aLeft > bRight)
            right = cutA - 1;
        else
            left = cutA + 1;
    }

    throw new ArgumentException("Input arrays must be sorted.");
}
~~~

Time O(log(min(N, M))), space O(1).

## 4. Why partition works

A valid partition satisfies:

max(left side) <= min(right side)

For an odd total length, the median is max(left side).

For an even total length, the median is the average of max(left side) and min(right side).

## 5. Common mistakes

- Binary searching the larger array instead of the smaller one.
- Forgetting the left partition size formula.
- Mishandling empty arrays with boundary sentinels.
- Averaging two int values without promoting to long first.
- Confusing kth smallest with kth largest.
- Returning the lower median for even total length.
