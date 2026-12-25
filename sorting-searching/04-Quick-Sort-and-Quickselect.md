# 04 — Quick Sort and Quickselect

## 1. Quick sort

Choose a pivot, partition values around it, then recursively sort the two partitions.

Average / expected time: O(N log N). Worst time: O(N²), for consistently poor pivot choices.

## 2. Randomized quick sort (Lomuto partition)

~~~csharp
public void QuickSort(int[] nums)
{
    if (nums.Length <= 1)
        return;

    var random = new Random();
    Sort(0, nums.Length - 1);

    void Sort(int left, int right)
    {
        if (left >= right)
            return;

        int pivotIndex = random.Next(left, right + 1);
        Swap(pivotIndex, right);

        int pivot = nums[right];
        int boundary = left;

        for (int i = left; i < right; i++)
        {
            if (nums[i] <= pivot)
            {
                Swap(i, boundary);
                boundary++;
            }
        }

        Swap(boundary, right);

        Sort(left, boundary - 1);
        Sort(boundary + 1, right);
    }

    void Swap(int i, int j)
    {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
~~~

Random pivot selection reduces the likelihood of consistently bad partitions, but does not eliminate the O(N²) worst case. Deep recursion can also cause stack pressure.

## 3. Quickselect

Quickselect finds the kth smallest element without sorting the entire array.

For kth largest, convert it to ascending index n - k.

~~~csharp
public int FindKthLargest(int[] nums, int k)
{
    int targetIndex = nums.Length - k;
    int left = 0;
    int right = nums.Length - 1;
    var random = new Random();

    while (left <= right)
    {
        int pivotIndex = random.Next(left, right + 1);
        int pivot = nums[pivotIndex];
        Swap(pivotIndex, right);

        int boundary = left;

        for (int i = left; i < right; i++)
        {
            if (nums[i] <= pivot)
            {
                Swap(i, boundary);
                boundary++;
            }
        }

        Swap(boundary, right);

        if (boundary == targetIndex)
            return nums[boundary];

        if (boundary < targetIndex)
            left = boundary + 1;
        else
            right = boundary - 1;
    }

    throw new ArgumentOutOfRangeException(nameof(k));

    void Swap(int i, int j)
    {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
~~~

Expected time O(N), worst O(N²), extra space O(1) apart from the random generator. The input array is rearranged.

## 4. Quickselect vs sorting

| Approach | Time | Extra space | Input modified |
|---|---:|---:|---|
| Sort then index | O(N log N) | Depends on sort | Yes |
| Quickselect | O(N) expected, O(N²) worst | O(1) iterative | Yes |
| Min-heap of size k | O(N log K) | O(K) | No, if heap built separately |

For a one-off kth-element problem, quickselect is often useful. For production code, use a tested library or heap when predictable behaviour is more important.

## 5. Three-way partition

When there are many duplicate values, partition into:
- Less than pivot.
- Equal to pivot.
- Greater than pivot.

This avoids repeatedly recursing through a large block of equal values.

## 6. C# built-in alternative

~~~csharp
Array.Sort(nums);
int kthLargest = nums[nums.Length - k];
~~~

This is usually the simplest accepted approach when O(N log N) is allowed.

## 7. Common mistakes

- Forgetting that k is 1-indexed.
- Using index k instead of n-k for kth largest.
- Returning the pivot value before its final position is known.
- Reusing an array after quickselect as though it were fully sorted.
- Claiming quickselect is always O(N); its worst case is O(N²).
