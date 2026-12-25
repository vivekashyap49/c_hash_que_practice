# 03 — Merge Sort and Inversion Counting

## 1. Merge sort idea

Divide the array into two halves, sort each half recursively, then merge the two sorted halves.

T(N) = 2T(N/2) + O(N), therefore time is O(N log N).

## 2. C# merge sort

~~~csharp
public void MergeSort(int[] nums)
{
    if (nums.Length <= 1)
        return;

    int[] temp = new int[nums.Length];
    Sort(0, nums.Length - 1);

    void Sort(int left, int right)
    {
        if (left >= right)
            return;

        int mid = left + (right - left) / 2;

        Sort(left, mid);
        Sort(mid + 1, right);
        Merge(left, mid, right);
    }

    void Merge(int left, int mid, int right)
    {
        int i = left;
        int j = mid + 1;
        int k = left;

        while (i <= mid && j <= right)
        {
            if (nums[i] <= nums[j])
                temp[k++] = nums[i++];
            else
                temp[k++] = nums[j++];
        }

        while (i <= mid)
            temp[k++] = nums[i++];

        while (j <= right)
            temp[k++] = nums[j++];

        for (int index = left; index <= right; index++)
            nums[index] = temp[index];
    }
}
~~~

- Time O(N log N).
- Auxiliary array O(N).
- Recursion stack O(log N).
- Stable because equal values are taken from the left half first.

## 3. Merge two sorted arrays

~~~csharp
public int[] MergeTwoSortedArrays(int[] a, int[] b)
{
    int i = 0;
    int j = 0;
    var result = new List<int>();

    while (i < a.Length && j < b.Length)
    {
        if (a[i] <= b[j])
            result.Add(a[i++]);
        else
            result.Add(b[j++]);
    }

    while (i < a.Length)
        result.Add(a[i++]);

    while (j < b.Length)
        result.Add(b[j++]);

    return result.ToArray();
}
~~~

Time O(N + M), extra space O(N + M).

## 4. Count inversions

An inversion is a pair (i, j) such that i < j and nums[i] > nums[j].

Example: [2, 4, 1, 3, 5] has three inversions: (2,1), (4,1), (4,3).

During merge, when nums[i] > nums[j], every remaining element in the left half is also greater than nums[j]. Add mid - i + 1.

~~~csharp
public long CountInversions(int[] nums)
{
    int[] temp = new int[nums.Length];
    return SortAndCount(0, nums.Length - 1);

    long SortAndCount(int left, int right)
    {
        if (left >= right)
            return 0;

        int mid = left + (right - left) / 2;

        long count = SortAndCount(left, mid);
        count += SortAndCount(mid + 1, right);
        count += MergeAndCount(left, mid, right);

        return count;
    }

    long MergeAndCount(int left, int mid, int right)
    {
        int i = left;
        int j = mid + 1;
        int k = left;
        long count = 0;

        while (i <= mid && j <= right)
        {
            if (nums[i] <= nums[j])
                temp[k++] = nums[i++];
            else
            {
                temp[k++] = nums[j++];
                count += mid - i + 1;
            }
        }

        while (i <= mid)
            temp[k++] = nums[i++];

        while (j <= right)
            temp[k++] = nums[j++];

        for (int index = left; index <= right; index++)
            nums[index] = temp[index];

        return count;
    }
}
~~~

Time O(N log N), extra space O(N). The input array is sorted as a side effect.

## 5. Reverse Pairs — #493

A reverse pair satisfies i < j and nums[i] > 2 × nums[j]. It resembles inversion counting, but the comparison is different. Use long for 2 × nums[j] to avoid int overflow. Full implementation is included in the P2 solutions chapter.

## 6. Common mistakes

- Forgetting to copy the merged segment back into the original array.
- Using incorrect inclusive bounds in the merge loops.
- Counting only one inversion when several left values exceed nums[j].
- Using int for inversion count; the maximum can exceed int.
- Forgetting that merge sort modifies the input array.
