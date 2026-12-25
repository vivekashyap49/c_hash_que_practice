# Trie — C# DSA Practice

A trie stores words by shared prefixes. Each edge represents a character; terminal nodes mark complete words.

## P0
[Implement Trie #208](https://leetcode.com/problems/implement-trie-prefix-tree/), [Design Add/Search Words #211](https://leetcode.com/problems/design-add-and-search-words-data-structure/), [Replace Words #648](https://leetcode.com/problems/replace-words/).

## P1
[Longest Word #720](https://leetcode.com/problems/longest-word-in-dictionary/), [Map Sum #677](https://leetcode.com/problems/map-sum-pairs/), [Search Suggestions #1268](https://leetcode.com/problems/search-suggestions-system/).

## P2
[Word Search II #212](https://leetcode.com/problems/word-search-ii/), [Maximum XOR #421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/), [Prefix/Suffix Search #745](https://leetcode.com/problems/prefix-and-suffix-search/).

## C# Trie core
~~~csharp
public class Trie
{
    private class Node
    {
        public Dictionary<char, Node> Children = new Dictionary<char, Node>();
        public bool IsWord;
    }
    private readonly Node root = new Node();

    public void Insert(string word)
    {
        Node node = root;
        foreach (char c in word)
        {
            if (!node.Children.ContainsKey(c)) node.Children[c] = new Node();
            node = node.Children[c];
        }
        node.IsWord = true;
    }

    public bool Search(string word)
    {
        Node node = root;
        foreach (char c in word)
        {
            if (!node.Children.TryGetValue(c, out Node next)) return false;
            node = next;
        }
        return node.IsWord;
    }

    public bool StartsWith(string prefix)
    {
        Node node = root;
        foreach (char c in prefix)
        {
            if (!node.Children.TryGetValue(c, out Node next)) return false;
            node = next;
        }
        return true;
    }
}
~~~
For alphabet size A and word length L, insert/search is O(L).
