# 06 — C# Array Syntax and Common Pitfalls

## Useful properties and methods
```csharp
arr.Length
Array.Sort(arr)
Array.Reverse(arr)
Array.IndexOf(arr, value)
Array.Copy(source, destination, source.Length)
(int[])arr.Clone()
Array.Clear(arr, 0, arr.Length)
Array.Resize(ref arr, newLength)
```

## C# vs Java quick comparison
| Task | C# | Java |
|---|---|---|
| Length | `arr.Length` | `arr.length` |
| Print array | `Console.WriteLine(string.Join(" ", arr))` | `Arrays.toString(arr)` |
| Sort | `Array.Sort(arr)` | `Arrays.sort(arr)` |
| Copy | `(int[])arr.Clone()` / `Array.Copy` | `arr.clone()` / `System.arraycopy` |
| Equality by contents | `SequenceEqual` (LINQ) | `Arrays.equals` |
| Parse integer | `int.Parse(s)` | `Integer.parseInt(s)` |

## Safe input parsing
```csharp
if (int.TryParse(Console.ReadLine(), out int n))
    Console.WriteLine(n);
else
    Console.WriteLine("Invalid integer");
```
Use `TryParse` when invalid input is possible. On coding platforms, follow the exact input contract.

## Null vs empty
- `null`: no array object/reference.
- `new int[0]`: valid array with zero elements.
- Before accessing `.Length`, decide whether null is possible.

## Overflow
Use `long` for sums/products if constraints can exceed 32-bit integer range. Be careful: multiplying two `int` values can overflow before assigning to `long`; cast first: `(long)a * b`.

## Value copy vs reference alias
```csharp
int[] a = { 1, 2 };
int[] b = a;
b[0] = 9;          // a[0] is also 9
int[] c = (int[])a.Clone();
c[0] = 100;        // a[0] unchanged
```

## Off-by-one checklist
- Last valid index: `Length - 1`.
- Loop condition: `i < Length`.
- Insert position may be `Length`.
- Delete position must be less than `Length`.
- Empty array: first index does not exist.

## Coding-platform discipline
Use the required class/method signature exactly. Do not add a second `Main` if the platform provides one. Return the required type; do not print when the method expects a return value.
