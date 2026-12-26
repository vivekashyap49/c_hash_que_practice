# Recursion & Backtracking — Complete Study Guide

This folder is a complete C#-first learning path from recursion basics to advanced backtracking, pruning, memoization and bitmask search. It is designed for a learner who knows basic programming and wants to become comfortable solving DSA questions independently.

## What you will learn

By the end, you should be able to:
1. Explain how recursive calls are created and removed from the call stack.
2. Identify base cases and prove that every call makes progress.
3. Draw recursion trees and estimate time and auxiliary space.
4. Generate subsets, subsequences, permutations and combinations.
5. Solve target-sum and reuse/no-reuse problems.
6. Partition arrays and strings into valid pieces.
7. Search grids without revisiting cells.
8. Solve constraint problems such as N-Queens and Sudoku.
9. Apply duplicate handling, pruning, symmetry breaking and memoization safely.
10. Recognize when recursion should become dynamic programming or bitmask DP.

## Prerequisites

You should be comfortable with:
- Variables, conditions, loops and methods.
- Arrays and strings.
- Lists, dictionaries and hash sets.
- Basic C# syntax, method signatures and return types.
- Big-O basics.

If List<T>, HashSet<T>, Dictionary<TKey,TValue>, or local functions are unfamiliar, revise those before the advanced chapters.

## Full syllabus

| Order | Topic | Main skill |
|---:|---|---|
| 1 | Recursion fundamentals | Base case, progress, call stack |
| 2 | Recursion trees and complexity | Count calls, branches and memory |
| 3 | Array and string recursion | Index-based state |
| 4 | Subsets and subsequences | Pick / not-pick |
| 5 | Permutations and combinations | Order, used array, start index |
| 6 | Combination Sum | Reuse vs single use |
| 7 | String partitioning | Choose a valid next segment |
| 8 | Grid and word search | Bounds, visited, mark and restore |
| 9 | Constraint backtracking | Maintain and validate constraints |
| 10 | Pruning and optimization | Avoid impossible or symmetric branches |
| 11 | Pattern recognition | Convert problem wording into a state |
| 12 | Complexity and common mistakes | Defend correctness and efficiency |
| 13–17 | Roadmap, exercises, mocks and templates | Structured practice |
| 18–22 | 45 C# solutions | Apply patterns to problems |

## The central mental model

A recursive problem is a sequence of decisions. At any point, write down:

- **State:** what information describes the current situation?
- **Choices:** what can I do next?
- **Constraint:** which choices are legal?
- **Base case:** when is the current answer complete?
- **Transition:** how does a choice create the next state?
- **Undo:** what must be restored before trying a sibling choice?

For ordinary recursion, the state often becomes smaller. For backtracking, the state is changed, explored and restored.

## The three templates to memorize

### 1. Linear recursion

~~~csharp
int Solve(int index)
{
    if (index == limit)
        return 0;

    return CurrentContribution(index) + Solve(index + 1);
}
~~~

### 2. Pick / not-pick

~~~csharp
void Dfs(int index)
{
    if (index == items.Length)
    {
        answer.Add(new List<int>(path));
        return;
    }

    Dfs(index + 1); // Skip.

    path.Add(items[index]);
    Dfs(index + 1); // Pick.
    path.RemoveAt(path.Count - 1);
}
~~~

### 3. Loop + choose + recurse + undo

~~~csharp
void Dfs(int start)
{
    SaveAnswerIfComplete();

    for (int i = start; i < items.Length; i++)
    {
        if (!IsValid(items[i]))
            continue;

        Apply(items[i]);
        Dfs(i + 1);
        Undo(items[i]);
    }
}
~~~

The third template is the foundation of many combination, partition and constraint problems. The recursive index may be i or i + 1 depending on whether reuse is allowed.

## How to study this folder

Do not read all 45 solutions first. Follow this order:

1. Read files 00–03 and trace every example by hand.
2. Read files 04–06 and implement subsets, permutations, combinations and Combination Sum without looking at solutions.
3. Read files 07–09 and understand string partitioning, grid DFS and constraints.
4. Read files 10–12 and learn how to optimize and explain complexity.
5. Attempt the PRA/IPA exercises and mock tests.
6. Solve the 45-question roadmap in priority order: P0, then P1, P2 and finally P3.

For every problem, write these five things before coding: state, choices, base case, transition, undo. Then dry-run the smallest useful input.

## C# conventions used in the solutions

The snippets generally expect these namespaces:

~~~csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
~~~

- Use List<T> for the current path.
- Copy a mutable path before storing it in the answer.
- Use bool[] for used positions or fixed constraints.
- Use HashSet<T> for same-depth duplicate detection.
- Use Dictionary<TKey,TValue> for frequency and mapping state.
- Use StringBuilder for mutable string construction.
- Use long when intermediate sums or products may overflow int.
- Follow the exact judge method signature; do not add Main unless asked.

## Completion checklist

You are ready to move to the next DSA topic when you can:
- Write the three templates from memory.
- Explain why the base case is correct.
- Explain why each recursive call makes progress.
- Restore all shared state after a branch.
- Distinguish i from i + 1 correctly.
- Explain why duplicate skipping is safe.
- Estimate time and auxiliary space.
- Solve a new easy/medium problem without copying a known solution.

## Important correction to a common belief

Recursion is not automatically the best solution. Use it when it expresses the state and decisions clearly. If the depth can be extremely large, prefer iteration when practical. If many different paths reach the same future-relevant state, consider memoization or dynamic programming.
