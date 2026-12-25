# Maths and Number Theory — C# DSA Practice

## Core concepts
GCD/LCM, prime checking, Sieve of Eratosthenes, modular arithmetic, fast exponentiation, digit extraction and combinatorics. Use long for intermediate products and handle int.MinValue carefully.

## P0
[Palindrome Number #9](https://leetcode.com/problems/palindrome-number/), [Reverse Integer #7](https://leetcode.com/problems/reverse-integer/), [Sqrt(x) #69](https://leetcode.com/problems/sqrtx/), [Pow(x,n) #50](https://leetcode.com/problems/powx-n/), [Count Primes #204](https://leetcode.com/problems/count-primes/), [Happy Number #202](https://leetcode.com/problems/happy-number/), [Trailing Zeroes #172](https://leetcode.com/problems/factorial-trailing-zeroes/).

## P1
[Integer to Roman #12](https://leetcode.com/problems/integer-to-roman/), [Roman to Integer #13](https://leetcode.com/problems/roman-to-integer/), [GCD of Strings #1071](https://leetcode.com/problems/greatest-common-divisor-of-strings/), [Multiply Strings #43](https://leetcode.com/problems/multiply-strings/), [Excel Column Number #171](https://leetcode.com/problems/excel-sheet-column-number/).

## P2
[Fraction to Recurring Decimal #166](https://leetcode.com/problems/fraction-to-recurring-decimal/), [Divide Two Integers #29](https://leetcode.com/problems/divide-two-integers/), [Max Points on a Line #149](https://leetcode.com/problems/max-points-on-a-line/).

## C# GCD / LCM
~~~csharp
public long Gcd(long a, long b)
{
    a = Math.Abs(a);
    b = Math.Abs(b);
    while (b != 0)
    {
        long remainder = a % b;
        a = b;
        b = remainder;
    }
    return a;
}

public long Lcm(long a, long b)
{
    if (a == 0 || b == 0) return 0;
    return Math.Abs((a / Gcd(a, b)) * b);
}
~~~

## C# Fast Power — O(log n)
~~~csharp
public double MyPow(double x, int n)
{
    long exponent = n;
    if (exponent < 0) { x = 1 / x; exponent = -exponent; }
    double answer = 1;
    while (exponent > 0)
    {
        if ((exponent & 1) == 1) answer *= x;
        x *= x;
        exponent >>= 1;
    }
    return answer;
}
~~~
