# 18 — P0 Solutions: Questions 1–15

**Namespace note:** Include the namespaces needed by your submission: System, System.Collections.Generic, System.Linq and System.Text. The snippets omit repeated using directives for readability. Follow the exact judge signature and do not add Main when the platform expects only a class or method.
These are the 15 core patterns to master first. Each snippet uses a common LeetCode C# method signature.

## 1. Subsets — LC 78
**Pattern:** pick / not-pick. Time O(n·2^n) including output copies; path/stack O(n).
~~~csharp
public IList<IList<int>> Subsets(int[] nums)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int index)
    {
        if (index == nums.Length)
        {
            answer.Add(new List<int>(path));
            return;
        }

        Dfs(index + 1);

        path.Add(nums[index]);
        Dfs(index + 1);
        path.RemoveAt(path.Count - 1);
    }

    Dfs(0);
    return answer;
}
~~~

## 2. Subsets II — LC 90
**Pattern:** sort + skip duplicates at the same depth. Time O(n·2^n) worst case including copies.
~~~csharp
public IList<IList<int>> SubsetsWithDup(int[] nums)
{
    Array.Sort(nums);
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start)
    {
        answer.Add(new List<int>(path));

        for (int i = start; i < nums.Length; i++)
        {
            if (i > start && nums[i] == nums[i - 1])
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

## 3. Permutations — LC 46
**Pattern:** used[] array. Time O(n·n!), path/stack O(n).
~~~csharp
public IList<IList<int>> Permute(int[] nums)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();
    var used = new bool[nums.Length];

    void Dfs()
    {
        if (path.Count == nums.Length)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i]) continue;

            used[i] = true;
            path.Add(nums[i]);

            Dfs();

            path.RemoveAt(path.Count - 1);
            used[i] = false;
        }
    }

    Dfs();
    return answer;
}
~~~

## 4. Permutations II — LC 47
**Pattern:** sort + used[] + previous-equal-used rule. Time O(n·n!) worst case.
~~~csharp
public IList<IList<int>> PermuteUnique(int[] nums)
{
    Array.Sort(nums);
    var answer = new List<IList<int>>();
    var path = new List<int>();
    var used = new bool[nums.Length];

    void Dfs()
    {
        if (path.Count == nums.Length)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i]) continue;

            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])
                continue;

            used[i] = true;
            path.Add(nums[i]);
            Dfs();
            path.RemoveAt(path.Count - 1);
            used[i] = false;
        }
    }

    Dfs();
    return answer;
}
~~~

## 5. Combinations — LC 77
**Pattern:** start index + choose k. Time O(k·C(n,k)) including copies.
~~~csharp
public IList<IList<int>> Combine(int n, int k)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start)
    {
        if (path.Count == k)
        {
            answer.Add(new List<int>(path));
            return;
        }

        int needed = k - path.Count;
        for (int value = start; value <= n - needed + 1; value++)
        {
            path.Add(value);
            Dfs(value + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(1);
    return answer;
}
~~~

## 6. Combination Sum — LC 39
**Pattern:** reuse candidate by recursing with the same index. Candidates are positive. Time is exponential; depth is bounded by target / minimum candidate.
~~~csharp
public IList<IList<int>> CombinationSum(int[] candidates, int target)
{
    Array.Sort(candidates);
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start, int remaining)
    {
        if (remaining == 0)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = start; i < candidates.Length; i++)
        {
            if (candidates[i] > remaining) break;

            path.Add(candidates[i]);
            Dfs(i, remaining - candidates[i]);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0, target);
    return answer;
}
~~~

## 7. Combination Sum II — LC 40
**Pattern:** each input position used once; sort and skip duplicates at the same depth.
~~~csharp
public IList<IList<int>> CombinationSum2(int[] candidates, int target)
{
    Array.Sort(candidates);
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start, int remaining)
    {
        if (remaining == 0)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = start; i < candidates.Length; i++)
        {
            if (i > start && candidates[i] == candidates[i - 1])
                continue;

            if (candidates[i] > remaining) break;

            path.Add(candidates[i]);
            Dfs(i + 1, remaining - candidates[i]);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0, target);
    return answer;
}
~~~

## 8. Combination Sum III — LC 216
**Pattern:** choose k distinct digits from 1 to 9 whose sum is n.
~~~csharp
public IList<IList<int>> CombinationSum3(int k, int n)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start, int remaining)
    {
        if (path.Count == k)
        {
            if (remaining == 0)
                answer.Add(new List<int>(path));
            return;
        }

        int needed = k - path.Count;

        for (int value = start; value <= 9; value++)
        {
            if (value > remaining) break;
            if (10 - value < needed) break;

            path.Add(value);
            Dfs(value + 1, remaining - value);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(1, n);
    return answer;
}
~~~

## 9. Generate Parentheses — LC 22
**Pattern:** only add a closing bracket when close < open. Time O(Catalan(n)·n) including strings.
~~~csharp
public IList<string> GenerateParenthesis(int n)
{
    var answer = new List<string>();
    var path = new System.Text.StringBuilder();

    void Dfs(int open, int close)
    {
        if (path.Length == 2 * n)
        {
            answer.Add(path.ToString());
            return;
        }

        if (open < n)
        {
            path.Append('(');
            Dfs(open + 1, close);
            path.Length--;
        }

        if (close < open)
        {
            path.Append(')');
            Dfs(open, close + 1);
            path.Length--;
        }
    }

    Dfs(0, 0);
    return answer;
}
~~~

## 10. Letter Combinations of a Phone Number — LC 17
**Pattern:** choose one letter for each digit. Time O(4^n) upper bound, output-dependent.
~~~csharp
public IList<string> LetterCombinations(string digits)
{
    if (string.IsNullOrEmpty(digits))
        return new List<string>();

    string[] map =
    {
        "", "", "abc", "def", "ghi",
        "jkl", "mno", "pqrs", "tuv", "wxyz"
    };

    var answer = new List<string>();
    var path = new System.Text.StringBuilder();

    void Dfs(int index)
    {
        if (index == digits.Length)
        {
            answer.Add(path.ToString());
            return;
        }

        string letters = map[digits[index] - '0'];
        foreach (char ch in letters)
        {
            path.Append(ch);
            Dfs(index + 1);
            path.Length--;
        }
    }

    Dfs(0);
    return answer;
}
~~~

## P0 mastery checklist
- Can explain pick/not-pick and loop-based DFS.
- Can distinguish permutation from combination.
- Can explain why LC 39 uses i but LC 40 uses i + 1.
- Can remove duplicate outputs without removing valid combinations.
- Can enforce constraints while generating parentheses.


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

## 15. Non-decreasing Subsequences — LC 491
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