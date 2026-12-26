# 09 — Constraint-Based Backtracking

## 1. What is constraint backtracking?

A constraint problem asks you to build an arrangement while obeying rules. At each step:
1. Choose an unassigned variable or position.
2. Try a candidate value.
3. Check whether it violates a constraint.
4. If valid, assign it and recurse.
5. If the branch fails, undo the assignment.

The main difference from simple subsets is that not every choice is legal. The algorithm must maintain constraints while building the answer.

## 2. State design

For every constraint problem, identify:
- **Variables:** what must be assigned?
- **Domain:** which values can each variable take?
- **Constraints:** which combinations are forbidden?
- **Partial assignment:** what has already been assigned?
- **Completion:** when is every variable assigned?
- **Undo:** which assignment and constraint markers must be removed?

A good state makes validity checks fast, ideally O(1).

## 3. N-Queens — LC 51

Place one queen in each row so no two queens share a column or diagonal.

For a queen at row r and column c:
- Column key: c.
- Main diagonal key: r − c + n − 1.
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

Why one queen per row? The algorithm processes one row at a time, so a row conflict cannot occur. Only column and diagonal constraints need explicit checks.

## 4. N-Queens II — LC 52

The only difference is the required output. Instead of building and storing boards, increment a counter whenever row == n. This avoids output construction and uses less memory.

## 5. Sudoku Solver — LC 37

Each empty cell can contain digits 1 through 9. A digit is valid only if it does not already occur in:
- The same row.
- The same column.
- The same 3 × 3 box.

Box index for row r and column c:

~~~csharp
int box = (r / 3) * 3 + (c / 3);
~~~

Use three lookup tables:
- rows[r, digit]
- cols[c, digit]
- boxes[box, digit]

This makes checking a candidate O(1). Try a digit, mark all three tables, recurse, then undo if the branch fails.

### Better variable ordering: MRV

A basic solver selects the first empty cell. A stronger solver uses Minimum Remaining Values (MRV): choose the empty cell with the fewest legal digits.

Why? If a cell has only one possible digit, assigning it first may expose a contradiction early. MRV is a heuristic for search order; it does not change which solutions are valid.

The standard Sudoku implementation is in the P1 solutions file.

## 6. Partition to K Equal Sum Subsets — LC 698

Let total be the sum of all values. If total is not divisible by k, the answer is immediately false. Each bucket must sum to target = total / k.

A common strategy:
1. Sort values descending.
2. Place each value into a bucket without exceeding target.
3. Recurse to the next value.
4. Undo if the branch fails.
5. Skip buckets with the same current sum because they are symmetric.
6. If placing a value into an empty bucket fails, trying another empty bucket is equivalent at that recursion level.

Positive values and small n are important assumptions in the standard problem.

## 7. Matchsticks to Square — LC 473

This is the same equal-bucket idea with exactly four sides. The total must be divisible by four. Sort matchsticks descending and assign each one to a side whose sum remains at most target.

Try larger sticks first because they have fewer possible placements. This often detects impossible arrangements earlier.

## 8. Constraint-state checklist

Before coding:
- What is the next variable to assign?
- What is its candidate domain?
- How can I test a candidate quickly?
- What state changes when I assign it?
- What exact state must be undone?
- Can two choices be symmetric?
- Should I find one solution, count solutions or return every solution?
- Can variable ordering reduce the search tree?

## 9. Common mistakes

- Checking a constraint after making an irreversible change.
- Forgetting to undo a row, column, diagonal or bucket update.
- Using the wrong diagonal formula.
- Storing complete boards when only a count is required.
- Treating symmetric bucket choices as different.
- Applying MRV without keeping candidate counts consistent.
- Using int for totals that may overflow.

## 10. Practice ladder

1. Place one queen safely on a board.
2. N-Queens — LC 51.
3. N-Queens II — LC 52.
4. Sudoku Solver — LC 37.
5. Matchsticks to Square — LC 473.
6. Partition to K Equal Sum Subsets — LC 698.
