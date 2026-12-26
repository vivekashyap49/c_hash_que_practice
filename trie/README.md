# Trie — C# DSA Mastery

A complete C# Trie module covering fundamentals, prefix counts, wildcard search, autocomplete, reversed and binary tries, Trie + DP, backtracking and 40 curated practice problems.

## Learning path

1. [Complete Trie study guide](00-Complete-Study-Guide.md)
2. [Trie fundamentals and terminology](01-Trie-Fundamentals.md)
3. [C# node design and implementations](02-CSharp-Trie-Implementations.md)
4. [Insert, search, prefix search and complexity](03-Core-Operations-and-Complexity.md)
5. [Delete, duplicate words and prefix counts](04-Delete-and-Prefix-Counts.md)
6. [Wildcard search and dictionary matching](05-Wildcard-and-Magic-Dictionary.md)
7. [Autocomplete and search suggestions](06-Autocomplete-and-Suggestions.md)
8. [Binary Trie and maximum XOR](07-Binary-Trie-and-XOR.md)
9. [40 must-do Trie questions](08-40-Must-Do-Trie-Questions.md)
10. [P0 C# solutions](09-P0-Solutions.md)
11. [P1 C# solutions](10-P1-Solutions.md)
12. [P2 and advanced C# solutions](11-P2-Advanced-Solutions.md)
13. [PRA / IPA-style practice](12-PRA-IPA-Practice.md)
14. [Mock tests and MCQs](13-Mock-Tests-and-MCQs.md)
15. [Revision cheat sheet and C# pitfalls](14-Revision-and-Pitfalls.md)
16. [P3 additional solutions](15-P3-Additional-Solutions.md)

## What to learn first

- Start with the [complete study guide](00-Complete-Study-Guide.md) if Trie is new to you.
- Understand why a Trie shares common prefixes.
- Implement a node using Dictionary<char, TrieNode> first.
- Master Insert, Search and StartsWith.
- Learn terminal markers: a path existing does not necessarily mean a complete word exists.
- Practise prefix counts, deletion and wildcard search.
- Learn binary tries only after ordinary tries are clear.

## Complexity notation

Let L be the queried word length, A the alphabet size, W the number of wildcard positions, N the number of inserted words and B the fixed number of bits in an integer.

| Operation | Typical complexity |
|---|---:|
| Insert / search / prefix search | O(L) expected with dictionary children |
| Search with W wildcards | O(A^W) worst case; pruned by existing edges |
| Delete | O(L) expected |
| Prefix score query | O(L) |
| Binary trie insert / query | O(B) |
| Trie storage | O(total number of inserted characters) nodes worst case |

## C# assessment reminder

- Match the exact class and method signatures in the question.
- Use Dictionary<char, TrieNode> for a flexible character set.
- Use TrieNode[26] only when the input is guaranteed to be lowercase English letters.
- Set IsWord = true only at the end of a complete word.
- Handle empty strings and duplicate insertions according to the problem statement.
- Use StringComparer.Ordinal when lexicographical ordering is required.
- Check the target .NET runtime before using newer APIs.

## Scope

This is a curated placement-oriented learning module, not an official TCS question bank or a guarantee of exact assessment questions. The P3 file adds selected solutions for gaps in the original list and four new implementation exercises. Some hard questions, including #3292 and #2977, are intentionally presented as advanced architecture practice rather than beginner copy-paste code.
