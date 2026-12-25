# 02 — GCD, LCM and Euclid's Algorithm

## 1. GCD

The greatest common divisor of two integers is the largest positive integer that divides both.

Example: GCD(24, 36) = 12.

## 2. Euclidean algorithm

Key identity:

GCD(a, b) = GCD(b, a % b)

Repeat until the second value becomes zero. The first value is the GCD.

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
~~~

This common version assumes neither input is long.MinValue. For fully general input, use BigInteger:

~~~csharp
using System.Numerics;

public BigInteger Gcd(BigInteger a, BigInteger b)
{
    a = BigInteger.Abs(a);
    b = BigInteger.Abs(b);

    while (b != 0)
    {
        BigInteger remainder = a % b;
        a = b;
        b = remainder;
    }

    return a;
}
~~~

Time complexity: O(log min(|a|, |b|)).

## 3. LCM

The least common multiple is the smallest positive integer divisible by both values.

Identity:

LCM(a, b) = |a / GCD(a, b) × b|

~~~csharp
public BigInteger Lcm(BigInteger a, BigInteger b)
{
    if (a == 0 || b == 0)
        return BigInteger.Zero;

    return BigInteger.Abs((a / Gcd(a, b)) * b);
}
~~~

Use the BigInteger GCD method from this chapter. The final LCM may exceed long.

## 4. GCD of an array

The GCD of an array is the repeated GCD of its elements.

~~~csharp
public int FindArrayGcd(int[] nums)
{
    int answer = 0;

    foreach (int value in nums)
        answer = (int)Gcd(answer, value);

    return answer;
}
~~~

For ordinary non-negative int inputs, this is sufficient.

## 5. Extended Euclidean algorithm

It finds integers x and y such that:

a × x + b × y = GCD(a, b)

This is useful for modular multiplicative inverses when the modulus is not necessarily prime.

~~~csharp
using System.Numerics;

public (BigInteger Gcd, BigInteger X, BigInteger Y)
    ExtendedGcd(BigInteger a, BigInteger b)
{
    if (b == 0)
        return (BigInteger.Abs(a), a.Sign, BigInteger.Zero);

    var next = ExtendedGcd(b, a % b);

    BigInteger x = next.Y;
    BigInteger y = next.X - (a / b) * next.Y;

    return (next.Gcd, x, y);
}
~~~

For negative inputs, verify coefficient signs against the exact convention required by the problem. Most coding problems provide non-negative values.

## 6. Modular inverse using extended GCD

An inverse of a modulo m exists exactly when GCD(a, m) = 1.

~~~csharp
public long? ModInverse(long a, long mod)
{
    var result = ExtendedGcd(a, mod);

    if (result.Gcd != 1)
        return null;

    BigInteger inverse =
        (result.X % mod + mod) % mod;

    return (long)inverse;
}
~~~

This assumes a positive modulus that fits in long.

## 7. GCD of Strings — LeetCode #1071

Two strings have a common divisor string if both can be formed by repeating the same base string.

First check concatenation equality:

str1 + str2 == str2 + str1

Then the base string length is GCD of the two string lengths.

~~~csharp
public string GcdOfStrings(string str1, string str2)
{
    if (str1 + str2 != str2 + str1)
        return "";

    int length = (int)Gcd(str1.Length, str2.Length);
    return str1.Substring(0, length);
}
~~~

## 8. Common mistakes

- Forgetting that GCD(0, a) = |a|.
- Using a × b before dividing by GCD in LCM.
- Assuming every number has a modular inverse.
- Calling Math.Abs on int.MinValue or long.MinValue.
- Returning a negative GCD when inputs are negative.
