# 14 — String DSA Revision Cheat Sheet

## C# essentials
- Length is a property: s.Length.
- Indexing is zero-based: s[0].
- Strings are immutable.
- StringBuilder is mutable.
- ToCharArray creates a mutable char array.
- Use StringComparison.Ordinal for exact comparisons.
- Use int.TryParse for safe numeric parsing.

## Pattern recognition

| Clue | Pattern |
|---|---|
| Same characters and counts | Frequency / Dictionary |
| First unique character | Frequency + second scan |
| One-to-one character mapping | Two dictionaries |
| Compare both ends | Two pointers |
| Longest substring with a condition | Sliding window |
| Fixed-size anagram/permutation | Fixed sliding window |
| Longest/count palindromic substring | Expand around center |
| Nested repetition | Stack |
| Find pattern inside text | KMP / LPS |
| Minimum edits / subsequence count | DP |
| Repeated output construction | StringBuilder |

## Complexity
- Single scan: O(n)
- Sorting characters: O(n log n)
- Two pointers: O(n)
- Sliding window: usually O(n) if both pointers move forward
- Expand around center: O(n^2)
- KMP: O(n+m)
- 2D DP: O(n*m)
- Backtracking: often exponential

## Useful formulas
- Window length = right - left + 1
- KMP fallback = lps[j - 1]
- Anagram = equal character frequencies
- Replacement window valid when windowLength - maxFrequency <= k
- Palindrome centers include odd and even centers.

## C# syntax
~~~csharp
var map = new Dictionary<char, int>();
var set = new HashSet<string>(StringComparer.Ordinal);
var stack = new Stack<char>();
var queue = new Queue<int>();
var sb = new StringBuilder();

map.TryGetValue('a', out int count);
sb.Append('x');
string result = sb.ToString();
~~~

## Before submitting
1. Read constraints.
2. Check empty input.
3. Confirm lowercase-only assumptions.
4. Confirm case sensitivity.
5. Decide whether spaces and punctuation count.
6. Distinguish substring from subsequence.
7. Check integer overflow.
8. Test repeated characters.
9. State complexity.
10. Match the platform signature.
