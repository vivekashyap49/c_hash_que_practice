# 11 — Advanced Trie Patterns — Selected C# Solutions

These are stretch problems. Understand the P0 and P1 patterns before attempting them.

## Maximum XOR of Two Numbers — #421

**Idea:** Insert every number into a binary trie. For each number, greedily choose the opposite bit from high to low.
~~~csharp
public int FindMaximumXOR(int[] nums)
{
    var root = new Node();

    void Insert(int value)
    {
        Node node = root;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;

            if (node.Children[current] == null)
                node.Children[current] = new Node();

            node = node.Children[current];
        }
    }

    int Query(int value)
    {
        Node node = root;
        int result = 0;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;
            int wanted = 1 - current;

            if (node.Children[wanted] != null)
            {
                result |= 1 << bit;
                node = node.Children[wanted];
            }
            else
            {
                node = node.Children[current];
            }
        }

        return result;
    }

    foreach (int value in nums)
        Insert(value);

    int answer = 0;

    foreach (int value in nums)
        answer = Math.Max(answer, Query(value));

    return answer;
}

private class Node
{
    public Node[] Children = new Node[2];
}
~~~
Time O(31N), space O(31N). Assumes non-negative values within the problem's 31-bit range.

## Maximum XOR With an Element From Array — #1707

**Idea:** Sort nums and queries by their maximum allowed value. Insert only eligible values before answering each query.
~~~csharp
public int[] MaximizeXor(int[] nums, int[][] queries)
{
    Array.Sort(nums);

    int[][] ordered = new int[queries.Length][];

    for (int i = 0; i < queries.Length; i++)
        ordered[i] = new int[] { queries[i][0], queries[i][1], i };

    Array.Sort(ordered, (a, b) => a[1].CompareTo(b[1]));

    var root = new Node();

    void Insert(int value)
    {
        Node node = root;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;

            if (node.Children[current] == null)
                node.Children[current] = new Node();

            node = node.Children[current];
        }
    }

    int Query(int value)
    {
        Node node = root;
        int result = 0;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;
            int wanted = 1 - current;

            if (node.Children[wanted] != null)
            {
                result |= 1 << bit;
                node = node.Children[wanted];
            }
            else
            {
                node = node.Children[current];
            }
        }

        return result;
    }

    int[] answer = new int[queries.Length];
    int inserted = 0;

    foreach (int[] query in ordered)
    {
        int x = query[0];
        int limit = query[1];
        int originalIndex = query[2];

        while (inserted < nums.Length && nums[inserted] <= limit)
        {
            Insert(nums[inserted]);
            inserted++;
        }

        answer[originalIndex] = inserted == 0 ? -1 : Query(x);
    }

    return answer;
}

private class Node
{
    public Node[] Children = new Node[2];
}
~~~
Time O(N log N + Q log Q + 31(N + Q)), space O(31N + Q).

## Count Pairs With XOR in a Range — #1803

**Idea:** Count pairs with XOR less than K. The answer is countLessThan(high + 1) minus countLessThan(low). Insert each number only after querying so each pair is counted once.
~~~csharp
public int CountPairs(int[] nums, int low, int high)
{
    var root = new Node();
    int answer = 0;

    foreach (int value in nums)
    {
        answer += CountLessThan(root, value, high + 1);
        answer -= CountLessThan(root, value, low);
        Insert(root, value);
    }

    return answer;
}

private void Insert(Node root, int value)
{
    Node node = root;
    node.Count++;

    for (int bit = 15; bit >= 0; bit--)
    {
        int current = (value >> bit) & 1;

        if (node.Children[current] == null)
            node.Children[current] = new Node();

        node = node.Children[current];
        node.Count++;
    }
}

private int CountLessThan(Node root, int value, int limit)
{
    if (limit <= 0)
        return 0;

    if (limit >= (1 << 16))
        return root.Count;

    Node node = root;
    int answer = 0;

    for (int bit = 15; bit >= 0; bit--)
    {
        if (node == null)
            break;

        int xBit = (value >> bit) & 1;
        int kBit = (limit >> bit) & 1;

        if (kBit == 1)
        {
            Node same = node.Children[xBit];

            if (same != null)
                answer += same.Count;

            node = node.Children[1 - xBit];
        }
        else
        {
            node = node.Children[xBit];
        }
    }

    return answer;
}

private class Node
{
    public Node[] Children = new Node[2];
    public int Count;
}
~~~
Time O(16N), space O(16N). This implementation uses the problem's 16-bit value constraint.

## Word Search II — #212

**Idea:** Build one trie for all words. DFS the board and follow only trie edges. Clear found words and prune exhausted branches to avoid duplicate work.
~~~csharp
public IList<string> FindWords(char[][] board, string[] words)
{
    var root = new Node();

    foreach (string word in words)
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

        node.Word = word;
    }

    var answer = new List<string>();

    for (int row = 0; row < board.Length; row++)
    {
        for (int col = 0; col < board[0].Length; col++)
            Dfs(board, row, col, root, answer);
    }

    return answer;
}

private void Dfs(
    char[][] board, int row, int col,
    Node parent, List<string> answer)
{
    if (row < 0 || row >= board.Length ||
        col < 0 || col >= board[0].Length)
        return;

    char ch = board[row][col];

    if (ch == '#' ||
        !parent.Children.TryGetValue(ch, out Node node))
        return;

    if (node.Word != null)
    {
        answer.Add(node.Word);
        node.Word = null;
    }

    board[row][col] = '#';

    Dfs(board, row - 1, col, node, answer);
    Dfs(board, row + 1, col, node, answer);
    Dfs(board, row, col - 1, node, answer);
    Dfs(board, row, col + 1, node, answer);

    board[row][col] = ch;

    if (node.Word == null && node.Children.Count == 0)
        parent.Children.Remove(ch);
}

private class Node
{
    public Dictionary<char, Node> Children =
        new Dictionary<char, Node>();

    public string Word;
}
~~~
Time is bounded by board DFS paths and trie pruning; worst-case exponential in board path length. Space O(total word characters + DFS depth).

## Minimum Number of Valid Strings to Form Target I — #3291

**Idea:** Every non-empty prefix of a dictionary word is a valid piece. From each reachable target index, follow trie edges and update the minimum number of pieces at every visited node.
~~~csharp
public int MinValidStrings(string[] words, string target)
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
    }

    const int INF = 100000000;
    int[] dp = new int[target.Length + 1];
    Array.Fill(dp, INF);
    dp[0] = 0;

    for (int start = 0; start < target.Length; start++)
    {
        if (dp[start] == INF)
            continue;

        Node node = root;

        for (int end = start; end < target.Length; end++)
        {
            node = node.Children[target[end] - 'a'];

            if (node == null)
                break;

            dp[end + 1] = Math.Min(dp[end + 1], dp[start] + 1);
        }
    }

    return dp[target.Length] == INF ? -1 : dp[target.Length];
}

private class Node
{
    public Node[] Children = new Node[26];
}
~~~
Time O(total dictionary characters + target length × maximum matched prefix length), space O(total trie nodes + target length).

## Extra Characters in a String — #2707

**Idea:** DP can skip a character as extra, or use a dictionary word found by walking the trie from the current position.
~~~csharp
public int MinExtraChar(string s, string[] dictionary)
{
    var root = new Node();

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

    int n = s.Length;
    const int INF = 100000000;
    int[] dp = new int[n + 1];
    Array.Fill(dp, INF);
    dp[0] = 0;

    for (int i = 0; i < n; i++)
    {
        dp[i + 1] = Math.Min(dp[i + 1], dp[i] + 1);

        Node node = root;

        for (int j = i; j < n; j++)
        {
            node = node.Children[s[j] - 'a'];

            if (node == null)
                break;

            if (node.IsWord)
                dp[j + 1] = Math.Min(dp[j + 1], dp[i]);
        }
    }

    return dp[n];
}

private class Node
{
    public Node[] Children = new Node[26];
    public bool IsWord;
}
~~~
Time O(N × L) worst case, space O(total dictionary characters + N).

## Design File System — #1166

**Idea:** Split the path into components. A path can be created only when its parent already exists and the full path does not.
~~~csharp
public class FileSystem
{
    private class Node
    {
        public Dictionary<string, Node> Children =
            new Dictionary<string, Node>();

        public int Value = -1;
    }

    private readonly Node root = new Node();

    public bool CreatePath(string path, int value)
    {
        string[] parts = path.Split(
            new char[] { '/' },
            StringSplitOptions.RemoveEmptyEntries);

        if (parts.Length == 0)
            return false;

        Node node = root;

        for (int i = 0; i < parts.Length - 1; i++)
        {
            if (!node.Children.TryGetValue(parts[i], out Node next))
                return false;

            node = next;
        }

        string last = parts[parts.Length - 1];

        if (node.Children.ContainsKey(last))
            return false;

        node.Children[last] = new Node { Value = value };
        return true;
    }

    public int Get(string path)
    {
        string[] parts = path.Split(
            new char[] { '/' },
            StringSplitOptions.RemoveEmptyEntries);

        Node node = root;

        foreach (string part in parts)
        {
            if (!node.Children.TryGetValue(part, out Node next))
                return -1;

            node = next;
        }

        return node.Value;
    }
}
~~~
Time O(number of path components) expected per operation.

## Word Squares — #425

**Idea:** At each row, the next word must start with the prefix formed by the existing square's next column. Store all words below each trie prefix.
~~~csharp
public IList<IList<string>> WordSquares(string[] words)
{
    var root = new Node();

    foreach (string word in words)
    {
        Node node = root;
        node.Words.Add(word);

        foreach (char ch in word)
        {
            int index = ch - 'a';

            if (node.Children[index] == null)
                node.Children[index] = new Node();

            node = node.Children[index];
            node.Words.Add(word);
        }
    }

    int size = words[0].Length;
    var answer = new List<IList<string>>();
    var square = new List<string>();

    void Build()
    {
        if (square.Count == size)
        {
            answer.Add(new List<string>(square));
            return;
        }

        int column = square.Count;
        var prefix = new System.Text.StringBuilder();

        foreach (string row in square)
            prefix.Append(row[column]);

        Node node = root;

        foreach (char ch in prefix.ToString())
        {
            node = node.Children[ch - 'a'];

            if (node == null)
                return;
        }

        foreach (string candidate in node.Words)
        {
            square.Add(candidate);
            Build();
            square.RemoveAt(square.Count - 1);
        }
    }

    foreach (string word in words)
    {
        square.Add(word);
        Build();
        square.Clear();
    }

    return answer;
}

private class Node
{
    public Node[] Children = new Node[26];
    public List<string> Words = new List<string>();
}
~~~
Time is output-sensitive and exponential in the number of valid word squares; trie prefix lookup reduces candidate scanning.

## Advanced reminders

- Binary trie: process bits from the most significant side.
- Offline maximum XOR: sort queries by their eligibility threshold.
- XOR range count: use a counted trie and count values strictly below K.
- Word Search II: combine trie pruning with board backtracking.
- Trie + DP: each reachable index starts a trie walk.
- Reversed trie: turn suffix matching into prefix matching.
