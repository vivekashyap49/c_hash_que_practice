# Hashing — C# DSA Practice

## Tools and patterns
HashSet<T> for membership; Dictionary<TKey,TValue> for counts, indices and prefix states. Use TryGetValue. Keep the earliest index for longest-subarray problems; keep a frequency for count-subarray problems. Use long for prefix sums when constraints demand it.

## P0
[Two Sum #1](https://leetcode.com/problems/two-sum/), [Contains Duplicate #217](https://leetcode.com/problems/contains-duplicate/), [Valid Anagram #242](https://leetcode.com/problems/valid-anagram/), [Group Anagrams #49](https://leetcode.com/problems/group-anagrams/), [Intersection of Two Arrays #349](https://leetcode.com/problems/intersection-of-two-arrays/), [Majority Element #169](https://leetcode.com/problems/majority-element/), [Longest Consecutive Sequence #128](https://leetcode.com/problems/longest-consecutive-sequence/), [Subarray Sum Equals K #560](https://leetcode.com/problems/subarray-sum-equals-k/).

## P1
[Top K Frequent #347](https://leetcode.com/problems/top-k-frequent-elements/), [4Sum II #454](https://leetcode.com/problems/4sum-ii/), [Contiguous Array #525](https://leetcode.com/problems/contiguous-array/), [Subarray Sums Divisible by K #974](https://leetcode.com/problems/subarray-sums-divisible-by-k/), [Isomorphic Strings #205](https://leetcode.com/problems/isomorphic-strings/), [Word Pattern #290](https://leetcode.com/problems/word-pattern/), [Longest Subarray Sum K — GFG](https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1).

## P2
[LRU Cache #146](https://leetcode.com/problems/lru-cache/), [Insert Delete GetRandom #380](https://leetcode.com/problems/insert-delete-getrandom-o1/), [Design HashMap #706](https://leetcode.com/problems/design-hashmap/).

## Core C# example — prefix sum count
~~~csharp
public int SubarraySum(int[] nums, int k)
{
    var frequency = new Dictionary<long, int>();
    frequency[0] = 1;
    long prefix = 0;
    int answer = 0;
    foreach (int x in nums)
    {
        prefix += x;
        if (frequency.TryGetValue(prefix - k, out int count)) answer += count;
        if (frequency.ContainsKey(prefix)) frequency[prefix]++;
        else frequency[prefix] = 1;
    }
    return answer;
}
~~~
Do not replace this with a shrinking window if negative numbers are allowed.
