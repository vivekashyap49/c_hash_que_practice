# 15 — P2 Advanced C# Solutions

These problems require careful invariants and often combine sorting with another data structure.

## 1. Find Minimum in Rotated Sorted Array II — #154

~~~csharp
public int FindMin(int[] nums)
{
    int left = 0, right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < nums[right])
            right = mid;
        else if (nums[mid] > nums[right])
            left = mid + 1;
        else
            right--;
    }

    return nums[left];
}
~~~

Average O(log N), worst O(N) with duplicates.

## 2. Median of Two Sorted Arrays — #4

The full binary-partition solution is in [chapter 11](11-Two-Sorted-Arrays-and-Median.md). It runs in O(log(min(N,M))) time and O(1) extra space. Re-implement it without looking at the notes.

## 3. Reverse Pairs — #493

A pair (i,j) is valid when i < j and nums[i] > 2 × nums[j]. Use merge sort; the comparison must promote to long.

~~~csharp
public int ReversePairs(int[] nums)
{
    int[] temp = new int[nums.Length];
    return SortAndCount(0, nums.Length - 1);

    int SortAndCount(int left, int right)
    {
        if (left >= right)
            return 0;

        int mid = left + (right - left) / 2;
        int count = SortAndCount(left, mid);
        count += SortAndCount(mid + 1, right);

        int j = mid + 1;

        for (int i = left; i <= mid; i++)
        {
            while (j <= right &&
                   (long)nums[i] > 2L * nums[j])
                j++;

            count += j - (mid + 1);
        }

        Merge(left, mid, right);
        return count;
    }

    void Merge(int left, int mid, int right)
    {
        int i = left, j = mid + 1, k = left;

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

        for (int p = left; p <= right; p++)
            nums[p] = temp[p];
    }
}
~~~

Time O(N log N), space O(N). The problem constraints keep the answer within int.

## 4. Count of Smaller Numbers After Self — #315

Coordinate-compress values to ranks, then scan from right to left using a Fenwick tree. Query the count of already-seen ranks smaller than the current rank.

~~~csharp
public IList<int> CountSmaller(int[] nums)
{
    int n = nums.Length;
    int[] sorted = (int[])nums.Clone();
    Array.Sort(sorted);

    var rank = new Dictionary<int, int>();
    int nextRank = 1;

    foreach (int value in sorted)
    {
        if (!rank.ContainsKey(value))
            rank[value] = nextRank++;
    }

    int[] bit = new int[nextRank + 1];
    int[] answer = new int[n];

    int Query(int index)
    {
        int sum = 0;

        while (index > 0)
        {
            sum += bit[index];
            index -= index & -index;
        }

        return sum;
    }

    void Update(int index)
    {
        while (index < bit.Length)
        {
            bit[index]++;
            index += index & -index;
        }
    }

    for (int i = n - 1; i >= 0; i--)
    {
        int currentRank = rank[nums[i]];
        answer[i] = Query(currentRank - 1);
        Update(currentRank);
    }

    return answer.ToList();
}
~~~

Time O(N log N), space O(N).

## 5. Maximum Gap — #164

Use buckets. The maximum adjacent gap must occur between two non-empty buckets, not inside a bucket, when bucket width is chosen using the pigeonhole principle.

~~~csharp
public int MaximumGap(int[] nums)
{
    int n = nums.Length;

    if (n < 2)
        return 0;

    long minimum = nums.Min();
    long maximum = nums.Max();

    if (minimum == maximum)
        return 0;

    long width = Math.Max(1L, (maximum - minimum) / (n - 1));
    int bucketCount = (int)((maximum - minimum) / width) + 1;

    long[] bucketMin = new long[bucketCount];
    long[] bucketMax = new long[bucketCount];
    bool[] used = new bool[bucketCount];

    for (int i = 0; i < bucketCount; i++)
    {
        bucketMin[i] = long.MaxValue;
        bucketMax[i] = long.MinValue;
    }

    foreach (int value in nums)
    {
        int index = (int)((value - minimum) / width);
        used[index] = true;
        bucketMin[index] = Math.Min(bucketMin[index], value);
        bucketMax[index] = Math.Max(bucketMax[index], value);
    }

    long answer = 0;
    long previousMaximum = minimum;

    for (int i = 0; i < bucketCount; i++)
    {
        if (!used[i])
            continue;

        answer = Math.Max(answer, bucketMin[i] - previousMaximum);
        previousMaximum = bucketMax[i];
    }

    return (int)answer;
}
~~~

Time O(N), space O(N). Standard problem constraints ensure the answer fits int.

## 6. Largest Number — #179

Sort number strings using the rule that a+b should come before b+a when it creates a larger concatenation.

~~~csharp
public string LargestNumber(int[] nums)
{
    string[] values = nums
        .Select(value => value.ToString())
        .ToArray();

    Array.Sort(values, (a, b) =>
        string.CompareOrdinal(b + a, a + b));

    if (values.Length > 0 && values[0] == "0")
        return "0";

    return string.Concat(values);
}
~~~

Time O(N log N × L), where L is the maximum number of digits per value. Space O(N × L).

## 7. Find K Closest Elements — #658

Binary-search the starting index of a window of size k. Compare the value just outside each side of the candidate window.

~~~csharp
public IList<int> FindClosestElements(
    int[] arr, int k, int x)
{
    int left = 0;
    int right = arr.Length - k;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        long leftDistance = (long)x - arr[mid];
        long rightDistance = (long)arr[mid + k] - x;

        if (leftDistance > rightDistance)
            left = mid + 1;
        else
            right = mid;
    }

    var result = new List<int>();

    for (int i = left; i < left + k; i++)
        result.Add(arr[i]);

    return result;
}
~~~

Time O(log(N-k) + K), extra space O(K) for the result.

## 8. Kth Smallest Pair Distance — #719

Sort the array. For a candidate distance d, count pairs with difference <= d using a sliding left pointer. Binary-search the smallest distance with at least k pairs.

~~~csharp
public int SmallestDistancePair(int[] nums, int k)
{
    Array.Sort(nums);

    int left = 0;
    int right = nums[nums.Length - 1] - nums[0];

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (CountPairsAtMost(nums, mid) >= k)
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}

private long CountPairsAtMost(int[] nums, int distance)
{
    long count = 0;
    int left = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        while ((long)nums[right] - nums[left] > distance)
            left++;

        count += right - left;
    }

    return count;
}
~~~

Time O(N log N + N log W), where W is the maximum possible distance. Space O(1) extra apart from sorting.

## 9. Aggressive Cows / Magnetic Force — #1552 pattern

Maximize the minimum distance between any two selected positions.

~~~csharp
public int MaxDistance(int[] position, int m)
{
    Array.Sort(position);

    int left = 1;
    int right = position[position.Length - 1] - position[0];

    while (left < right)
    {
        int mid = left + (right - left + 1) / 2;

        if (CanPlaceBalls(position, m, mid))
            left = mid;
        else
            right = mid - 1;
    }

    return left;
}

private bool CanPlaceBalls(int[] position, int balls, int distance)
{
    int placed = 1;
    int last = position[0];

    for (int i = 1; i < position.Length; i++)
    {
        if ((long)position[i] - last >= distance)
        {
            placed++;
            last = position[i];

            if (placed >= balls)
                return true;
        }
    }

    return placed >= balls;
}
~~~

Time O(N log N + N log W), space O(1) extra apart from sorting.

## 10. Wiggle Sort II — #324

A straightforward solution sorts a copy and fills the output by alternating the lower half in reverse with the upper half in reverse. This is O(N log N), not the optimal O(N) follow-up.

~~~csharp
public void WiggleSort(int[] nums)
{
    int[] sorted = (int[])nums.Clone();
    Array.Sort(sorted);

    int left = (nums.Length - 1) / 2;
    int right = nums.Length - 1;

    for (int i = 0; i < nums.Length; i++)
    {
        if (i % 2 == 0)
            nums[i] = sorted[left--];
        else
            nums[i] = sorted[right--];
    }
}
~~~

Time O(N log N), extra space O(N). The problem guarantees a valid arrangement exists. For the optimal expected O(N) method, combine quickselect with three-way partitioning and virtual indexing.

## 11. K-th Smallest Prime Fraction — #786

Use a min-heap of fractions. Each row i starts with fraction arr[i] / arr[n-1]. After removing a fraction arr[i] / arr[j], the next candidate in that row is arr[i] / arr[j-1]. Compare fractions exactly with cross multiplication.

~~~csharp
public int[] KthSmallestPrimeFraction(int[] arr, int k)
{
    var comparer = Comparer<(int Num, int Den)>.Create(
        (a, b) =>
            ((long)a.Num * b.Den).CompareTo(
             (long)b.Num * a.Den));

    var heap =
        new PriorityQueue<(int I, int J), (int Num, int Den)>(
            comparer);

    int n = arr.Length;

    for (int i = 0; i < n - 1; i++)
        heap.Enqueue((i, n - 1), (arr[i], arr[n - 1]));

    for (int step = 1; step < k; step++)
    {
        var current = heap.Dequeue();

        int i = current.I;
        int j = current.J - 1;

        if (j > i)
            heap.Enqueue((i, j), (arr[i], arr[j]));
    }

    var answer = heap.Peek();

    return new int[] {
        arr[answer.I],
        arr[answer.J]
    };
}
~~~

Time O((N + K) log N), space O(N). Requires .NET 6+ for PriorityQueue. Cross multiplication uses long for the problem's bounded prime values.

## 12. Find the Duplicate Number — #287

Binary-search the value range [1, N]. For a candidate mid, if more than mid values are <= mid, the duplicate must be in the lower half.

~~~csharp
public int FindDuplicate(int[] nums)
{
    int left = 1;
    int right = nums.Length - 1;

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        int count = 0;

        foreach (int value in nums)
        {
            if (value <= mid)
                count++;
        }

        if (count > mid)
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}
~~~

Time O(N log N), space O(1). This approach does not modify the input and follows the problem's value-range constraints.
