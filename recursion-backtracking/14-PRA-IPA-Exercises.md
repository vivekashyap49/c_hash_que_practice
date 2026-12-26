# 14 — PRA / IPA Practice Exercises

Attempt these in C# without looking at the solution files first.

## Beginner drills
1. Print 1 to N recursively.
2. Find factorial.
3. Find sum of array elements recursively.
4. Reverse a string recursively.
5. Check whether a string is a palindrome.
6. Generate all binary strings of length N.
7. Generate all subsets of an array.
8. Generate all permutations of distinct values.
9. Check whether a bracket string can be generated with valid nesting.
10. Find all combinations that sum to a target.

## PRA-style coding prompts

### Exercise A — Generate Subsets
Given an integer array, return every subset. The empty subset must be included.

### Exercise B — Unique Permutations
Given an array that may contain duplicates, return each distinct permutation exactly once.

### Exercise C — Combination Sum
Given positive candidates and a target, return all unique combinations that sum to target. A candidate may be reused.

### Exercise D — Palindrome Partitioning
Return all ways to split a string so that every part is a palindrome.

### Exercise E — Word Search
Given a character grid and a word, determine whether the word can be formed by adjacent horizontal/vertical cells without reusing a cell.

## Mini exercise — print all subsequences
~~~csharp
public IList<string> Subsequences(string s)
{
    var answer = new List<string>();
    var path = new System.Text.StringBuilder();

    void Dfs(int index)
    {
        if (index == s.Length)
        {
            answer.Add(path.ToString());
            return;
        }

        Dfs(index + 1);

        path.Append(s[index]);
        Dfs(index + 1);
        path.Length--;
    }

    Dfs(0);
    return answer;
}
~~~

## Assessment checklist
- [ ] I can explain base case and recursive progress.
- [ ] I can draw a recursion tree for n = 2 or n = 3.
- [ ] I can implement pick / not-pick.
- [ ] I can generate subsets and permutations.
- [ ] I know why permutations need used[].
- [ ] I know why combinations need a start index.
- [ ] I can handle duplicates after sorting.
- [ ] I can explain choose → explore → undo.
- [ ] I can safely mark and restore a grid cell.
- [ ] I can state time and auxiliary-space complexity.

## 40-minute revision drill
- 8 minutes: recursion fundamentals and base cases.
- 10 minutes: subsets and permutations.
- 10 minutes: Combination Sum and duplicate pruning.
- 12 minutes: Word Search or Generate Parentheses.


## Intermediate / advanced PRA-style prompts

### Exercise F — Generate Parentheses
Given n pairs of parentheses, generate every valid balanced string. Use open/close counters; never add a closing bracket when close == open.

### Exercise G — Restore IP Addresses
Given a digit string, return every valid IPv4 address that can be formed by splitting it into exactly four segments.

### Exercise H — N-Queens
Place n queens on an n × n board so that no two queens share a row, column or diagonal. Return all valid boards.

### Exercise I — Combination Sum II
Given candidates that may contain duplicates, return unique combinations that sum to target. Each input position can be used once.

### Exercise J — Beautiful Subsets
Count non-empty subsets where no two selected values differ by exactly k.

## Seven-day practice plan

- Day 1: Base cases, recursion tree, factorial, array/string recursion.
- Day 2: Subsets, subsequences and duplicate pruning.
- Day 3: Permutations, combinations and used[].
- Day 4: Combination Sum I/II/III and Generate Parentheses.
- Day 5: Palindrome partitioning, Restore IP and string branching.
- Day 6: Word Search, N-Queens and bucket partitioning.
- Day 7: Timed mock; review state restoration, pruning and complexity.

Attempt each prompt in C# before reading the matching solution. For a PRA-style assessment, prioritize subsets, permutations, combinations, parentheses and simple grid DFS before the advanced P2/P3 problems.
