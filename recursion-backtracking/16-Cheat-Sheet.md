# 16 — Recursion & Backtracking Cheat Sheet

## Universal template
~~~csharp
void Dfs(State state)
{
    if (IsComplete(state))
    {
        answer.Add(CopyCurrentPath());
        return;
    }

    foreach (var choice in GetChoices(state))
    {
        if (!IsValid(choice, state)) continue;

        Apply(choice, state);
        Dfs(state);
        Undo(choice, state);
    }
}
~~~

## Subsets
Two choices per index: skip or take.

## Permutations
Loop through all indices; skip used indices; set used true; recurse; reset false.

## Combinations
Loop from start; recurse with i + 1.

## Combination Sum
- Unlimited reuse: recurse with i.
- Single use: recurse with i + 1.
- Sort and skip equal values at the same depth.

## Generate Parentheses
Add '(' if open < n. Add ')' if close < open.

## Palindrome Partitioning
Try every end index; recurse only when substring is palindrome.

## Word Search
Bounds → character match → mark → explore four directions → restore.

## N-Queens
Track columns, row-col diagonal and row+col diagonal.

## Duplicate pruning
~~~csharp
if (i > start && nums[i] == nums[i - 1])
    continue;
~~~

## Permutation duplicate pruning
~~~csharp
if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])
    continue;
~~~

## Must remember
- Save copies of mutable paths.
- Undo every state change.
- Distinguish i from i + 1.
- Do not prune unless the branch is provably impossible.
- Include recursion stack in auxiliary space.
