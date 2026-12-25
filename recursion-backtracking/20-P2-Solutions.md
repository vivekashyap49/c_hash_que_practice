# 20 — P2 Solutions: Questions 21–30

These problems combine backtracking with buckets, tries, grids, bitmasks and memoization.

## 21. Partition to K Equal Sum Subsets — LC 698
**Pattern:** sort descending and place each value into one of k equal-sum buckets. Time exponential; n is small in the original problem.
~~~csharp
public bool CanPartitionKSubsets(int[] nums, int k)
{
    if (k <= 0 || nums.Length < k) return false;

    int total = nums.Sum();
    if (total % k != 0) return false;

    int target = total / k;
    Array.Sort(nums);
    Array.Reverse(nums);

    if (nums[0] > target) return false;

    int[] buckets = new int[k];

    bool Dfs(int index)
    {
        if (index == nums.Length)
            return true;

        int value = nums[index];

        for (int i = 0; i < k; i++)
        {
            if (buckets[i] + value > target)
                continue;

            if (i > 0 && buckets[i] == buckets[i - 1])
                continue;

            buckets[i] += value;

            if (Dfs(index + 1))
                return true;

            buckets[i] -= value;

            if (buckets[i] == 0)
                break;
        }

        return false;
    }

    return Dfs(0);
}
~~~
The standard problem uses positive values and small n. For generalized large sums, use long for total, target and bucket sums.

## 22. Word Search II — LC 212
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

## 23. Unique Paths III — LC 980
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

## 24. Path with Maximum Gold — LC 1219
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

## 25. Maximum Length of a Concatenated String with Unique Characters — LC 1239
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

## 26. Remove Invalid Parentheses — LC 301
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

## 27. Expression Add Operators — LC 282
**Pattern:** build expressions recursively; track evaluated value and the last operand so multiplication can override the previous addition/subtraction.
~~~csharp
public IList<string> AddOperators(string num, int target)
{
    var answer = new List<string>();
    var path = new System.Text.StringBuilder();

    void Dfs(int index, long value, long lastOperand)
    {
        if (index == num.Length)
        {
            if (value == target)
                answer.Add(path.ToString());
            return;
        }

        long current = 0;

        for (int end = index; end < num.Length; end++)
        {
            if (end > index && num[index] == '0')
                break;

            current = current * 10 + (num[end] - '0');
            int oldLength = path.Length;

            if (index == 0)
            {
                path.Append(current);
                Dfs(end + 1, current, current);
                path.Length = oldLength;
            }
            else
            {
                path.Append('+').Append(current);
                Dfs(end + 1, value + current, current);
                path.Length = oldLength;

                path.Append('-').Append(current);
                Dfs(end + 1, value - current, -current);
                path.Length = oldLength;

                path.Append('*').Append(current);
                Dfs(end + 1,
                    value - lastOperand + lastOperand * current,
                    lastOperand * current);
                path.Length = oldLength;
            }
        }
    }

    Dfs(0, 0, 0);
    return answer;
}
~~~
The original problem's input length and target constraints fit 64-bit intermediate arithmetic. For more general inputs, add explicit overflow checks.

## 28. Split Array into Fibonacci Sequence — LC 842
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

## 30. Beautiful Arrangement — LC 526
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

## P2 mastery checklist
- Can explain bucket symmetry pruning.
- Can build and traverse a Trie.
- Can track remaining unvisited grid cells.
- Can use bitmasks for fixed alphabets.
- Can memoize by a complete state.
- Can handle operator precedence using the last operand.
