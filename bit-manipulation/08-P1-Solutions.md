# 08 — P1 Bit Manipulation Solutions (Questions 13–26)

## 13. Single Number II — #137

**Problem:** Every value appears three times except one. Count each bit modulo 3 using two state masks.
~~~csharp
public int SingleNumber(int[] nums)
{
    int ones = 0;
    int twos = 0;

    foreach (int value in nums)
    {
        ones = (ones ^ value) & ~twos;
        twos = (twos ^ value) & ~ones;
    }

    return ones;
}
~~~
Time O(n), space O(1). Works with negative values under the problem's 32-bit integer constraints.

## 14. Single Number III — #260

**Problem:** Exactly two values occur once; all others occur twice.
~~~csharp
public int[] SingleNumber(int[] nums)
{
    int xor = 0;

    foreach (int value in nums)
        xor ^= value;

    // Unsigned arithmetic safely isolates the lowest differing bit.
    uint diffBit = (uint)xor & (0u - (uint)xor);

    int first = 0;
    int second = 0;

    foreach (int value in nums)
    {
        if (((uint)value & diffBit) != 0)
            first ^= value;
        else
            second ^= value;
    }

    return new int[] { first, second };
}
~~~
Time O(n), space O(1).

## 15. Sum of Two Integers — #371

**Idea:** XOR computes addition without carry; AND followed by left shift computes the carry.
~~~csharp
public int GetSum(int a, int b)
{
    while (b != 0)
    {
        int carry = (a & b) << 1;
        a = a ^ b;
        b = carry;
    }

    return a;
}
~~~
Time O(32) = O(1), space O(1). Uses fixed-width two's-complement bit arithmetic.

## 16. Bitwise AND of Numbers Range — #201

**Idea:** Only the common most-significant prefix survives the AND of every number in the range.
~~~csharp
public int RangeBitwiseAnd(int left, int right)
{
    int shifts = 0;

    while (left < right)
    {
        left >>= 1;
        right >>= 1;
        shifts++;
    }

    return left << shifts;
}
~~~
Time O(32), space O(1). Inputs are non-negative.

## 17. XOR Queries of a Subarray — #1310

**Idea:** Prefix XOR makes each range query O(1).
~~~csharp
public int[] XorQueries(int[] arr, int[][] queries)
{
    int[] prefix = new int[arr.Length + 1];

    for (int i = 0; i < arr.Length; i++)
        prefix[i + 1] = prefix[i] ^ arr[i];

    int[] answer = new int[queries.Length];

    for (int i = 0; i < queries.Length; i++)
    {
        int left = queries[i][0];
        int right = queries[i][1];

        answer[i] = prefix[right + 1] ^ prefix[left];
    }

    return answer;
}
~~~
Time O(n + q), space O(n).

## 18. Count Triplets With Equal XOR — #1442

**Idea:** If prefix XOR at indices i and k is equal, every j between them forms a valid triplet. Contribution is k - i - 1.
~~~csharp
public int CountTriplets(int[] arr)
{
    var info = new Dictionary<int, (long Count, long Sum)>();
    info[0] = (1, 0);

    int prefix = 0;
    long answer = 0;

    for (int k = 1; k <= arr.Length; k++)
    {
        prefix ^= arr[k - 1];

        if (info.TryGetValue(prefix, out var old))
            answer += old.Count * (k - 1) - old.Sum;

        if (info.TryGetValue(prefix, out old))
            info[prefix] = (old.Count + 1, old.Sum + k);
        else
            info[prefix] = (1, k);
    }

    return (int)answer;
}
~~~
Time O(n) expected, space O(n).

## 19. Minimize XOR — #2429

**Goal:** Make the number of set bits in result equal the number of set bits in num2, while minimizing result XOR num1. Preserve high set bits of num1 first; if more bits are needed, use low zero positions.
~~~csharp
public int MinimizeXor(int num1, int num2)
{
    uint source = (uint)num1;
    int needed = CountBits((uint)num2);
    uint result = 0;

    for (int bit = 31; bit >= 0 && needed > 0; bit--)
    {
        uint mask = 1u << bit;

        if ((source & mask) != 0)
        {
            result |= mask;
            needed--;
        }
    }

    for (int bit = 0; bit < 32 && needed > 0; bit++)
    {
        uint mask = 1u << bit;

        if ((result & mask) == 0)
        {
            result |= mask;
            needed--;
        }
    }

    return (int)result;
}

private int CountBits(uint n)
{
    int count = 0;

    while (n != 0)
    {
        n &= n - 1;
        count++;
    }

    return count;
}
~~~
Time O(32), space O(1). Problem inputs are non-negative.

## 20. Sort Integers by Number of 1 Bits — #1356

**Idea:** Sort by popcount, then by numeric value.
~~~csharp
public int[] SortByBits(int[] arr)
{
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

    Array.Sort(arr, (a, b) =>
    {
        int byBits = CountBits(a).CompareTo(CountBits(b));
        return byBits != 0 ? byBits : a.CompareTo(b);
    });

    return arr;
}
~~~
Time O(n log n × 32), space depends on sorting implementation.

## 21. Binary Gap — #868

**Idea:** Track the previous set-bit position and maximize the distance between consecutive set bits.
~~~csharp
public int BinaryGap(int n)
{
    int previous = -1;
    int best = 0;

    for (int bit = 0; bit < 31; bit++)
    {
        if ((n & (1 << bit)) == 0)
            continue;

        if (previous != -1)
            best = Math.Max(best, bit - previous);

        previous = bit;
    }

    return best;
}
~~~
Time O(31), space O(1). The problem uses positive integers.

## 22. Binary Number with Alternating Bits — #693

**Idea:** XOR adjacent positions using `n ^ (n >> 1)`. Alternating bits produce a run of ones, which is one less than a power of two.
~~~csharp
public bool HasAlternatingBits(int n)
{
    int x = n ^ (n >> 1);
    return (x & (x + 1)) == 0;
}
~~~
Time O(1), space O(1).

## 23. Prime Number of Set Bits — #762

~~~csharp
public int CountPrimeSetBits(int left, int right)
{
    bool[] isPrime = new bool[33];

    for (int i = 2; i < isPrime.Length; i++)
        isPrime[i] = true;

    for (int p = 2; p * p < isPrime.Length; p++)
    {
        if (!isPrime[p]) continue;

        for (int multiple = p * p;
             multiple < isPrime.Length;
             multiple += p)
        {
            isPrime[multiple] = false;
        }
    }

    int answer = 0;

    for (int value = left; value <= right; value++)
    {
        int bits = 0;
        int x = value;

        while (x != 0)
        {
            x &= x - 1;
            bits++;
        }

        if (isPrime[bits])
            answer++;
    }

    return answer;
}
~~~
Time O((right-left+1) × 32 + 33 log log 33), space O(1).

## 24. Neighboring Bitwise XOR — #2683

**Idea:** XOR of every derived element must be zero because each original element appears exactly twice in the total XOR.
~~~csharp
public bool DoesValidArrayExist(int[] derived)
{
    int xor = 0;

    foreach (int value in derived)
        xor ^= value;

    return xor == 0;
}
~~~
Time O(n), space O(1).

## 25. Bitwise XOR of All Pairings — #2425

**Idea:** Each nums1 value is repeated nums2.Length times; each nums2 value is repeated nums1.Length times. An even repetition cancels.
~~~csharp
public int XorAllNums(int[] nums1, int[] nums2)
{
    int answer = 0;

    if (nums2.Length % 2 == 1)
        foreach (int value in nums1)
            answer ^= value;

    if (nums1.Length % 2 == 1)
        foreach (int value in nums2)
            answer ^= value;

    return answer;
}
~~~
Time O(n + m), space O(1).

## 26. Minimum Flips to Make a OR b Equal to c — #1318

**Idea:** If c has a 1, at least one of a or b must have a 1. If c has a 0, every 1 in a and b must be cleared.
~~~csharp
public int MinFlips(int a, int b, int c)
{
    int flips = 0;

    for (int bit = 0; bit < 32; bit++)
    {
        int mask = 1 << bit;
        bool aSet = (a & mask) != 0;
        bool bSet = (b & mask) != 0;
        bool cSet = (c & mask) != 0;

        if (cSet)
        {
            if (!aSet && !bSet)
                flips++;
        }
        else
        {
            if (aSet) flips++;
            if (bSet) flips++;
        }
    }

    return flips;
}
~~~
Time O(32), space O(1).

## P1 revision
- Single Number II: track bits modulo 3.
- Single Number III: split using a bit where the two unique values differ.
- Sum: XOR sum + shifted carry.
- Range AND: keep common prefix.
- XOR queries: prefix XOR.
- Minimize XOR: preserve high matching set bits first.
- Neighboring XOR: total XOR must be zero.
