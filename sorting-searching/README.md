# Sorting and Searching — C# DSA Practice

## Must know
Binary search needs sorted input or a monotonic predicate. Lower bound is first index with value >= target; upper bound is first index with value > target. Binary search on answer requires a monotonic feasibility test.

## P0
[Binary Search #704](https://leetcode.com/problems/binary-search/), [Search Insert #35](https://leetcode.com/problems/search-insert-position/), [First and Last Position #34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/), [Search Rotated Array #33](https://leetcode.com/problems/search-in-rotated-sorted-array/), [Find Minimum Rotated Array #153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/), [Sort Colors #75](https://leetcode.com/problems/sort-colors/).

## P1
[Find Peak #162](https://leetcode.com/problems/find-peak-element/), [Search 2D Matrix #74](https://leetcode.com/problems/search-a-2d-matrix/), [Koko #875](https://leetcode.com/problems/koko-eating-bananas/), [Ship Packages #1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/), [Kth Largest #215](https://leetcode.com/problems/kth-largest-element-in-an-array/), [Sort Array #912](https://leetcode.com/problems/sort-an-array/), [Count Inversions — GFG](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1).

## P2
[Median of Two Sorted Arrays #4](https://leetcode.com/problems/median-of-two-sorted-arrays/), [Rotated Array II #154](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/), [Split Array Largest Sum #410](https://leetcode.com/problems/split-array-largest-sum/), [Aggressive Cows — GFG](https://www.geeksforgeeks.org/problems/aggressive-cows/1), [Allocate Pages — GFG](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1).

## C# binary search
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

## C# lower bound
~~~csharp
public int LowerBound(int[] nums, int target)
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
