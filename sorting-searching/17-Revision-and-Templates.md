# 17 — Sorting & Searching Revision Sheet

## 1. Pattern recognition

| Problem clue | Pattern |
|---|---|
| Find exact value in sorted array | Standard binary search |
| First index >= target | Lower bound |
| First index > target | Upper bound |
| Count duplicates | Upper bound - lower bound |
| Merge sorted arrays | Two pointers |
| Count inversions | Merge sort |
| kth smallest / largest | Quickselect |
| Rotated array | Identify sorted half |
| Minimum in rotated array | Compare mid with right |
| Peak element | Compare mid with mid+1 |
| Sorted matrix, row-major | Flattened binary search |
| Sorted rows and columns | Staircase search |
| Minimum feasible speed / capacity | First-true binary search |
| Maximum feasible distance | Last-true binary search |
| Small bounded integer range | Counting sort |

## 2. Exact binary search

~~~csharp
int left = 0;
int right = nums.Length - 1;

while (left <= right)
{
    int mid = left + (right - left) / 2;

    if (nums[mid] == target)
        return mid;

    if (nums[mid] < target)
        left = mid + 1;
    else
        right = mid - 1;
}

return -1;
~~~

## 3. Lower bound

~~~csharp
int left = 0;
int right = nums.Length;

while (left < right)
{
    int mid = left + (right - left) / 2;

    if (nums[mid] < target)
        left = mid + 1;
    else
        right = mid;
}

return left;
~~~

## 4. Upper bound

~~~csharp
int left = 0;
int right = nums.Length;

while (left < right)
{
    int mid = left + (right - left) / 2;

    if (nums[mid] <= target)
        left = mid + 1;
    else
        right = mid;
}

return left;
~~~

## 5. First true / minimum feasible answer

~~~csharp
long left = minimumPossible;
long right = maximumPossible;

while (left < right)
{
    long mid = left + (right - left) / 2;

    if (Can(mid))
        right = mid;
    else
        left = mid + 1;
}

return left;
~~~

## 6. Last true / maximum feasible answer

~~~csharp
long left = minimumPossible;
long right = maximumPossible;

while (left < right)
{
    long mid = left + (right - left + 1) / 2;

    if (Can(mid))
        left = mid;
    else
        right = mid - 1;
}

return left;
~~~

The upper-mid formula prevents an infinite loop when left and right differ by one.

## 7. Merge two sorted arrays

~~~csharp
int i = 0, j = 0, k = 0;

while (i < a.Length && j < b.Length)
{
    if (a[i] <= b[j])
        result[k++] = a[i++];
    else
        result[k++] = b[j++];
}

while (i < a.Length)
    result[k++] = a[i++];

while (j < b.Length)
    result[k++] = b[j++];
~~~

## 8. Merge sort recurrence

T(N) = 2T(N/2) + O(N) = O(N log N)

Extra array: O(N). Recursion stack: O(log N).

## 9. Quickselect index

For kth largest in a zero-based ascending partition:

targetIndex = nums.Length - k

Expected time O(N), worst O(N²).

## 10. Matrix search

- Row-major globally sorted matrix: flatten index i into row i / cols and column i % cols.
- Rows and columns sorted: start top-right; move left if too large, down if too small.

## 11. Binary search on answer checklist

1. Establish low and high.
2. Define Can(mid).
3. Prove monotonicity.
4. Use long for sums and products.
5. Decide first true or last true.
6. Verify the boundary answer.
7. Test the smallest and largest feasible inputs.

## 12. C# reminders

- Array.Sort(nums) sorts ascending.
- Array.Reverse(nums) reverses an array.
- Use CompareTo for custom comparators.
- Use long for sum and product calculations when constraints demand it.
- Use Array.Copy for copying array segments.
- Use List<T> for dynamic results.
- Use Dictionary<TKey,TValue> for coordinate compression / rank maps.
- Use int[] for Fenwick-tree storage when frequencies fit in int.

## 13. Last-minute study order

1. Standard binary search.
2. Lower and upper bounds.
3. Merge sorted arrays.
4. Rotated sorted array.
5. Binary search on answer.
6. Merge sort and inversions.
7. Quickselect.
8. Matrix search.
9. Median of two sorted arrays.
