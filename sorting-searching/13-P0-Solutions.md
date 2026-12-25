# 13 — P0 C# Solutions

Each method is written in LeetCode-style format. Add using System and using System.Collections.Generic where needed.

## 1. Binary Search — #704

~~~csharp
public int Search(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target)
            return mid;

        if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid - 1;
    }

    return -1;
}
~~~

Time O(log N), space O(1).

## 2. Search Insert Position — #35

~~~csharp
public int SearchInsert(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(log N), space O(1).

## 3. Find First and Last Position — #34

~~~csharp
public int[] SearchRange(int[] nums, int target)
{
    int first = Bound(nums, target, false);

    if (first == nums.Length || nums[first] != target)
        return new int[] { -1, -1 };

    int afterLast = Bound(nums, target, true);

    return new int[] { first, afterLast - 1 };
}

private int Bound(int[] nums, int target, bool upper)
{
    int left = 0;
    int right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target ||
            (upper && nums[mid] == target))
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(log N), space O(1).

## 4. Merge Sorted Array — #88

The first array has enough empty capacity at the end. Fill from the back to avoid overwriting unprocessed values.

~~~csharp
public void Merge(int[] nums1, int m, int[] nums2, int n)
{
    int i = m - 1;
    int j = n - 1;
    int write = m + n - 1;

    while (j >= 0)
    {
        if (i >= 0 && nums1[i] > nums2[j])
            nums1[write--] = nums1[i--];
        else
            nums1[write--] = nums2[j--];
    }
}
~~~

Time O(M + N), extra space O(1).

## 5. Squares of a Sorted Array — #977

The largest square comes from one of the two ends because negative values become positive after squaring.

~~~csharp
public int[] SortedSquares(int[] nums)
{
    int n = nums.Length;
    int[] answer = new int[n];

    int left = 0;
    int right = n - 1;
    int write = n - 1;

    while (left <= right)
    {
        long leftSquare = (long)nums[left] * nums[left];
        long rightSquare = (long)nums[right] * nums[right];

        if (leftSquare > rightSquare)
        {
            answer[write--] = (int)leftSquare;
            left++;
        }
        else
        {
            answer[write--] = (int)rightSquare;
            right--;
        }
    }

    return answer;
}
~~~

Time O(N), space O(N). The problem constraints guarantee squared values fit in int.

## 6. Sort Colors — #75

Dutch National Flag algorithm maintains three regions: zeros, ones and twos.

~~~csharp
public void SortColors(int[] nums)
{
    int low = 0;
    int mid = 0;
    int high = nums.Length - 1;

    while (mid <= high)
    {
        if (nums[mid] == 0)
        {
            Swap(nums, low, mid);
            low++;
            mid++;
        }
        else if (nums[mid] == 1)
        {
            mid++;
        }
        else
        {
            Swap(nums, mid, high);
            high--;
        }
    }
}

private void Swap(int[] nums, int i, int j)
{
    int temp = nums[i];
    nums[i] = nums[j];
    nums[j] = temp;
}
~~~

Time O(N), space O(1).

## 7. Sort an Array — #912

For a simple platform solution, use the framework sort:

~~~csharp
public int[] SortArray(int[] nums)
{
    Array.Sort(nums);
    return nums;
}
~~~

Time O(N log N) for the framework's general-purpose sorting implementation. If the assessment explicitly asks you to implement a sorting algorithm, write merge sort or quicksort instead.

## 8. Kth Largest Element — #215

~~~csharp
public int FindKthLargest(int[] nums, int k)
{
    Array.Sort(nums);
    return nums[nums.Length - k];
}
~~~

Time O(N log N), extra space depends on the framework implementation. For expected O(N), use the quickselect template in chapter 04.

## 9. Find Smallest Letter Greater Than Target — #744

~~~csharp
public char NextGreatestLetter(char[] letters, char target)
{
    int left = 0;
    int right = letters.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (letters[mid] <= target)
            left = mid + 1;
        else
            right = mid;
    }

    return letters[left % letters.Length];
}
~~~

Time O(log N), space O(1). The modulo handles wraparound when no letter is greater than target.

## 10. Kth Missing Positive Number — #1539

For index i, the number of missing positives before arr[i] is arr[i] - (i + 1).

~~~csharp
public int FindKthPositive(int[] arr, int k)
{
    int left = 0;
    int right = arr.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        int missing = arr[mid] - (mid + 1);

        if (missing < k)
            left = mid + 1;
        else
            right = mid;
    }

    return left + k;
}
~~~

Time O(log N), space O(1).


## 11. Intersection of Two Arrays — #349

Return each common value once.

~~~csharp
public int[] Intersection(int[] nums1, int[] nums2)
{
    var values = new HashSet<int>(nums1);
    var answer = new HashSet<int>();

    foreach (int value in nums2)
    {
        if (values.Contains(value))
            answer.Add(value);
    }

    return answer.ToArray();
}
~~~

Expected time O(N + M), extra space O(N + M).

## 12. Intersection of Two Arrays II — #350

Preserve duplicate counts by storing frequencies.

~~~csharp
public int[] Intersect(int[] nums1, int[] nums2)
{
    var frequency = new Dictionary<int, int>();

    foreach (int value in nums1)
    {
        if (!frequency.ContainsKey(value))
            frequency[value] = 0;

        frequency[value]++;
    }

    var answer = new List<int>();

    foreach (int value in nums2)
    {
        if (frequency.TryGetValue(value, out int count) &&
            count > 0)
        {
            answer.Add(value);
            frequency[value] = count - 1;
        }
    }

    return answer.ToArray();
}
~~~

Expected time O(N + M), extra space O(N).

## 13. Peak Index in a Mountain Array — #852

~~~csharp
public int PeakIndexInMountainArray(int[] arr)
{
    int left = 0;
    int right = arr.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (arr[mid] < arr[mid + 1])
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(log N), space O(1).

## 14. First Bad Version — #278

The platform supplies IsBadVersion(version). Find the first version for which it returns true.

~~~csharp
public int FirstBadVersion(int n)
{
    int left = 1;
    int right = n;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (IsBadVersion(mid))
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}
~~~

Time O(log N), space O(1). Do not implement IsBadVersion yourself when the platform provides it.

## 15. Count Negative Numbers in a Sorted Matrix — #1351

Rows and columns are sorted in non-increasing order. Start at the bottom-left.

~~~csharp
public int CountNegatives(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;

    int row = rows - 1;
    int col = 0;
    int count = 0;

    while (row >= 0 && col < cols)
    {
        if (grid[row][col] < 0)
        {
            count += cols - col;
            row--;
        }
        else
        {
            col++;
        }
    }

    return count;
}
~~~

Time O(R + C), space O(1). Assumes a non-empty rectangular matrix as specified by the problem.
