# 13 — 45 Must-Do Recursion & Backtracking Questions

Priority order is a study plan, not a prediction of exact TCS assessment questions.

## P0 — Core placement patterns (1–15)

| # | Problem | LC | Pattern | Difficulty |
|---:|---|---:|---|---|
| 1 | [Subsets](https://leetcode.com/problems/subsets/) | 78 | Pick / not-pick | Medium |
| 2 | [Subsets II](https://leetcode.com/problems/subsets-ii/) | 90 | Duplicate pruning | Medium |
| 3 | [Permutations](https://leetcode.com/problems/permutations/) | 46 | Used array | Medium |
| 4 | [Permutations II](https://leetcode.com/problems/permutations-ii/) | 47 | Unique permutations | Medium |
| 5 | [Combinations](https://leetcode.com/problems/combinations/) | 77 | Start index | Medium |
| 6 | [Combination Sum](https://leetcode.com/problems/combination-sum/) | 39 | Reuse candidate | Medium |
| 7 | [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | 40 | Single-use + duplicates | Medium |
| 8 | [Combination Sum III](https://leetcode.com/problems/combination-sum-iii/) | 216 | Fixed k and target | Medium |
| 9 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | 22 | Constraint backtracking | Medium |
| 10 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | 17 | Cartesian choices | Medium |
| 11 | [Letter Case Permutation](https://leetcode.com/problems/letter-case-permutation/) | 784 | String branching | Medium |
| 12 | [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | 131 | Partition DFS | Medium |
| 13 | [Restore IP Addresses](https://leetcode.com/problems/restore-ip-addresses/) | 93 | Fixed 4-part split | Medium |
| 14 | [Word Search](https://leetcode.com/problems/word-search/) | 79 | Grid backtracking | Medium |
| 15 | [Non-decreasing Subsequences](https://leetcode.com/problems/non-decreasing-subsequences/) | 491 | Same-depth HashSet | Medium |

## P1 — Strong intermediate coverage (16–30)

| # | Problem | LC | Pattern | Difficulty |
|---:|---|---:|---|---|
| 16 | [N-Queens](https://leetcode.com/problems/n-queens/) | 51 | Column / diagonal constraints | Hard |
| 17 | [N-Queens II](https://leetcode.com/problems/n-queens-ii/) | 52 | Count solutions | Hard |
| 18 | [Sudoku Solver](https://leetcode.com/problems/sudoku-solver/) | 37 | Constraint satisfaction | Hard |
| 19 | [Matchsticks to Square](https://leetcode.com/problems/matchsticks-to-square/) | 473 | Four-bucket pruning | Medium |
| 20 | [Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) | 698 | Bucket backtracking | Medium |
| 21 | [Word Search II](https://leetcode.com/problems/word-search-ii/) | 212 | Trie + grid DFS | Hard |
| 22 | [Unique Paths III](https://leetcode.com/problems/unique-paths-iii/) | 980 | Visit every cell | Hard |
| 23 | [Path with Maximum Gold](https://leetcode.com/problems/path-with-maximum-gold/) | 1219 | Grid path maximum | Medium |
| 24 | [Maximum Length of a Concatenated String with Unique Characters](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/) | 1239 | Bitmask / backtracking | Medium |
| 25 | [Beautiful Arrangement](https://leetcode.com/problems/beautiful-arrangement/) | 526 | Position constraints | Medium |
| 26 | [Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/) | 377 | Memoized recursion | Medium |
| 27 | [Split Array into Fibonacci Sequence](https://leetcode.com/problems/split-array-into-fibonacci-sequence/) | 842 | String parsing + pruning | Medium |
| 28 | [Remove Invalid Parentheses](https://leetcode.com/problems/remove-invalid-parentheses/) | 301 | Minimum-removal search | Hard |
| 29 | [Word Break II](https://leetcode.com/problems/word-break-ii/) | 140 | Memoized segmentation | Hard |
| 30 | [Letter Tile Possibilities](https://leetcode.com/problems/letter-tile-possibilities/) | 1079 | Frequency backtracking | Medium |

## P2 — Advanced / stretch (31–45)

31. [Expression Add Operators](https://leetcode.com/problems/expression-add-operators/) — arithmetic expression DFS.
32. [Maximum Score Words Formed by Letters](https://leetcode.com/problems/maximum-score-words-formed-by-letters/) — resource-constrained search.
33. [Beautiful Subsets](https://leetcode.com/problems/the-number-of-beautiful-subsets/) — subset constraints.
34. [Construct the Lexicographically Largest Valid Sequence](https://leetcode.com/problems/construct-the-lexicographically-largest-valid-sequence/) — placement constraints.
35. [Distribute Repeating Integers](https://leetcode.com/problems/distribute-repeating-integers/) — frequency allocation.
36. [Word Pattern II](https://leetcode.com/problems/word-pattern-ii/) — bijective string mapping.
37. [Word Squares](https://leetcode.com/problems/word-squares/) — Trie + prefix pruning.
38. [Maximum Compatibility Score Sum](https://leetcode.com/problems/maximum-compatibility-score-sum/) — assignment permutations.
39. [Maximum Number of Achievable Transfer Requests](https://leetcode.com/problems/maximum-number-of-achievable-transfer-requests/) — choose/skip with balance.
40. [Number of Ways to Wear Different Hats to Each Other](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/) — bitmask DP.
41. [Binary Watch](https://leetcode.com/problems/binary-watch/) — choose LEDs / combinations.
42. [Lexicographical Numbers](https://leetcode.com/problems/lexicographical-numbers/) — recursive traversal.
43. [Sequential Digits](https://leetcode.com/problems/sequential-digits/) — digit generation.
44. [The k-th Lexicographical String of All Happy Strings of Length n](https://leetcode.com/problems/the-k-th-lexicographical-string-of-all-happy-strings-of-length-n/) — constrained string generation.
45. [Find Unique Binary String](https://leetcode.com/problems/find-unique-binary-string/) — constructive diagonalization / search.

## Solution files
- [P0 solutions — questions 1–15](18-P0-Solutions.md)
- [P1 solutions — questions 16–20](19-P1-Solutions.md)
- [P2 solutions — questions 21–30](20-P2-Solutions.md)
- [P3 solutions — questions 31–45](22-P3-Solutions.md)

## Suggested completion order
Finish P0 first. Then do P1 problems 16–25. Treat P2 as stretch practice after the core patterns are comfortable.
