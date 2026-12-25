# 16 — Complexity, Edge Cases and Common Mistakes

## Complexity table

| Technique | Time | Extra space |
|---|---:|---:|
| Single scan | O(n) | O(1) |
| Fixed-alphabet frequency | O(n) | O(1) |
| Dictionary frequency | O(n) expected | O(k) |
| Sort characters | O(n log n) | O(n) typical |
| Two pointers | O(n) | O(1) |
| Sliding window | O(n) expected | O(k) |
| Expand around center | O(n^2) | O(1) |
| KMP | O(n+m) | O(m) |
| LCS / Edit Distance | O(n*m) | O(min(n,m)) optimized |
| Backtracking partitions | Exponential | Recursion + output |

## Edge cases
- Empty string.
- One-character string.
- All characters identical.
- All characters distinct.
- Repeated prefix such as "abababab".
- Leading/trailing spaces.
- Multiple consecutive spaces.
- Mixed uppercase/lowercase.
- Punctuation and digits.
- Pattern longer than text.
- Pattern equals text.
- No valid window.
- Entire string is the answer.
- Very long input.
- Numeric overflow.
- Unicode if allowed by the statement.

## Common mistakes
1. Treating string as mutable.
2. Accessing s[0] before checking Length.
3. Using int[26] without an a-z guarantee.
4. Forgetting inclusive window length: right-left+1.
5. Moving left behind the last occurrence.
6. Confusing substring with subsequence.
7. Forgetting even palindrome centers.
8. Incorrect KMP fallback.
9. Using only one map for isomorphic strings.
10. Repeated concatenation in a large loop.
11. Confusing Substring(start,length) with start/end.
12. Ignoring spaces/sign in atoi.
13. Not clamping atoi overflow.
14. Adding a mutable backtracking path without copying it.

## Substring vs subsequence
- Substring: contiguous characters.
- Subsequence: order is preserved, gaps are allowed.

For "abcde", "bcd" is both; "ace" is a subsequence but not a substring.

## Interview explanation format
1. State brute force.
2. Identify repeated work.
3. Select the pattern.
4. Explain the invariant.
5. State time and space complexity.
6. Walk through one example.
7. Test edge cases.
