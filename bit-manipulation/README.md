# Bit Manipulation — C# DSA Practice

## Operators
AND &, OR |, XOR ^, NOT ~, shifts << and >>. XOR identities: x^x=0, x^0=x. x&(x-1) removes the lowest set bit. x&-x isolates it.

## P0
[Single Number #136](https://leetcode.com/problems/single-number/), [Number of 1 Bits #191](https://leetcode.com/problems/number-of-1-bits/), [Counting Bits #338](https://leetcode.com/problems/counting-bits/), [Power of Two #231](https://leetcode.com/problems/power-of-two/), [Missing Number #268](https://leetcode.com/problems/missing-number/), [Reverse Bits #190](https://leetcode.com/problems/reverse-bits/).

## P1
[Single Number II #137](https://leetcode.com/problems/single-number-ii/), [Single Number III #260](https://leetcode.com/problems/single-number-iii/), [Sum of Two Integers #371](https://leetcode.com/problems/sum-of-two-integers/), [Bitwise AND Range #201](https://leetcode.com/problems/bitwise-and-of-numbers-range/), [XOR Queries #1310](https://leetcode.com/problems/xor-queries-of-a-subarray/).

## P2
[Maximum XOR #421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/), [Minimize XOR #2429](https://leetcode.com/problems/minimize-xor/), [Find Difference #389](https://leetcode.com/problems/find-the-difference/).

## C# Single Number — O(n), O(1)
~~~csharp
public int SingleNumber(int[] nums)
{
    int answer = 0;
    foreach (int x in nums) answer ^= x;
    return answer;
}
~~~

## C# Count set bits — O(number of set bits)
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
Use uint when unsigned 32-bit shift behavior is intended.
