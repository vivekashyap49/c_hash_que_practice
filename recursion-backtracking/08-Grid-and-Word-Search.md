# 08 — Grid and Word-Search Backtracking

## 1. Grid DFS state

A grid problem usually tracks:
- Current row and column.
- Current word index, path length or accumulated score.
- Visited cells.
- Any constraint such as obstacle, character match or remaining steps.

The four common directions are up, down, left and right.

~~~csharp
int[][] directions =
{
    new[] { -1, 0 },
    new[] { 1, 0 },
    new[] { 0, -1 },
    new[] { 0, 1 }
};
~~~

For each move, calculate the next row and column and check bounds before accessing the grid.

## 2. Word Search — LC 79

Find whether a word can be formed by adjacent cells. A cell cannot be reused in the same path.

~~~csharp
public bool Exist(char[][] board, string word)
{
    if (string.IsNullOrEmpty(word))
        return true;

    int rows = board.Length;
    int cols = board[0].Length;

    bool Dfs(int r, int c, int index)
    {
        if (index == word.Length)
            return true;

        if (r < 0 || r >= rows || c < 0 || c >= cols)
            return false;

        if (board[r][c] != word[index])
            return false;

        char saved = board[r][c];
        board[r][c] = '#';

        bool found =
            Dfs(r + 1, c, index + 1) ||
            Dfs(r - 1, c, index + 1) ||
            Dfs(r, c + 1, index + 1) ||
            Dfs(r, c - 1, index + 1);

        board[r][c] = saved;
        return found;
    }

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (Dfs(r, c, 0))
                return true;
        }
    }

    return false;
}
~~~

The base case is checked before bounds because index == word.Length means the last required character has already been matched by the previous call.

The marker '#' is safe only because the standard problem uses letters. If any character can appear, use a separate bool[,] visited array.

## 3. The mark → explore → restore rule

This is the most important grid backtracking pattern:

1. Save the original cell value.
2. Mark the cell as visited.
3. Explore all legal neighbors.
4. Restore the original value before returning.

If you return early before restoring, sibling branches may see a cell as incorrectly visited.

## 4. Grid safety checklist

Before accessing a neighbor:
- Check row >= 0.
- Check row < rows.
- Check column >= 0.
- Check column < cols.
- Check obstacle / blocked cell.
- Check visited status.
- Check whether diagonal movement is allowed by the prompt.

Do not assume diagonal moves are allowed.

## 5. Complexity of Word Search

For R rows, C columns and a word of length L:
- There are R × C possible starting cells.
- The first cell has at most four directions.
- After the first move, the previous cell is blocked, so at most three new directions remain.

A common upper bound is O(R × C × 3^(L−1)), often simplified to O(R × C × 4^L). Auxiliary recursion/visited space is O(L), excluding the board.

## 6. Maximum Gold — LC 1219

Start DFS from each positive cell. Add the current gold, mark the cell, explore neighbors and restore it. Track the best path sum.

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

        int nextBest = 0;
        nextBest = Math.Max(nextBest, Dfs(r + 1, c));
        nextBest = Math.Max(nextBest, Dfs(r - 1, c));
        nextBest = Math.Max(nextBest, Dfs(r, c + 1));
        nextBest = Math.Max(nextBest, Dfs(r, c - 1));

        grid[r][c] = gold;
        return gold + nextBest;
    }

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (grid[r][c] > 0)
                best = Math.Max(best, Dfs(r, c));
        }
    }

    return best;
}
~~~

The method temporarily changes a visited cell to zero and restores it after exploring. This is safe because zero represents an unusable cell in the problem.

## 7. Unique Paths III — LC 980

This problem requires visiting every non-obstacle cell exactly once, then reaching the end.

State:
- Current row and column.
- Number of non-obstacle cells still to visit.
- Visited state.

At the start, count the starting cell and all empty cells. Each move reduces the remaining count. Reaching the ending cell is valid only when no required cell remains unvisited.

Do not treat this like ordinary shortest-path BFS: the path must cover every usable cell exactly once.

## 8. Word Search II — LC 212

Searching each word independently repeats work when words share prefixes. A Trie stores shared prefixes.

Process:
1. Insert every word into a Trie.
2. Start DFS from every board cell.
3. Follow only Trie edges matching the current board character.
4. When a terminal word is found, add it to the answer.
5. Mark the board cell, explore neighbors, and restore it.
6. Remove exhausted Trie branches when safe to reduce future work.

The full implementation is in the P2 solution file.

## 9. When to use a separate visited array

Use a separate bool[,] when:
- Every character could be a valid grid value.
- Modifying the input is not allowed.
- The original cell value cannot be represented by a safe marker.
- The problem needs to preserve the board throughout the search.

~~~csharp
bool[,] visited = new bool[rows, cols];

visited[r, c] = true;
Dfs(nextRow, nextCol);
visited[r, c] = false;
~~~

For a C# rectangular two-dimensional array, use visited[r, c]. For a jagged array declared as bool[][], use visited[r][c].

## 10. Common mistakes

- Checking the board before checking bounds.
- Forgetting to mark a cell before recursion.
- Forgetting to restore a cell after recursion.
- Reusing a cell in the same path.
- Returning early without restoring shared state.
- Using the wrong direction set.
- Confusing path length with remaining cells.
- Assuming a successful path can stop the search when all paths must be counted.

## 11. Practice ladder

1. Count cells in a grid.
2. Flood fill.
3. Word Search — LC 79.
4. Maximum Gold — LC 1219.
5. Unique Paths III — LC 980.
6. Word Search II — LC 212.
