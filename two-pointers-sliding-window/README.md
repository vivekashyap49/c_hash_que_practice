# Two Pointers and Sliding Window — C# DSA Practice

## Two-pointer P0
[Two Sum II #167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/), [Valid Palindrome #125](https://leetcode.com/problems/valid-palindrome/), [Move Zeroes #283](https://leetcode.com/problems/move-zeroes/), [Remove Duplicates #26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/), [Container With Most Water #11](https://leetcode.com/problems/container-with-most-water/), [3Sum #15](https://leetcode.com/problems/3sum/), [Merge Sorted Array #88](https://leetcode.com/problems/merge-sorted-array/).

## Sliding-window P0
[Maximum Average Subarray #643](https://leetcode.com/problems/maximum-average-subarray-i/), [Minimum Size Subarray Sum #209](https://leetcode.com/problems/minimum-size-subarray-sum/), [Longest Substring Without Repeating #3](https://leetcode.com/problems/longest-substring-without-repeating-characters/), [Max Consecutive Ones III #1004](https://leetcode.com/problems/max-consecutive-ones-iii/).

## P1/P2
[3Sum Closest #16](https://leetcode.com/problems/3sum-closest/), [4Sum #18](https://leetcode.com/problems/4sum/), [Trapping Rain Water #42](https://leetcode.com/problems/trapping-rain-water/), [Permutation in String #567](https://leetcode.com/problems/permutation-in-string/), [Find All Anagrams #438](https://leetcode.com/problems/find-all-anagrams-in-a-string/), [Character Replacement #424](https://leetcode.com/problems/longest-repeating-character-replacement/), [Product Less Than K #713](https://leetcode.com/problems/subarray-product-less-than-k/), [Fruit Into Baskets #904](https://leetcode.com/problems/fruit-into-baskets/), [Minimum Window #76](https://leetcode.com/problems/minimum-window-substring/), [Sliding Window Maximum #239](https://leetcode.com/problems/sliding-window-maximum/).

## C# core — two sum on sorted array
~~~csharp
public int[] TwoSum(int[] numbers, int target)
{
    int left = 0, right = numbers.Length - 1;
    while (left < right)
    {
        long sum = (long)numbers[left] + numbers[right];
        if (sum == target) return new int[] { left + 1, right + 1 };
        if (sum < target) left++;
        else right--;
    }
    return Array.Empty<int>();
}
~~~

## C# core — variable window (positive values)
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
Important: this shrinking-window solution requires positive values. For arbitrary negatives, use prefix sums / a monotonic deque as appropriate.
