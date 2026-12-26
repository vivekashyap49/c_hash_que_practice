# 14 — P3 Additional Bit Manipulation Solutions (Questions 41–50)

These ten additions extend the original 40-question roadmap. P3 is stretch practice; master P0 and P1 first.

LeetCode-style methods. Add using System; and using System.Collections.Generic; where needed. Each method is a separate submission; do not paste all methods into one class without renaming duplicate signatures.

## 41. Power of Four — #342

**Idea:** A positive power of four has exactly one set bit, and that bit is at an even position. The mask 0x55555555 has ones at positions 0, 2, 4, ...

~~~csharp
public bool IsPowerOfFour(int n)
{
    return n > 0 &&
           (n & (n - 1)) == 0 &&
           (n & 0x55555555) != 0;
}
~~~

**Complexity:** O(1) time and O(1) space.

## 42. Total Hamming Distance — #477

**Idea:** For each bit position, if c numbers have a 1, then c × (n-c) pairs differ at that bit. Add this contribution over all 31 non-sign bits for the problem's non-negative input constraints.

~~~csharp
public int TotalHammingDistance(int[] nums)
{
    long answer = 0;
    int n = nums.Length;

    for (int bit = 0; bit < 31; bit++)
    {
        int ones = 0;
        int mask = 1 << bit;

        foreach (int value in nums)
        {
            if ((value & mask) != 0)
                ones++;
        }

        answer += (long)ones * (n - ones);
    }

    return (int)answer;
}
~~~

**Complexity:** O(31n) time and O(1) extra space. The problem constraints keep the answer within Int32.

## 43. Sum of All Subset XOR Totals — #1863

**Idea:** A bit contributes to a subset XOR exactly when it is set in an odd number of selected elements. Every bit that appears in at least one input value appears in exactly half of all subsets. Therefore:

answer = bitwiseOR(nums) × 2^(n-1)

~~~csharp
public int SubsetXORSum(int[] nums)
{
    int combinedOr = 0;

    foreach (int value in nums)
        combinedOr |= value;

    return combinedOr * (1 << (nums.Length - 1));
}
~~~

**Complexity:** O(n) time and O(1) extra space. The LeetCode problem guarantees a non-empty array with small n, so the shift and result fit in int.

## 44. Bitwise ORs of Subarrays — #898

**Idea:** Keep the distinct OR values of subarrays ending at the previous index. For the current value, OR it with each previous result and add the single-element subarray.

~~~csharp
public int SubarrayBitwiseORs(int[] arr)
{
    var ending = new HashSet<int>();
    var all = new HashSet<int>();

    foreach (int value in arr)
    {
        var current = new HashSet<int>();
        current.Add(value);

        foreach (int previousOr in ending)
            current.Add(previousOr | value);

        foreach (int result in current)
            all.Add(result);

        ending = current;
    }

    return all.Count;
}
~~~

**Complexity:** O(31n) expected time and O(31n) space for non-negative 31-bit values. At each index, the number of distinct OR results is bounded by the number of bits because each new OR can only add set bits.

## 45. Gray Code — #89

**Idea:** The i-th Gray code is i XOR (i >> 1). Consecutive codes differ in exactly one bit.

~~~csharp
public IList<int> GrayCode(int n)
{
    int size = 1 << n;
    var answer = new List<int>(size);

    for (int i = 0; i < size; i++)
        answer.Add(i ^ (i >> 1));

    return answer;
}
~~~

**Complexity:** O(2^n) time and O(2^n) output space. The problem constrains n so the result size fits in memory and the shift is safe.

## 46. UTF-8 Validation — #393

**Idea:** A leading byte determines how many continuation bytes must follow. Every continuation byte must have the form 10xxxxxx.

~~~csharp
public bool ValidUtf8(int[] data)
{
    int remaining = 0;

    foreach (int value in data)
    {
        if (value < 0 || value > 255)
            return false;

        if (remaining == 0)
        {
            if ((value & 0b10000000) == 0)
                continue;

            if ((value & 0b11100000) == 0b11000000)
                remaining = 1;
            else if ((value & 0b11110000) == 0b11100000)
                remaining = 2;
            else if ((value & 0b11111000) == 0b11110000)
                remaining = 3;
            else
                return false;
        }
        else
        {
            if ((value & 0b11000000) != 0b10000000)
                return false;

            remaining--;
        }
    }

    return remaining == 0;
}
~~~

**Complexity:** O(n) time and O(1) space. This implements the byte-pattern rules used by the coding problem; it is not a complete Unicode scalar-value validator.

## 47. Number of Excellent Pairs — #2354

**Idea:** For any a and b:

popcount(a AND b) + popcount(a OR b) = popcount(a) + popcount(b)

The condition therefore depends only on the two popcounts. First remove duplicate input values because the problem counts pairs from distinct values. Pairs are ordered, and a value may pair with itself.

~~~csharp
public long CountExcellentPairs(int[] nums, int k)
{
    var unique = new HashSet<int>(nums);
    long[] frequency = new long[32];

    int CountBits(int value)
    {
        uint x = (uint)value;
        int count = 0;

        while (x != 0)
        {
            x &= x - 1;
            count++;
        }

        return count;
    }

    foreach (int value in unique)
        frequency[CountBits(value)]++;

    long answer = 0;

    for (int first = 0; first <= 31; first++)
    {
        for (int second = 0; second <= 31; second++)
        {
            if (first + second >= k)
                answer += frequency[first] * frequency[second];
        }
    }

    return answer;
}
~~~

**Complexity:** O(n + 32²) expected time and O(32) extra space, excluding the set of distinct values. Inputs are non-negative integers under the problem constraints.

## 48. Longest Subarray With Maximum Bitwise AND — #2419

**Idea:** The AND of a subarray cannot exceed its largest element. To equal the global maximum, every element in that subarray must equal that maximum. So find the longest consecutive run of the maximum value.

~~~csharp
public int LongestSubarray(int[] nums)
{
    int maximum = nums[0];

    foreach (int value in nums)
        maximum = Math.Max(maximum, value);

    int current = 0;
    int answer = 0;

    foreach (int value in nums)
    {
        if (value == maximum)
        {
            current++;
            answer = Math.Max(answer, current);
        }
        else
        {
            current = 0;
        }
    }

    return answer;
}
~~~

**Complexity:** O(n) time and O(1) extra space. The input array is non-empty.

## 49. Minimum Array End — #3133

**Idea:** The bitwise AND of all array values must equal x. Keep every set bit of x, then place the binary bits of n-1 into the zero positions of x from least significant to most significant. This produces the smallest possible final value.

~~~csharp
public long MinEnd(int n, int x)
{
    ulong result = (uint)x;
    ulong remaining = (uint)(n - 1);

    for (int bit = 0; remaining > 0; bit++)
    {
        ulong mask = 1UL << bit;

        if ((result & mask) == 0)
        {
            if ((remaining & 1UL) != 0)
                result |= mask;

            remaining >>= 1;
        }
    }

    return (long)result;
}
~~~

**Complexity:** O(64) time and O(1) space. Use 64-bit arithmetic because the answer can exceed Int32.

## 50. Maximum OR — #2680

**Idea:** Exactly one element is shifted left by k. For each candidate index, combine:
- OR of all elements before it,
- the shifted current element,
- OR of all elements after it.

A suffix OR array and a running prefix OR evaluate every candidate in O(1).

~~~csharp
public long MaximumOr(int[] nums, int k)
{
    int n = nums.Length;
    long[] suffixOr = new long[n + 1];

    for (int i = n - 1; i >= 0; i--)
        suffixOr[i] = suffixOr[i + 1] | (uint)nums[i];

    long prefixOr = 0;
    long answer = 0;

    for (int i = 0; i < n; i++)
    {
        long shifted = (long)nums[i] << k;
        long candidate = prefixOr | shifted | suffixOr[i + 1];

        answer = Math.Max(answer, candidate);
        prefixOr |= (uint)nums[i];
    }

    return answer;
}
~~~

**Complexity:** O(n) time and O(n) extra space. Cast to long before shifting; otherwise a 32-bit intermediate can overflow.

## P3 pattern recap

| Question | Pattern |
|---:|---|
| 41 | Power-of-four bit-position mask |
| 42 | Per-bit pair counting |
| 43 | OR of all values × half the subsets |
| 44 | Distinct OR states ending at each index |
| 45 | Gray code formula |
| 46 | Leading-byte and continuation-byte masks |
| 47 | Popcount frequency aggregation |
| 48 | Longest run of the maximum value |
| 49 | Greedy placement into zero bits |
| 50 | Prefix/suffix OR + one shifted element |
