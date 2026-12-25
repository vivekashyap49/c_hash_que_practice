# 04 — Two Pointers for Strings

## 1. Basic palindrome
~~~csharp
public bool IsSimplePalindrome(string s)
{
    int left = 0, right = s.Length - 1;
    while (left < right)
    {
        if (s[left] != s[right]) return false;
        left++;
        right--;
    }
    return true;
}
~~~
Time O(n), extra space O(1).

## 2. Valid Palindrome — #125
Skip non-alphanumeric characters and compare case-insensitively.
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

## 3. Reverse String — #344
Use two pointers on a char array. Swap the outer characters until the pointers meet. The problem requires modifying the supplied array in place.

## 4. Reverse Words — #151
A simple approach is Split with RemoveEmptyEntries, reverse the word array, then Join with one space. Time O(n), extra space O(n).

## 5. Is Subsequence — #392
~~~csharp
public bool IsSubsequence(string s, string t)
{
    int i = 0;
    for (int j = 0; j < t.Length && i < s.Length; j++)
        if (s[i] == t[j]) i++;
    return i == s.Length;
}
~~~
The subsequence characters must remain in order but do not need to be contiguous.

## 6. Backspace String Compare — #844
Use two pointers from the end. Count backspaces and skip deleted characters without building new strings.

## 7. Good use cases
- Compare from both ends.
- Reverse or skip characters.
- Compare a candidate subsequence with a larger string.
- Process sorted or paired inputs.

## 8. Mistakes
- Accessing s[right] when right is -1.
- Moving a pointer before using its current character.
- Forgetting to skip consecutive punctuation or backspaces.
- Ignoring case-sensitivity requirements.
