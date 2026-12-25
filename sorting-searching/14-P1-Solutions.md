# 14 — P1 C# Solutions

These solutions cover rotated arrays, matrix search and answer-space binary search.

## 1. Search in Rotated Sorted Array — #33

~~~csharp
public int Search(int[] nums, int target)
{
    int left = 0, right = nums.Length - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target)
            return mid;

        if (nums[left] <= nums[mid])
        {
            if (nums[left] <= target && target < nums[mid])
                right = mid - 1;
            else
                left = mid + 1;
        }
        else
        {
            if (nums[mid] < target && target <= nums[right])
                left = mid + 1;
            else
                right = mid - 1;
        }
    }

    return -1;
}
~~~

Time O(log N), space O(1). Assumes distinct values.

## 2. Find Minimum in Rotated Sorted Array — #153

~~~csharp
public int FindMin(int[] nums)
{
    int left = 0, right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] > nums[right])
            left = mid + 1;
        else
            right = mid;
    }

    return nums[left];
}
~~~

Time O(log N), space O(1).

## 3. Find Peak Element — #162

~~~csharp
public int FindPeakElement(int[] nums)
{
    int left = 0, right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < nums[mid + 1])
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(log N), space O(1).

## 4. Search a 2D Matrix — #74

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

Time O(log(R × C)), space O(1). Assumes row-major sorted matrix.

## 5. Search a 2D Matrix II — #240

~~~csharp
public bool SearchMatrix(int[][] matrix, int target)
{
    if (matrix.Length == 0 || matrix[0].Length == 0)
        return false;

    int row = 0;
    int col = matrix[0].Length - 1;

    while (row < matrix.Length && col >= 0)
    {
        if (matrix[row][col] == target)
            return true;

        if (matrix[row][col] > target)
            col--;
        else
            row++;
    }

    return false;
}
~~~

Time O(R + C), space O(1).

## 6. Koko Eating Bananas — #875

~~~csharp
public int MinEatingSpeed(int[] piles, int h)
{
    int left = 1;
    int right = piles.Max();

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        long hours = 0;

        foreach (int pile in piles)
            hours += (pile - 1L) / mid + 1;

        if (hours <= h)
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}
~~~

Time O(N log M), space O(1).

## 7. Capacity to Ship Packages Within D Days — #1011

~~~csharp
public int ShipWithinDays(int[] weights, int days)
{
    long left = weights.Max();
    long right = weights.Sum(x => (long)x);

    while (left < right)
    {
        long mid = left + (right - left) / 2;

        if (CanShip(weights, days, mid))
            right = mid;
        else
            left = mid + 1;
    }

    return (int)left;
}

private bool CanShip(int[] weights, int days, long capacity)
{
    int usedDays = 1;
    long load = 0;

    foreach (int weight in weights)
    {
        if (load + weight > capacity)
        {
            usedDays++;
            load = 0;
        }

        load += weight;
    }

    return usedDays <= days;
}
~~~

Time O(N log(sum(weights))), space O(1).

## 8. Smallest Divisor Given a Threshold — #1283

~~~csharp
public int SmallestDivisor(int[] nums, int threshold)
{
    int left = 1;
    int right = nums.Max();

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        long sum = 0;

        foreach (int value in nums)
            sum += (value - 1L) / mid + 1;

        if (sum <= threshold)
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}
~~~

Time O(N log M), space O(1).

## 9. Minimum Days to Make m Bouquets — #1482

~~~csharp
public int MinDays(int[] bloomDay, int m, int k)
{
    if ((long)m * k > bloomDay.Length)
        return -1;

    int left = bloomDay.Min();
    int right = bloomDay.Max();

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (CanMake(bloomDay, m, k, mid))
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}

private bool CanMake(int[] bloomDay, int m, int k, int day)
{
    int bouquets = 0;
    int consecutive = 0;

    foreach (int bloom in bloomDay)
    {
        if (bloom <= day)
        {
            consecutive++;

            if (consecutive == k)
            {
                bouquets++;
                consecutive = 0;
            }
        }
        else
        {
            consecutive = 0;
        }
    }

    return bouquets >= m;
}
~~~

Time O(N log(maxDay-minDay)), space O(1).

## 10. Split Array Largest Sum — #410

~~~csharp
public int SplitArray(int[] nums, int k)
{
    long left = nums.Max();
    long right = nums.Sum(x => (long)x);

    while (left < right)
    {
        long mid = left + (right - left) / 2;

        if (RequiredParts(nums, mid) <= k)
            right = mid;
        else
            left = mid + 1;
    }

    return (int)left;
}

private int RequiredParts(int[] nums, long limit)
{
    int parts = 1;
    long sum = 0;

    foreach (int value in nums)
    {
        if (sum + value > limit)
        {
            parts++;
            sum = 0;
        }

        sum += value;
    }

    return parts;
}
~~~

Time O(N log(sum(nums))), space O(1). Assumes non-negative values.
