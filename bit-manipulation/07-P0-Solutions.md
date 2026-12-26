# 07 — P0 Bit Manipulation Solutions (Questions 1–12)

LeetCode-style C# methods. Add `using System;` where needed and follow the exact signature required by your judge.

## 1. Single Number — #136

**Idea:** Every duplicate cancels because `x ^ x = 0`. The unique value remains.
~~~csharp
public int SingleNumber(int[] nums)
{
    int answer = 0;

    foreach (int value in nums)
        answer ^= value;

    return answer;
}
~~~
Time O(n), space O(1).

## 2. Number of 1 Bits — #191

**Idea:** `n & (n - 1)` removes the lowest set bit. Repeat until zero.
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

## 3. Counting Bits — #338

**Idea:** `bits[i] = bits[i >> 1] + (i & 1)`.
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

## 4. Power of Two — #231

**Idea:** A positive power of two has exactly one set bit.
~~~csharp
public bool IsPowerOfTwo(int n)
{
    return n > 0 && (n & (n - 1)) == 0;
}
~~~
Time O(1), space O(1).

## 5. Missing Number — #268

**Idea:** XOR the full index range and all array values. Every present value cancels with its index.
~~~csharp
public int MissingNumber(int[] nums)
{
    int answer = nums.Length;

    for (int i = 0; i < nums.Length; i++)
        answer ^= i ^ nums[i];

    return answer;
}
~~~
Time O(n), space O(1).

## 6. Reverse Bits — #190

**Idea:** Repeatedly append the lowest input bit to the result, then shift the input right.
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
Time O(32) = O(1), space O(1).

## 7. Find the Difference — #389

**Idea:** XOR every character from both strings. Equal characters cancel.
~~~csharp
public char FindTheDifference(string s, string t)
{
    char answer = '\0';

    foreach (char ch in s)
        answer ^= ch;

    foreach (char ch in t)
        answer ^= ch;

    return answer;
}
~~~
Time O(n), space O(1).

## 8. Hamming Distance — #461

**Idea:** Differing bits are exactly the set bits of `x ^ y`.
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
Time O(number of differing bits), space O(1).

## 9. Number Complement — #476

**Idea:** Build a mask containing ones up to the highest set bit, then XOR with the number.
~~~csharp
public int FindComplement(int num)
{
    if (num == 0) return 1;

    uint value = (uint)num;
    uint mask = 1;

    while (mask < value)
        mask = (mask << 1) | 1u;

    return (int)(value ^ mask);
}
~~~
Time O(32), space O(1). The problem supplies a positive integer.

## 10. Complement of Base 10 Integer — #1009

**Idea:** Same variable-width complement rule; zero is a special case.
~~~csharp
public int BitwiseComplement(int n)
{
    if (n == 0) return 1;

    uint value = (uint)n;
    uint mask = 1;

    while (mask < value)
        mask = (mask << 1) | 1u;

    return (int)(value ^ mask);
}
~~~
Time O(32), space O(1).

## 11. XOR Operation in an Array — #1486

**Idea:** XOR the generated values `start + 2 * i`.
~~~csharp
public int XorOperation(int n, int start)
{
    int answer = 0;

    for (int i = 0; i < n; i++)
        answer ^= start + 2 * i;

    return answer;
}
~~~
Time O(n), space O(1).

## 12. Minimum Bit Flips to Convert Number — #2220

**Idea:** Every set bit in `start ^ goal` must be flipped once.
~~~csharp
public int MinBitFlips(int start, int goal)
{
    uint diff = (uint)(start ^ goal);
    int count = 0;

    while (diff != 0)
    {
        diff &= diff - 1;
        count++;
    }

    return count;
}
~~~
Time O(32) = O(1), space O(1).

## P0 revision table

| Problem | One-line pattern |
|---|---|
| Single Number | XOR cancels pairs |
| Number of 1 Bits | Remove lowest set bit |
| Counting Bits | DP from `i >> 1` |
| Power of Two | One set bit |
| Missing Number | XOR indices and values |
| Reverse Bits | Shift and append |
| Find Difference | XOR characters |
| Hamming Distance | Popcount of XOR |
| Number Complement | Highest-bit mask XOR n |
| Complement of Base 10 Integer | Variable-width complement; handle zero |
| XOR Operation | XOR generated sequence |
| Minimum Flips | Popcount of XOR |
