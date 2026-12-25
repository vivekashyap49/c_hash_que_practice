# 18 — Complexity, Pitfalls and Edge Cases

## 1. Complexity table

| Algorithm / pattern | Time | Extra space |
|---|---|---|
| Linear search | O(N) | O(1) |
| Binary search | O(log N) | O(1) iterative |
| Lower / upper bound | O(log N) | O(1) |
| Bubble sort | O(N²), best O(N) optimized | O(1) |
| Selection sort | O(N²) | O(1) |
| Insertion sort | O(N²), best O(N) | O(1) |
| Merge sort | O(N log N) | O(N) |
| Quicksort | Expected O(N log N), worst O(N²) | Expected O(log N) recursion |
| Quickselect | Expected O(N), worst O(N²) | O(1) iterative |
| Counting sort | O(N + K) | O(K) or O(N + K) |
| Radix sort | O(D × (N + B)) | O(N + B) |
| Staircase matrix search | O(R + C) | O(1) |
| First feasible answer | O(N log W) if Can is O(N) | O(1) |
| Median of two sorted arrays | O(log min(N,M)) | O(1) |
| Inversion counting | O(N log N) | O(N) |

W is the answer-range width; D is digit count; B is the radix base.

## 2. Binary-search edge cases

Always test:
1. Empty array.
2. One element.
3. Target smaller than all elements.
4. Target larger than all elements.
5. Target at the first index.
6. Target at the last index.
7. Target absent between two values.
8. All values equal.
9. Many duplicates.
10. Very large indices / values.

## 3. Sorting edge cases

- Already sorted input.
- Reverse sorted input.
- All values equal.
- Negative and positive values mixed.
- Duplicate values.
- Empty and one-element arrays.
- Very large value range for counting sort.
- Nearly sorted input for insertion sort.
- Quicksort with repeated pivot values.

## 4. Integer overflow traps

### Midpoint

~~~csharp
int mid = left + (right - left) / 2;
~~~

### Sum of values

~~~csharp
long total = nums.Sum(x => (long)x);
~~~

### Multiplication in comparisons

~~~csharp
if ((long)a > 2L * b)
{
    // comparison
}
~~~

### Average of two middle values

~~~csharp
double median = ((long)leftMiddle + rightMiddle) / 2.0;
~~~

### Distance between coordinates

~~~csharp
long distance = (long)right - left;
~~~

## 5. Binary-search mistakes

- Using a binary search on unsorted data without a monotonic predicate.
- Moving left = mid instead of mid + 1 in a closed-interval exact search.
- Mixing closed and half-open interval templates.
- Using lower bound when upper bound is required.
- Forgetting the array can contain duplicates.
- Failing to prove the Can(mid) function is monotonic.
- Using a lower midpoint when searching for the maximum feasible answer.
- Forgetting that the feasible answer may be at an endpoint.

## 6. Sorting mistakes

- Writing comparator subtraction such as b-a, which may overflow.
- Forgetting stable ordering when records have equal keys.
- Forgetting that quickselect rearranges the input.
- Claiming quicksort is always O(N log N).
- Using counting sort for an enormous range.
- Using unstable counting passes in radix sort.
- Forgetting to copy merged values back.

## 7. Platform and C# pitfalls

- Check the exact method name, parameter types and return type.
- Some HackerRank templates require reading input from Console; LeetCode gives a class method.
- Do not add a Main method when the platform supplies one.
- Include required namespaces: System, System.Linq, System.Collections.Generic.
- Use only APIs supported by the target .NET runtime.
- Array.Sort is acceptable unless the question explicitly asks you to implement a sorting algorithm.
- Test code with the platform's exact input constraints.

## 8. Final submission checklist

- [ ] Correct algorithm selected.
- [ ] Loop invariant understood.
- [ ] Boundary conditions handled.
- [ ] No integer overflow in midpoint, sum or product.
- [ ] Duplicates handled correctly.
- [ ] Return value matches the required definition.
- [ ] Time and space complexity stated.
- [ ] Code compiles with the target C# version.
