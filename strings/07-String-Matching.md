# 07 — String Matching: Naive Search, KMP and LPS

## 1. Goal
Given text and pattern, return the first index where pattern occurs in text, or -1 if absent.

## 2. Naive approach
Try every possible starting index and compare characters. Worst-case O(n*m) time, O(1) extra space.

## 3. KMP idea
Knuth-Morris-Pratt avoids rechecking characters already known to match. It preprocesses the pattern into an LPS array.

LPS = Longest Proper Prefix which is also a Suffix.

LPS[i] is the length of the longest proper prefix of pattern[0..i] that is also a suffix of pattern[0..i].

## 4. Build LPS
~~~csharp
private int[] BuildLps(string pattern)
{
    int[] lps = new int[pattern.Length];
    int length = 0, i = 1;

    while (i < pattern.Length)
    {
        if (pattern[i] == pattern[length])
        {
            lps[i++] = ++length;
        }
        else if (length > 0)
        {
            length = lps[length - 1];
        }
        else
        {
            lps[i++] = 0;
        }
    }
    return lps;
}
~~~

## 5. KMP search
~~~csharp
public int StrStr(string text, string pattern)
{
    if (pattern.Length == 0) return 0;
    int[] lps = BuildLps(pattern);
    int i = 0, j = 0;

    while (i < text.Length)
    {
        if (text[i] == pattern[j])
        {
            i++;
            j++;
            if (j == pattern.Length) return i - j;
        }
        else if (j > 0)
            j = lps[j - 1];
        else
            i++;
    }
    return -1;
}
~~~

## 6. Complexity
- LPS construction: O(m).
- Text scan: O(n).
- Total: O(n+m) time and O(m) extra space.

## 7. Other approaches
- Rabin-Karp: rolling hash.
- Z algorithm: longest prefix match at each position.
- IndexOf: convenient built-in search, but not a replacement when asked to implement the algorithm.

## 8. KMP mistakes
- Falling back to lps[j] instead of lps[j-1].
- Forgetting the empty-pattern case.
- Incrementing i on every mismatch even when j > 0.
- Returning i instead of i-j after a complete match.
