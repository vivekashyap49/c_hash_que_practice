# 06 — Autocomplete and Search Suggestions

## 1. Autocomplete idea
Given a prefix, find all stored words below its trie node. A DFS can enumerate completions. To return suggestions in lexicographic order, visit child characters in sorted order.

## 2. Basic autocomplete with a dictionary trie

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

    public List<string> AutoComplete(string prefix, int limit)
    {
        Node node = root;

        foreach (char ch in prefix)
        {
            if (!node.Children.TryGetValue(ch, out Node next))
                return new List<string>();

            node = next;
        }

        var result = new List<string>();
        var path = new System.Text.StringBuilder(prefix);

        Collect(node, path, result, limit);
        return result;
    }

    private void Collect(
        Node node,
        System.Text.StringBuilder path,
        List<string> result,
        int limit)
    {
        if (result.Count == limit)
            return;

        if (node.IsWord)
            result.Add(path.ToString());

        var keys = new List<char>(node.Children.Keys);
        keys.Sort();

        foreach (char ch in keys)
        {
            path.Append(ch);
            Collect(node.Children[ch], path, result, limit);
            path.Length--;

            if (result.Count == limit)
                return;
        }
    }
}
~~~

## 3. Search Suggestions System — LeetCode #1268

For each typed prefix, return up to three lexicographically smallest products.

A useful optimization:
1. Sort products once.
2. Insert them in sorted order.
3. Store only the first three products at every prefix node.
4. Each query prefix can then return its stored list immediately.

~~~csharp
public class Solution
{
    private class Node
    {
        public Node[] Children = new Node[26];
        public List<string> Suggestions = new List<string>();
    }

    public IList<IList<string>> SuggestedProducts(
        string[] products, string searchWord)
    {
        Array.Sort(products, StringComparer.Ordinal);

        Node root = new Node();

        foreach (string product in products)
        {
            Node node = root;

            foreach (char ch in product)
            {
                int index = ch - 'a';

                if (node.Children[index] == null)
                    node.Children[index] = new Node();

                node = node.Children[index];

                if (node.Suggestions.Count < 3)
                    node.Suggestions.Add(product);
            }
        }

        var answer = new List<IList<string>>();
        Node current = root;
        bool pathExists = true;

        foreach (char ch in searchWord)
        {
            if (pathExists)
            {
                int index = ch - 'a';
                current = current.Children[index];

                if (current == null)
                    pathExists = false;
            }

            if (pathExists)
                answer.Add(new List<string>(current.Suggestions));
            else
                answer.Add(new List<string>());
        }

        return answer;
    }
}
~~~

## 4. Complexity

Let P be the total number of product characters and S the search word length:
- Sorting: O(N log N × average product length) comparison work.
- Trie construction: O(P).
- Stored suggestion references: at most 3 per trie node.
- Query: O(S) traversal plus copying at most 3 suggestions per prefix.

## 5. Alternative: sorted list + binary search
For some interview problems, sorting products and using lower-bound binary search is simpler and uses less memory than storing suggestions at every trie node. A trie is especially useful when many prefix queries are served from the same dictionary.

## 6. Pitfalls

- Sort with ordinal comparison for predictable lexicographic ordering.
- Store suggestions at the node after consuming each character.
- The root represents the empty prefix; do not accidentally return it for the first typed character.
- If fewer than three products match, return only the available products.
- When the prefix path fails, all longer prefixes also fail.
