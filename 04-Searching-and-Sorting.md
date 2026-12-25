# 04 — Searching and Sorting

## Linear search
Works on sorted or unsorted arrays. O(n) time, O(1) extra space.

## Binary search
**Precondition: array must already be sorted.**
```csharp
static int BinarySearch(int[] a, int target)
{
    int left = 0, right = a.Length - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```
Time O(log n), extra space O(1). The midpoint expression avoids potential overflow from `(left + right) / 2`.

## Built-in binary search
```csharp
int index = Array.BinarySearch(a, target);
```
The array must be sorted using the same ordering. A negative result means not found; it encodes the insertion position.

## Sorting
```csharp
Array.Sort(a);                         // ascending, modifies a
Array.Reverse(a);                      // reverse current order
int[] descending = a.OrderByDescending(x => x).ToArray(); // LINQ
```
For LINQ add `using System.Linq;`. Sorting with LINQ creates a new sequence/array; `Array.Sort` mutates the original.

## Selection sort (learn the mechanism)
Repeatedly select the smallest remaining element and swap it into position. O(n²) time, O(1) extra space.

## Bubble sort (learning only)
Repeatedly swap adjacent out-of-order values. O(n²) average/worst case; optimized best case O(n). Usually not the best production choice.

## Insertion sort (learning only)
Insert each next element into the sorted prefix. O(n²) average/worst; O(n) best for nearly sorted input.

## Which should you use?
- Assessment asks to implement a sorting algorithm: implement the specified one.
- General C# task: prefer `Array.Sort` unless constraints require something else.
- Binary search: first verify sortedness; do not silently assume it.

## Duplicates
Ordinary binary search may return any matching duplicate. For first/last occurrence, continue searching after a match while tracking the candidate index.
