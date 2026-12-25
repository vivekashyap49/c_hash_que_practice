# 08 — Grid and Word-Search Backtracking

## 1. Four directions
A common direction array:
~~~csharp
int[][] directions =
{
    new[] { 1, 0 },
    new[] { -1, 0 },
    new[] { 0, 1 },
    new[] { 0, -1 }
};
~~~

## 2. Word Search — LC 79
Start at each cell matching the first character. Mark the current cell as visited, explore four neighbors, then restore the original character.

~~~csharp
public bool Exist(char[][] board, string word)
{
    int rows = board.Length;
    int cols = board[0].Length;

    bool Dfs(int r, int c, int index)
    {
        if (index == word.Length) return true;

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
        for (int c = 0; c < cols; c++)
            if (Dfs(r, c, 0))
                return true;

    return false;
}
~~~
The standard problem uses letters, so '#' can be used as a visited marker. In a general problem, use a separate bool[,] visited array.

## 3. Unique Paths III — LC 980
Count all empty squares and the start square. DFS must visit every non-obstacle square exactly once before reaching the end. Mark and restore cells.

## 4. Maximum Gold — LC 1219
Start at every positive cell. Collect its gold, mark visited, explore neighbors, restore the cell, and return the maximum path sum.

## 5. Word Search II — LC 212
A Trie shares common prefixes between words. DFS follows board characters through Trie children; when a terminal word is found, add it and clear the terminal marker to avoid duplicates.

## 6. Grid safety checklist
- Check bounds before accessing a cell.
- Reject obstacles and already-visited cells.
- Mark before recursion.
- Restore after recursion, even when a branch succeeds.
- Do not revisit a cell if the problem forbids it.
- Confirm whether diagonal movement is allowed.
