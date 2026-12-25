# 09 — Constraint-Based Backtracking

## 1. N-Queens — LC 51
Place one queen per row. A position is valid if its column and both diagonals are free.

For row r and column c:
- Column key: c.
- Main diagonal key: r - c + n - 1.
- Anti-diagonal key: r + c.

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

## 2. Sudoku Solver — LC 37
For each empty cell, try digits 1 through 9. A digit is valid if it is absent from the row, column and 3×3 box. Recurse; if the branch fails, restore '.' and try the next digit.

## 3. Partition to K Equal Sum Subsets — LC 698
The total sum must be divisible by k. Sort descending and fill one bucket at a time, never allowing a bucket sum above target. Skip equal choices at the same depth to reduce duplicate branches.

## 4. Matchsticks to Square — LC 473
The total length must be divisible by four. Sort descending and assign each matchstick to one of four sides. A side cannot exceed target.

## 5. Constraint-state checklist
- What decisions are being made?
- What makes a partial state invalid?
- Can a constraint be checked in O(1)?
- What state must be restored?
- Can symmetric branches be skipped?
- Is the first valid answer enough, or must all answers be collected?
