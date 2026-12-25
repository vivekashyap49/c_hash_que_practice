# Strings — C# P0 Solutions

Each method is a separate submission. Add using System, System.Collections.Generic and System.Text as required.

## Valid Anagram #242 — O(n), O(1) for lowercase a-z
~~~csharp
public bool IsAnagram(string s, string t)
{
    if (s.Length != t.Length) return false;
    int[] count = new int[26];
    foreach (char c in s) count[c - 'a']++;
    foreach (char c in t) if (--count[c - 'a'] < 0) return false;
    return true;
}
~~~

## Valid Palindrome #125 — O(n), O(1)
~~~csharp
public bool IsPalindrome(string s)
{
    int l = 0, r = s.Length - 1;
    while (l < r)
    {
        while (l < r && !char.IsLetterOrDigit(s[l])) l++;
        while (l < r && !char.IsLetterOrDigit(s[r])) r--;
        if (char.ToLowerInvariant(s[l]) != char.ToLowerInvariant(s[r])) return false;
        l++; r--;
    }
    return true;
}
~~~

## Reverse String #344 — O(n), O(1)
~~~csharp
public void ReverseString(char[] s)
{
    int l = 0, r = s.Length - 1;
    while (l < r)
    {
        (s[l], s[r]) = (s[r], s[l]);
        l++; r--;
    }
}
~~~

## First Unique Character #387 — O(n), O(1) for lowercase a-z
~~~csharp
public int FirstUniqChar(string s)
{
    int[] count = new int[26];
    foreach (char c in s) count[c - 'a']++;
    for (int i = 0; i < s.Length; i++)
        if (count[s[i] - 'a'] == 1) return i;
    return -1;
}
~~~

## Group Anagrams #49 — O(n*k log k)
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

## Longest Substring Without Repeating #3 — O(n)
~~~csharp
public int LengthOfLongestSubstring(string s)
{
    var last = new Dictionary<char, int>();
    int left = 0, best = 0;
    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];
        if (last.TryGetValue(c, out int previous) && previous >= left)
            left = previous + 1;
        last[c] = right;
        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~

## Longest Palindromic Substring #5 — O(n²), O(1)
~~~csharp
public string LongestPalindrome(string s)
{
    if (s.Length < 2) return s;
    int start = 0, best = 1;
    void Expand(int l, int r)
    {
        while (l >= 0 && r < s.Length && s[l] == s[r])
        {
            if (r - l + 1 > best) { start = l; best = r - l + 1; }
            l--; r++;
        }
    }
    for (int i = 0; i < s.Length; i++)
    {
        Expand(i, i);
        Expand(i, i + 1);
    }
    return s.Substring(start, best);
}
~~~

## String Compression #443 — O(n), O(1)
~~~csharp
public int Compress(char[] chars)
{
    int write = 0, read = 0;
    while (read < chars.Length)
    {
        char current = chars[read];
        int start = read;
        while (read < chars.Length && chars[read] == current) read++;
        chars[write++] = current;
        int count = read - start;
        if (count > 1)
            foreach (char digit in count.ToString()) chars[write++] = digit;
    }
    return write;
}
~~~

## Add Strings #415 — O(n+m)
~~~csharp
public string AddStrings(string a, string b)
{
    int i = a.Length - 1, j = b.Length - 1, carry = 0;
    var result = new StringBuilder();
    while (i >= 0 || j >= 0 || carry > 0)
    {
        int sum = carry;
        if (i >= 0) sum += a[i--] - '0';
        if (j >= 0) sum += b[j--] - '0';
        result.Append((char)('0' + sum % 10));
        carry = sum / 10;
    }
    char[] output = result.ToString().ToCharArray();
    Array.Reverse(output);
    return new string(output);
}
~~~
