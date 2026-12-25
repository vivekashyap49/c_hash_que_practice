# 07 — String Dynamic Programming

String DP commonly uses prefixes of two strings or intervals within one string.

## 1. Edit Distance
State `dp[i][j]` = minimum edits to convert the first i characters of word1 into the first j characters of word2.
- Same last character: copy diagonal.
- Otherwise: 1 + minimum of insert, delete, replace.

~~~csharp
public int MinDistance(string word1, string word2)
{
    int m = word1.Length, n = word2.Length;
    int[,] dp = new int[m + 1, n + 1];

    for (int i = 0; i <= m; i++) dp[i, 0] = i;
    for (int j = 0; j <= n; j++) dp[0, j] = j;

    for (int i = 1; i <= m; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            if (word1[i - 1] == word2[j - 1])
                dp[i, j] = dp[i - 1, j - 1];
            else
                dp[i, j] = 1 + Math.Min(
                    dp[i - 1, j - 1],
                    Math.Min(dp[i - 1, j], dp[i, j - 1]));
        }
    }

    return dp[m, n];
}
~~~
Time O(mn), space O(mn).

## 2. Distinct Subsequences
Count how many subsequences of s equal t. When characters match, use the source character or skip it:
`dp[i][j] = dp[i-1][j-1] + dp[i-1][j]`.
If they do not match, only skip the source character.

For 1D compression, iterate target indices backward so a source character is used only once per update.

## 3. Word Break
`dp[i]` means the prefix s[0..i) can be segmented. For every possible final word, check whether the preceding prefix is reachable and the suffix is in the dictionary.

## 4. Decode Ways
A single digit is valid from '1' to '9'; a two-digit number is valid from 10 to 26. A zero cannot be decoded alone.

## 5. Longest Palindromic Subsequence
For substring s[i..j]:
- Equal endpoints: `2 + dp[i+1][j-1]`.
- Different endpoints: `max(dp[i+1][j], dp[i][j-1])`.

## 6. Palindromic Substrings
Count palindromes by expanding around each odd and even center. This is O(n²) time and O(1) extra space, and is often simpler than a 2D DP table.

## 7. Interleaving String
State `dp[i][j]` says whether the first i chars of s1 and first j chars of s2 form the first i+j chars of s3. Check whether the next character can come from either source string.

## 8. Regular Expression Matching
For '.' and '*':
- '.' matches any one character.
- '*' repeats the preceding pattern element zero or more times.
Use 2D DP; when '*' is seen, consider zero occurrences or one/more occurrences if the preceding pattern element matches.

## 9. Important distinctions
- LCS is not edit distance.
- Subsequence is not substring.
- '*' in the regex problem is not a standalone wildcard; it applies to the preceding pattern character.
- Empty-string base cases often determine whether the recurrence is correct.
