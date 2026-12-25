# 09 — P0 Trie Solutions (Questions 1–10)

LeetCode-style C# methods. Each section is a separate solution; do not paste multiple classes named Solution into one file.

## 1. Implement Trie — #208

**Idea:** Follow or create one child per character. Mark the final node as a complete word.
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

            if (node.Children[index] == null)
                return null;

            node = node.Children[index];
        }

        return node;
    }
}
~~~
Time O(L) per operation, space O(total inserted characters × 26 references in this array representation).

## 2. Design Add and Search Words — #211

**Idea:** Dot is a wildcard. Explore every existing child only at wildcard positions.
~~~csharp
public class WordDictionary
{
    private class Node
    {
        public Node[] Children = new Node[26];
        public bool IsWord;
    }

    private readonly Node root = new Node();

    public void AddWord(string word)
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
        return SearchFrom(root, word, 0);
    }

    private bool SearchFrom(Node node, string word, int index)
    {
        if (index == word.Length)
            return node.IsWord;

        char ch = word[index];

        if (ch != '.')
        {
            Node next = node.Children[ch - 'a'];
            return next != null &&
                   SearchFrom(next, word, index + 1);
        }

        for (int i = 0; i < 26; i++)
        {
            Node next = node.Children[i];

            if (next != null &&
                SearchFrom(next, word, index + 1))
                return true;
        }

        return false;
    }
}
~~~

## 3. Replace Words — #648

**Idea:** For each sentence word, stop at the first terminal trie node. That is the shortest dictionary root.
~~~csharp
public string ReplaceWords(IList<string> dictionary, string sentence)
{
    var root = new Node();

    foreach (string word in dictionary)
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

    string[] words = sentence.Split(' ');
    var result = new List<string>();

    foreach (string word in words)
    {
        Node node = root;
        var prefix = new System.Text.StringBuilder();
        bool replaced = false;

        foreach (char ch in word)
        {
            if (!node.Children.TryGetValue(ch, out Node next))
                break;

            prefix.Append(ch);
            node = next;

            if (node.IsWord)
            {
                result.Add(prefix.ToString());
                replaced = true;
                break;
            }
        }

        if (!replaced)
            result.Add(word);
    }

    return string.Join(" ", result);
}

private class Node
{
    public Dictionary<char, Node> Children =
        new Dictionary<char, Node>();

    public bool IsWord;
}
~~~
Time O(total dictionary characters + total sentence characters), expected with dictionary children.

## 4. Implement Magic Dictionary — #676

**Idea:** A query is valid only if exactly one character changes and the lengths are equal.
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
            Node next = node.Children[i];

            if (next == null)
                continue;

            int nextChanges = changes + (i == wanted ? 0 : 1);

            if (SearchFrom(next, word, index + 1, nextChanges))
                return true;
        }

        return false;
    }
}
~~~

## 5. Map Sum Pairs — #677

**Idea:** Store the sum of all key values passing through each node. When a key is updated, add only its value difference.
~~~csharp
public class MapSum
{
    private class Node
    {
        public Node[] Children = new Node[26];
        public int Sum;
    }

    private readonly Node root = new Node();
    private readonly Dictionary<string, int> values =
        new Dictionary<string, int>();

    public void Insert(string key, int val)
    {
        int oldValue = values.ContainsKey(key) ? values[key] : 0;
        int difference = val - oldValue;
        values[key] = val;

        Node node = root;
        node.Sum += difference;

        foreach (char ch in key)
        {
            int index = ch - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
            node.Sum += difference;
        }
    }

    public int Sum(string prefix)
    {
        Node node = root;

        foreach (char ch in prefix)
        {
            node = node.Children[ch - 'a'];

            if (node == null)
                return 0;
        }

        return node.Sum;
    }
}
~~~
Time O(L) per Insert/Sum, space O(total key characters).

## 6. Longest Word in Dictionary — #720

**Idea:** DFS only through terminal nodes. Since children are visited from a to z, the first word at a given length is lexicographically smallest.
~~~csharp
public string LongestWord(string[] words)
{
    var root = new Node();

    foreach (string word in words)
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

    string best = "";
    var path = new System.Text.StringBuilder();

    void Dfs(Node node)
    {
        for (int i = 0; i < 26; i++)
        {
            Node child = node.Children[i];

            if (child == null || !child.IsWord)
                continue;

            path.Append((char)('a' + i));
            string candidate = path.ToString();

            if (candidate.Length > best.Length)
                best = candidate;

            Dfs(child);
            path.Length--;
        }
    }

    Dfs(root);
    return best;
}

private class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~
Time O(total characters + visited trie nodes), space O(total characters + recursion depth).

## 7. Search Suggestions System — #1268

**Idea:** Sort products, insert in sorted order and keep the first three products at each prefix node.
~~~csharp
public IList<IList<string>> SuggestedProducts(
    string[] products, string searchWord)
{
    Array.Sort(products, StringComparer.Ordinal);
    var root = new Node();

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
    bool exists = true;

    foreach (char ch in searchWord)
    {
        if (exists)
        {
            current = current.Children[ch - 'a'];

            if (current == null)
                exists = false;
        }

        answer.Add(exists
            ? new List<string>(current.Suggestions)
            : new List<string>());
    }

    return answer;
}

private class Node
{
    public Node[] Children = new Node[26];
    public List<string> Suggestions = new List<string>();
}
~~~

## 8. Sum of Prefix Scores — #2416

**Idea:** Every node stores how many words pass through it. The score of a word is the sum of these counts along its path.
~~~csharp
public int[] SumPrefixScores(string[] words)
{
    var root = new Node();

    foreach (string word in words)
    {
        Node node = root;

        foreach (char ch in word)
        {
            int index = ch - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
            node.Count++;
        }
    }

    int[] answer = new int[words.Length];

    for (int i = 0; i < words.Length; i++)
    {
        Node node = root;
        int score = 0;

        foreach (char ch in words[i])
        {
            node = node.Children[ch - 'a'];
            score += node.Count;
        }

        answer[i] = score;
    }

    return answer;
}

private class Node
{
    public Node[] Children = new Node[26];
    public int Count;
}
~~~
Time O(total characters), space O(total trie nodes).

## 9. Find the Length of the Longest Common Prefix — #3043

**Idea:** Insert every number from arr1 as a digit string. For each number in arr2, follow matching digits and record the deepest path.
~~~csharp
public int LongestCommonPrefix(int[] arr1, int[] arr2)
{
    var root = new Node();

    foreach (int value in arr1)
    {
        Node node = root;

        foreach (char digit in value.ToString())
        {
            if (!node.Children.TryGetValue(digit, out Node next))
            {
                next = new Node();
                node.Children[digit] = next;
            }

            node = next;
        }
    }

    int answer = 0;

    foreach (int value in arr2)
    {
        Node node = root;
        int length = 0;

        foreach (char digit in value.ToString())
        {
            if (!node.Children.TryGetValue(digit, out Node next))
                break;

            node = next;
            length++;
        }

        answer = Math.Max(answer, length);
    }

    return answer;
}

private class Node
{
    public Dictionary<char, Node> Children =
        new Dictionary<char, Node>();
}
~~~
Time O(total digits in arr1 + total digits in arr2), expected.

## 10. Remove Sub-Folders from the Filesystem — #1233

**Idea:** Sort paths and insert path components. If an ancestor node is already a complete folder, the current path is a subfolder.
~~~csharp
public IList<string> RemoveSubfolders(string[] folder)
{
    Array.Sort(folder, StringComparer.Ordinal);

    var root = new Node();
    var answer = new List<string>();

    foreach (string path in folder)
    {
        string[] parts = path.Split(
            new char[] { '/' },
            StringSplitOptions.RemoveEmptyEntries);

        Node node = root;
        bool hasParentFolder = false;

        foreach (string part in parts)
        {
            if (node.IsFolder)
            {
                hasParentFolder = true;
                break;
            }

            if (!node.Children.TryGetValue(part, out Node next))
            {
                next = new Node();
                node.Children[part] = next;
            }

            node = next;
        }

        if (!hasParentFolder && !node.IsFolder)
        {
            node.IsFolder = true;
            answer.Add(path);
        }
    }

    return answer;
}

private class Node
{
    public Dictionary<string, Node> Children =
        new Dictionary<string, Node>();

    public bool IsFolder;
}
~~~
Time O(total path components × sorting factor), space O(total path components).

## P0 review

- #208: path + terminal flag.
- #211: DFS at wildcard.
- #648: stop at first terminal prefix.
- #676: track exactly one mismatch.
- #677: update prefix sums by value difference.
- #720: traverse only terminal prefixes.
- #1268: cache top three suggestions at each prefix.
- #2416: count words passing through each prefix node.
- #3043: trie over decimal digits.
- #1233: folder components + ancestor terminal marker.
