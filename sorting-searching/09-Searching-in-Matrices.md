# 09 — Searching in Matrices

Different matrix ordering rules require different search strategies.

## 1. Search a 2D Matrix — #74

Each row is sorted, and the first element of a row is greater than the last element of the previous row. Treat the matrix as one sorted 1D array.

~~~csharp
public bool SearchMatrix(int[][] matrix, int target)
{
    if (matrix.Length == 0 || matrix[0].Length == 0)
        return false;

    int rows = matrix.Length;
    int cols = matrix[0].Length;

    int left = 0;
    int right = rows * cols - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;
        int value = matrix[mid / cols][mid % cols];

        if (value == target)
            return true;

        if (value < target)
            left = mid + 1;
        else
            right = mid - 1;
    }

    return false;
}
~~~

Time O(log(R × C)), space O(1). For extremely large dimensions, calculate rows × cols using long before converting indices.

## 2. Search a 2D Matrix II — #240

Rows and columns are each sorted, but the matrix is not necessarily globally sorted in row-major order.

Start at the top-right:
- If current value is too large, move left.
- If current value is too small, move down.

~~~csharp
public bool SearchMatrixII(int[][] matrix, int target)
{
    if (matrix.Length == 0 || matrix[0].Length == 0)
        return false;

    int row = 0;
    int col = matrix[0].Length - 1;

    while (row < matrix.Length && col >= 0)
    {
        int value = matrix[row][col];

        if (value == target)
            return true;

        if (value > target)
            col--;
        else
            row++;
    }

    return false;
}
~~~

Time O(R + C), space O(1).

## 3. Kth Smallest Element in a Sorted Matrix — #378

Two common approaches:
- Min-heap with one candidate from each row.
- Binary search on the value range, counting values <= mid.

Value-space binary search:

~~~csharp
public int KthSmallest(int[][] matrix, int k)
{
    int n = matrix.Length;
    int left = matrix[0][0];
    int right = matrix[n - 1][n - 1];

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        int count = CountLessOrEqual(matrix, mid);

        if (count < k)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}

private int CountLessOrEqual(int[][] matrix, int target)
{
    int n = matrix.Length;
    int row = n - 1;
    int col = 0;
    int count = 0;

    while (row >= 0 && col < n)
    {
        if (matrix[row][col] <= target)
        {
            count += row + 1;
            col++;
        }
        else
        {
            row--;
        }
    }

    return count;
}
~~~

Time O(N log(maxValue-minValue)), space O(1) for an N×N matrix. Assumes rows and columns are sorted.

## 4. Choose the right method

| Matrix property | Method |
|---|---|
| Globally sorted row-major | Flattened binary search |
| Each row and column sorted | Staircase search |
| Rows/columns sorted, kth value required | Heap or value binary search |

## 5. Common mistakes

- Applying flattened binary search to Matrix II.
- Forgetting empty matrix / empty row checks.
- Using row count where column count is needed.
- Assuming every matrix is square.
- Counting values incorrectly in kth-smallest matrix search.
