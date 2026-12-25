# 19 — P1 Solutions: Questions 11–20

## 11. Letter Case Permutation — LC 784
**Pattern:** branch on letters; digits have one choice. Time O(2^L · n), where L is the number of letters.
~~~csharp
public IList<string> LetterCasePermutation(string s)
{
    var answer = new List<string>();
    char[] chars = s.ToCharArray();

    void Dfs(int index)
    {
        if (index == chars.Length)
        {
            answer.Add(new string(chars));
            return;
        }

        if (char.IsLetter(chars[index]))
        {
            char original = chars[index];

            chars[index] = char.ToLowerInvariant(original);
            Dfs(index + 1);

            chars[index] = char.ToUpperInvariant(original);
            Dfs(index + 1);

            chars[index] = original;
        }
        else
        {
            Dfs(index + 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

## 12. Palindrome Partitioning — LC 131
**Pattern:** try each possible substring and recurse only when it is a palindrome. Time exponential in string length.
~~~csharp
public IList<IList<string>> Partition(string s)
{
    var answer = new List<IList<string>>();
    var path = new List<string>();

    bool IsPalindrome(int left, int right)
    {
        while (left < right)
        {
            if (s[left++] != s[right--]) return false;
        }
        return true;
    }

    void Dfs(int start)
    {
        if (start == s.Length)
        {
            answer.Add(new List<string>(path));
            return;
        }

        for (int end = start; end < s.Length; end++)
        {
            if (!IsPalindrome(start, end)) continue;

            path.Add(s.Substring(start, end - start + 1));
            Dfs(end + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

## 13. Restore IP Addresses — LC 93
**Pattern:** exactly four valid numeric segments. Each segment has 1–3 digits, no leading zero unless it is "0", and value <= 255.
~~~csharp
public IList<string> RestoreIpAddresses(string s)
{
    var answer = new List<string>();
    var parts = new List<string>();

    void Dfs(int start)
    {
        int remainingParts = 4 - parts.Count;
        int remainingChars = s.Length - start;

        if (remainingChars < remainingParts ||
            remainingChars > remainingParts * 3)
            return;

        if (parts.Count == 4)
        {
            if (start == s.Length)
                answer.Add(string.Join(".", parts));
            return;
        }

        for (int length = 1; length <= 3 && start + length <= s.Length; length++)
        {
            if (length > 1 && s[start] == '0')
                break;

            string part = s.Substring(start, length);
            if (int.Parse(part) > 255)
                break;

            parts.Add(part);
            Dfs(start + length);
            parts.RemoveAt(parts.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

## 14. Word Search — LC 79
**Pattern:** grid DFS + visited matrix. Time O(R·C·4^L) upper bound; space O(L + R·C) including visited.
~~~csharp
public bool Exist(char[][] board, string word)
{
    if (string.IsNullOrEmpty(word)) return true;
    if (board == null || board.Length == 0 || board[0].Length == 0)
        return false;

    int rows = board.Length;
    int cols = board[0].Length;
    var visited = new bool[rows, cols];

    bool Dfs(int r, int c, int index)
    {
        if (r < 0 || r >= rows || c < 0 || c >= cols)
            return false;

        if (visited[r, c] || board[r][c] != word[index])
            return false;

        if (index == word.Length - 1)
            return true;

        visited[r, c] = true;

        bool found =
            Dfs(r + 1, c, index + 1) ||
            Dfs(r - 1, c, index + 1) ||
            Dfs(r, c + 1, index + 1) ||
            Dfs(r, c - 1, index + 1);

        visited[r, c] = false;
        return found;
    }

    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            if (Dfs(r, c, 0))
                return true;

    return false;
}
~~~

## 15. N-Queens — LC 51
**Pattern:** one queen per row + column and diagonal occupancy. Time is exponential; auxiliary space O(n).
~~~csharp
public IList<IList<string>> SolveNQueens(int n)
{
    var answer = new List<IList<string>>();
    var board = new char[n][];
    for (int r = 0; r < n; r++)
    {
        board[r] = new char[n];
        Array.Fill(board[r], '.');
    }

    bool[] columns = new bool[n];
    bool[] diag1 = new bool[2 * n - 1];
    bool[] diag2 = new bool[2 * n - 1];

    void Dfs(int row)
    {
        if (row == n)
        {
            var solution = new List<string>();
            for (int r = 0; r < n; r++)
                solution.Add(new string(board[r]));
            answer.Add(solution);
            return;
        }

        for (int col = 0; col < n; col++)
        {
            int d1 = row - col + n - 1;
            int d2 = row + col;
            if (columns[col] || diag1[d1] || diag2[d2])
                continue;

            columns[col] = diag1[d1] = diag2[d2] = true;
            board[row][col] = 'Q';

            Dfs(row + 1);

            board[row][col] = '.';
            columns[col] = diag1[d1] = diag2[d2] = false;
        }
    }

    Dfs(0);
    return answer;
}
~~~

## 16. N-Queens II — LC 52
**Pattern:** same constraints, count valid complete boards instead of storing them.
~~~csharp
public int TotalNQueens(int n)
{
    bool[] columns = new bool[n];
    bool[] diag1 = new bool[2 * n - 1];
    bool[] diag2 = new bool[2 * n - 1];
    int count = 0;

    void Dfs(int row)
    {
        if (row == n)
        {
            count++;
            return;
        }

        for (int col = 0; col < n; col++)
        {
            int d1 = row - col + n - 1;
            int d2 = row + col;

            if (columns[col] || diag1[d1] || diag2[d2])
                continue;

            columns[col] = diag1[d1] = diag2[d2] = true;
            Dfs(row + 1);
            columns[col] = diag1[d1] = diag2[d2] = false;
        }
    }

    Dfs(0);
    return count;
}
~~~

## 17. Sudoku Solver — LC 37
**Pattern:** choose an empty cell, try legal digits, recurse, and undo on failure. The platform expects the board to be modified in place.
~~~csharp
public void SolveSudoku(char[][] board)
{
    bool[,] rows = new bool[9, 10];
    bool[,] cols = new bool[9, 10];
    bool[,] boxes = new bool[9, 10];

    int Box(int r, int c) => (r / 3) * 3 + c / 3;

    for (int r = 0; r < 9; r++)
    {
        for (int c = 0; c < 9; c++)
        {
            if (board[r][c] == '.') continue;

            int digit = board[r][c] - '0';
            rows[r, digit] = true;
            cols[c, digit] = true;
            boxes[Box(r, c), digit] = true;
        }
    }

    bool Dfs(int position)
    {
        if (position == 81) return true;

        int r = position / 9;
        int c = position % 9;

        if (board[r][c] != '.')
            return Dfs(position + 1);

        int box = Box(r, c);

        for (int digit = 1; digit <= 9; digit++)
        {
            if (rows[r, digit] || cols[c, digit] || boxes[box, digit])
                continue;

            board[r][c] = (char)('0' + digit);
            rows[r, digit] = cols[c, digit] = boxes[box, digit] = true;

            if (Dfs(position + 1))
                return true;

            board[r][c] = '.';
            rows[r, digit] = cols[c, digit] = boxes[box, digit] = false;
        }

        return false;
    }

    Dfs(0);
}
~~~
The puzzle is guaranteed to have one solution. On success, the solved board is intentionally left in place.

## 18. Non-decreasing Subsequences — LC 491
**Pattern:** same-depth HashSet prevents duplicate choices; path must remain non-decreasing.
~~~csharp
public IList<IList<int>> FindSubsequences(int[] nums)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start)
    {
        if (path.Count >= 2)
            answer.Add(new List<int>(path));

        var usedAtThisDepth = new HashSet<int>();

        for (int i = start; i < nums.Length; i++)
        {
            if (path.Count > 0 && nums[i] < path[path.Count - 1])
                continue;

            if (!usedAtThisDepth.Add(nums[i]))
                continue;

            path.Add(nums[i]);
            Dfs(i + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

## 19. Combination Sum IV — LC 377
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

## 20. Matchsticks to Square — LC 473
**Pattern:** sort descending, assign each stick to one of four sides, and skip symmetric side states. Time exponential in the number of sticks.
~~~csharp
public bool Makesquare(int[] matchsticks)
{
    if (matchsticks == null || matchsticks.Length < 4)
        return false;

    long total = 0;
    foreach (int stick in matchsticks)
        total += stick;

    if (total % 4 != 0) return false;

    long target = total / 4;
    Array.Sort(matchsticks);
    Array.Reverse(matchsticks);

    if (matchsticks[0] > target) return false;

    long[] sides = new long[4];

    bool Dfs(int index)
    {
        if (index == matchsticks.Length)
            return sides[0] == target &&
                   sides[1] == target &&
                   sides[2] == target &&
                   sides[3] == target;

        int stick = matchsticks[index];

        for (int side = 0; side < 4; side++)
        {
            if (sides[side] + stick > target)
                continue;

            if (side > 0 && sides[side] == sides[side - 1])
                continue;

            sides[side] += stick;

            if (Dfs(index + 1))
                return true;

            sides[side] -= stick;

            if (sides[side] == 0)
                break;
        }

        return false;
    }

    return Dfs(0);
}
~~~
