# 19 — P1 Solutions: Questions 16–20

**Namespace note:** Include the namespaces needed by your submission: System, System.Collections.Generic, System.Linq and System.Text. The snippets omit repeated using directives for readability. Follow the exact judge signature and do not add Main when the platform expects only a class or method.
These cover constraint satisfaction, board placement and equal-bucket partitioning. Each snippet uses a common LeetCode C# method signature.

## 16. N-Queens — LC 51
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

## 17. N-Queens II — LC 52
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

## 18. Sudoku Solver — LC 37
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

## 19. Matchsticks to Square — LC 473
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

## 20. Partition to K Equal Sum Subsets — LC 698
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

## P1 mastery checklist
- [ ] Track columns and both diagonals for N-Queens.
- [ ] Validate Sudoku row, column and 3×3 box constraints.
- [ ] Sort descending before bucket assignment.
- [ ] Skip symmetric bucket states safely.
- [ ] Restore state after every failed branch.
