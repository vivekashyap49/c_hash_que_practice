# 08 — 40 Must-Do Trie Questions

A curated question bank for C# DSA practice. The priority is a learning sequence, not a prediction of exact TCS assessment questions.

## P0 — Build the foundation (1–10)

| # | Problem | Main pattern |
|---:|---|---|
| 1 | [Implement Trie / Prefix Tree #208](https://leetcode.com/problems/implement-trie-prefix-tree/) | Insert, search, prefix |
| 2 | [Design Add and Search Words #211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Wildcard DFS |
| 3 | [Replace Words #648](https://leetcode.com/problems/replace-words/) | Shortest root prefix |
| 4 | [Implement Magic Dictionary #676](https://leetcode.com/problems/implement-magic-dictionary/) | Exactly one mismatch |
| 5 | [Map Sum Pairs #677](https://leetcode.com/problems/map-sum-pairs/) | Prefix sum |
| 6 | [Longest Word in Dictionary #720](https://leetcode.com/problems/longest-word-in-dictionary/) | Terminal-prefix DFS |
| 7 | [Search Suggestions System #1268](https://leetcode.com/problems/search-suggestions-system/) | Autocomplete |
| 8 | [Sum of Prefix Scores of Strings #2416](https://leetcode.com/problems/sum-of-prefix-scores-of-strings/) | Pass counts |
| 9 | [Find the Length of the Longest Common Prefix #3043](https://leetcode.com/problems/find-the-length-of-the-longest-common-prefix/) | Digit trie |
| 10 | [Remove Sub-Folders from the Filesystem #1233](https://leetcode.com/problems/remove-sub-folders-from-the-filesystem/) | Path-prefix trie |

## P1 — Common interview patterns (11–25)

| # | Problem | Main pattern |
|---:|---|---|
| 11 | [Word Search II #212](https://leetcode.com/problems/word-search-ii/) | Trie + backtracking |
| 12 | [Maximum XOR of Two Numbers in an Array #421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | Binary trie |
| 13 | [Maximum XOR With an Element From Array #1707](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) | Offline queries + binary trie |
| 14 | [Prefix and Suffix Search #745](https://leetcode.com/problems/prefix-and-suffix-search/) | Combined prefix/suffix trie |
| 15 | [Short Encoding of Words #820](https://leetcode.com/problems/short-encoding-of-words/) | Reversed trie |
| 16 | [Concatenated Words #472](https://leetcode.com/problems/concatenated-words/) | Trie + DP |
| 17 | [Stream of Characters #1032](https://leetcode.com/problems/stream-of-characters/) | Reversed trie |
| 18 | [Word Break #139](https://leetcode.com/problems/word-break/) | Trie + DP |
| 19 | [Word Break II #140](https://leetcode.com/problems/word-break-ii/) | Trie + memoized DFS |
| 20 | [Longest Common Prefix #14](https://leetcode.com/problems/longest-common-prefix/) | Prefix path |
| 21 | [Palindrome Pairs #336](https://leetcode.com/problems/palindrome-pairs/) | Reversed trie |
| 22 | [Design Search Autocomplete System #642](https://leetcode.com/problems/design-search-autocomplete-system/) | Ranked suggestions |
| 23 | [Design File System #1166](https://leetcode.com/problems/design-file-system/) | Path trie |
| 24 | [Count Pairs With XOR in a Range #1803](https://leetcode.com/problems/count-pairs-with-xor-in-a-range/) | Binary trie + counts |
| 25 | [Longest Word With All Prefixes #1858](https://leetcode.com/problems/longest-word-with-all-prefixes/) | Prefix-terminal traversal |

## P2 — Advanced / stretch (26–35)

| # | Problem | Main pattern |
|---:|---|---|
| 26 | [Maximum Genetic Difference Query #1938](https://leetcode.com/problems/maximum-genetic-difference-query/) | Tree DFS + binary trie |
| 27 | [Delete Duplicate Folders in System #1948](https://leetcode.com/problems/delete-duplicate-folders-in-system/) | Trie serialization |
| 28 | [Word Squares #425](https://leetcode.com/problems/word-squares/) | Trie + backtracking |
| 29 | [Count Prefix and Suffix Pairs II #3045](https://leetcode.com/problems/count-prefix-and-suffix-pairs-ii/) | Paired-character trie |
| 30 | [Extra Characters in a String #2707](https://leetcode.com/problems/extra-characters-in-a-string/) | Trie + DP |
| 31 | [Minimum Number of Valid Strings to Form Target I #3291](https://leetcode.com/problems/minimum-number-of-valid-strings-to-form-target-i/) | Trie + DP |
| 32 | [Minimum Number of Valid Strings to Form Target II #3292](https://leetcode.com/problems/minimum-number-of-valid-strings-to-form-target-ii/) | Trie / string matching |
| 33 | [Longest Common Suffix Queries #3093](https://leetcode.com/problems/longest-common-suffix-queries/) | Reversed trie |
| 34 | [Count Prefix and Suffix Pairs I #3042](https://leetcode.com/problems/count-prefix-and-suffix-pairs-i/) | Prefix/suffix matching |
| 35 | [Lexicographical Numbers #386](https://leetcode.com/problems/lexicographical-numbers/) | Digit-prefix DFS / implicit trie |

## P3 — Additional practice (36–40)

| # | Problem | Main pattern |
|---:|---|---|
| 36 | [Implement Trie II / Prefix Tree #1804](https://leetcode.com/problems/implement-trie-ii-prefix-tree/) | PassCount, EndCount and erase |
| 37 | [Design In-Memory File System #588](https://leetcode.com/problems/design-in-memory-file-system/) | Path-component Trie |
| 38 | [Length of the Longest Valid Substring #2781](https://leetcode.com/problems/length-of-the-longest-valid-substring/) | Reversed Trie + sliding window |
| 39 | [Count Words With a Given Prefix #2185](https://leetcode.com/problems/counting-words-with-a-given-prefix/) | Prefix counts |
| 40 | [Minimum Cost to Convert String II #2977](https://leetcode.com/problems/minimum-cost-to-convert-string-ii/) | Trie + shortest paths + DP |

P3 selected C# implementations and advanced notes are in [15-P3-Additional-Solutions.md](15-P3-Additional-Solutions.md).

## How to practise

1. Implement a basic Trie from memory before solving #208.
2. Solve P0 in order.
3. For every problem, identify the exact node state required: terminal flag, count, sum, best index or bit children.
4. Explain why a normal HashSet or sorting is not enough, or why it may be simpler.
5. Dry-run at least one prefix shared by multiple words.
6. Test duplicates, empty input, a word that is only a prefix, and a word that is both terminal and a prefix.
7. Move to binary tries only after character tries are comfortable.

## Priority note

Do not attempt all 35 in one sitting. Complete P0 first, then select P1 based on the patterns you need to strengthen. P2 is stretch practice.


## P3 priority note

Problems 36–39 are useful extensions. Problem 40 is a hard stretch problem; understand the architecture before attempting implementation. The question bank is a study sequence, not a prediction of exact TCS assessment questions.
