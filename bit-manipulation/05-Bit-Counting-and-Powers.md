# 05 — Bit Counting, Hamming Distance and Powers

## 1. Count set bits — Brian Kernighan
~~~csharp
public int HammingWeight(uint n)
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
Time O(number of set bits), space O(1).

## 2. Count set bits — check every bit
~~~csharp
public int HammingWeight(uint n)
{
    int count = 0;

    for (int i = 0; i < 32; i++)
    {
        if ((n & (1u << i)) != 0)
            count++;
    }

    return count;
}
~~~
Time O(32) = O(1) for fixed-width 32-bit integers.

## 3. Counting Bits for every number 0..n
If i is even, it has the same number of set bits as i/2. If i is odd, add one.
~~~csharp
public int[] CountBits(int n)
{
    int[] answer = new int[n + 1];

    for (int i = 1; i <= n; i++)
        answer[i] = answer[i >> 1] + (i & 1);

    return answer;
}
~~~
Time O(n), space O(n).

## 4. Hamming Distance
The differing positions are the set bits of `x ^ y`.
~~~csharp
public int HammingDistance(int x, int y)
{
    uint diff = (uint)(x ^ y);
    int count = 0;

    while (diff != 0)
    {
        diff &= diff - 1;
        count++;
    }

    return count;
}
~~~

## 5. Power of two
~~~csharp
public bool IsPowerOfTwo(int n)
{
    return n > 0 && (n & (n - 1)) == 0;
}
~~~

## 6. Power of four
A positive power of four has one set bit, and that bit is at an even position.
~~~csharp
public bool IsPowerOfFour(int n)
{
    return n > 0 &&
           (n & (n - 1)) == 0 &&
           (n & 0x55555555) != 0;
}
~~~

## 7. Reverse 32 bits
~~~csharp
public uint ReverseBits(uint n)
{
    uint result = 0;

    for (int i = 0; i < 32; i++)
    {
        result = (result << 1) | (n & 1u);
        n >>= 1;
    }

    return result;
}
~~~

## 8. Minimum bit flips to convert a to b
The bits that need to change are the set bits in `a ^ b`.
~~~csharp
public int MinBitFlips(int start, int goal)
{
    uint x = (uint)(start ^ goal);
    int count = 0;

    while (x != 0)
    {
        x &= x - 1;
        count++;
    }

    return count;
}
~~~

## 9. Built-in bit operations
Modern .NET provides `System.Numerics.BitOperations`:
~~~csharp
using System.Numerics;

int count = BitOperations.PopCount(0b101101u);
int leading = BitOperations.LeadingZeroCount(8u);
int trailing = BitOperations.TrailingZeroCount(8u);
~~~
Check the assessment runtime before using these APIs. Manual implementations are more portable.

## 10. Pattern summary
- Count bits: repeatedly clear the lowest set bit.
- Hamming distance: count bits in XOR.
- Power of two: exactly one set bit.
- Power of four: power of two + even-position bit mask.
- Reverse bits: shift result left, append current lowest input bit.
- Minimum flips: popcount of XOR.
