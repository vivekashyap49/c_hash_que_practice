# 12 — P2 Advanced String DSA Solutions (C#)

## 41. Word Break — #139 | O(n^2) expected
~~~csharp
public bool WordBreak(string s, IList<string> wordDict)
{
    var words = new HashSet<string>(wordDict, StringComparer.Ordinal);
    bool[] dp = new bool[s.Length + 1];
    dp[0] = true;

    for (int end = 1; end <= s.Length; end++)
        for (int start = 0; start < end; start++)
            if (dp[start] && words.Contains(s.Substring(start, end - start)))
            {
                dp[end] = true;
                break;
            }
    return dp[s.Length];
}
~~~

## 42. Edit Distance — #72 | O(m*n), O(n)
~~~csharp
public int MinDistance(string word1, string word2)
{
    int n = word2.Length;
    int[] dp = new int[n + 1];
    for (int j = 0; j <= n; j++) dp[j] = j;

    for (int i = 1; i <= word1.Length; i++)
    {
        int diagonal = dp[0];
        dp[0] = i;
        for (int j = 1; j <= n; j++)
        {
            int old = dp[j];
            if (word1[i - 1] == word2[j - 1]) dp[j] = diagonal;
            else dp[j] = 1 + Math.Min(diagonal, Math.Min(dp[j], dp[j - 1]));
            diagonal = old;
        }
    }
    return dp[n];
}
~~~

## 43. Longest Common Subsequence — #1143 | O(m*n), O(n)
~~~csharp
public int LongestCommonSubsequence(string a, string b)
{
    int[] dp = new int[b.Length + 1];
    for (int i = 1; i <= a.Length; i++)
    {
        int diagonal = 0;
        for (int j = 1; j <= b.Length; j++)
        {
            int old = dp[j];
            if (a[i - 1] == b[j - 1]) dp[j] = diagonal + 1;
            else dp[j] = Math.Max(dp[j], dp[j - 1]);
            diagonal = old;
        }
    }
    return dp[b.Length];
}
~~~

## 44. Distinct Subsequences — #115 | O(m*n), O(n)
~~~csharp
public int NumDistinct(string s, string t)
{
    long[] dp = new long[t.Length + 1];
    dp[0] = 1;
    foreach (char c in s)
        for (int j = t.Length; j >= 1; j--)
            if (c == t[j - 1]) dp[j] += dp[j - 1];
    return (int)dp[t.Length];
}
~~~
The problem constraints keep the answer within Int32; use a wider intermediate type.

## 45. Regular Expression Matching — #10 | O(m*n)
Supports '.' and '*' with LeetCode semantics.
~~~csharp
public bool IsMatch(string s, string p)
{
    int m = s.Length, n = p.Length;
    bool[,] dp = new bool[m + 1, n + 1];
    dp[0, 0] = true;

    for (int j = 2; j <= n; j++)
        if (p[j - 1] == '*') dp[0, j] = dp[0, j - 2];

    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
        {
            char pc = p[j - 1];
            if (pc == '.' || pc == s[i - 1])
                dp[i, j] = dp[i - 1, j - 1];
            else if (pc == '*' && j >= 2)
            {
                dp[i, j] = dp[i, j - 2];
                char before = p[j - 2];
                if (before == '.' || before == s[i - 1])
                    dp[i, j] |= dp[i - 1, j];
            }
        }
    return dp[m, n];
}
~~~

## 46. Wildcard Matching — #44 | O(m*n), O(n)
~~~csharp
public bool IsMatch(string s, string p)
{
    bool[] dp = new bool[p.Length + 1];
    dp[0] = true;
    for (int j = 1; j <= p.Length; j++)
        dp[j] = dp[j - 1] && p[j - 1] == '*';

    for (int i = 1; i <= s.Length; i++)
    {
        bool diagonal = dp[0];
        dp[0] = false;
        for (int j = 1; j <= p.Length; j++)
        {
            bool old = dp[j];
            if (p[j - 1] == '*') dp[j] = dp[j - 1] || old;
            else if (p[j - 1] == '?' || p[j - 1] == s[i - 1])
                dp[j] = diagonal;
            else dp[j] = false;
            diagonal = old;
        }
    }
    return dp[p.Length];
}
~~~

## 47. Text Justification — #68
~~~csharp
public IList<string> FullJustify(string[] words, int maxWidth)
{
    var answer = new List<string>();
    int i = 0;

    while (i < words.Length)
    {
        int j = i, letters = 0;
        while (j < words.Length &&
               letters + words[j].Length + (j - i) <= maxWidth)
        {
            letters += words[j].Length;
            j++;
        }

        int gaps = j - i - 1;
        var line = new StringBuilder();

        if (j == words.Length || gaps == 0)
        {
            for (int k = i; k < j; k++)
            {
                if (k > i) line.Append(' ');
                line.Append(words[k]);
            }
            line.Append(' ', maxWidth - line.Length);
        }
        else
        {
            int spaces = maxWidth - letters;
            int each = spaces / gaps, extra = spaces % gaps;
            for (int k = i; k < j; k++)
            {
                line.Append(words[k]);
                if (k < j - 1)
                    line.Append(' ', each + (k - i < extra ? 1 : 0));
            }
        }

        answer.Add(line.ToString());
        i = j;
    }
    return answer;
}
~~~

## 48. Shortest Palindrome — #214 | O(n)
Assumption: input alphabet does not contain '#'.
~~~csharp
public string ShortestPalindrome(string s)
{
    string reversed = new string(s.Reverse().ToArray());
    string combined = s + "#" + reversed;
    int[] lps = new int[combined.Length];

    for (int i = 1, len = 0; i < combined.Length;)
    {
        if (combined[i] == combined[len]) lps[i++] = ++len;
        else if (len > 0) len = lps[len - 1];
        else lps[i++] = 0;
    }

    int prefixLength = lps[combined.Length - 1];
    return reversed.Substring(0, s.Length - prefixLength) + s;
}
~~~
Add using System.Linq.

## 49. Palindrome Partitioning — #131 | Exponential output
~~~csharp
public IList<IList<string>> Partition(string s)
{
    var answer = new List<IList<string>>();
    var path = new List<string>();

    bool IsPalindrome(int left, int right)
    {
        while (left < right)
            if (s[left++] != s[right--]) return false;
        return true;
    }

    void Backtrack(int start)
    {
        if (start == s.Length)
        {
            answer.Add(new List<string>(path));
            return;
        }

        for (int end = start; end < s.Length; end++)
        {
            if (!IsPalindrome(start, end)) continue;
            path.Add(s.Substring(start, end - start + 1));
            Backtrack(end + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Backtrack(0);
    return answer;
}
~~~

## 50. Count Substrings Containing All Three Characters — #1358 | O(n)
Assumption: only a, b and c occur.
~~~csharp
public int NumberOfSubstrings(string s)
{
    int[] last = { -1, -1, -1 };
    int answer = 0;

    for (int right = 0; right < s.Length; right++)
    {
        last[s[right] - 'a'] = right;
        int smallest = Math.Min(last[0], Math.Min(last[1], last[2]));
        if (smallest >= 0) answer += smallest + 1;
    }
    return answer;
}
~~~
