# 20 — P2 Solutions: Questions 21–30

**Namespace note:** Include the namespaces needed by your submission: System, System.Collections.Generic, System.Linq and System.Text. The snippets omit repeated using directives for readability. Follow the exact judge signature and do not add Main when the platform expects only a class or method.
These combine grid DFS, memoized recursion, bitmasks and string partitioning. Each snippet uses a common LeetCode C# method signature.

## 21. Word Search II — LC 212
**Pattern:** Trie + board DFS. A Trie prevents searching prefixes that cannot lead to any dictionary word.
~~~csharp
private class TrieNode
{
    public Dictionary<char, TrieNode> Children =
        new Dictionary<char, TrieNode>();

    public string Word;
}

public IList<string> FindWords(char[][] board, string[] words)
{
    var root = new TrieNode();

    foreach (string word in words)
    {
        TrieNode node = root;
        foreach (char ch in word)
        {
            if (!node.Children.ContainsKey(ch))
                node.Children[ch] = new TrieNode();

            node = node.Children[ch];
        }
        node.Word = word;
    }

    var answer = new List<string>();
    int rows = board.Length;
    int cols = board[0].Length;

    void Dfs(int r, int c, TrieNode parent)
    {
        char ch = board[r][c];
        if (!parent.Children.TryGetValue(ch, out TrieNode node))
            return;

        if (node.Word != null)
        {
            answer.Add(node.Word);
            node.Word = null;
        }

        board[r][c] = '#';

        if (r > 0 && board[r - 1][c] != '#')
            Dfs(r - 1, c, node);
        if (r + 1 < rows && board[r + 1][c] != '#')
            Dfs(r + 1, c, node);
        if (c > 0 && board[r][c - 1] != '#')
            Dfs(r, c - 1, node);
        if (c + 1 < cols && board[r][c + 1] != '#')
            Dfs(r, c + 1, node);

        board[r][c] = ch;

        if (node.Children.Count == 0 && node.Word == null)
            parent.Children.Remove(ch);
    }

    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            Dfs(r, c, root);

    return answer;
}
~~~
The original problem uses lowercase English letters, so '#' is safe as a visited marker. This method restores the board before returning.

## 22. Unique Paths III — LC 980
**Pattern:** visit every non-obstacle cell exactly once. The end is valid only when no walkable cell remains unvisited.
~~~csharp
public int UniquePathsIII(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;
    int startRow = 0, startCol = 0;
    int walkable = 0;

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (grid[r][c] != -1) walkable++;
            if (grid[r][c] == 1)
            {
                startRow = r;
                startCol = c;
            }
        }
    }

    int Dfs(int r, int c, int remaining)
    {
        if (r < 0 || r >= rows || c < 0 || c >= cols ||
            grid[r][c] == -1)
            return 0;

        if (grid[r][c] == 2)
            return remaining == 1 ? 1 : 0;

        int saved = grid[r][c];
        grid[r][c] = -1;

        int paths =
            Dfs(r + 1, c, remaining - 1) +
            Dfs(r - 1, c, remaining - 1) +
            Dfs(r, c + 1, remaining - 1) +
            Dfs(r, c - 1, remaining - 1);

        grid[r][c] = saved;
        return paths;
    }

    return Dfs(startRow, startCol, walkable);
}
~~~

## 23. Path with Maximum Gold — LC 1219
**Pattern:** start DFS from every positive cell; mark a cell while exploring and restore it afterward.
~~~csharp
public int GetMaximumGold(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;
    int best = 0;

    int Dfs(int r, int c)
    {
        if (r < 0 || r >= rows || c < 0 || c >= cols ||
            grid[r][c] == 0)
            return 0;

        int gold = grid[r][c];
        grid[r][c] = 0;

        int nextBest = Math.Max(
            Math.Max(Dfs(r + 1, c), Dfs(r - 1, c)),
            Math.Max(Dfs(r, c + 1), Dfs(r, c - 1)));

        grid[r][c] = gold;
        return gold + nextBest;
    }

    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            best = Math.Max(best, Dfs(r, c));

    return best;
}
~~~

## 24. Maximum Length of a Concatenated String with Unique Characters — LC 1239
**Pattern:** convert each valid word to a bitmask, then choose or skip each word. Time O(2^n) after preprocessing.
~~~csharp
public int MaxLength(IList<string> arr)
{
    var masks = new List<(int Mask, int Length)>();

    foreach (string word in arr)
    {
        int mask = 0;
        bool valid = true;

        foreach (char ch in word)
        {
            int bit = 1 << (ch - 'a');
            if ((mask & bit) != 0)
            {
                valid = false;
                break;
            }
            mask |= bit;
        }

        if (valid)
            masks.Add((mask, word.Length));
    }

    int Dfs(int index, int usedMask)
    {
        if (index == masks.Count) return 0;

        int best = Dfs(index + 1, usedMask);

        var item = masks[index];
        if ((usedMask & item.Mask) == 0)
        {
            best = Math.Max(
                best,
                item.Length + Dfs(index + 1, usedMask | item.Mask));
        }

        return best;
    }

    return Dfs(0, 0);
}
~~~

## 25. Beautiful Arrangement — LC 526
**Pattern:** fill positions in order; a value is valid when either divides the position or is divisible by it.
~~~csharp
public int CountArrangement(int n)
{
    bool[] used = new bool[n + 1];

    int Dfs(int position)
    {
        if (position > n) return 1;

        int count = 0;

        for (int value = 1; value <= n; value++)
        {
            if (used[value]) continue;

            if (value % position != 0 &&
                position % value != 0)
                continue;

            used[value] = true;
            count += Dfs(position + 1);
            used[value] = false;
        }

        return count;
    }

    return Dfs(1);
}
~~~

## 26. Combination Sum IV — LC 377
**Pattern:** memoized recursion; order matters. Time O(target × number of candidates), space O(target).
~~~csharp
public int CombinationSum4(int[] nums, int target)
{
    var memo = new int[target + 1];
    Array.Fill(memo, -1);
    memo[0] = 1;

    int Dfs(int remaining)
    {
        if (memo[remaining] != -1)
            return memo[remaining];

        int ways = 0;
        foreach (int num in nums)
        {
            if (num <= remaining)
                ways += Dfs(remaining - num);
        }

        memo[remaining] = ways;
        return ways;
    }

    return Dfs(target);
}
~~~
The standard problem constraints keep the answer within a 32-bit signed integer. For larger custom constraints, use long.

## 27. Split Array into Fibonacci Sequence — LC 842
**Pattern:** parse candidate numbers, enforce int range and Fibonacci sum, and backtrack on failure.
~~~csharp
public IList<int> SplitIntoFibonacci(string num)
{
    var sequence = new List<int>();

    bool Dfs(int index)
    {
        if (index == num.Length)
            return sequence.Count >= 3;

        long value = 0;

        for (int end = index; end < num.Length; end++)
        {
            if (end > index && num[index] == '0')
                break;

            value = value * 10 + (num[end] - '0');
            if (value > int.MaxValue)
                break;

            if (sequence.Count >= 2)
            {
                long expected =
                    (long)sequence[sequence.Count - 1] +
                    sequence[sequence.Count - 2];

                if (value < expected) continue;
                if (value > expected) break;
            }

            sequence.Add((int)value);

            if (Dfs(end + 1))
                return true;

            sequence.RemoveAt(sequence.Count - 1);
        }

        return false;
    }

    if (Dfs(0))
        return sequence;

    return new List<int>();
}
~~~

## 28. Remove Invalid Parentheses — LC 301
**Pattern:** first calculate the minimum number of left/right removals, then DFS while removing exactly those counts. A HashSet avoids duplicate answers.
~~~csharp
public IList<string> RemoveInvalidParentheses(string s)
{
    int leftRemove = 0;
    int rightRemove = 0;

    foreach (char ch in s)
    {
        if (ch == '(')
        {
            leftRemove++;
        }
        else if (ch == ')')
        {
            if (leftRemove == 0)
                rightRemove++;
            else
                leftRemove--;
        }
    }

    var answer = new HashSet<string>();
    var path = new System.Text.StringBuilder();

    void Dfs(int index, int leftCount, int rightCount,
             int removeLeft, int removeRight)
    {
        if (index == s.Length)
        {
            if (removeLeft == 0 && removeRight == 0)
                answer.Add(path.ToString());
            return;
        }

        char ch = s[index];

        if (ch == '(' && removeLeft > 0)
            Dfs(index + 1, leftCount, rightCount,
                removeLeft - 1, removeRight);

        if (ch == ')' && removeRight > 0)
            Dfs(index + 1, leftCount, rightCount,
                removeLeft, removeRight - 1);

        path.Append(ch);

        if (ch != '(' && ch != ')')
        {
            Dfs(index + 1, leftCount, rightCount,
                removeLeft, removeRight);
        }
        else if (ch == '(')
        {
            Dfs(index + 1, leftCount + 1, rightCount,
                removeLeft, removeRight);
        }
        else if (rightCount < leftCount)
        {
            Dfs(index + 1, leftCount, rightCount + 1,
                removeLeft, removeRight);
        }

        path.Length--;
    }

    Dfs(0, 0, 0, leftRemove, rightRemove);
    return answer.ToList();
}
~~~

## 29. Word Break II — LC 140
**Pattern:** memoize all valid sentences from each start index. The suffix position completely describes the remaining subproblem.
~~~csharp
public IList<string> WordBreak(string s, IList<string> wordDict)
{
    var dictionary = new HashSet<string>(wordDict);
    var memo = new Dictionary<int, List<string>>();

    List<string> Dfs(int start)
    {
        if (memo.TryGetValue(start, out List<string> cached))
            return cached;

        var result = new List<string>();

        if (start == s.Length)
        {
            result.Add("");
            return result;
        }

        foreach (string word in dictionary)
        {
            if (start + word.Length > s.Length)
                continue;

            if (string.CompareOrdinal(
                    s, start, word, 0, word.Length) != 0)
                continue;

            List<string> suffixes = Dfs(start + word.Length);

            foreach (string suffix in suffixes)
            {
                result.Add(suffix.Length == 0
                    ? word
                    : word + " " + suffix);
            }
        }

        memo[start] = result;
        return result;
    }

    return Dfs(0);
}
~~~
The output itself can be exponential; memoization avoids recomputing the same suffix states.

## 30. Letter Tile Possibilities — LC 1079

**Pattern:** frequency-based backtracking. At each step, choose any character with a remaining count. Every non-empty prefix is one valid sequence. Time is proportional to the number of distinct sequences times the alphabet size; auxiliary space O(26).

~~~csharp
public int NumTilePossibilities(string tiles)
{
    int[] frequency = new int[26];

    foreach (char ch in tiles)
        frequency[ch - 'A']++;

    int Dfs()
    {
        int count = 0;

        for (int i = 0; i < 26; i++)
        {
            if (frequency[i] == 0)
                continue;

            count++;
            frequency[i]--;

            count += Dfs();

            frequency[i]++;
        }

        return count;
    }

    return Dfs();
}
~~~

## P2 mastery checklist
- [ ] Build and prune a Trie during grid DFS.
- [ ] Track remaining cells in a constrained path.
- [ ] Use bitmasks when the alphabet/state is small.
- [ ] Memoize by a complete future-relevant state.
- [ ] Handle numeric parsing and leading zeros safely.
