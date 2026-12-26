# 14 — Trie Revision Cheat Sheet and C# Pitfalls

## Core node templates

### Lowercase English alphabet
~~~csharp
class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~

### Flexible character set
~~~csharp
class Node
{
    public Dictionary<char, Node> Children =
        new Dictionary<char, Node>();
    public bool IsWord;
}
~~~

### Binary trie
~~~csharp
class Node
{
    public Node[] Children = new Node[2];
}
~~~

## Core operations

| Operation | Logic |
|---|---|
| Insert | Follow/create each character child; mark terminal |
| Search | Follow all characters; return terminal flag |
| StartsWith | Return whether the prefix path exists |
| Delete | Unmark terminal; prune only unused nodes |
| Prefix count | Read PassCount at the prefix node |
| Exact count | Read EndCount at the final node |
| Wildcard | DFS over possible children |
| Autocomplete | DFS below the prefix node |
| Prefix score | Sum pass counts along the word path |
| Maximum XOR | Greedily choose the opposite bit from MSB |

## Pattern recognition

| Problem clue | Trie technique |
|---|---|
| Many words share prefixes | Standard character trie |
| Search has a wildcard | Trie + DFS |
| Need shortest root replacement | Stop at first terminal prefix |
| Need count of words per prefix | PassCount |
| Need updateable prefix sum | Node sum + key value difference |
| Need top suggestions | Sorted insert + top-k list at each node |
| Need suffix matching | Reversed trie |
| Need stream suffix matching | Reversed trie + recent character buffer |
| Need max XOR | Binary trie |
| Need max XOR with threshold | Offline sort + binary trie |
| Need split target into dictionary pieces | Trie + DP |
| Need board word search | Trie + DFS/backtracking + pruning |

## Complexity

Let L be word length, T total inserted characters, A alphabet size, B bit width.

| Operation | Typical time |
|---|---:|
| Insert / Search / StartsWith | O(L) |
| Delete | O(L) |
| Wildcard search | O(number of trie states visited), worst-case branching |
| Prefix score | O(L) |
| Binary trie insert/query | O(B) |
| Trie space | O(T) nodes worst case |

## C# pitfalls

1. **Wrong alphabet assumption:** Do not use ch - 'a' unless lowercase input is guaranteed.
2. **Missing terminal flag:** A path existing does not prove that the word exists.
3. **Shared-prefix deletion:** Do not remove a node that is terminal or has children.
4. **Duplicate insertions:** Decide whether the trie is a set or a multiset.
5. **Prefix counts:** Increment root and every node on the inserted path consistently.
6. **Wildcard search:** Explore all existing children only where the wildcard occurs.
7. **Autocomplete order:** Dictionary iteration is not a reliable lexicographic order; sort child keys or use an ordered array.
8. **Binary trie width:** Derive the highest bit from constraints; use uint if the sign bit matters.
9. **Empty string:** It is represented by the root's terminal flag.
10. **Recursion depth:** Very long words may cause deep recursion; use iterative traversal where possible.
11. **Memory:** An array of 26 children allocates many unused references; use dictionaries for sparse alphabets.
12. **String allocation:** Avoid repeated Substring calls in inner loops when constraints are large.

## Last-minute revision

- Insert = create path.
- Search = path + terminal.
- Prefix = path only.
- Delete = unmark + safe pruning.
- PassCount = words passing through node.
- EndCount = words ending at node.
- Reverse trie = suffix query.
- Binary trie = integer bit query.
- Trie + DP = dictionary segmentation.
- Trie + DFS = wildcard or board search.

## Before submitting on HackerRank

- Confirm whether the platform expects a complete Program/Main or only a class method.
- Copy the exact method signature.
- Include required namespaces such as System and System.Collections.Generic.
- Check the runtime before using Array.Fill or newer language features.
- Test a missing word, a word that is only a prefix, a terminal word with children, duplicates and empty input if allowed.


## P3 pattern reminders

| Requirement | Technique |
|---|---|
| Find concatenated palindrome pairs | Reversed Trie + palindrome checks |
| Keep top autocomplete results | Top-k cache at each prefix |
| Query ancestors while traversing a tree | Counted binary Trie + enter/exit DFS |
| Detect duplicate folder structures | Canonical child signatures + frequency |
| Lexicographical integer order | Implicit decimal prefix tree |
| Prefix and suffix in the same word pair | Paired-character Trie or direct baseline |
| Delete duplicates safely | PassCount + bottom-up pruning |
| File paths and content | Trie keyed by path components |
| Forbidden substrings | Reversed Trie + sliding window |
| Count matching prefixes | PassCount |

## Additional C# checks

- Use StringComparer.Ordinal for deterministic lexicographical ordering.
- Use StringComparison.Ordinal for exact prefix/suffix comparisons.
- Sort or use an ordered child map when output order is required.
- Update a sentence's frequency before re-sorting cached autocomplete suggestions.
- Keep a binary Trie count consistent on both insertion and removal.
- Intern recursive folder signatures into integer IDs to avoid quadratic string copying.
- Prefer iterative DFS for a very deep parent tree.
- Use StringBuilder for repeated file-content appends.
- Test a word that is both terminal and a prefix, duplicate words, empty prefix, missing paths and removal of the last word using a branch.
