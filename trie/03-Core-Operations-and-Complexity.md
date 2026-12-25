# 03 — Core Trie Operations and Complexity

## 1. Insert

For every character:
1. Check whether the current node has that child.
2. Create the child if it does not exist.
3. Move to the child.
4. Mark the final node as a complete word.

~~~csharp
public void Insert(string word)
{
    Node node = root;

    foreach (char ch in word)
    {
        if (!node.Children.ContainsKey(ch))
            node.Children[ch] = new Node();

        node = node.Children[ch];
    }

    node.IsWord = true;
}
~~~

## 2. Exact Search

Search follows all characters. Return true only if the final node exists and `IsWord` is true.
~~~csharp
public bool Search(string word)
{
    Node node = root;

    foreach (char ch in word)
    {
        if (!node.Children.TryGetValue(ch, out Node next))
            return false;

        node = next;
    }

    return node.IsWord;
}
~~~

## 3. Prefix Search

Prefix search follows the prefix characters but does not require a terminal marker.
~~~csharp
public bool StartsWith(string prefix)
{
    Node node = root;

    foreach (char ch in prefix)
    {
        if (!node.Children.TryGetValue(ch, out Node next))
            return false;

        node = next;
    }

    return true;
}
~~~

## 4. Search for a prefix node

This helper is useful for autocomplete, prefix scores and suggestions.
~~~csharp
private Node FindNode(string prefix)
{
    Node node = root;

    foreach (char ch in prefix)
    {
        if (!node.Children.TryGetValue(ch, out Node next))
            return null;

        node = next;
    }

    return node;
}
~~~

## 5. Complexity analysis

Let L be the query length, A the alphabet size and T the total number of inserted characters.

| Operation | Time | Extra space |
|---|---:|---:|
| Insert | O(L) expected | O(L) new nodes worst case |
| Search | O(L) expected | O(1) iterative |
| StartsWith | O(L) expected | O(1) iterative |
| Find prefix node | O(L) expected | O(1) iterative |
| DFS all words below prefix | O(number of visited nodes + output) | O(depth) recursion |

The expected-time qualification applies to dictionary operations. With a fixed child array, each edge lookup is worst-case O(1).

## 6. Dry run

Insert `car`, then `care`:
- Insert c → a → r; mark r as terminal.
- Insert c → a → r; reuse existing nodes.
- Add e below r; mark e as terminal.

Results:
- Search(`car`) = true.
- Search(`care`) = true.
- Search(`ca`) = false.
- StartsWith(`ca`) = true.
- StartsWith(`caref`) = false.

## 7. Empty string behavior

A standard trie can represent an empty string by marking the root as terminal:
- Insert empty string: `root.IsWord = true`.
- Search empty string: returns `root.IsWord`.
- StartsWith empty string: normally returns true because the root is the starting node.

Follow the exact problem's constraints if empty strings are excluded.

## 8. Interview explanation

“A trie stores strings character by character. Each node contains outgoing character edges and a terminal marker. Insert, exact search and prefix search take time proportional to the length of the string, rather than the number of stored words.”
