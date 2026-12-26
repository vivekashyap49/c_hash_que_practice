# 20 — P3 Additional Dynamic Programming Solutions (Questions 46–60)

LeetCode-style methods; add `using System;` and `using System.Collections.Generic;` as needed. Each method is a separate solution, not one class to paste together.

These additions fill common interview gaps beyond the core 45-question roadmap. P3 means stretch practice; master P0 and P1 first.

## 46. Perfect Squares — #279

**State:** dp[x] = minimum number of perfect squares that sum to x.

~~~csharp
public int NumSquares(int n)
{
    int[] dp = new int[n + 1];
    Array.Fill(dp, n + 1);
    dp[0] = 0;

    for (int value = 1; value <= n; value++)
    {
        for (int root = 1; root * root <= value; root++)
        {
            int square = root * root;
            dp[value] = Math.Min(
                dp[value],
                dp[value - square] + 1);
        }
    }

    return dp[n];
}
~~~

**Complexity:** O(n√n) time, O(n) space. This is an unbounded minimum-count DP because each square may be used repeatedly.

## 47. Integer Break — #343

Split n into at least two positive integers to maximize their product.

~~~csharp
public int IntegerBreak(int n)
{
    int[] dp = new int[n + 1];

    for (int value = 2; value <= n; value++)
    {
        for (int first = 1; first < value; first++)
        {
            int remaining = value - first;

            dp[value] = Math.Max(
                dp[value],
                Math.Max(first * remaining,
                         first * dp[remaining]));
        }
    }

    return dp[n];
}
~~~

**Complexity:** O(n²) time, O(n) space. The two choices are to stop splitting the remaining part or to split it further.

## 48. Maximum Product Subarray — #152

Track both the maximum and minimum product ending at the current index. A negative number can turn the smallest product into the largest.

~~~csharp
public int MaxProduct(int[] nums)
{
    int maxEnding = nums[0];
    int minEnding = nums[0];
    int answer = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        int value = nums[i];

        if (value < 0)
        {
            int temp = maxEnding;
            maxEnding = minEnding;
            minEnding = temp;
        }

        maxEnding = Math.Max(value, maxEnding * value);
        minEnding = Math.Min(value, minEnding * value);
        answer = Math.Max(answer, maxEnding);
    }

    return answer;
}
~~~

**Complexity:** O(n) time, O(1) space. Input is non-empty. The problem guarantees the returned answer fits in int.

## 49. Minimum Falling Path Sum — #931

A cell can be reached from the three valid cells in the previous row.

~~~csharp
public int MinFallingPathSum(int[][] matrix)
{
    int n = matrix.Length;
    int[] previous = new int[n];

    Array.Copy(matrix[0], previous, n);

    for (int r = 1; r < n; r++)
    {
        int[] current = new int[n];

        for (int c = 0; c < n; c++)
        {
            int best = previous[c];

            if (c > 0)
                best = Math.Min(best, previous[c - 1]);

            if (c + 1 < n)
                best = Math.Min(best, previous[c + 1]);

            current[c] = matrix[r][c] + best;
        }

        previous = current;
    }

    int answer = previous[0];

    for (int c = 1; c < n; c++)
        answer = Math.Min(answer, previous[c]);

    return answer;
}
~~~

**Complexity:** O(n²) time, O(n) extra space.

## 50. Dungeon Game — #174

Work backward. dp[r,c] is the minimum health required before entering cell (r,c) to ensure health never falls below 1.

~~~csharp
public int CalculateMinimumHP(int[][] dungeon)
{
    int rows = dungeon.Length;
    int cols = dungeon[0].Length;
    const int INF = int.MaxValue;

    int[,] dp = new int[rows + 1, cols + 1];

    for (int r = 0; r <= rows; r++)
        for (int c = 0; c <= cols; c++)
            dp[r, c] = INF;

    dp[rows, cols - 1] = 1;
    dp[rows - 1, cols] = 1;

    for (int r = rows - 1; r >= 0; r--)
    {
        for (int c = cols - 1; c >= 0; c--)
        {
            int requiredAfterCell = Math.Min(
                dp[r + 1, c],
                dp[r, c + 1]);

            dp[r, c] = Math.Max(
                1,
                requiredAfterCell - dungeon[r][c]);
        }
    }

    return dp[0, 0];
}
~~~

**Complexity:** O(rows × cols) time and space. The answer is at least 1. Reverse DP is important because the health required now depends on the best requirement after leaving this cell.

## 51. Frog Jump — #403

The state must include both the stone position and the previous jump length.

~~~csharp
public bool CanCross(int[] stones)
{
    int n = stones.Length;

    if (n <= 1)
        return true;

    if (stones[1] != 1)
        return false;

    var positions = new HashSet<int>(stones);
    var jumpsAt = new Dictionary<int, HashSet<int>>();

    foreach (int position in stones)
        jumpsAt[position] = new HashSet<int>();

    jumpsAt[0].Add(0);

    foreach (int position in stones)
    {
        foreach (int lastJump in jumpsAt[position])
        {
            for (int nextJump = lastJump - 1;
                 nextJump <= lastJump + 1;
                 nextJump++)
            {
                if (nextJump <= 0)
                    continue;

                int nextPosition = position + nextJump;

                if (positions.Contains(nextPosition))
                    jumpsAt[nextPosition].Add(nextJump);
            }
        }
    }

    return jumpsAt[stones[n - 1]].Count > 0;
}
~~~

**Complexity:** O(n²) expected time and O(n²) space. Each stone can be reached with multiple possible last-jump lengths; storing only one boolean per stone is insufficient.

## 52. Arithmetic Slices — #413

Count contiguous arithmetic subarrays of length at least three.

~~~csharp
public int NumberOfArithmeticSlices(int[] nums)
{
    int endingHere = 0;
    int answer = 0;

    for (int i = 2; i < nums.Length; i++)
    {
        if (nums[i] - nums[i - 1] ==
            nums[i - 1] - nums[i - 2])
        {
            endingHere++;
            answer += endingHere;
        }
        else
        {
            endingHere = 0;
        }
    }

    return answer;
}
~~~

**Complexity:** O(n) time, O(1) space. endingHere counts the arithmetic slices that end at the current index.

## 53. Longest Arithmetic Subsequence — #1027

For every ending index, map a difference to the longest arithmetic subsequence with that difference.

~~~csharp
public int LongestArithSeqLength(int[] nums)
{
    int n = nums.Length;
    if (n <= 2)
        return n;

    var dp = new Dictionary<int, int>[n];

    for (int i = 0; i < n; i++)
        dp[i] = new Dictionary<int, int>();

    int answer = 2;

    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < i; j++)
        {
            int difference = nums[i] - nums[j];
            int length = 2;

            if (dp[j].TryGetValue(difference, out int previous))
                length = previous + 1;

            if (!dp[i].TryGetValue(difference, out int existing) ||
                length > existing)
            {
                dp[i][difference] = length;
            }

            answer = Math.Max(answer, length);
        }
    }

    return answer;
}
~~~

**Complexity:** O(n²) expected time and O(n²) space.

## 54. Russian Doll Envelopes — #354

Sort widths ascending and equal widths by height descending. Then find a strictly increasing subsequence of heights.

~~~csharp
public int MaxEnvelopes(int[][] envelopes)
{
    Array.Sort(envelopes, (a, b) =>
    {
        int widthOrder = a[0].CompareTo(b[0]);

        if (widthOrder != 0)
            return widthOrder;

        return b[1].CompareTo(a[1]);
    });

    var tails = new List<int>();

    foreach (int[] envelope in envelopes)
    {
        int height = envelope[1];
        int left = 0, right = tails.Count;

        while (left < right)
        {
            int mid = left + (right - left) / 2;

            if (tails[mid] < height)
                left = mid + 1;
            else
                right = mid;
        }

        if (left == tails.Count)
            tails.Add(height);
        else
            tails[left] = height;
    }

    return tails.Count;
}
~~~

**Complexity:** O(n log n) time, O(n) space. Descending height for equal widths prevents envelopes of equal width from entering the same increasing subsequence.

## 55. Paint House — #256

Each house must use a different color from its immediate neighbor.

~~~csharp
public int MinCost(int[][] costs)
{
    int n = costs.Length;

    if (n == 0)
        return 0;

    int red = costs[0][0];
    int blue = costs[0][1];
    int green = costs[0][2];

    for (int i = 1; i < n; i++)
    {
        int nextRed = costs[i][0] + Math.Min(blue, green);
        int nextBlue = costs[i][1] + Math.Min(red, green);
        int nextGreen = costs[i][2] + Math.Min(red, blue);

        red = nextRed;
        blue = nextBlue;
        green = nextGreen;
    }

    return Math.Min(red, Math.Min(blue, green));
}
~~~

**Complexity:** O(n) time, O(1) extra space. Compute all three next states before overwriting the previous states.

## 56. Number of Dice Rolls With Target Sum — #1155

For each die, build the next row from the previous row. Apply modulo at every addition.

~~~csharp
public int NumRollsToTarget(int n, int k, int target)
{
    const int MOD = 1_000_000_007;

    int[] dp = new int[target + 1];
    dp[0] = 1;

    for (int die = 1; die <= n; die++)
    {
        int[] next = new int[target + 1];

        for (int sum = 1; sum <= target; sum++)
        {
            for (int face = 1; face <= k && face <= sum; face++)
            {
                next[sum] = (next[sum] + dp[sum - face]) % MOD;
            }
        }

        dp = next;
    }

    return dp[target];
}
~~~

**Complexity:** O(n × target × k) time, O(target) space.

## 57. Count Square Submatrices with All Ones — #1277

At a cell containing 1, the largest square ending there depends on its top, left and top-left neighbors.

~~~csharp
public int CountSquares(int[][] matrix)
{
    int rows = matrix.Length;
    int cols = matrix[0].Length;
    int[,] dp = new int[rows + 1, cols + 1];

    int answer = 0;

    for (int r = 1; r <= rows; r++)
    {
        for (int c = 1; c <= cols; c++)
        {
            if (matrix[r - 1][c - 1] == 1)
            {
                dp[r, c] = 1 + Math.Min(
                    dp[r - 1, c],
                    Math.Min(dp[r, c - 1], dp[r - 1, c - 1]));

                answer += dp[r, c];
            }
        }
    }

    return answer;
}
~~~

**Complexity:** O(rows × cols) time and space. A cell with DP value x contributes x different all-ones squares.

## 58. Super Egg Drop — #887

Instead of asking how many moves are needed for each floor count, let dp[e] be the maximum number of floors that can be tested with the current number of moves and e eggs.

~~~csharp
public int SuperEggDrop(int k, int n)
{
    if (n == 0)
        return 0;

    if (k == 0)
        return -1;

    int[] dp = new int[k + 1];
    int moves = 0;

    while (dp[k] < n)
    {
        moves++;

        for (int eggs = k; eggs >= 1; eggs--)
        {
            dp[eggs] = dp[eggs] + dp[eggs - 1] + 1;
        }
    }

    return moves;
}
~~~

**Complexity:** O(k × moves) time, O(k) space, where moves is the returned minimum number of moves. Descending egg updates preserve the previous move's values.

## 59. Minimum Cost Tree From Leaf Values — #1130

Interval DP: choose the split between the left and right subtrees. The maximum leaf in each side determines the root cost.

~~~csharp
public int MctFromLeafValues(int[] arr)
{
    int n = arr.Length;
    if (n <= 1)
        return 0;

    int[,] maxLeaf = new int[n, n];

    for (int left = 0; left < n; left++)
    {
        maxLeaf[left, left] = arr[left];

        for (int right = left + 1; right < n; right++)
            maxLeaf[left, right] =
                Math.Max(maxLeaf[left, right - 1], arr[right]);
    }

    int[,] dp = new int[n, n];

    for (int length = 2; length <= n; length++)
    {
        for (int left = 0; left + length <= n; left++)
        {
            int right = left + length - 1;
            dp[left, right] = int.MaxValue;

            for (int split = left; split < right; split++)
            {
                int cost = dp[left, split] +
                           dp[split + 1, right] +
                           maxLeaf[left, split] *
                           maxLeaf[split + 1, right];

                dp[left, right] = Math.Min(dp[left, right], cost);
            }
        }
    }

    return dp[0, n - 1];
}
~~~

**Complexity:** O(n³) time, O(n²) space. A monotonic-stack solution is faster, but this interval DP makes the partition recurrence explicit.

## 60. Maximum Score from Performing Multiplication Operations — #1770

After i operations and choosing left elements times, the right pointer is determined: right = n - 1 - (i - left).

~~~csharp
public int MaximumScore(int[] nums, int[] multipliers)
{
    int n = nums.Length;
    int m = multipliers.Length;

    int[,] dp = new int[m + 1, m + 1];

    for (int operation = m - 1; operation >= 0; operation--)
    {
        for (int left = 0; left <= operation; left++)
        {
            int right = n - 1 - (operation - left);
            int takeLeft =
                multipliers[operation] * nums[left] +
                dp[operation + 1, left + 1];

            int takeRight =
                multipliers[operation] * nums[right] +
                dp[operation + 1, left];

            dp[operation, left] = Math.Max(takeLeft, takeRight);
        }
    }

    return dp[0, 0];
}
~~~

**Complexity:** O(m²) time and O(m²) space, where m is the number of multipliers.

## P3 pattern recap

| Question | Pattern to recognize |
|---:|---|
| 46 | Unbounded minimum-count DP |
| 47 | Integer partition / product DP |
| 48 | Track both maximum and minimum ending products |
| 49 | Rolling-row grid DP |
| 50 | Reverse grid DP with minimum required resource |
| 51 | Position + previous jump state |
| 52 | Count subarrays ending at current index |
| 53 | Difference-indexed subsequence DP |
| 54 | Sorting + LIS |
| 55 | Small finite state DP |
| 56 | Counting DP with rolling rows and modulo |
| 57 | Count all squares ending at each cell |
| 58 | Moves-based resource DP |
| 59 | Interval partition DP |
| 60 | Two-ended choice DP |
