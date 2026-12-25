# 13 — String Mock Tests (C#)

Attempt without opening the answer key. Suggested time: 20–25 minutes per set.

## Test 1 — Fundamentals
1. What is printed?
~~~csharp
string s = "code";
s.ToUpper();
Console.WriteLine(s);
~~~
2. What is the last valid index of a string of length 8?
3. Is string mutable or immutable?
4. Which class is preferred for repeated appends?
5. What does Substring(2, 3) mean?
6. What does RemoveEmptyEntries do in Split?
7. Which method parses an integer without throwing for invalid input?
8. Complexity of traversing n characters?
9. Can s[0] be accessed if s is empty?
10. Is == case-sensitive?

## Test 2 — Patterns
1. Pattern for Valid Anagram?
2. Pattern for Longest Substring Without Repeating?
3. Pattern for Longest Palindromic Substring?
4. What does LPS mean in KMP?
5. Why use two maps for Isomorphic Strings?
6. Window length in Permutation in String?
7. What should Minimum Window Substring return if no valid window exists?
8. Does a subsequence need to be contiguous?
9. Which data structure helps decode nested repetition?
10. Why can int[26] fail for arbitrary Unicode input?

## Test 3 — Coding
1. Reverse a string.
2. Return the first non-repeating character index.
3. Check whether two strings are anagrams.
4. Find the longest substring without repeated characters.
5. Count palindromic substrings.

## Answer key — Test 1
1. code
2. 7
3. Immutable
4. StringBuilder
5. Start at index 2 and take 3 characters
6. Removes empty entries created by repeated delimiters
7. int.TryParse
8. O(n)
9. No
10. Yes

## Answer key — Test 2
1. Frequency counting
2. Variable sliding window with last-seen indices
3. Expand around center
4. Longest Proper Prefix which is also a Suffix
5. To enforce one-to-one mapping in both directions
6. Exactly pattern.Length
7. Empty string
8. No; order matters but gaps are allowed
9. Stack
10. The input alphabet is not restricted to a-z

## Coding evaluation checklist
- Exact method signature and return type.
- Empty and one-character input.
- Duplicate and repeated characters.
- No out-of-range indexing.
- Correct case and punctuation rules.
- Correct time and auxiliary-space complexity.
