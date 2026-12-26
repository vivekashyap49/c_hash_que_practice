# 15 — P3 Additional Trie Solutions and Advanced Patterns

These solutions fill important gaps in the 35-question list and add five further practice problems. Each code section is an independent LeetCode-style submission. Add the required namespaces and use only one Solution class at a time.

## 21. Palindrome Pairs — #336

**Idea:** Insert each word in reverse. Every node stores word indices whose remaining prefix is a palindrome. During search, check whether the unmatched suffix of the current word is a palindrome.

~~~csharp
public IList<IList<int>> PalindromePairs(string[] words)
{
    var root = new Node();

    for (int index = 0; index < words.Length; index++)
    {
        string word = words[index];
        Node node = root;

        for (int j = word.Length - 1; j >= 0; j--)
        {
            if (IsPalindrome(word, 0, j))
                node.PalindromeIndices.Add(index);

            char ch = word[j];

            if (!node.Children.TryGetValue(ch, out Node next))
            {
                next = new Node();
                node.Children[ch] = next;
            }

            node = next;
        }

        node.WordIndices.Add(index);
        node.PalindromeIndices.Add(index);
    }

    var answer = new List<IList<int>>();
    var seen = new HashSet<long>();

    for (int index = 0; index < words.Length; index++)
    {
        string word = words[index];
        Node node = root;
        bool pathExists = true;

        for (int j = 0; j < word.Length; j++)
        {
            if (IsPalindrome(word, j, word.Length - 1))
            {
                foreach (int other in node.WordIndices)
                {
                    if (other != index)
                        AddPair(index, other, seen, answer);
                }
            }

            if (!node.Children.TryGetValue(word[j], out Node next))
            {
                pathExists = false;
                break;
            }

            node = next;
        }

        if (pathExists)
        {
            foreach (int other in node.PalindromeIndices)
            {
                if (other != index)
                    AddPair(index, other, seen, answer);
            }
        }
    }

    return answer;
}

private void AddPair(
    int first,
    int second,
    HashSet<long> seen,
    List<IList<int>> answer)
{
    long key = ((long)first << 32) | (uint)second;

    if (seen.Add(key))
        answer.Add(new List<int> { first, second });
}

private bool IsPalindrome(string text, int left, int right)
{
    while (left < right)
    {
        if (text[left] != text[right])
            return false;

        left++;
        right--;
    }

    return true;
}

private class Node
{
    public Dictionary<char, Node> Children =
        new Dictionary<char, Node>();

    public List<int> WordIndices = new List<int>();
    public List<int> PalindromeIndices = new List<int>();
}
~~~

**Complexity:** O(sum of word lengths squared + output) with the direct palindrome checks; O(total Trie nodes + output) space.

## 22. Design Search Autocomplete System — #642

**Idea:** Every prefix node stores its best three sentences. The ranking is frequency descending, then lexicographical order ascending. When a sentence frequency changes, insert it into each prefix's top-three list and re-sort that small list.

~~~csharp
public class AutocompleteSystem
{
    private class Node
    {
        public Dictionary<char, Node> Children =
            new Dictionary<char, Node>();

        public List<string> TopThree = new List<string>();
    }

    private readonly Node root = new Node();
    private readonly Dictionary<string, int> frequencies =
        new Dictionary<string, int>();

    private readonly System.Text.StringBuilder current =
        new System.Text.StringBuilder();

    private Node currentNode;

    public AutocompleteSystem(string[] sentences, int[] times)
    {
        currentNode = root;

        for (int i = 0; i < sentences.Length; i++)
        {
            frequencies[sentences[i]] = times[i];
            UpdatePath(sentences[i]);
        }
    }

    public IList<string> Input(char c)
    {
        if (c == '#')
        {
            string sentence = current.ToString();

            if (!frequencies.ContainsKey(sentence))
                frequencies[sentence] = 0;

            frequencies[sentence]++;
            UpdatePath(sentence);

            current.Clear();
            currentNode = root;

            return new List<string>();
        }

        current.Append(c);

        if (currentNode != null &&
            currentNode.Children.TryGetValue(c, out Node next))
        {
            currentNode = next;
        }
        else
        {
            currentNode = null;
        }

        return currentNode == null
            ? new List<string>()
            : new List<string>(currentNode.TopThree);
    }

    private void UpdatePath(string sentence)
    {
        Node node = root;

        foreach (char ch in sentence)
        {
            if (!node.Children.TryGetValue(ch, out Node next))
            {
                next = new Node();
                node.Children[ch] = next;
            }

            node = next;

            if (!node.TopThree.Contains(sentence))
                node.TopThree.Add(sentence);

            node.TopThree.Sort(CompareSentences);

            if (node.TopThree.Count > 3)
                node.TopThree.RemoveAt(3);
        }
    }

    private int CompareSentences(string first, string second)
    {
        int byFrequency =
            frequencies[second].CompareTo(frequencies[first]);

        if (byFrequency != 0)
            return byFrequency;

        return string.CompareOrdinal(first, second);
    }
}
~~~

**Complexity:** Updating a sentence takes O(L × (k log k)) with k capped at 4 during each local update; query traversal is O(L) over the typed characters, and each result returns at most three strings. Trie storage is proportional to distinct sentence prefixes and their cached top-three references.

## 26. Maximum Genetic Difference Query — #1938

**Idea:** Traverse the parent tree. Keep only the current root-to-node path in a counted binary Trie. Add a node on entry and remove it on exit. Answer that node's queries while its ancestors are present.

~~~csharp
public int[] MaxGeneticDifference(int[] parents, int[][] queries)
{
    int n = parents.Length;
    int rootNode = -1;

    var children = new List<int>[n];
    var queriesAtNode = new List<int[]>[n];

    for (int i = 0; i < n; i++)
    {
        children[i] = new List<int>();
        queriesAtNode[i] = new List<int>();

        if (parents[i] == -1)
            rootNode = i;
        else
            children[parents[i]].Add(i);
    }

    for (int i = 0; i < queries.Length; i++)
    {
        int node = queries[i][0];
        int value = queries[i][1];

        queriesAtNode[node].Add(new int[] { value, i });
    }

    int[] answer = new int[queries.Length];
    var trie = new CountedBinaryTrie();
    var stack = new Stack<int[]>();

    stack.Push(new int[] { rootNode, 0 });

    while (stack.Count > 0)
    {
        int[] frame = stack.Pop();
        int node = frame[0];
        bool exiting = frame[1] == 1;

        if (exiting)
        {
            trie.Add(node, -1);
            continue;
        }

        trie.Add(node, 1);

        foreach (int[] query in queriesAtNode[node])
            answer[query[1]] = trie.GetMaximumXor(query[0]);

        stack.Push(new int[] { node, 1 });

        foreach (int child in children[node])
            stack.Push(new int[] { child, 0 });
    }

    return answer;
}

private class CountedBinaryTrie
{
    private class Node
    {
        public Node[] Children = new Node[2];
        public int Count;
    }

    private readonly Node root = new Node();

    public void Add(int value, int delta)
    {
        Node node = root;
        node.Count += delta;

        for (int bit = 17; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;

            if (node.Children[current] == null)
                node.Children[current] = new Node();

            node = node.Children[current];
            node.Count += delta;
        }
    }

    public int GetMaximumXor(int value)
    {
        Node node = root;
        int answer = 0;

        for (int bit = 17; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;
            int opposite = 1 - current;

            if (node.Children[opposite] != null &&
                node.Children[opposite].Count > 0)
            {
                answer |= 1 << bit;
                node = node.Children[opposite];
            }
            else
            {
                node = node.Children[current];
            }
        }

        return answer;
    }
}
~~~

**Complexity:** O((N + Q) × 18) time and O(N × 18 + Q + N) space for the problem's value constraints. The iterative tree traversal avoids deep recursive calls.

## 27. Delete Duplicate Folders in System — #1948

**Idea:** Serialize each folder's child structure. Intern each serialization into an integer ID so a long chain does not repeatedly copy entire descendant strings. Count non-leaf folder signatures, then skip every folder whose signature occurs more than once.

~~~csharp
public IList<IList<string>> DeleteDuplicateFolder(
    IList<IList<string>> paths)
{
    var root = new Node();
    var signatureIds = new Dictionary<string, int>();
    var signatureCounts = new Dictionary<int, int>();
    int nextId = 1;

    foreach (IList<string> path in paths)
    {
        Node node = root;

        foreach (string folder in path)
        {
            if (!node.Children.TryGetValue(folder, out Node next))
            {
                next = new Node();
                node.Children[folder] = next;
            }

            node = next;
        }
    }

    int Serialize(Node node, bool isRoot)
    {
        var builder = new System.Text.StringBuilder();

        foreach (var pair in node.Children)
        {
            int childId = Serialize(pair.Value, false);

            builder.Append(pair.Key.Length)
                   .Append('#')
                   .Append(pair.Key)
                   .Append(':')
                   .Append(childId)
                   .Append(';');
        }

        string signature = builder.ToString();

        if (!signatureIds.TryGetValue(signature, out int id))
        {
            id = nextId++;
            signatureIds[signature] = id;
        }

        node.SignatureId = id;

        if (!isRoot && node.Children.Count > 0)
        {
            if (!signatureCounts.ContainsKey(id))
                signatureCounts[id] = 0;

            signatureCounts[id]++;
        }

        return id;
    }

    Serialize(root, true);

    var answer = new List<IList<string>>();
    var pathSoFar = new List<string>();

    void Collect(Node node)
    {
        foreach (var pair in node.Children)
        {
            int id = pair.Value.SignatureId;

            if (signatureCounts.ContainsKey(id) &&
                signatureCounts[id] > 1)
                continue;

            pathSoFar.Add(pair.Key);
            answer.Add(new List<string>(pathSoFar));

            Collect(pair.Value);

            pathSoFar.RemoveAt(pathSoFar.Count - 1);
        }
    }

    Collect(root);
    return answer;
}

private class Node
{
    public SortedDictionary<string, Node> Children =
        new SortedDictionary<string, Node>(StringComparer.Ordinal);

    public int SignatureId;
}
~~~

**Complexity:** O(total path components plus serialization work and ordered-child traversal); space O(number of Trie nodes plus distinct signatures). The root is not counted as a deletable folder, and leaf folders are not counted as duplicate structures.

## 34. Count Prefix and Suffix Pairs I — #3042

**Idea:** For every pair i < j, check whether words[i] is both a prefix and a suffix of words[j]. This is the simple baseline; the paired-character Trie in #3045 is the optimized pattern.

~~~csharp
public int CountPrefixSuffixPairs(string[] words)
{
    int answer = 0;

    for (int i = 0; i < words.Length; i++)
    {
        for (int j = i + 1; j < words.Length; j++)
        {
            if (words[j].StartsWith(
                    words[i], StringComparison.Ordinal) &&
                words[j].EndsWith(
                    words[i], StringComparison.Ordinal))
            {
                answer++;
            }
        }
    }

    return answer;
}
~~~

**Complexity:** O(N² × L) worst-case time and O(1) extra space. Use this straightforward version for the easier constraints; compare it with the paired-character Trie solution for #3045.

## 35. Lexicographical Numbers — #386

**Idea:** The numbers form an implicit decimal prefix tree. Move to the first child by multiplying by ten; otherwise move to the next sibling, climbing up when necessary.

~~~csharp
public IList<int> LexicalOrder(int n)
{
    var answer = new List<int>(n);
    int current = 1;

    for (int i = 0; i < n; i++)
    {
        answer.Add(current);

        if (current <= n / 10)
        {
            current *= 10;
        }
        else
        {
            while (current % 10 == 9 || current + 1 > n)
                current /= 10;

            current++;
        }
    }

    return answer;
}
~~~

**Complexity:** O(N) time and O(1) auxiliary space, excluding the output list.

## 36. Implement Trie II / Prefix Tree — #1804

**Idea:** Use PassCount and EndCount so duplicate insertions, exact-word counts, prefix counts and erase operations are supported.

~~~csharp
public class Trie
{
    private class Node
    {
        public Node[] Children = new Node[26];
        public int PassCount;
        public int EndCount;
    }

    private readonly Node root = new Node();

    public void Insert(string word)
    {
        Node node = root;
        node.PassCount++;

        foreach (char ch in word)
        {
            int index = ch - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
            node.PassCount++;
        }

        node.EndCount++;
    }

    public int CountWordsEqualTo(string word)
    {
        Node node = FindNode(word);
        return node == null ? 0 : node.EndCount;
    }

    public int CountWordsStartingWith(string prefix)
    {
        Node node = FindNode(prefix);
        return node == null ? 0 : node.PassCount;
    }

    public void Erase(string word)
    {
        Node[] path = new Node[word.Length + 1];
        path[0] = root;

        Node node = root;

        for (int i = 0; i < word.Length; i++)
        {
            int index = word[i] - 'a';
            node = node.Children[index];

            if (node == null)
                return;

            path[i + 1] = node;
        }

        if (path[word.Length].EndCount == 0)
            return;

        root.PassCount--;

        for (int i = 1; i <= word.Length; i++)
            path[i].PassCount--;

        path[word.Length].EndCount--;

        for (int i = word.Length; i >= 1; i--)
        {
            if (path[i].PassCount != 0)
                break;

            path[i - 1].Children[word[i - 1] - 'a'] = null;
        }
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

**Complexity:** O(L) per operation; O(total Trie nodes) space.

## 37. Design In-Memory File System — #588

**Idea:** Each directory node maps a path component to a child. A file node stores its content. Listing a file returns only its file name; listing a directory returns its sorted child names.

~~~csharp
public class FileSystem
{
    private class Node
    {
        public SortedDictionary<string, Node> Children =
            new SortedDictionary<string, Node>(StringComparer.Ordinal);

        public bool IsFile;
        public System.Text.StringBuilder Content =
            new System.Text.StringBuilder();
    }

    private readonly Node root = new Node();

    public IList<string> Ls(string path)
    {
        string[] parts = SplitPath(path);
        Node node = root;

        foreach (string part in parts)
            node = node.Children[part];

        if (node.IsFile)
            return new List<string> { parts[parts.Length - 1] };

        return new List<string>(node.Children.Keys);
    }

    public void Mkdir(string path)
    {
        Node node = root;

        foreach (string part in SplitPath(path))
        {
            if (!node.Children.TryGetValue(part, out Node next))
            {
                next = new Node();
                node.Children[part] = next;
            }

            node = next;
        }
    }

    public void AddContentToFile(string filePath, string content)
    {
        string[] parts = SplitPath(filePath);
        Node node = root;

        for (int i = 0; i < parts.Length - 1; i++)
        {
            string part = parts[i];

            if (!node.Children.TryGetValue(part, out Node next))
            {
                next = new Node();
                node.Children[part] = next;
            }

            node = next;
        }

        string fileName = parts[parts.Length - 1];

        if (!node.Children.TryGetValue(fileName, out Node file))
        {
            file = new Node();
            node.Children[fileName] = file;
        }

        file.IsFile = true;
        file.Content.Append(content);
    }

    public string ReadContentFromFile(string filePath)
    {
        string[] parts = SplitPath(filePath);
        Node node = root;

        foreach (string part in parts)
            node = node.Children[part];

        return node.Content.ToString();
    }

    private string[] SplitPath(string path)
    {
        return path.Split(
            new char[] { '/' },
            StringSplitOptions.RemoveEmptyEntries);
    }
}
~~~

**Complexity:** O(number of path components + content length) per operation, excluding the returned listing. Child maps are ordered so directory listings are lexicographic.

## 38. Length of the Longest Valid Substring — #2781

**Idea:** Insert forbidden words in reverse. For every right endpoint, scan backwards through the current window. The first terminal node found is the longest-restricting forbidden suffix for that endpoint; move the left boundary past it.

~~~csharp
public int LongestValidSubstring(
    string word, IList<string> forbidden)
{
    var root = new Node();
    int maxLength = 0;

    foreach (string item in forbidden)
    {
        maxLength = Math.Max(maxLength, item.Length);
        Node node = root;

        for (int i = item.Length - 1; i >= 0; i--)
        {
            int index = item[i] - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
        }

        node.IsEnd = true;
    }

    int left = 0;
    int answer = 0;

    for (int right = 0; right < word.Length; right++)
    {
        Node node = root;

        for (int i = right;
             i >= left && right - i < maxLength;
             i--)
        {
            node = node.Children[word[i] - 'a'];

            if (node == null)
                break;

            if (node.IsEnd)
            {
                left = i + 1;
                break;
            }
        }

        answer = Math.Max(answer, right - left + 1);
    }

    return answer;
}

private class Node
{
    public Node[] Children = new Node[26];
    public bool IsEnd;
}
~~~

**Complexity:** O(total forbidden characters + word length × maximum forbidden length) time and O(total forbidden Trie nodes) space. The problem bounds forbidden word length, making the backward scan efficient.

## 39. Count Words With a Given Prefix — #2185

**Idea:** Store the number of inserted words passing through each prefix node. This is a useful small exercise for PassCount, although a direct StartsWith scan may be simpler for a one-off query.

~~~csharp
public int PrefixCount(string[] words, string pref)
{
    var root = new Node();

    foreach (string word in words)
    {
        Node node = root;
        node.Count++;

        foreach (char ch in word)
        {
            int index = ch - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
            node.Count++;
        }
    }

    Node current = root;

    foreach (char ch in pref)
    {
        int index = ch - 'a';

        if (current.Children[index] == null)
            return 0;

        current = current.Children[index];
    }

    return current.Count;
}

private class Node
{
    public Node[] Children = new Node[26];
    public int Count;
}
~~~

**Complexity:** O(total input characters + prefix length) time and O(total Trie nodes) space.

## 40. Minimum Cost to Convert String II — #2977

**Advanced approach outline — not a beginner implementation:**
1. Give every distinct source/target rule string an integer ID.
2. Build a directed weighted graph from each original rule string to its changed string, using the rule cost as the edge weight.
3. Use shortest paths to find the cheapest sequence of rule conversions between rule-string IDs.
4. Use Trie-based matching to identify rule strings that begin at each source and target position.
5. Combine valid non-overlapping conversions with DP over string positions.

This is a hard Trie + graph shortest-path + DP problem. Do not confuse it with a simple character-Trie walk; the constraints require careful optimization.

## Additional note — Minimum Number of Valid Strings to Form Target II — #3292

The direct Trie + DP solution for #3291 is a useful baseline, but the larger constraints in #3292 require a more optimized string-matching approach. Treat #3292 as advanced practice after understanding prefix matching and the greedy/range-reach interpretation. Do not blindly reuse the O(target length × maximum word length) loop.

## P3 pattern recap

| Question | Pattern |
|---:|---|
| 21 | Reversed Trie + palindrome checks |
| 22 | Trie + ranked top-three suggestions |
| 26 | Tree DFS + counted binary Trie |
| 27 | Canonical subtree signatures |
| 34 | Prefix/suffix brute-force baseline |
| 35 | Implicit decimal Trie |
| 36 | PassCount + EndCount + safe erase |
| 37 | Path-component Trie + file content |
| 38 | Reversed Trie + sliding window |
| 39 | Prefix PassCount |
| 40 | Trie + graph shortest paths + DP |
