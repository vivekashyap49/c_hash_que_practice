# 00 — Complete Trie Study Guide (C#)

A practical guide to understanding ordinary tries, prefix counts, wildcard matching, autocomplete, reversed tries, binary tries and trie + DP patterns. Read this before solving the question bank.

## 1. What is a Trie?

A Trie (pronounced "try") is a tree that stores keys by their prefixes. Each edge represents one character or bit. A node represents the prefix formed by the path from the root.

Example words: cat, car, care and dog.
- cat, car and care share the path c → a.
- The node for car is terminal and also has a child for e.
- The terminal marker is essential: a path can exist without representing a complete word.

A Trie is useful when many operations depend on prefixes. It is not automatically better than a HashSet or sorted array; choose it when prefix structure is useful.

## 2. Design the node state from the question

| Requirement | Useful node fields |
|---|---|
| Insert / exact search / prefix search | Children, IsWord |
| Duplicate word counts | EndCount |
| Number of words passing through a prefix | PassCount |
| Prefix sum / MapSum | Sum |
| Autocomplete | Children, terminal sentence, top suggestions |
| Best suffix match | Children, BestIndex |
| Binary maximum XOR | Children[2], optional Count |
| File system | Children keyed by path component, IsFile, Content |

Do not add every field to every Trie. Store only what the problem needs.

## 3. Choose the child representation

### Fixed array — lowercase a to z

~~~csharp
class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~

Map a lowercase character with ch - 'a'. This gives direct O(1) child access, but every node reserves 26 references.

### Dictionary — flexible alphabet

~~~csharp
class Node
{
    public Dictionary<char, Node> Children =
        new Dictionary<char, Node>();
    public bool IsWord;
}
~~~

Use this for uppercase, digits or a broader character set. Dictionary operations are expected O(1), with hashing overhead.

## 4. Core operations

~~~csharp
public class Trie
{
    private class Node
    {
        public Node[] Children = new Node[26];
        public bool IsWord;
    }

    private readonly Node root = new Node();

    public void Insert(string word)
    {
        Node node = root;

        foreach (char ch in word)
        {
            int index = ch - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
        }

        node.IsWord = true;
    }

    public bool Search(string word)
    {
        Node node = FindNode(word);
        return node != null && node.IsWord;
    }

    public bool StartsWith(string prefix)
    {
        return FindNode(prefix) != null;
    }

    private Node FindNode(string text)
    {
        Node node = root;

        foreach (char ch in text)
        {
            int index = ch - 'a';

            if (index < 0 || index >= 26 ||
                node.Children[index] == null)
                return null;

            node = node.Children[index];
        }

        return node;
    }
}
~~~

For a word of length L:
- Insert: O(L).
- Search: O(L).
- StartsWith: O(L).
- Iterative extra space per operation: O(1).
- Trie storage: O(total inserted characters) nodes in the worst case.

## 5. Prefix counts and duplicate words

Use two counters:
- PassCount: number of inserted words passing through a node.
- EndCount: number of inserted copies ending at a node.

When inserting a word, increment PassCount at the root and each node on its path; increment EndCount at the final node.

This supports:
- CountWordsEqualTo(word): final node's EndCount.
- CountWordsStartingWith(prefix): prefix node's PassCount.
- Erase(word): decrement counts only if EndCount is positive, then prune nodes whose PassCount becomes zero.

A set-style Trie and a multiset-style Trie are different. Decide which one the problem expects.

## 6. Deletion and shared prefixes

Suppose both car and care are inserted. Deleting car must clear the terminal marker at r but must not delete the r node because care still uses it.

A node can be removed only when:
1. It is no longer terminal.
2. It has no children, or its PassCount is zero in a counted Trie.

## 7. Wildcard search

For a normal character, follow one child. For a wildcard such as dot:
1. Explore every existing child.
2. Advance the pattern index.
3. Stop when one branch succeeds.
4. At the end, require the terminal marker.

Worst-case search can branch exponentially in the number of wildcard positions, but only over existing Trie states.

## 8. Autocomplete and ranking

To list every word under a prefix:
1. Find the prefix node.
2. Run DFS from that node.
3. Maintain the current word in a StringBuilder.
4. Visit children in sorted character order for lexicographic output.

For top-k suggestions, sorting every descendant at query time can be expensive. A common optimization is to store the best k suggestions at each prefix node. When a sentence frequency changes, update its ranking along the sentence path.

## 9. Reversed tries

Reverse each word before insertion. A suffix of the original word becomes a prefix of the reversed word.

Useful for:
- Short Encoding of Words.
- Stream of Characters.
- Longest Common Suffix Queries.
- Palindrome Pairs (with additional palindrome checks).

## 10. Binary Trie and maximum XOR

A binary Trie stores one bit per edge. For a maximum-XOR query:
1. Start at the most significant relevant bit.
2. Prefer the opposite bit because it makes the XOR bit 1.
3. If that branch is absent, follow the matching bit.
4. Continue to the least significant bit.

For B fixed bits, insert and query take O(B). Use a counted Trie when values must be added and removed during DFS or when queries need counts.

## 11. Trie + DP

For Word Break:
- dp[i] means the prefix ending before index i can be formed.
- From every reachable i, walk the Trie along the target string.
- Whenever a terminal node is reached, mark the corresponding endpoint reachable.

For minimum valid prefixes:
- Every non-empty prefix of a dictionary word may be a valid piece.
- From each reachable target index, follow Trie edges and relax the next positions.
- Check constraints carefully: a direct O(targetLength × maximumWordLength) walk may be too slow for a larger variant such as #3292.

For Word Break II, memoize the result from each starting index. The output itself can be exponential, so report output-sensitive complexity.

## 12. Trie + backtracking

Word Search II:
1. Insert all words into one Trie.
2. Start DFS from every board cell.
3. Follow only matching Trie edges.
4. Mark a board cell as visited during the current path.
5. Restore it after recursion.
6. Remove a found word or prune a node when its subtree has no remaining words.

This avoids searching every dictionary word independently.

## 13. Trie + offline queries

For Maximum XOR With an Element From Array:
1. Sort array values.
2. Sort queries by their maximum allowed value.
3. Insert values only when they become eligible.
4. Query the binary Trie and restore original query order.

The Trie represents exactly the currently eligible values.

## 14. Complexity reference

| Pattern | Typical time |
|---|---:|
| Character Trie insert/search/prefix | O(L) |
| Prefix count / MapSum | O(L) |
| Wildcard search | Depends on visited branches; exponential worst case |
| Autocomplete | O(prefix length + visited output subtree) |
| Reversed Trie operation | O(L) |
| Binary Trie insert/query | O(B) |
| Trie + DP | O(N × maximum match length) in the direct version |
| Word Search II | Worst-case exponential board search, reduced by Trie pruning |
| Offline maximum XOR | O((N + Q)B + sorting) |

## 15. Common C# mistakes

1. Using ch - 'a' when the alphabet is not guaranteed to be lowercase.
2. Returning true from Search when the path exists but IsWord is false.
3. Forgetting to mark the final node terminal.
4. Deleting a node shared by a longer word.
5. Decrementing PassCount when the word does not exist.
6. Treating duplicate insertions as one word when multiplicity matters.
7. Assuming Dictionary iteration is lexicographically ordered.
8. Forgetting to restore a board cell after DFS.
9. Querying an empty binary Trie.
10. Using only bits 0–30 when the problem requires the full unsigned 32-bit range.
11. Building giant subtree strings for duplicate-folder detection; intern child signatures into integer IDs instead.
12. Using recursion for a potentially 100,000-node tree without considering stack depth.

## 16. Recommended learning order

- **P0:** Basic Trie, wildcard search, root replacement, Magic Dictionary, MapSum and prefix scores.
- **P1:** Reversed Trie, Trie + DP, suffix matching, binary Trie and autocomplete.
- **P2:** Word Search II, offline XOR, counted binary Trie and advanced target construction.
- **P3:** Palindrome Pairs, genetic difference queries, duplicate-folder serialization, file systems and sliding-window Trie.

For every problem, explain the node state, invariant, transition, stopping condition, time complexity, space complexity and edge cases. Adapt the method to the exact HackerRank/PRA signature.
