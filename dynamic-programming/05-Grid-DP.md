# 05 — Grid Dynamic Programming

Grid DP often asks for path counts, minimum path cost, or maximum collected value.

## 1. Unique Paths
From a cell, the last move came from above or left:
`dp[r][c] = dp[r - 1][c] + dp[r][c - 1]`.

Space-optimized implementation:
~~~csharp
public int UniquePaths(int m, int n)
{
    int[] dp = new int[n];
    Array.Fill(dp, 1);

    for (int r = 1; r < m; r++)
    {
        for (int c = 1; c < n; c++)
            dp[c] += dp[c - 1];
    }

    return dp[n - 1];
}
~~~
Time O(mn), space O(n).

## 2. Unique Paths II — obstacles
A blocked cell has zero paths. The start cell has one path only if it is not blocked:
~~~csharp
public int UniquePathsWithObstacles(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;
    int[] dp = new int[cols];

    dp[0] = grid[0][0] == 1 ? 0 : 1;

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (grid[r][c] == 1)
            {
                dp[c] = 0;
            }
            else if (c > 0)
            {
                dp[c] += dp[c - 1];
            }
        }
    }

    return dp[cols - 1];
}
~~~
Time O(mn), space O(n). Use long or modulo if the problem requires it.

## 3. Minimum Path Sum
For each cell, add its value to the cheaper of the top and left predecessor:
~~~csharp
public int MinPathSum(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;
    int[] dp = new int[cols];

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (r == 0 && c == 0)
                dp[c] = grid[r][c];
            else if (r == 0)
                dp[c] = dp[c - 1] + grid[r][c];
            else if (c == 0)
                dp[c] += grid[r][c];
            else
                dp[c] = Math.Min(dp[c], dp[c - 1]) + grid[r][c];
        }
    }

    return dp[cols - 1];
}
~~~
Time O(mn), space O(n).

## 4. Triangle minimum path
Start from the bottom row. For each cell, choose the cheaper of the two children:
~~~csharp
public int MinimumTotal(IList<IList<int>> triangle)
{
    int n = triangle.Count;
    int[] dp = new int[n];

    for (int c = 0; c < n; c++)
        dp[c] = triangle[n - 1][c];

    for (int r = n - 2; r >= 0; r--)
    {
        for (int c = 0; c <= r; c++)
        {
            dp[c] = triangle[r][c] +
                    Math.Min(dp[c], dp[c + 1]);
        }
    }

    return dp[0];
}
~~~
Time O(n²), space O(n).

## 5. Falling Path Sum
At each cell, consider the valid predecessor cells directly above, above-left and above-right. Handle boundaries explicitly.

## 6. Cherry Pickup II
Two robots move row by row. State is `dp[row][col1][col2]`; both robots' positions are needed because their future choices depend on both columns.

A 3D DP has O(rows × cols²) states and up to 9 transitions per state. Optimize to two 2D layers.

## 7. Grid DP checklist
- Are moves only right/down, or can they move in more directions?
- Is there an obstacle?
- Is the answer number of paths, min cost, or max reward?
- Does a state need more than row and column?
- Is the start blocked?
- Can the answer overflow int?
- Is in-place update safe, or should two rows be retained?
