# 02 — Array Traversal and Patterns

## 1. Index-based traversal
Use `for` when you need the index or want to update elements.
```csharp
for (int i = 0; i < arr.Length; i++)
    Console.WriteLine($"Index {i}: {arr[i]}");
```

## 2. foreach traversal
Use `foreach` when you only need to read each element.
```csharp
foreach (int value in arr)
    Console.WriteLine(value);
```
Changing the loop variable does not update the array element. Use an indexed loop for updates.

## 3. Reverse traversal
```csharp
for (int i = arr.Length - 1; i >= 0; i--)
    Console.Write(arr[i] + " ");
```
For an empty array, `arr.Length - 1` is -1, so the loop correctly does not execute.

## 4. Running sum / aggregate
```csharp
long sum = 0;
foreach (int x in arr) sum += x;
```
Use `long` when the sum might exceed the `int` range.

## 5. Min and max
```csharp
if (arr.Length == 0)
    throw new ArgumentException("Array must not be empty");

int min = arr[0], max = arr[0];
for (int i = 1; i < arr.Length; i++)
{
    if (arr[i] < min) min = arr[i];
    if (arr[i] > max) max = arr[i];
}
```
Do not initialize min/max to zero: that fails for all-positive or all-negative arrays.

## 6. Count matching elements
```csharp
int count = 0;
foreach (int x in arr)
    if (x == target) count++;
```

## 7. Two-pointer pattern
Useful for reversing in-place and for sorted-array problems.
```csharp
int left = 0, right = arr.Length - 1;
while (left < right)
{
    (arr[left], arr[right]) = (arr[right], arr[left]);
    left++;
    right--;
}
```
Tuple assignment swaps values in modern C#.

## 8. Prefix sum
```csharp
int[] prefix = new int[arr.Length + 1];
for (int i = 0; i < arr.Length; i++)
    prefix[i + 1] = prefix[i] + arr[i];
// sum from l to r inclusive:
int rangeSum = prefix[r + 1] - prefix[l];
```
This assumes valid indices and that sums fit in `int`; use `long[]` for large totals.

## 9. Sliding window (fixed size k)
```csharp
long window = 0;
for (int i = 0; i < k; i++) window += arr[i];
long best = window;
for (int i = k; i < arr.Length; i++)
{
    window += arr[i] - arr[i - k];
    best = Math.Max(best, window);
}
```
Validate `1 <= k <= arr.Length` first.

## PRA focus
Be able to explain the loop invariant: what the processed portion of the array represents after each iteration.
