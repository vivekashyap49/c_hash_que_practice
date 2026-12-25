# 09 — Complexity and Common Mistakes

## Complexity table

| Pattern | Typical time | Extra space |
|---|---:|---:|
| Opposite-direction two pointers | O(n) | O(1) |
| Read/write pointers | O(n) | O(1) |
| Fixed-size window | O(n) | O(1) |
| Variable-size window | O(n) | O(1) or O(k) |
| Frequency map window | O(n) expected | O(k) |
| 3Sum | O(n²) | Depends on sort/output |
| 4Sum | O(n³) | Depends on sort/output |
| Sliding window maximum | O(n) | O(k) |
| Shortest subarray with sum >= K | O(n) | O(n) |
| Sort + two-pointer scan | O(n log n) + scan | Sort/output dependent |

## Common mistakes
1. Applying sliding window to a non-contiguous subsequence problem.
2. Applying a positive-number sum window when negative values are allowed.
3. Using if where multiple left-pointer moves may be required.
4. Forgetting to remove the outgoing item from the window state.
5. Updating a longest-window answer before restoring validity.
6. Updating a shortest-window answer only once instead of while valid.
7. Not skipping duplicates in 3Sum/4Sum.
8. Returning zero-based indices when the problem asks for one-based indices.
9. Using int for large sums or products.
10. Forgetting to expire deque indices outside the current window.
11. Using character arithmetic for an alphabet the input does not guarantee.
12. Recomputing a frequency map from scratch for every window.
13. Sorting when original positions must be preserved.
14. Assuming every two-pointer solution is O(n); nested pointer loops can be O(n²).
15. Forgetting empty input, K=1 or K=n.

## C# notes
- Use `long` for sums/products when constraints demand it.
- Use `Dictionary<TKey,TValue>` for arbitrary values and `int[26]` for lowercase/uppercase English letters when guaranteed.
- Use `LinkedList<int>` as a deque when you need front and back operations.
- Use `TryGetValue` to avoid duplicate dictionary lookups.
- Use `Array.Empty<int>()` for an empty array result.
- Use `SequenceEqual` only after importing `System.Linq`.

## Before submission
- Confirm exact method name and return type.
- Check constraints and input alphabet.
- Confirm whether input can be modified.
- Test smallest and largest allowed window sizes.
- Test duplicates, negative numbers and no valid answer.
- State time and space complexity accurately.
