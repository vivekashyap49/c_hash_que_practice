# 09 — Selected Array Solutions in C#

Solutions below cover common PRA/HackerRank patterns. For remaining questions, use the same patterns and add your own tests.

## 1. Sum (Q3)
```csharp
static long Sum(int[] a)
{
    long sum = 0;
    foreach (int x in a) sum += x;
    return sum;
}
```
Time O(n), space O(1).

## 2. Min and max (Q4)
```csharp
static (int min, int max) MinMax(int[] a)
{
    if (a.Length == 0) throw new ArgumentException("Empty array");
    int min = a[0], max = a[0];
    for (int i = 1; i < a.Length; i++)
    {
        min = Math.Min(min, a[i]);
        max = Math.Max(max, a[i]);
    }
    return (min, max);
}
```

## 3. Linear search (Q7)
```csharp
static int Search(int[] a, int target)
{
    for (int i = 0; i < a.Length; i++)
        if (a[i] == target) return i;
    return -1;
}
```

## 4. Reverse in-place (Q11)
```csharp
static void Reverse(int[] a)
{
    int l = 0, r = a.Length - 1;
    while (l < r)
    {
        (a[l], a[r]) = (a[r], a[l]);
        l++; r--;
    }
}
```

## 5. Second-largest distinct (Q12)
```csharp
static int? SecondLargest(int[] a)
{
    int? largest = null, second = null;
    foreach (int x in a)
    {
        if (largest == null || x > largest)
        {
            second = largest;
            largest = x;
        }
        else if (x != largest && (second == null || x > second))
            second = x;
    }
    return second;
}
```
Returns null if fewer than two distinct values exist. O(n) time, O(1) space.

## 6. Move zeroes to end (Q13)
```csharp
static void MoveZeroes(int[] a)
{
    int write = 0;
    foreach (int x in a)
        if (x != 0) a[write++] = x;
    while (write < a.Length) a[write++] = 0;
}
```
Stable for non-zero elements; O(n) time, O(1) extra space.

## 7. Rotate right by k (Q16)
```csharp
static void RotateRight(int[] a, int k)
{
    if (a.Length == 0) return;
    k = ((k % a.Length) + a.Length) % a.Length;
    ReverseRange(a, 0, a.Length - 1);
    ReverseRange(a, 0, k - 1);
    ReverseRange(a, k, a.Length - 1);
}
static void ReverseRange(int[] a, int l, int r)
{
    while (l < r)
    {
        (a[l], a[r]) = (a[r], a[l]);
        l++; r--;
    }
}
```

## 8. Binary search (Q21)
```csharp
static int BinarySearch(int[] a, int target)
{
    int l = 0, r = a.Length - 1;
    while (l <= r)
    {
        int mid = l + (r - l) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
```

## 9. First occurrence (Q22)
```csharp
static int FirstOccurrence(int[] a, int target)
{
    int l = 0, r = a.Length - 1, answer = -1;
    while (l <= r)
    {
        int mid = l + (r - l) / 2;
        if (a[mid] >= target)
        {
            if (a[mid] == target) answer = mid;
            r = mid - 1;
        }
        else l = mid + 1;
    }
    return answer;
}
```

## 10. Pair sum (Q26) — sorted array
```csharp
static bool HasPairSumSorted(int[] a, int target)
{
    int l = 0, r = a.Length - 1;
    while (l < r)
    {
        long sum = (long)a[l] + a[r];
        if (sum == target) return true;
        if (sum < target) l++;
        else r--;
    }
    return false;
}
```
For an unsorted array, use a HashSet in expected O(n) time.

## 11. Kadane's algorithm (Q20)
```csharp
static long MaxSubarraySum(int[] a)
{
    if (a.Length == 0) throw new ArgumentException("Empty array");
    long current = a[0], best = a[0];
    for (int i = 1; i < a.Length; i++)
    {
        current = Math.Max(a[i], current + a[i]);
        best = Math.Max(best, current);
    }
    return best;
}
```
Correctly handles all-negative arrays.

## 12. Matrix transpose (Q34)
```csharp
static int[,] Transpose(int[,] a)
{
    int rows = a.GetLength(0), cols = a.GetLength(1);
    int[,] result = new int[cols, rows];
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            result[c, r] = a[r, c];
    return result;
}
```

## Before submitting
- Confirm whether the question wants an index, value, boolean, count, or modified array.
- Confirm whether duplicates are allowed.
- Confirm if the input is sorted.
- Confirm expected behavior for empty input and missing answer.
- Use `long` where sums can overflow.
