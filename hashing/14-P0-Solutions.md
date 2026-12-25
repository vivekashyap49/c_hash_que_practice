# 14 — P0 Hashing DSA Solutions (C#)

Each method is intended for the corresponding LeetCode Solution class. Add using System and using System.Collections.Generic as needed.

## 1. Two Sum — #1 | O(n) expected time, O(n) space
~~~csharp
public int[] TwoSum(int[] nums, int target)
{
    var map = new Dictionary<int, int>();
    for (int i = 0; i < nums.Length; i++)
    {
        int need = target - nums[i];
        if (map.TryGetValue(need, out int j))
            return new int[] { j, i };
        map[nums[i]] = i;
    }
    return Array.Empty<int>();
}
~~~

## 2. Contains Duplicate — #217 | O(n) expected
~~~csharp
public bool ContainsDuplicate(int[] nums)
{
    var seen = new HashSet<int>();
    foreach (int x in nums)
        if (!seen.Add(x)) return true;
    return false;
}
~~~

## 3. Valid Anagram — #242 | O(n), O(1)
Assumption: lowercase English letters.
~~~csharp
public bool IsAnagram(string s, string t)
{
    if (s.Length != t.Length) return false;
    int[] count = new int[26];
    foreach (char c in s) count[c - 'a']++;
    foreach (char c in t)
        if (--count[c - 'a'] < 0) return false;
    return true;
}
~~~

## 4. Group Anagrams — #49 | O(n*k log k)
~~~csharp
public IList<IList<string>> GroupAnagrams(string[] strs)
{
    var groups = new Dictionary<string, IList<string>>();
    foreach (string word in strs)
    {
        char[] chars = word.ToCharArray();
        Array.Sort(chars);
        string key = new string(chars);
        if (!groups.ContainsKey(key)) groups[key] = new List<string>();
        groups[key].Add(word);
    }
    return new List<IList<string>>(groups.Values);
}
~~~

## 5. Intersection of Two Arrays — #349 | O(n+m) expected
~~~csharp
public int[] Intersection(int[] nums1, int[] nums2)
{
    var set = new HashSet<int>(nums1);
    var answer = new List<int>();
    foreach (int x in nums2)
        if (set.Remove(x)) answer.Add(x);
    return answer.ToArray();
}
~~~

## 6. Majority Element — #169 | O(n) expected, O(n) space
~~~csharp
public int MajorityElement(int[] nums)
{
    var count = new Dictionary<int, int>();
    foreach (int x in nums)
    {
        count[x] = count.TryGetValue(x, out int old) ? old + 1 : 1;
        if (count[x] > nums.Length / 2) return x;
    }
    return nums[0];
}
~~~
The problem guarantees a majority element and a non-empty array.

## 7. Longest Consecutive Sequence — #128 | O(n) expected
~~~csharp
public int LongestConsecutive(int[] nums)
{
    var set = new HashSet<int>(nums);
    int best = 0;

    foreach (int x in set)
    {
        if (x != int.MinValue && set.Contains(x - 1)) continue;

        long current = x;
        while (current < int.MaxValue && set.Contains((int)(current + 1)))
            current++;

        best = Math.Max(best, (int)(current - x + 1));
    }
    return best;
}
~~~

## 8. Subarray Sum Equals K — #560 | O(n) expected
~~~csharp
public int SubarraySum(int[] nums, int k)
{
    var frequency = new Dictionary<long, int> { [0] = 1 };
    long prefix = 0;
    int answer = 0;

    foreach (int x in nums)
    {
        prefix += x;
        if (frequency.TryGetValue(prefix - k, out int count))
            answer += count;

        frequency[prefix] = frequency.TryGetValue(prefix, out int old) ? old + 1 : 1;
    }
    return answer;
}
~~~

## 9. Isomorphic Strings — #205 | O(n)
~~~csharp
public bool IsIsomorphic(string s, string t)
{
    if (s.Length != t.Length) return false;
    var forward = new Dictionary<char, char>();
    var reverse = new Dictionary<char, char>();

    for (int i = 0; i < s.Length; i++)
    {
        if (forward.TryGetValue(s[i], out char a) && a != t[i]) return false;
        if (reverse.TryGetValue(t[i], out char b) && b != s[i]) return false;
        forward[s[i]] = t[i];
        reverse[t[i]] = s[i];
    }
    return true;
}
~~~

## 10. Word Pattern — #290 | O(n)
~~~csharp
public bool WordPattern(string pattern, string s)
{
    string[] words = s.Split(' ', StringSplitOptions.RemoveEmptyEntries);
    if (pattern.Length != words.Length) return false;

    var forward = new Dictionary<char, string>();
    var reverse = new Dictionary<string, char>(StringComparer.Ordinal);

    for (int i = 0; i < pattern.Length; i++)
    {
        char p = pattern[i];
        string word = words[i];

        if (forward.TryGetValue(p, out string existing) && existing != word)
            return false;
        if (reverse.TryGetValue(word, out char previous) && previous != p)
            return false;

        forward[p] = word;
        reverse[word] = p;
    }
    return true;
}
~~~

## 11. Happy Number — #202 | Cycle detection
~~~csharp
public bool IsHappy(int n)
{
    var seen = new HashSet<int>();
    while (n != 1 && seen.Add(n))
    {
        int sum = 0;
        while (n > 0)
        {
            int digit = n % 10;
            sum += digit * digit;
            n /= 10;
        }
        n = sum;
    }
    return n == 1;
}
~~~

## 12. Contains Duplicate II — #219 | O(n) expected
~~~csharp
public bool ContainsNearbyDuplicate(int[] nums, int k)
{
    var lastIndex = new Dictionary<int, int>();
    for (int i = 0; i < nums.Length; i++)
    {
        if (lastIndex.TryGetValue(nums[i], out int previous) &&
            i - previous <= k)
            return true;
        lastIndex[nums[i]] = i;
    }
    return false;
}
~~~

## 13. Single Number — #136 | O(n) expected
~~~csharp
public int SingleNumber(int[] nums)
{
    var frequency = new Dictionary<int, int>();
    foreach (int x in nums)
        frequency[x] = frequency.TryGetValue(x, out int old) ? old + 1 : 1;

    foreach (var pair in frequency)
        if (pair.Value == 1) return pair.Key;

    return 0;
}
~~~
The problem guarantees exactly one value occurs once and all others occur twice. XOR is an O(1)-space alternative.

## 14. Unique Number of Occurrences — #1207 | O(n) expected
~~~csharp
public bool UniqueOccurrences(int[] arr)
{
    var frequency = new Dictionary<int, int>();
    foreach (int x in arr)
        frequency[x] = frequency.TryGetValue(x, out int old) ? old + 1 : 1;

    var usedCounts = new HashSet<int>();
    foreach (int count in frequency.Values)
        if (!usedCounts.Add(count)) return false;

    return true;
}
~~~

## 15. Find the Difference — #389 | O(n)
Assumption: lowercase English letters.
~~~csharp
public char FindTheDifference(string s, string t)
{
    int[] count = new int[26];
    foreach (char c in s) count[c - 'a']++;
    foreach (char c in t)
    {
        count[c - 'a']--;
        if (count[c - 'a'] < 0) return c;
    }
    return '\0';
}
~~~
