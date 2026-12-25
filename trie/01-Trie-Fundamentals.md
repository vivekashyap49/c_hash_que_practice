# 01 — Trie Fundamentals

## 1. What is a Trie?
A Trie (pronounced “try”) is a tree-like data structure used to store strings by their prefixes. Each edge represents a character, and each node represents the prefix formed along the path from the root.

Words with the same starting characters share nodes.

Example words: `cat`, `car`, `care`, `dog`.

- `ca` is a shared prefix of cat, car and care.
- The node for `car` is both a complete word and a prefix of `care`.
- A terminal marker distinguishes a complete word from a prefix only.

## 2. Why use a Trie?
A normal list may need to inspect many strings for a prefix query. A trie follows one edge per character.

Useful for:
- Insert and search words.
- Prefix lookup.
- Autocomplete and search suggestions.
- Dictionary matching with wildcards.
- Word search on a board.
- Prefix scoring and counting.
- Maximum XOR using a binary trie.

## 3. Basic structure

~~~text
(root)
 ├── c
 │    └── a
 │         ├── t*
 │         └── r*
 │              └── e*
 └── d
      └── o
           └── g*
~~~

`*` means that the node marks the end of a complete word.

## 4. Trie terminology

| Term | Meaning |
|---|---|
| Root | Empty starting node |
| Child | Node reached by one character edge |
| Prefix | Starting part of a word |
| Terminal / IsWord | Marks a complete inserted word |
| Path | Sequence of edges from root |
| Node degree | Number of child nodes |
| Word depth | Number of characters from root |

## 5. Core idea: path vs complete word

Suppose only `apple` is inserted:
- `StartsWith("app")` returns true.
- `Search("app")` returns false.
- `Search("apple")` returns true.

The path for `app` exists, but it is not marked as a complete word.

## 6. Trie vs HashSet vs Sorted Array

| Data structure | Exact word search | Prefix search | Ordered suggestions |
|---|---:|---:|---:|
| HashSet | Expected O(1) | Usually O(total words) | No |
| Sorted array/list | O(log N) lookup | O(log N + output) with bounds | Yes |
| Trie | O(L) | O(L) | Yes, with ordered traversal |

A trie is not always the best choice. For a small fixed dictionary with only exact lookups, a HashSet may be simpler and more memory-efficient.

## 7. Complexity

Let L be the string length and T be the total number of characters inserted:
- Insert: O(L) expected.
- Search: O(L) expected.
- StartsWith: O(L) expected.
- Space: O(T) nodes in the worst case.

With a fixed `TrieNode[26]`, each child lookup is O(1), but each node reserves 26 references even when most are unused. A dictionary uses space for only present edges but has hashing overhead.

## 8. Important interview questions

1. Why do we need an end-of-word flag?
2. Can one trie node represent the end of one word and a prefix of another?
3. What is the time complexity of inserting a word?
4. When would a HashSet be better?
5. What changes when the alphabet is not limited to lowercase English letters?
6. Why can a trie consume more memory than a HashSet?
