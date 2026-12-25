# Trie — C# DSA Mastery

A complete topic-wise module for learning prefix trees in C#. It covers ordinary word tries, prefix counts, wildcard search, autocomplete, binary tries for XOR, problem patterns and assessment practice.

## Learning path

1. [Trie fundamentals and terminology](01-Trie-Fundamentals.md)
2. [C# node design and implementations](02-CSharp-Trie-Implementations.md)
3. [Insert, search, prefix search and complexity](03-Core-Operations-and-Complexity.md)
4. [Delete, duplicate words and prefix counts](04-Delete-and-Prefix-Counts.md)
5. [Wildcard search and dictionary matching](05-Wildcard-and-Magic-Dictionary.md)
6. [Autocomplete and search suggestions](06-Autocomplete-and-Suggestions.md)
7. [Binary Trie and maximum XOR](07-Binary-Trie-and-XOR.md)
8. [35 must-do Trie questions](08-35-Must-Do-Trie-Questions.md)
9. [P0 C# solutions](09-P0-Solutions.md)
10. [P1 C# solutions](10-P1-Solutions.md)
11. [P2 and advanced C# solutions](11-P2-Advanced-Solutions.md)
12. [PRA / IPA-style practice](12-PRA-IPA-Practice.md)
13. [Mock tests and MCQs](13-Mock-Tests-and-MCQs.md)
14. [Revision cheat sheet and C# pitfalls](14-Revision-and-Pitfalls.md)

## What to learn first

- Understand why a trie shares common prefixes.
- Implement a node using a `Dictionary<char, TrieNode>` first.
- Master `Insert`, `Search` and `StartsWith`.
- Learn terminal markers: a path existing does not necessarily mean a complete word exists.
- Practise prefix counts, deletion and wildcard search.
- Learn binary tries only after ordinary tries are clear.

## Complexity notation

Let L be the queried word length, A the alphabet size, N the number of inserted words and B the fixed number of bits in an integer.

| Operation | Typical complexity |
|---|---:|
| Insert / search / prefix search | O(L) expected with dictionary children |
| Search with one wildcard | O(A^L) worst case; usually pruned by existing edges |
| Delete | O(L) expected |
| Prefix score query | O(L) |
| Binary trie insert / query | O(B) |
| Trie storage | O(total number of inserted characters) nodes worst case |

## C# assessment reminder

- Match the exact class and method signatures in the question.
- Use `Dictionary<char, TrieNode>` for a flexible character set.
- Use `TrieNode[26]` only when the input is guaranteed to be lowercase English letters.
- Set `IsWord = true` only at the end of a complete word.
- Handle empty strings and duplicate insertions according to the problem statement.
- Check the target .NET runtime before using newer APIs.

## Scope

This is a curated placement-oriented learning module, not an official TCS question bank or a guarantee of exact assessment questions.
