# 06 — Palindrome Patterns

A palindrome reads the same forward and backward.

## 1. Expand Around Center
A palindrome has an odd center (one character) or an even center (between two characters).

~~~csharp
private int Expand(string s, int left, int right)
{
    while (left >= 0 && right < s.Length && s[left] == s[right])
    {
        left--;
        right++;
    }
    return right - left - 1;
}
~~~

## 2. Longest Palindromic Substring — #5
For every index i, expand from (i,i) and (i,i+1). Keep the longest range. Time O(n^2), extra space O(1).

## 3. Palindromic Substrings — #647
Use the same centers, but count every successful expansion. Time O(n^2), extra space O(1).

## 4. Palindrome Partitioning — #131
Backtracking:
1. Start at index start.
2. Try every possible end index.
3. If s[start..end] is a palindrome, add it to the current path.
4. Recurse from end + 1.
5. Undo the choice before trying the next end.

The number of partitions can be exponential.

## 5. Shortest Palindrome — #214
Use KMP to find the longest palindromic prefix. Reverse the remaining suffix and prepend it to the original string.

## 6. Common mistakes
- Forgetting even-length centers.
- Returning the wrong substring length.
- Confusing substring with subsequence.
- Not copying a mutable path when adding a backtracking answer.
