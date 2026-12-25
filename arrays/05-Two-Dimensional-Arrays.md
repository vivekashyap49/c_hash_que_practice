# 05 — Two-Dimensional Arrays

## Declare and initialize
```csharp
int[,] grid = new int[2, 3];
int[,] matrix = { { 1, 2, 3 }, { 4, 5, 6 } };
Console.WriteLine(matrix.GetLength(0)); // rows = 2
Console.WriteLine(matrix.GetLength(1)); // columns = 3
```

## Traverse row by row
```csharp
for (int r = 0; r < matrix.GetLength(0); r++)
{
    for (int c = 0; c < matrix.GetLength(1); c++)
        Console.Write(matrix[r, c] + " ");
    Console.WriteLine();
}
```

## Column traversal
Swap the loop order: columns outer, rows inner.

## Main diagonal
For a square matrix, elements where `r == c`.
```csharp
int n = matrix.GetLength(0);
for (int i = 0; i < n; i++)
    Console.Write(matrix[i, i] + " ");
```
Only use this exact loop if the matrix is square and dimensions allow it.

## Anti-diagonal
For an n x n matrix, elements where `r + c == n - 1`: `matrix[i, n - 1 - i]`.

## Row sums
For each row, reset sum to zero, then add all columns. Column sums use the opposite loop order.

## Transpose
For an R x C matrix, transpose has C rows and R columns:
```csharp
int rows = matrix.GetLength(0), cols = matrix.GetLength(1);
int[,] t = new int[cols, rows];
for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        t[c, r] = matrix[r, c];
```

## Jagged arrays
```csharp
int[][] jagged = {
    new[] { 1, 2 },
    new[] { 3, 4, 5 }
};
for (int r = 0; r < jagged.Length; r++)
    for (int c = 0; c < jagged[r].Length; c++)
        Console.Write(jagged[r][c] + " ");
```
Use `jagged[r].Length`, not a common column count.

## Common matrix mistakes
- Using `Length` as the row count (it is total element count for rectangular arrays).
- Mixing row and column indices.
- Assuming every matrix is square.
- Using `matrix[r][c]` for rectangular arrays; correct syntax is `matrix[r, c]`.
