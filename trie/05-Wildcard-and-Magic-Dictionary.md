# 05 — Wildcard Search and Magic Dictionary

## 1. Why wildcard search needs DFS
A normal trie follows exactly one child for each character. A wildcard such as `.` can represent any character, so the search may need to explore multiple child branches.

## 2. Design Add and Search Words — LeetCode #211

Rule:
- A normal character follows its matching child.
- A dot explores every existing child.
- At the end, the node must be terminal.

~~~csharp
public class WordDictionary
{
    private class Node
    {
        public Dictionary<char, Node> Children =
            new Dictionary<char, Node>();

        public bool IsWord;
    }

    private readonly Node root = new Node();

    public void AddWord(string word)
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
        return SearchFrom(root, word, 0);
    }

    private bool SearchFrom(Node node, string word, int index)
    {
        if (index == word.Length)
            return node.IsWord;

        char ch = word[index];

        if (ch != '.')
        {
            if (!node.Children.TryGetValue(ch, out Node next))
                return false;

            return SearchFrom(next, word, index + 1);
        }

        foreach (Node child in node.Children.Values)
        {
            if (SearchFrom(child, word, index + 1))
                return true;
        }

        return false;
    }
}
~~~

## 3. Complexity

- AddWord: O(L) expected.
- Search without wildcard: O(L) expected.
- Search with wildcards: worst case O(A^W), where A is alphabet size and W is the number of wildcard positions, bounded by the trie nodes actually visited.
- Recursion stack: O(L).

## 4. Implement Magic Dictionary — LeetCode #676

A query succeeds if it can be changed by exactly one character to match a dictionary word of the same length.

~~~csharp
public class MagicDictionary
{
    private class Node
    {
        public Node[] Children = new Node[26];
        public bool IsWord;
    }

    private readonly Node root = new Node();

    public void BuildDict(string[] dictionary)
    {
        foreach (string word in dictionary)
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
    }

    public bool Search(string searchWord)
    {
        return SearchFrom(root, searchWord, 0, 0);
    }

    private bool SearchFrom(
        Node node, string word, int index, int changes)
    {
        if (changes > 1)
            return false;

        if (index == word.Length)
            return node.IsWord && changes == 1;

        int wanted = word[index] - 'a';

        for (int i = 0; i < 26; i++)
        {
            if (node.Children[i] == null)
                continue;

            int nextChanges = changes + (i == wanted ? 0 : 1);

            if (SearchFrom(
                node.Children[i], word, index + 1, nextChanges))
                return true;
        }

        return false;
    }
}
~~~

## 5. Difference between wildcard and Magic Dictionary

| Feature | Wildcard dictionary | Magic Dictionary |
|---|---|---|
| Query symbol | Dot means any character | No wildcard symbol |
| Matching rule | Match the pattern | Exactly one character must differ |
| Length | Same as pattern length | Same as stored word |
| Search strategy | Branch only at wildcard positions | Branch over possible characters while tracking mismatch count |

## 6. Pitfalls

- Do not accept a prefix as a complete word.
- For Magic Dictionary, zero changes is not a match.
- More than one changed character is not a match.
- Do not allow different word lengths to match.
- Check the alphabet constraints before using a 26-element child array.
