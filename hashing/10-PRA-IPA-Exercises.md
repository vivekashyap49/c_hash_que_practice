# 10 — Beginner Hashing Exercises for PRA / IPA

Attempt each problem before reading the solution. These are useful for learning HashSet and Dictionary syntax in C#.

## 1. Remove duplicates
Input: [1, 2, 2, 3, 1] -> [1, 2, 3]
~~~csharp
public int[] RemoveDuplicates(int[] nums)
{
    var seen = new HashSet<int>();
    var answer = new List<int>();
    foreach (int x in nums)
        if (seen.Add(x)) answer.Add(x);
    return answer.ToArray();
}
~~~

## 2. Count frequency
Input: [2, 2, 3, 2, 3] -> 2:3, 3:2
~~~csharp
public Dictionary<int, int> Frequency(int[] nums)
{
    var map = new Dictionary<int, int>();
    foreach (int x in nums)
    {
        if (!map.ContainsKey(x)) map[x] = 0;
        map[x]++;
    }
    return map;
}
~~~

## 3. Find first repeated value
Input: [4, 2, 7, 2, 9] -> 2
~~~csharp
public int FirstRepeated(int[] nums)
{
    var seen = new HashSet<int>();
    foreach (int x in nums)
        if (!seen.Add(x)) return x;
    return -1;
}
~~~

## 4. Two Sum
Input: [2, 7, 11, 15], target=9 -> indices [0,1]
~~~csharp
public int[] TwoSum(int[] nums, int target)
{
    var map = new Dictionary<int, int>();
    for (int i = 0; i < nums.Length; i++)
    {
        int needed = target - nums[i];
        if (map.TryGetValue(needed, out int j))
            return new int[] { j, i };
        map[nums[i]] = i;
    }
    return Array.Empty<int>();
}
~~~

## 5. Check whether two arrays share a value
Input: [1,3,5], [2,5,8] -> true
~~~csharp
public bool HaveCommonElement(int[] a, int[] b)
{
    var set = new HashSet<int>(a);
    foreach (int x in b)
        if (set.Contains(x)) return true;
    return false;
}
~~~

## 6. Find the most frequent value
Return the value with the highest frequency. If there is a tie, this implementation returns whichever tied value is encountered first in the dictionary enumeration; define a tie rule if the question requires one.
~~~csharp
public int MostFrequent(int[] nums)
{
    if (nums.Length == 0) return -1;
    var map = new Dictionary<int, int>();
    foreach (int x in nums)
        map[x] = map.TryGetValue(x, out int count) ? count + 1 : 1;

    int answer = nums[0], best = 0;
    foreach (var pair in map)
        if (pair.Value > best)
        {
            best = pair.Value;
            answer = pair.Key;
        }
    return answer;
}
~~~

## 7. Count pairs with sum K
Each pair uses two different indices. This returns the number of index pairs.
~~~csharp
public int CountPairsWithSum(int[] nums, int target)
{
    var frequency = new Dictionary<int, int>();
    int answer = 0;
    foreach (int x in nums)
    {
        int need = target - x;
        if (frequency.TryGetValue(need, out int count)) answer += count;
        frequency[x] = frequency.TryGetValue(x, out int old) ? old + 1 : 1;
    }
    return answer;
}
~~~

## 8. Count distinct values
~~~csharp
public int CountDistinct(int[] nums) => new HashSet<int>(nums).Count;
~~~

## 9. First non-repeating character
~~~csharp
public char? FirstUnique(string s)
{
    var count = new Dictionary<char, int>();
    foreach (char c in s)
        count[c] = count.TryGetValue(c, out int old) ? old + 1 : 1;

    foreach (char c in s)
        if (count[c] == 1) return c;
    return null;
}
~~~

## 10. Longest subarray with sum K
Works with negative values too.
~~~csharp
public int LongestSubarraySumK(int[] nums, long k)
{
    var first = new Dictionary<long, int> { [0] = -1 };
    long prefix = 0;
    int best = 0;
    for (int i = 0; i < nums.Length; i++)
    {
        prefix += nums[i];
        if (first.TryGetValue(prefix - k, out int start))
            best = Math.Max(best, i - start);
        if (!first.ContainsKey(prefix)) first[prefix] = i;
    }
    return best;
}
~~~

## Practice without looking
1. Check whether two arrays are equal as multisets.
2. Find all values that occur more than once.
3. Find the intersection of two arrays including duplicate counts.
4. Count subarrays with sum equal to K.
5. Find the longest consecutive sequence.
6. Group words that are anagrams.
7. Check whether two strings follow the same pattern.
8. Count pairs whose sum is divisible by K.

## Self-check
Can you explain why HashSet.Add is useful for duplicate detection? Can you choose between storing a frequency and storing the earliest index? Can you solve Two Sum in one pass? Can you explain why prefix-sum hashing works with negative values?
