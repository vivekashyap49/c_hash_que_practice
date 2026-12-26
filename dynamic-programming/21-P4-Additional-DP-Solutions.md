# 21 — P4 Additional Dynamic Programming Solutions in C# (Questions 61–70)

These ten additions target gaps in the earlier roadmap: tree DP, interval partitioning, job scheduling, bounded-step counting, grid bitmask DP, sequence chains and string deletion cost.

Each method is a separate LeetCode-style solution. For tree questions, use the platform-provided TreeNode type. Add System, System.Collections.Generic and other namespaces only when required by the judge.

## 61. House Robber III — #337

**Pattern:** Tree DP. Return two values from each subtree: maximum money if the current node is robbed, and maximum money if it is skipped.

~~~csharp
public int Rob(TreeNode root)
{
    int[] Dfs(TreeNode node)
    {
        if (node == null)
            return new int[] { 0, 0 };

        int[] left = Dfs(node.left);
        int[] right = Dfs(node.right);

        int rob = node.val + left[1] + right[1];

        int skip =
            Math.Max(left[0], left[1]) +
            Math.Max(right[0], right[1]);

        return new int[] { rob, skip };
    }

    int[] answer = Dfs(root);
    return Math.Max(answer[0], answer[1]);
}
~~~

**Complexity:** O(n) time, O(h) recursion stack, where h is tree height. Each node is processed once.

## 62. Binary Tree Maximum Path Sum — #124

**Pattern:** Tree DP with a postorder DFS. A path returned to the parent can extend through only one child, but the global best path may pass through both children.

~~~csharp
public int MaxPathSum(TreeNode root)
{
    int best = int.MinValue;

    int Dfs(TreeNode node)
    {
        if (node == null)
            return 0;

        int left = Math.Max(0, Dfs(node.left));
        int right = Math.Max(0, Dfs(node.right));

        int pathThroughNode = node.val + left + right;
        best = Math.Max(best, pathThroughNode);

        return node.val + Math.Max(left, right);
    }

    Dfs(root);
    return best;
}
~~~

**Complexity:** O(n) time, O(h) recursion stack. Keeping the global answer separate is essential: the maximum path need not start at the root.

## 63. Minimum Cost to Cut a Stick — #1547

**Pattern:** Interval partition DP. Choose the first cut made inside each interval. Smaller left and right intervals are solved independently.

~~~csharp
public int MinCost(int n, int[] cuts)
{
    int m = cuts.Length;
    int[] points = new int[m + 2];

    points[0] = 0;
    points[m + 1] = n;

    for (int i = 0; i < m; i++)
        points[i + 1] = cuts[i];

    Array.Sort(points);

    int[,] dp = new int[m + 2, m + 2];

    // gap is the distance between the boundary indices.
    for (int gap = 2; gap < m + 2; gap++)
    {
        for (int left = 0; left + gap < m + 2; left++)
        {
            int right = left + gap;
            dp[left, right] = int.MaxValue;

            for (int firstCut = left + 1;
                 firstCut < right;
                 firstCut++)
            {
                int cost =
                    points[right] - points[left] +
                    dp[left, firstCut] +
                    dp[firstCut, right];

                dp[left, right] =
                    Math.Min(dp[left, right], cost);
            }
        }
    }

    return dp[0, m + 1];
}
~~~

**Complexity:** O(m³) time and O(m²) space, where m is the number of cuts. If there are no cuts, the answer is zero.

## 64. Minimum Difficulty of a Job Schedule — #1335

**Pattern:** Partition DP. dp[day, i] is the minimum total difficulty for scheduling the first i jobs across exactly day days. Try every possible start of the final day's job block.

~~~csharp
public int MinDifficulty(int[] jobDifficulty, int d)
{
    int n = jobDifficulty.Length;

    if (n < d)
        return -1;

    const int INF = int.MaxValue / 4;
    int[,] dp = new int[d + 1, n + 1];

    for (int day = 0; day <= d; day++)
    {
        for (int i = 0; i <= n; i++)
            dp[day, i] = INF;
    }

    dp[0, 0] = 0;

    for (int day = 1; day <= d; day++)
    {
        for (int i = day; i <= n; i++)
        {
            int hardest = 0;

            // The final day receives jobs j through i - 1.
            for (int j = i - 1; j >= day - 1; j--)
            {
                hardest = Math.Max(hardest, jobDifficulty[j]);

                if (dp[day - 1, j] != INF)
                {
                    dp[day, i] = Math.Min(
                        dp[day, i],
                        dp[day - 1, j] + hardest);
                }
            }
        }
    }

    return dp[d, n];
}
~~~

**Complexity:** O(d × n²) time and O(d × n) space. At least one job must be assigned to each day.

## 65. Number of Ways to Stay in the Same Place After Some Steps — #1269

**Pattern:** Bounded 1D counting DP. At each step, the pointer can stay, move left or move right. It cannot move beyond the array or below index zero.

~~~csharp
public int NumWays(int steps, int arrLen)
{
    const int MOD = 1_000_000_007;

    int maxPosition = Math.Min(arrLen - 1, steps);
    int[] dp = new int[maxPosition + 1];
    dp[0] = 1;

    for (int step = 1; step <= steps; step++)
    {
        int[] next = new int[maxPosition + 1];

        for (int position = 0;
             position <= maxPosition;
             position++)
        {
            long ways = dp[position];

            if (position > 0)
                ways += dp[position - 1];

            if (position < maxPosition)
                ways += dp[position + 1];

            next[position] = (int)(ways % MOD);
        }

        dp = next;
    }

    return dp[0];
}
~~~

**Complexity:** O(steps × min(arrLen, steps)) time and O(min(arrLen, steps)) space. The rolling array preserves the previous step's states.

## 66. Unique Paths III — #980

**Pattern:** Grid bitmask DP / memoized DFS. A state must record both the current cell and the set of walkable cells already visited. The path must visit every non-obstacle cell exactly once.

~~~csharp
public int UniquePathsIII(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;

    int[,] id = new int[rows, cols];

    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        id[r, c] = -1;

    int startR = 0, startC = 0;
    int endR = 0, endC = 0;
    int cellCount = 0;

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (grid[r][c] == -1)
                continue;

            id[r, c] = cellCount++;

            if (grid[r][c] == 1)
            {
                startR = r;
                startC = c;
            }
            else if (grid[r][c] == 2)
            {
                endR = r;
                endC = c;
            }
        }
    }

    int fullMask = (1 << cellCount) - 1;
    int startMask = 1 << id[startR, startC];

    var memo = new Dictionary<(int cell, int mask), int>();

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    int Dfs(int r, int c, int mask)
    {
        if (r == endR && c == endC)
            return mask == fullMask ? 1 : 0;

        int currentId = id[r, c];
        var state = (currentId, mask);

        if (memo.TryGetValue(state, out int cached))
            return cached;

        int ways = 0;

        for (int direction = 0; direction < 4; direction++)
        {
            int nr = r + dr[direction];
            int nc = c + dc[direction];

            if (nr < 0 || nr >= rows ||
                nc < 0 || nc >= cols)
                continue;

            int nextId = id[nr, nc];

            if (nextId == -1)
                continue;

            int bit = 1 << nextId;

            if ((mask & bit) != 0)
                continue;

            ways += Dfs(nr, nc, mask | bit);
        }

        memo[state] = ways;
        return ways;
    }

    return Dfs(startR, startC, startMask);
}
~~~

**Complexity:** O(K × 2^K) states/transitions up to a constant grid degree, O(K × 2^K) worst-case memo space, where K is the number of non-obstacle cells. The problem limits K to at most 20.

## 67. Longest String Chain — #1048

**Pattern:** Sort by word length. For each word, remove one character at a time; each resulting shorter word can be its predecessor.

~~~csharp
public int LongestStrChain(string[] words)
{
    Array.Sort(words, (a, b) =>
        a.Length.CompareTo(b.Length));

    var best = new Dictionary<string, int>();
    int answer = 0;

    foreach (string word in words)
    {
        int current = 1;

        for (int i = 0; i < word.Length; i++)
        {
            string previous = word.Remove(i, 1);

            if (best.TryGetValue(previous, out int length))
                current = Math.Max(current, length + 1);
        }

        best[word] = current;
        answer = Math.Max(answer, current);
    }

    return answer;
}
~~~

**Complexity:** O(N × L²) time with string creation, O(N × L) space, where N is the number of words and L is maximum word length.

## 68. Largest Divisible Subset — #368

**Pattern:** LIS-style sequence DP after sorting. A number can extend a subset when it is divisible by the previous selected number.

~~~csharp
public IList<int> LargestDivisibleSubset(int[] nums)
{
    int n = nums.Length;

    if (n == 0)
        return new List<int>();

    Array.Sort(nums);

    int[] length = new int[n];
    int[] parent = new int[n];

    Array.Fill(length, 1);
    Array.Fill(parent, -1);

    int bestLength = 1;
    int bestIndex = 0;

    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < i; j++)
        {
            if (nums[i] % nums[j] == 0 &&
                length[j] + 1 > length[i])
            {
                length[i] = length[j] + 1;
                parent[i] = j;
            }
        }

        if (length[i] > bestLength)
        {
            bestLength = length[i];
            bestIndex = i;
        }
    }

    var answer = new List<int>();

    while (bestIndex != -1)
    {
        answer.Add(nums[bestIndex]);
        bestIndex = parent[bestIndex];
    }

    answer.Reverse();
    return answer;
}
~~~

**Complexity:** O(n²) time and O(n) auxiliary space. The input contains positive integers.

## 69. Minimum ASCII Delete Sum for Two Strings — #712

**Pattern:** 2D string DP. dp[i,j] is the minimum ASCII deletion cost to make the suffixes starting at i and j equal.

~~~csharp
public int MinimumDeleteSum(string s1, string s2)
{
    int m = s1.Length;
    int n = s2.Length;

    int[,] dp = new int[m + 1, n + 1];

    for (int i = m - 1; i >= 0; i--)
        dp[i, n] = dp[i + 1, n] + s1[i];

    for (int j = n - 1; j >= 0; j--)
        dp[m, j] = dp[m, j + 1] + s2[j];

    for (int i = m - 1; i >= 0; i--)
    {
        for (int j = n - 1; j >= 0; j--)
        {
            if (s1[i] == s2[j])
            {
                dp[i, j] = dp[i + 1, j + 1];
            }
            else
            {
                int deleteFromFirst =
                    s1[i] + dp[i + 1, j];

                int deleteFromSecond =
                    s2[j] + dp[i, j + 1];

                dp[i, j] = Math.Min(
                    deleteFromFirst,
                    deleteFromSecond);
            }
        }
    }

    return dp[0, 0];
}
~~~

**Complexity:** O(m × n) time and O(m × n) space. Empty-string suffixes are handled by the final row and column.

## 70. Maximize Score After N Operations — #1799

**Pattern:** Bitmask DP. The mask records used numbers. The operation number is determined by the number of selected pairs, so it does not need a separate state dimension.

~~~csharp
public int MaxScore(int[] nums)
{
    int n = nums.Length;
    int fullMask = (1 << n) - 1;

    int[] memo = new int[1 << n];
    Array.Fill(memo, -1);

    int Gcd(int a, int b)
    {
        while (b != 0)
        {
            int remainder = a % b;
            a = b;
            b = remainder;
        }

        return a;
    }

    int CountBits(int mask)
    {
        int count = 0;

        while (mask != 0)
        {
            count += mask & 1;
            mask >>= 1;
        }

        return count;
    }

    int Dfs(int mask)
    {
        if (mask == fullMask)
            return 0;

        if (memo[mask] != -1)
            return memo[mask];

        int operation = CountBits(mask) / 2 + 1;
        int best = 0;

        for (int i = 0; i < n; i++)
        {
            if ((mask & (1 << i)) != 0)
                continue;

            for (int j = i + 1; j < n; j++)
            {
                if ((mask & (1 << j)) != 0)
                    continue;

                int nextMask =
                    mask | (1 << i) | (1 << j);

                int score =
                    operation * Gcd(nums[i], nums[j]) +
                    Dfs(nextMask);

                best = Math.Max(best, score);
            }
        }

        memo[mask] = best;
        return best;
    }

    return Dfs(0);
}
~~~

**Complexity:** O(n² × 2^n) time and O(2^n) memo space. The problem has a small even array length (at most 14), making bitmask DP feasible.

## P4 pattern recap

| Question | Problem | Main pattern |
|---:|---|---|
| 61 | House Robber III | Tree DP: rob / skip |
| 62 | Binary Tree Maximum Path Sum | Postorder tree DP |
| 63 | Minimum Cost to Cut a Stick | Interval partition DP |
| 64 | Minimum Difficulty of a Job Schedule | Day / prefix partition DP |
| 65 | Number of Ways to Stay in the Same Place | Bounded 1D counting DP |
| 66 | Unique Paths III | Grid + visited bitmask |
| 67 | Longest String Chain | Sorting + sequence DP |
| 68 | Largest Divisible Subset | LIS-style DP + reconstruction |
| 69 | Minimum ASCII Delete Sum | 2D string DP |
| 70 | Maximize Score After N Operations | Pairing bitmask DP |
