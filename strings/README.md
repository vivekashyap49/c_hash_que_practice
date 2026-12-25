# Strings — C# DSA Roadmap

## C# essentials
Strings are immutable. Use s.Length, s[i], Substring, StringComparison.Ordinal, char.IsLetterOrDigit and StringBuilder. Use int[26] only when the input is guaranteed lowercase a-z. For Unicode/general characters, use Dictionary<char,int> or appropriate text-element handling.

## Patterns
- Frequency map: anagram, ransom note, first unique character.
- Two pointers: palindrome, reverse, compare ends.
- Sliding window: longest unique substring, permutation, minimum window.
- Expand around center: palindromic substring.
- KMP: linear-time pattern matching.
- Stack/recursion: decode nested strings.
- DP: word break, edit distance, distinct subsequences.

## P0
1. [Valid Anagram #242](https://leetcode.com/problems/valid-anagram/)
2. [Valid Palindrome #125](https://leetcode.com/problems/valid-palindrome/)
3. [Reverse String #344](https://leetcode.com/problems/reverse-string/)
4. [Longest Common Prefix #14](https://leetcode.com/problems/longest-common-prefix/)
5. [First Unique Character #387](https://leetcode.com/problems/first-unique-character-in-a-string/)
6. [Ransom Note #383](https://leetcode.com/problems/ransom-note/)
7. [Isomorphic Strings #205](https://leetcode.com/problems/isomorphic-strings/)
8. [Group Anagrams #49](https://leetcode.com/problems/group-anagrams/)
9. [Longest Substring Without Repeating #3](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
10. [Longest Palindromic Substring #5](https://leetcode.com/problems/longest-palindromic-substring/)
11. [Valid Parentheses #20](https://leetcode.com/problems/valid-parentheses/)
12. [String Compression #443](https://leetcode.com/problems/string-compression/)

## P1
13. [Reverse Words #151](https://leetcode.com/problems/reverse-words-in-a-string/)
14. [Permutation in String #567](https://leetcode.com/problems/permutation-in-string/)
15. [Find All Anagrams #438](https://leetcode.com/problems/find-all-anagrams-in-a-string/)
16. [Longest Repeating Character Replacement #424](https://leetcode.com/problems/longest-repeating-character-replacement/)
17. [Palindromic Substrings #647](https://leetcode.com/problems/palindromic-substrings/)
18. [Find Index of First Occurrence #28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)
19. [String to Integer #8](https://leetcode.com/problems/string-to-integer-atoi/)
20. [Add Strings #415](https://leetcode.com/problems/add-strings/)
21. [Decode String #394](https://leetcode.com/problems/decode-string/)

## P2
22. [Minimum Window Substring #76](https://leetcode.com/problems/minimum-window-substring/)
23. [Edit Distance #72](https://leetcode.com/problems/edit-distance/)
24. [Word Break #139](https://leetcode.com/problems/word-break/)
25. [Distinct Subsequences #115](https://leetcode.com/problems/distinct-subsequences/)
26. [Regular Expression Matching #10](https://leetcode.com/problems/regular-expression-matching/)
27. [Wildcard Matching #44](https://leetcode.com/problems/wildcard-matching/)
28. [Text Justification #68](https://leetcode.com/problems/text-justification/)
29. [Longest Happy Prefix #1392](https://leetcode.com/problems/longest-happy-prefix/)

## Practice checklist
For each problem, write brute force, optimized pattern, invariant, complexity and 3 edge cases. Check empty input, one char, repeated chars, case sensitivity, spaces and punctuation. Do not assume a sliding window works until you prove the left boundary moves monotonically.

See [02-P0-Solutions.md](02-P0-Solutions.md) for C# implementations.
