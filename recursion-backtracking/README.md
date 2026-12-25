# Recursion and Backtracking — C# DSA Practice

## Framework
Define state, choices and base case. Make a choice, recurse, then undo the choice. Copy the current path when adding an answer. Sort first when duplicate-skip logic is required.

## P0
[Fibonacci #509](https://leetcode.com/problems/fibonacci-number/), [Subsets #78](https://leetcode.com/problems/subsets/), [Permutations #46](https://leetcode.com/problems/permutations/), [Combination Sum #39](https://leetcode.com/problems/combination-sum/), [Phone Letter Combinations #17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/), [Generate Parentheses #22](https://leetcode.com/problems/generate-parentheses/).

## P1
[Subsets II #90](https://leetcode.com/problems/subsets-ii/), [Combination Sum II #40](https://leetcode.com/problems/combination-sum-ii/), [Palindrome Partitioning #131](https://leetcode.com/problems/palindrome-partitioning/), [Word Search #79](https://leetcode.com/problems/word-search/), [Permutations II #47](https://leetcode.com/problems/permutations-ii/), [Combinations #77](https://leetcode.com/problems/combinations/).

## P2
[N-Queens #51](https://leetcode.com/problems/n-queens/), [Sudoku Solver #37](https://leetcode.com/problems/sudoku-solver/), [Word Search II #212](https://leetcode.com/problems/word-search-ii/), [Restore IP #93](https://leetcode.com/problems/restore-ip-addresses/), [Expression Add Operators #282](https://leetcode.com/problems/expression-add-operators/).

## C# subsets template — O(n*2^n)
~~~csharp
public IList<IList<int>> Subsets(int[] nums)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start)
    {
        answer.Add(new List<int>(path));
        for (int i = start; i < nums.Length; i++)
        {
            path.Add(nums[i]);
            Dfs(i + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~
