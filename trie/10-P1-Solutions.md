# 10 — P1 and Extended Trie Patterns — Selected C# Solutions

These solutions introduce reversed tries, trie + DP, paired-character tries and suffix/prefix indexing.

## 11. Short Encoding of Words — #820

**Idea:** Reverse every distinct word. A word contributes to the encoding only if its reversed path is a leaf.
~~~csharp
public int MinimumLengthEncoding(string[] words)
{
    var root = new Node();
    var unique = new HashSet<string>(words);

    foreach (string word in unique)
    {
        Node node = root;

        for (int i = word.Length - 1; i >= 0; i--)
        {
            int index = word[i] - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
        }
    }

    int answer = 0;

    foreach (string word in unique)
    {
        Node node = root;

        for (int i = word.Length - 1; i >= 0; i--)
            node = node.Children[word[i] - 'a'];

        bool hasChild = false;

        foreach (Node child in node.Children)
        {
            if (child != null)
            {
                hasChild = true;
                break;
            }
        }

        if (!hasChild)
            answer += word.Length + 1;
    }

    return answer;
}

private class Node
{
    public Node[] Children = new Node[26];
}
~~~
Time O(total characters), space O(total trie nodes).

## 12. Concatenated Words — #472

**Idea:** Sort by length. Before inserting a word, use DP over the trie of shorter words. A valid concatenated word must contain at least two pieces.
~~~csharp
public IList<string> FindAllConcatenatedWordsInADict(string[] words)
{
    Array.Sort(words, (a, b) => a.Length.CompareTo(b.Length));

    var root = new Node();
    var answer = new List<string>();

    foreach (string word in words)
    {
        if (word.Length > 0 && CanForm(word, root))
            answer.Add(word);

        Insert(root, word);
    }

    return answer;
}

private bool CanForm(string word, Node root)
{
    int n = word.Length;
    int[] pieces = new int[n + 1];
    Array.Fill(pieces, int.MaxValue);
    pieces[0] = 0;

    for (int i = 0; i < n; i++)
    {
        if (pieces[i] == int.MaxValue)
            continue;

        Node node = root;

        for (int j = i; j < n; j++)
        {
            int index = word[j] - 'a';
            node = node.Children[index];

            if (node == null)
                break;

            if (node.IsWord)
                pieces[j + 1] = Math.Min(
                    pieces[j + 1], pieces[i] + 1);
        }
    }

    return pieces[n] >= 2 && pieces[n] != int.MaxValue;
}

private void Insert(Node root, string word)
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

private class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~
Time depends on total input length and the DP trie traversals; space O(total characters + longest word).

## 13. Stream of Characters — #1032

**Idea:** Store dictionary words in reverse. For each query, inspect the recent stream backwards, stopping at the maximum dictionary word length.
~~~csharp
public class StreamChecker
{
    private class Node
    {
        public Node[] Children = new Node[26];
        public bool IsWord;
    }

    private readonly Node root = new Node();
    private readonly char[] stream;
    private readonly int maxLength;
    private int count;

    public StreamChecker(string[] words)
    {
        maxLength = 0;

        foreach (string word in words)
        {
            maxLength = Math.Max(maxLength, word.Length);
            Node node = root;

            for (int i = word.Length - 1; i >= 0; i--)
            {
                int index = word[i] - 'a';

                if (node.Children[index] == null)
                    node.Children[index] = new Node();

                node = node.Children[index];
            }

            node.IsWord = true;
        }

        stream = new char[Math.Max(1, maxLength)];
    }

    public bool Query(char letter)
    {
        stream[count % stream.Length] = letter;
        count++;

        Node node = root;
        int steps = Math.Min(count, maxLength);

        for (int k = 0; k < steps; k++)
        {
            int position = (count - 1 - k) % stream.Length;
            int index = stream[position] - 'a';

            node = node.Children[index];

            if (node == null)
                return false;

            if (node.IsWord)
                return true;
        }

        return false;
    }
}
~~~
Query time O(maximum word length), stream storage O(maximum word length), trie storage O(total dictionary characters).

## 14. Word Break — #139

**Idea:** DP marks reachable string positions. From each reachable position, walk the trie and mark every terminal endpoint.
~~~csharp
public bool WordBreak(string s, IList<string> wordDict)
{
    var root = new Node();

    foreach (string word in wordDict)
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

    bool[] dp = new bool[s.Length + 1];
    dp[0] = true;

    for (int i = 0; i < s.Length; i++)
    {
        if (!dp[i])
            continue;

        Node node = root;

        for (int j = i; j < s.Length; j++)
        {
            int index = s[j] - 'a';
            node = node.Children[index];

            if (node == null)
                break;

            if (node.IsWord)
                dp[j + 1] = true;
        }
    }

    return dp[s.Length];
}

private class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~
Time O(N × L) worst case for string length N and maximum trie traversal length L; space O(N + total dictionary characters).

## 15. Word Break II — #140

**Idea:** Use trie traversal to find valid next words and memoize all sentences from each starting index.
~~~csharp
public IList<string> WordBreak(string s, IList<string> wordDict)
{
    var root = new Node();

    foreach (string word in wordDict)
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

    var memo = new Dictionary<int, List<string>>();

    List<string> Build(int start)
    {
        if (memo.TryGetValue(start, out List<string> cached))
            return cached;

        var result = new List<string>();

        if (start == s.Length)
        {
            result.Add("");
            return result;
        }

        Node node = root;

        for (int end = start; end < s.Length; end++)
        {
            node = node.Children[s[end] - 'a'];

            if (node == null)
                break;

            if (!node.IsWord)
                continue;

            string firstWord = s.Substring(start, end - start + 1);

            foreach (string suffix in Build(end + 1))
            {
                result.Add(suffix.Length == 0
                    ? firstWord
                    : firstWord + " " + suffix);
            }
        }

        memo[start] = result;
        return result;
    }

    return Build(0);
}

private class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~
Time is output-sensitive and can be exponential because the number of valid sentences can be exponential. Memoization avoids recomputing the same suffix index.

## 16. Longest Common Prefix — #14

**Idea:** Build a trie. From the root, continue while exactly one child exists and the current node is not already a complete word.
~~~csharp
public string LongestCommonPrefix(string[] strs)
{
    if (strs == null || strs.Length == 0)
        return "";

    var root = new Node();

    foreach (string word in strs)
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

    var prefix = new System.Text.StringBuilder();
    Node current = root;

    while (!current.IsWord)
    {
        int childCount = 0;
        int nextIndex = -1;

        for (int i = 0; i < 26; i++)
        {
            if (current.Children[i] != null)
            {
                childCount++;
                nextIndex = i;
            }
        }

        if (childCount != 1)
            break;

        prefix.Append((char)('a' + nextIndex));
        current = current.Children[nextIndex];
    }

    return prefix.ToString();
}

private class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~
This array implementation assumes lowercase English letters. For uppercase or arbitrary characters, use a dictionary.

## 17. Longest Word With All Prefixes — #1858

**Idea:** A word is valid when every prefix is also a word. Sorting lexicographically lets a HashSet verify the immediate shorter prefix; this is simpler than a trie and uses the same prefix property.
~~~csharp
public string LongestWord(string[] words)
{
    Array.Sort(words, StringComparer.Ordinal);

    var valid = new HashSet<string>();
    string answer = "";

    foreach (string word in words)
    {
        bool canBuild = word.Length == 1 ||
            valid.Contains(word.Substring(0, word.Length - 1));

        if (!canBuild)
            continue;

        valid.Add(word);

        if (word.Length > answer.Length)
            answer = word;
    }

    return answer;
}
~~~
Time O(total input sorting and hashing work), space O(total stored words).

## 18. Count Prefix and Suffix Pairs II — #3045

**Idea:** For each word, walk paired characters from the beginning and end. A prior word ending at a paired-trie node is both a prefix and suffix of the current word.
~~~csharp
public long CountPrefixSuffixPairs(string[] words)
{
    var root = new Node();
    long answer = 0;

    foreach (string word in words)
    {
        Node node = root;

        for (int i = 0; i < word.Length; i++)
        {
            string pair = new string(new char[]
            {
                word[i],
                word[word.Length - 1 - i]
            });

            if (!node.Children.TryGetValue(pair, out Node next))
            {
                next = new Node();
                node.Children[pair] = next;
            }

            node = next;
            answer += node.EndCount;
        }

        node.EndCount++;
    }

    return answer;
}

private class Node
{
    public Dictionary<string, Node> Children =
        new Dictionary<string, Node>();

    public long EndCount;
}
~~~
Time O(total characters) expected, space O(total paired prefixes). This counts pairs with earlier index first.

## 19. Longest Common Suffix Queries — #3093

**Idea:** Store container words in reverse. Every node remembers the best word index for that suffix: shortest word first, then earliest original index.
~~~csharp
public int[] StringIndices(string[] wordsContainer, string[] wordsQuery)
{
    var root = new Node();

    for (int index = 0; index < wordsContainer.Length; index++)
    {
        string word = wordsContainer[index];
        UpdateBest(root, wordsContainer, index);

        Node node = root;

        for (int i = word.Length - 1; i >= 0; i--)
        {
            char ch = word[i];

            if (!node.Children.TryGetValue(ch, out Node next))
            {
                next = new Node();
                node.Children[ch] = next;
            }

            node = next;
            UpdateBest(node, wordsContainer, index);
        }
    }

    int[] answer = new int[wordsQuery.Length];

    for (int q = 0; q < wordsQuery.Length; q++)
    {
        Node node = root;
        int best = root.BestIndex;
        string query = wordsQuery[q];

        for (int i = query.Length - 1; i >= 0; i--)
        {
            if (!node.Children.TryGetValue(query[i], out Node next))
                break;

            node = next;
            best = node.BestIndex;
        }

        answer[q] = best;
    }

    return answer;
}

private void UpdateBest(Node node, string[] words, int index)
{
    if (node.BestIndex == -1 ||
        words[index].Length < words[node.BestIndex].Length ||
        (words[index].Length == words[node.BestIndex].Length &&
         index < node.BestIndex))
    {
        node.BestIndex = index;
    }
}

private class Node
{
    public Dictionary<char, Node> Children =
        new Dictionary<char, Node>();

    public int BestIndex = -1;
}
~~~
Time O(total container characters + total query characters), expected. Root stores the fallback answer when no suffix character matches.

## 20. Prefix and Suffix Search — #745

**Idea:** Insert every key formed by `suffix + '{' + word`. Store the latest index at every node. Query with `suffix + '{' + prefix`.
~~~csharp
public class WordFilter
{
    private class Node
    {
        public Node[] Children = new Node[27];
        public int Index = -1;
    }

    private readonly Node root = new Node();

    public WordFilter(string[] words)
    {
        for (int index = 0; index < words.Length; index++)
        {
            string word = words[index];

            for (int start = 0; start <= word.Length; start++)
            {
                Node node = root;
                string key = word.Substring(start) + "{" + word;

                node.Index = index;

                foreach (char ch in key)
                {
                    int childIndex = ch == '{' ? 26 : ch - 'a';

                    if (node.Children[childIndex] == null)
                        node.Children[childIndex] = new Node();

                    node = node.Children[childIndex];
                    node.Index = index;
                }
            }
        }
    }

    public int F(string pref, string suff)
    {
        Node node = root;
        string key = suff + "{" + pref;

        foreach (char ch in key)
        {
            int index = ch == '{' ? 26 : ch - 'a';
            node = node.Children[index];

            if (node == null)
                return -1;
        }

        return node.Index;
    }
}
~~~
Construction time O(sum of word lengths squared), query O(prefix length + suffix length). This is the standard combined-key trie approach.

## P1 review

- Reversed trie: #820 and #1032.
- Trie + DP: #472, #139 and #140.
- Paired-character trie: #3045.
- Reversed suffix trie: #3093.
- Combined prefix/suffix key: #745.
