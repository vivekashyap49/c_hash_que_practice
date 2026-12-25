# 07 — Time and Space Complexity for Arrays

Let n be array length; for two arrays use n and m; for a matrix use rows R and columns C.

| Operation | Typical time | Extra space |
|---|---:|---:|
| Read/update by index | O(1) | O(1) |
| Traverse / sum / min / max | O(n) | O(1) |
| Linear search | O(n) | O(1) |
| Reverse in-place | O(n) | O(1) |
| Copy array | O(n) | O(n) |
| Insert/delete with new array | O(n) | O(n) |
| Binary search (sorted) | O(log n) | O(1) iterative |
| Comparison sorting | typically O(n log n) | algorithm-dependent |
| Matrix traversal | O(RC) | O(1) |
| Matrix transpose | O(RC) | O(RC) |

## How to derive complexity
1. Count how many times the main operation executes.
2. Drop constants and lower-order terms.
3. For nested loops, multiply iteration counts when independent.
4. For consecutive loops, add costs, then keep the dominant term.
5. State auxiliary space separately from output space.

Examples:
- One loop over n elements: O(n).
- Two nested loops each up to n: O(n²).
- Two consecutive loops of n: O(n + n) = O(n).
- Halving search range each iteration: O(log n).

## Common traps
- A loop with `i *= 2` is logarithmic, not linear.
- Sorting followed by traversal: O(n log n + n) = O(n log n).
- Creating a new array is not O(1) extra space.
- Recursive algorithms may use call-stack space.
- Big-O describes growth, not exact runtime.
