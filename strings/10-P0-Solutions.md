# 10 — P0 String DSA Solutions (C#)

Each method is intended for the corresponding LeetCode Solution class. Add using System, System.Collections.Generic and System.Text as needed.

## 1. Valid Anagram — #242 | O(n), O(1)
Assumption: lowercase a-z.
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

## 2. Valid Palindrome — #125 | O(n), O(1)
~~~csharp
public bool IsPalindrome(string s)
{
    int left = 0, right = s.Length - 1;
    while (left < right)
    {
        while (left < right && !char.IsLetterOrDigit(s[left])) left++;
        while (left < right && !char.IsLetterOrDigit(s[right])) right--;
        if (char.ToLowerInvariant(s[left]) != char.ToLowerInvariant(s[right]))
            return false;
        left++;
        right--;
    }
    return true;
}
~~~

## 3. Reverse String — #344 | O(n), O(1)
~~~csharp
public void ReverseString(char[] s)
{
    int left = 0, right = s.Length - 1;
    while (left < right)
    {
        (s[left], s[right]) = (s[right], s[left]);
        left++;
        right--;
    }
}
~~~

## 4. Longest Common Prefix — #14 | O(n*k)
~~~csharp
public string LongestCommonPrefix(string[] strs)
{
    if (strs.Length == 0) return "";
    string first = strs[0];

    for (int i = 0; i < first.Length; i++)
    {
        for (int j = 1; j < strs.Length; j++)
            if (i >= strs[j].Length || strs[j][i] != first[i])
                return first.Substring(0, i);
    }
    return first;
}
~~~

## 5. First Unique Character — #387 | O(n), O(1)
Assumption: lowercase a-z.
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

## 6. Ransom Note — #383 | O(n+m), O(1)
Assumption: lowercase a-z.
~~~csharp
public bool CanConstruct(string ransomNote, string magazine)
{
    int[] count = new int[26];
    foreach (char c in magazine) count[c - 'a']++;
    foreach (char c in ransomNote)
    {
        if (count[c - 'a'] == 0) return false;
        count[c - 'a']--;
    }
    return true;
}
~~~

## 7. Isomorphic Strings — #205 | O(n)
~~~csharp
public bool IsIsomorphic(string s, string t)
{
    if (s.Length != t.Length) return false;
    var st = new Dictionary<char, char>();
    var ts = new Dictionary<char, char>();

    for (int i = 0; i < s.Length; i++)
    {
        char a = s[i], b = t[i];
        if (st.TryGetValue(a, out char x) && x != b) return false;
        if (ts.TryGetValue(b, out char y) && y != a) return false;
        st[a] = b;
        ts[b] = a;
    }
    return true;
}
~~~

## 8. Group Anagrams — #49 | O(n*k log k)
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

## 9. Longest Substring Without Repeating — #3 | O(n) expected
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

## 10. Longest Palindromic Substring — #5 | O(n^2), O(1)
~~~csharp
public string LongestPalindrome(string s)
{
    if (s.Length < 2) return s;
    int start = 0, best = 1;

    void Expand(int left, int right)
    {
        while (left >= 0 && right < s.Length && s[left] == s[right])
        {
            if (right - left + 1 > best)
            {
                start = left;
                best = right - left + 1;
            }
            left--;
            right++;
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

## 11. Valid Parentheses — #20 | O(n)
~~~csharp
public bool IsValid(string s)
{
    var stack = new Stack<char>();
    foreach (char c in s)
    {
        if (c == '(' || c == '[' || c == '{') stack.Push(c);
        else
        {
            if (stack.Count == 0) return false;
            char open = stack.Pop();
            if ((c == ')' && open != '(') ||
                (c == ']' && open != '[') ||
                (c == '}' && open != '{')) return false;
        }
    }
    return stack.Count == 0;
}
~~~

## 12. String Compression — #443 | O(n), O(1)
~~~csharp
public int Compress(char[] chars)
{
    int read = 0, write = 0;
    while (read < chars.Length)
    {
        char current = chars[read];
        int start = read;
        while (read < chars.Length && chars[read] == current) read++;

        chars[write++] = current;
        int count = read - start;
        if (count > 1)
            foreach (char digit in count.ToString())
                chars[write++] = digit;
    }
    return write;
}
~~~

## 13. Reverse Words — #151 | O(n)
~~~csharp
public string ReverseWords(string s)
{
    string[] words = s.Split(' ', StringSplitOptions.RemoveEmptyEntries);
    Array.Reverse(words);
    return string.Join(" ", words);
}
~~~

## 14. Permutation in String — #567 | O(26*n)
Assumption: lowercase a-z.
~~~csharp
public bool CheckInclusion(string pattern, string s)
{
    if (pattern.Length > s.Length) return false;
    int[] count = new int[26];
    foreach (char c in pattern) count[c - 'a']++;

    int left = 0;
    for (int right = 0; right < s.Length; right++)
    {
        count[s[right] - 'a']--;
        if (right - left + 1 > pattern.Length)
            count[s[left++] - 'a']++;

        if (right - left + 1 == pattern.Length)
        {
            bool match = true;
            for (int k = 0; k < 26; k++)
                if (count[k] != 0) { match = false; break; }
            if (match) return true;
        }
    }
    return false;
}
~~~

## 15. Find All Anagrams — #438 | O(26*n)
Assumption: lowercase a-z.
~~~csharp
public IList<int> FindAnagrams(string s, string p)
{
    var answer = new List<int>();
    if (p.Length > s.Length) return answer;

    int[] count = new int[26];
    foreach (char c in p) count[c - 'a']++;

    int left = 0;
    for (int right = 0; right < s.Length; right++)
    {
        count[s[right] - 'a']--;
        if (right - left + 1 > p.Length)
            count[s[left++] - 'a']++;

        if (right - left + 1 == p.Length)
        {
            bool match = true;
            for (int k = 0; k < 26; k++)
                if (count[k] != 0) { match = false; break; }
            if (match) answer.Add(left);
        }
    }
    return answer;
}
~~~

## 16. Longest Repeating Character Replacement — #424 | O(n)
Assumption: uppercase A-Z.
~~~csharp
public int CharacterReplacement(string s, int k)
{
    int[] count = new int[26];
    int left = 0, maxFrequency = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        int index = s[right] - 'A';
        count[index]++;
        maxFrequency = Math.Max(maxFrequency, count[index]);

        while (right - left + 1 - maxFrequency > k)
            count[s[left++] - 'A']--;

        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~

## 17. Palindromic Substrings — #647 | O(n^2)
~~~csharp
public int CountSubstrings(string s)
{
    int answer = 0;
    void Expand(int left, int right)
    {
        while (left >= 0 && right < s.Length && s[left] == s[right])
        {
            answer++;
            left--;
            right++;
        }
    }

    for (int i = 0; i < s.Length; i++)
    {
        Expand(i, i);
        Expand(i, i + 1);
    }
    return answer;
}
~~~

## 18. Find First Occurrence — #28 | KMP O(n+m)
~~~csharp
public int StrStr(string haystack, string needle)
{
    if (needle.Length == 0) return 0;

    int[] lps = new int[needle.Length];
    for (int i = 1, len = 0; i < needle.Length;)
    {
        if (needle[i] == needle[len]) lps[i++] = ++len;
        else if (len > 0) len = lps[len - 1];
        else lps[i++] = 0;
    }

    int a = 0, b = 0;
    while (a < haystack.Length)
    {
        if (haystack[a] == needle[b])
        {
            a++;
            b++;
            if (b == needle.Length) return a - b;
        }
        else if (b > 0) b = lps[b - 1];
        else a++;
    }
    return -1;
}
~~~

## 19. String to Integer — #8 | O(n)
~~~csharp
public int MyAtoi(string s)
{
    int i = 0, sign = 1;
    while (i < s.Length && s[i] == ' ') i++;

    if (i < s.Length && (s[i] == '+' || s[i] == '-'))
    {
        if (s[i] == '-') sign = -1;
        i++;
    }

    long value = 0;
    while (i < s.Length && s[i] >= '0' && s[i] <= '9')
    {
        value = value * 10 + s[i] - '0';
        if (sign == 1 && value > int.MaxValue) return int.MaxValue;
        if (sign == -1 && -value < int.MinValue) return int.MinValue;
        i++;
    }
    return (int)(sign * value);
}
~~~

## 20. Add Strings — #415 | O(n+m)
~~~csharp
public string AddStrings(string num1, string num2)
{
    int i = num1.Length - 1, j = num2.Length - 1, carry = 0;
    var sb = new StringBuilder();

    while (i >= 0 || j >= 0 || carry > 0)
    {
        int sum = carry;
        if (i >= 0) sum += num1[i--] - '0';
        if (j >= 0) sum += num2[j--] - '0';
        sb.Append((char)('0' + sum % 10));
        carry = sum / 10;
    }

    char[] result = sb.ToString().ToCharArray();
    Array.Reverse(result);
    return new string(result);
}
~~~

## 21. Decode String — #394 | O(decoded output)
~~~csharp
public string DecodeString(string s)
{
    var counts = new Stack<int>();
    var previous = new Stack<StringBuilder>();
    var current = new StringBuilder();
    int number = 0;

    foreach (char c in s)
    {
        if (c >= '0' && c <= '9') number = number * 10 + c - '0';
        else if (c == '[')
        {
            counts.Push(number);
            previous.Push(current);
            current = new StringBuilder();
            number = 0;
        }
        else if (c == ']')
        {
            int repeat = counts.Pop();
            StringBuilder prefix = previous.Pop();
            for (int k = 0; k < repeat; k++) prefix.Append(current);
            current = prefix;
        }
        else current.Append(c);
    }
    return current.ToString();
}
~~~

## 22. Minimum Window Substring — #76 | O(n+m) expected
~~~csharp
public string MinWindow(string s, string t)
{
    if (t.Length == 0 || s.Length < t.Length) return "";

    var need = new Dictionary<char, int>();
    foreach (char c in t)
    {
        if (!need.ContainsKey(c)) need[c] = 0;
        need[c]++;
    }

    var window = new Dictionary<char, int>();
    int required = need.Count, formed = 0;
    int left = 0, bestStart = 0, bestLength = int.MaxValue;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];
        if (!window.ContainsKey(c)) window[c] = 0;
        window[c]++;

        if (need.TryGetValue(c, out int target) && window[c] == target)
            formed++;

        while (formed == required)
        {
            int length = right - left + 1;
            if (length < bestLength)
            {
                bestLength = length;
                bestStart = left;
            }

            char remove = s[left++];
            window[remove]--;
            if (need.TryGetValue(remove, out int requiredCount) &&
                window[remove] < requiredCount)
                formed--;
        }
    }

    return bestLength == int.MaxValue ? "" : s.Substring(bestStart, bestLength);
}
~~~

## 23. Is Subsequence — #392 | O(n)
~~~csharp
public bool IsSubsequence(string s, string t)
{
    int i = 0;
    for (int j = 0; j < t.Length && i < s.Length; j++)
        if (s[i] == t[j]) i++;
    return i == s.Length;
}
~~~

## 24. Remove Adjacent Duplicates — #1047 | O(n)
~~~csharp
public string RemoveDuplicates(string s)
{
    var stack = new StringBuilder();
    foreach (char c in s)
    {
        if (stack.Length > 0 && stack[stack.Length - 1] == c)
            stack.Length--;
        else
            stack.Append(c);
    }
    return stack.ToString();
}
~~~

## 25. Backspace String Compare — #844 | O(n), O(1)
~~~csharp
public bool BackspaceCompare(string s, string t)
{
    int PreviousValid(string value, int index)
    {
        int skip = 0;
        while (index >= 0)
        {
            if (value[index] == '#') skip++;
            else if (skip > 0) skip--;
            else break;
            index--;
        }
        return index;
    }

    int i = s.Length - 1, j = t.Length - 1;
    while (i >= 0 || j >= 0)
    {
        i = PreviousValid(s, i);
        j = PreviousValid(t, j);
        if (i < 0 || j < 0) return i == j;
        if (s[i] != t[j]) return false;
        i--;
        j--;
    }
    return true;
}
~~~
