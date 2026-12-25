# 01 — Array Fundamentals in C#

## 1. What is an array?
An array stores a fixed number of elements of the same type. Elements are accessed by zero-based index. If an array has length `n`, valid indices are `0` through `n - 1`.

## 2. Declaration and initialization
```csharp
int[] a;                         // declaration
a = new int[5];                  // allocation; values default to 0
int[] b = new int[] { 10, 20, 30 };
int[] c = { 10, 20, 30 };        // initializer shorthand
string[] names = { "A", "B" };
```

Array length is fixed after creation. To change the number of elements, create another array or use a collection such as `List<T>`.

## 3. Read and update
```csharp
int[] marks = { 70, 80, 90 };
Console.WriteLine(marks[0]); // 70
marks[1] = 85;
Console.WriteLine(marks.Length); // 3
```

Accessing `marks[3]` throws `IndexOutOfRangeException`.

## 4. Default values
- Numeric value types: zero (or zero-equivalent).
- `bool`: `false`.
- `char`: `'\\0'`.
- Reference types such as `string`: `null`.

## 5. Input and output
```csharp
int n = int.Parse(Console.ReadLine()!);
int[] values = new int[n];
for (int i = 0; i < n; i++)
    values[i] = int.Parse(Console.ReadLine()!);

for (int i = 0; i < values.Length; i++)
    Console.Write(values[i] + " ");
```
For HackerRank-style input, values are often space-separated:
```csharp
int[] values = Array.ConvertAll(
    Console.ReadLine()!.Split(' ', StringSplitOptions.RemoveEmptyEntries),
    int.Parse);
```
Check the platform's input format; do not assume one integer per line.

## 6. One-dimensional vs jagged vs rectangular
```csharp
int[] oneD = new int[4];
int[,] matrix = new int[2, 3];       // rectangular: 2 rows, 3 columns
int[][] jagged = new int[2][];       // rows can have different lengths
jagged[0] = new int[2];
jagged[1] = new int[4];
```

## 7. Passing arrays to methods
Arrays are reference types. A method can modify their elements:
```csharp
static void SetFirst(int[] data)
{
    if (data.Length > 0) data[0] = 99;
}
```
The parameter receives a copy of the reference; reassigning the parameter does not replace the caller's variable.

## 8. Common mistakes
1. Using `<= array.Length` instead of `< array.Length`.
2. Confusing an index with an element value.
3. Assuming arrays grow automatically.
4. Forgetting that the last index is `Length - 1`.
5. Using `==` to compare array contents. Use `SequenceEqual` from LINQ or compare elements manually.

## Practice
1. Create an array of five integers and print its first and last elements.
2. Read `n` integers and print them in reverse order.
3. Count how many values are even.
4. Explain why an array of length 0 has no valid index.
