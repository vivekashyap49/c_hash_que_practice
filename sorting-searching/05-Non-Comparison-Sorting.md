# 05 — Counting Sort, Radix Sort and Bucket Sort

Non-comparison sorts exploit constraints on the values rather than comparing every pair.

## 1. Counting sort

Works well when integer values lie in a reasonably small range.

~~~csharp
public int[] CountingSort(int[] nums, int minValue, int maxValue)
{
    int range = checked(maxValue - minValue + 1);
    int[] count = new int[range];

    foreach (int value in nums)
        count[value - minValue]++;

    int index = 0;

    for (int value = 0; value < range; value++)
    {
        while (count[value] > 0)
        {
            nums[index++] = value + minValue;
            count[value]--;
        }
    }

    return nums;
}
~~~

Time O(N + K), space O(K), where K is maxValue - minValue + 1. Validate that the range is feasible before allocating. This version sorts integer values but is not a stable record-sorting implementation.

## 2. Stable counting sort

To preserve the relative order of equal-key records:
1. Count each key.
2. Convert counts to prefix sums.
3. Traverse input from right to left.
4. Place each item at its final output position.

Stable counting sort is commonly used as a digit pass in radix sort.

## 3. Radix sort for non-negative integers

Sort by least significant digit first. Each digit pass must be stable.

~~~csharp
public void RadixSort(int[] nums)
{
    if (nums.Length <= 1)
        return;

    if (nums.Any(value => value < 0))
        throw new ArgumentException(
            "This implementation supports non-negative integers only.");

    int[] output = new int[nums.Length];

    for (long exp = 1; exp <= int.MaxValue; exp *= 10)
    {
        int[] count = new int[10];

        foreach (int value in nums)
            count[(int)((value / exp) % 10)]++;

        for (int i = 1; i < 10; i++)
            count[i] += count[i - 1];

        for (int i = nums.Length - 1; i >= 0; i--)
        {
            int digit = (int)((nums[i] / exp) % 10);
            output[--count[digit]] = nums[i];
        }

        Array.Copy(output, nums, nums.Length);

        if (exp > int.MaxValue / 10)
            break;
    }
}
~~~

Time O(D × (N + 10)), where D is the number of decimal digits. Extra space O(N + 10). This implementation supports non-negative 32-bit integers only.

## 4. Bucket sort

Distribute values into buckets, sort each bucket, then concatenate. It is useful when values are spread relatively uniformly over a known range. Performance depends on the distribution and bucket sorting method.

## 5. Which sort should you choose?

| Situation | Good choice |
|---|---|
| General-purpose array sorting | Array.Sort |
| Small array / nearly sorted | Insertion sort |
| Need stable O(N log N) merge | Merge sort |
| Need kth element | Quickselect |
| Small integer range | Counting sort |
| Non-negative integers with many digits | Radix sort |
| Uniformly distributed numeric values | Bucket sort |

## 6. Common mistakes

- Using counting sort when the value range is enormous.
- Forgetting the minValue offset for negative values.
- Using an unstable digit pass in radix sort.
- Claiming radix sort is O(N) without specifying digit count and base.
- Assuming bucket sort is always linear.
