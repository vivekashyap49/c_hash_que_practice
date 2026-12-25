# 02 — C# Trie Node Design and Implementations

## 1. Dictionary-based node — flexible alphabet

Use this when input can contain arbitrary characters supported by the problem.
~~~csharp
public class TrieNode
{
    public Dictionary<char, TrieNode> Children =
        new Dictionary<char, TrieNode>();

    public bool IsWord;
}
~~~

Advantages:
- Stores only edges that exist.
- Supports uppercase, lowercase, digits and other characters.
- Good default implementation for learning.

## 2. Array-based node — lowercase a to z

Use this only when the input is guaranteed to contain lowercase English letters.
~~~csharp
public class TrieNode
{
    public TrieNode[] Children = new TrieNode[26];
    public bool IsWord;
}
~~~
Map a character with `index = ch - 'a'`.

Advantages:
- Direct O(1) child access.
- No hashing overhead.
- Often faster for a fixed alphabet.

Disadvantage: every node reserves 26 child references.

## 3. Complete basic Trie class — dictionary version

~~~csharp
public class Trie
{
    private class Node
    {
        public Dictionary<char, Node> Children =
            new Dictionary<char, Node>();

        public bool IsWord;
    }

    private readonly Node root = new Node();

    public void Insert(string word)
    {
        Node node = root;

        foreach (char ch in word)
        {
            if (!node.Children.TryGetValue(ch, out Node next))
            {
                next = new Node();
                node.Children[ch] = next;
            }

            node = next;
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
            if (!node.Children.TryGetValue(ch, out Node next))
                return null;

            node = next;
        }

        return node;
    }
}
~~~

## 4. Complete basic Trie class — array version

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

## 5. How to choose

| Input condition | Suggested node |
|---|---|
| Only lowercase a–z | `Node[26]` |
| Lowercase + uppercase | `Dictionary<char, Node>` |
| Arbitrary characters | `Dictionary<char, Node>` |
| Binary values | `Node[2]` |
| Need prefix counts | Add `PassCount` |
| Need duplicate word counts | Add `EndCount` |

## 6. C# syntax to remember

- `Dictionary<char, Node>` stores character-to-child mappings.
- `TryGetValue(key, out value)` checks and retrieves in one operation.
- `readonly` prevents replacing the root reference after construction.
- `node.IsWord = true` marks the final node as a complete word.
- `ch - 'a'` maps lowercase letters to indices 0 through 25.

## 7. Common mistakes

- Using `Children[ch - 'a']` when the input is not guaranteed lowercase.
- Forgetting to set `IsWord`.
- Returning true from Search just because the path exists.
- Recreating the root inside Insert.
- Making the root static when separate Trie objects should be independent.
