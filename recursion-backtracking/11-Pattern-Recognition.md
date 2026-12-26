# 11 — Pattern Recognition

## 1. The most important skill

The hard part of recursion is often not writing the code. It is translating the problem statement into:
- A state.
- A set of choices.
- A base case.
- A validity rule.
- A transition.
- An undo operation.

Do this before choosing a template.

## 2. Problem wording → likely pattern

| Clue in the problem | Likely pattern |
|---|---|
| Every element can be selected or skipped | Pick / not-pick |
| Return all subsets | Subset DFS |
| Return all subsequences | Index-based DFS |
| Return every ordering | Permutation + used[] |
| Choose k values from n | Combination + start index |
| Reuse candidates to reach a target | Combination Sum; recurse with i |
| Each candidate can be used once | Recurse with i + 1 |
| Input has duplicates, output must be unique | Sort + same-depth duplicate skipping |
| Split a string into valid pieces | Partition DFS |
| Every piece must be a palindrome | Palindrome partitioning |
| Build a word using adjacent cells | Grid DFS + visited |
| Place queens / fill a Sudoku board | Constraint backtracking |
| Find whether one arrangement exists | Return on first valid answer |
| Return every valid arrangement | Collect all answers |
| Count ways | Count branch results or use memoization |
| Find maximum / minimum | Update best answer and use bounds |
| Same state is reached repeatedly | Consider memoization / DP |
| Prefix dictionary words on a board | Trie + DFS |
| Assign people to unique resources | used[] or bitmask assignment |
| Four equal target buckets | Sort descending + symmetry pruning |
| Need lexicographically largest sequence | Explore larger choices first |

## 3. Choose the correct state

Common state variables:

| Variable | Meaning |
|---|---|
| index | Next input position to decide |
| start | Earliest candidate allowed in a combination |
| used[i] | Whether input position i is used in current permutation |
| path | Partial answer built so far |
| remaining | Target still required |
| count | Number of selections still required |
| row, col | Current grid position |
| visited[r,c] | Cell is already used in the current path |
| mask | Set of used items encoded as bits |
| mapping | Character/value assignment already made |

The state must be sufficient to decide all future choices. Avoid storing information that can be derived from the current state unless doing so makes the code clearer or faster.

## 4. Pick / not-pick or loop + start?

Use pick / not-pick when every input position has two clear decisions and you want to express them explicitly.

Use loop + start when you want to choose the next candidate from a range and avoid generating different orders of the same combination.

Both can generate subsets, but the state and code structure differ.

## 5. Return one answer, all answers, count or best?

| Required output | Typical method |
|---|---|
| Does any valid answer exist? | bool; stop on first success |
| Return one valid arrangement | Save it and stop |
| Return all valid arrangements | Add a copy at each complete state |
| Count valid arrangements | Sum counts from branches or memoize |
| Maximum / minimum score | Update best value; consider bounds |

Do not collect every answer if the prompt asks only whether one exists. Do not stop at the first answer if the prompt asks for all answers.

## 6. A decision checklist

Ask in this order:

1. Does the problem ask for a sequence or a set?
2. Does order matter?
3. Can an input position be reused?
4. Can the input contain duplicates?
5. Must output be unique?
6. Is the problem building a string, a path, a board or an assignment?
7. What makes a partial answer invalid?
8. What must be restored after recursion?
9. Is the same future state reached more than once?
10. Is the requested output one answer, all answers, a count or an optimum?

## 7. Tiny examples reveal the pattern

For nums = [1, 2]:
- Subsets: [], [1], [2], [1,2].
- Permutations: [1,2], [2,1].
- Combinations of size 2: [1,2].
- Ordered target sequences for target 3 with values 1 and 2: [1,2], [2,1], [1,1,1].

If the output treats [1,2] and [2,1] as identical, order does not matter. If they are different, order matters.

## 8. Common diagnostics

- Duplicate permutations: inspect sorting and used[i - 1] rule.
- Duplicate combinations: inspect start index and same-depth skip.
- Candidate reused unexpectedly: inspect i versus i + 1.
- Candidate cannot be reused when it should: inspect i + 1 versus i.
- Sibling branches contaminate each other: inspect undo logic.
- Infinite recursion: inspect progress and base case.
- Too slow despite correct output: inspect repeated states and safe pruning.
- Wrong answer only on empty input: inspect base case and output contract.
- Wrong count: determine whether order matters and whether duplicates count separately.

## 9. How to explain a solution in an assessment

Use this short structure:
1. **State:** what the DFS parameters represent.
2. **Base case:** when the answer is complete.
3. **Choices:** which candidates are tried.
4. **Validity:** how invalid choices are skipped.
5. **Backtracking:** which changes are undone.
6. **Complexity:** time, auxiliary space and output space.

## 10. Pattern recognition practice

For each problem in the 45-question roadmap, write the pattern name before reading the solution. Then explain why the next recursion index is correct.
