# 11 — Array Revision Cheat Sheet

## Syntax
```csharp
int[] a = { 3, 1, 5 };
int n = a.Length;
int first = a[0];
a[1] = 10;
Array.Sort(a);
Array.Reverse(a);
int index = Array.IndexOf(a, 5);
Console.WriteLine(string.Join(" ", a));
```

## Loop templates
```csharp
for (int i = 0; i < a.Length; i++) { }
for (int i = a.Length - 1; i >= 0; i--) { }
foreach (int x in a) { }
```

## Remember
- First index = 0; last index = Length - 1.
- `Length` is a property, not a method.
- `Array.Sort` changes the original array.
- `b = a` aliases; `Clone` makes a shallow copy.
- Binary search requires sorted input.
- Use `GetLength(0/1)` for rectangular matrix dimensions.
- Empty array has Length 0.
- Use `long` for potentially large sums.
- Check duplicates and negative numbers.
- Return what the method signature asks for; do not substitute console output.

## Pattern recognition
| Clue | Pattern |
|---|---|
| Reverse / palindrome | Two pointers |
| Sorted + find target | Binary search |
| Pair sum in sorted array | Two pointers |
| Range sum queries | Prefix sum |
| Contiguous fixed-size window | Sliding window |
| Max contiguous subarray | Kadane |
| Count frequencies | Dictionary / frequency array |
| Move zeroes / partition | Read-write pointer |
| Matrix rows/columns | Nested loops |

## Final submission checklist
1. Correct signature and return type?
2. Correct loop boundaries?
3. Empty and one-element cases?
4. Duplicate and negative values?
5. Overflow risk?
6. Input format and output format?
7. Complexity understood?
