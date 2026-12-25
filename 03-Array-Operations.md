# 03 — Core Array Operations

## Search
```csharp
static int LinearSearch(int[] arr, int target)
{
    for (int i = 0; i < arr.Length; i++)
        if (arr[i] == target) return i;
    return -1;
}
```
Returns the first matching index; `-1` means not found. Time O(n), extra space O(1).

## Reverse in-place
```csharp
static void Reverse(int[] arr)
{
    int l = 0, r = arr.Length - 1;
    while (l < r)
    {
        (arr[l], arr[r]) = (arr[r], arr[l]);
        l++; r--;
    }
}
```
Time O(n), extra space O(1).

## Copy
```csharp
int[] copy = (int[])arr.Clone();
int[] copy2 = new int[arr.Length];
Array.Copy(arr, copy2, arr.Length);
```
Assignment `int[] b = arr;` does not clone; both variables refer to the same array.

## Insert at index (new array)
```csharp
static int[] InsertAt(int[] arr, int index, int value)
{
    if (index < 0 || index > arr.Length)
        throw new ArgumentOutOfRangeException(nameof(index));

    int[] result = new int[arr.Length + 1];
    Array.Copy(arr, 0, result, 0, index);
    result[index] = value;
    Array.Copy(arr, index, result, index + 1, arr.Length - index);
    return result;
}
```
Time O(n), extra space O(n).

## Delete at index (new array)
```csharp
static int[] RemoveAt(int[] arr, int index)
{
    if (index < 0 || index >= arr.Length)
        throw new ArgumentOutOfRangeException(nameof(index));

    int[] result = new int[arr.Length - 1];
    Array.Copy(arr, 0, result, 0, index);
    Array.Copy(arr, index + 1, result, index, arr.Length - index - 1);
    return result;
}
```

## Rotate right by k
Normalize k because k can exceed array length.
```csharp
static void RotateRight(int[] a, int k)
{
    if (a.Length == 0) return;
    k %= a.Length;
    if (k < 0) k += a.Length;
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
Time O(n), extra space O(1).

## Merge two sorted arrays
Use two pointers. Compare current elements, append the smaller, then append leftovers. Time O(n + m), output space O(n + m).

## Frequency
For a small bounded domain, use a frequency array. For arbitrary integers, use `Dictionary<int,int>`:
```csharp
var freq = new Dictionary<int, int>();
foreach (int x in arr)
    freq[x] = freq.GetValueOrDefault(x, 0) + 1;
```
If the target runtime lacks `GetValueOrDefault`, use `ContainsKey` or `TryGetValue`.

## Important distinction
- `Array.Resize(ref arr, newSize)` creates a resized array and updates the variable.
- `List<int>` is a dynamic collection, not an array.
- `Array.Sort(arr)` sorts the original array in-place.
