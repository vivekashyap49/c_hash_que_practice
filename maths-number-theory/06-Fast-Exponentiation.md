# 06 — Fast Exponentiation

## 1. Repeated multiplication

Computing x^n by multiplying x repeatedly takes O(n) time.

Binary exponentiation reduces this to O(log n) by using the binary representation of the exponent.

## 2. Core idea

If n is even:

x^n = (x × x)^(n/2)

If n is odd:

x^n = x × x^(n-1)

## 3. Pow(x, n) — LeetCode #50

~~~csharp
public double MyPow(double x, int n)
{
    long exponent = n;

    if (exponent < 0)
    {
        x = 1.0 / x;
        exponent = -exponent;
    }

    double answer = 1.0;

    while (exponent > 0)
    {
        if ((exponent & 1) == 1)
            answer *= x;

        x *= x;
        exponent >>= 1;
    }

    return answer;
}
~~~

Why convert n to long? Negating int.MinValue overflows an int.

Time O(log |n|), space O(1).

## 4. Modular exponentiation

Compute a^b mod M without constructing the enormous power.

~~~csharp
public long PowMod(long a, long exponent, long mod)
{
    if (mod <= 0)
        throw new ArgumentOutOfRangeException(nameof(mod));

    if (exponent < 0)
        throw new ArgumentOutOfRangeException(nameof(exponent));

    long result = 1 % mod;
    long current = ((a % mod) + mod) % mod;

    while (exponent > 0)
    {
        if ((exponent & 1) == 1)
            result = (result * current) % mod;

        current = (current * current) % mod;
        exponent >>= 1;
    }

    return result;
}
~~~

This long-based implementation is safe when the normalized product remains within long, such as modulus 1,000,000,007. For arbitrary large modulus use BigInteger.ModPow.

## 5. BigInteger modular exponentiation

~~~csharp
using System.Numerics;

BigInteger answer = BigInteger.ModPow(
    new BigInteger(123456789),
    new BigInteger(1000000),
    new BigInteger(1000000007));
~~~

## 6. Why binary exponentiation works

At each iteration:
- The current exponent is divided by 2.
- The base is squared.
- If the current exponent is odd, include the current base in the answer.

The exponent loses approximately half its value at every step, giving logarithmic time.

## 7. Common mistakes

- Not handling negative exponents in Pow(x, n).
- Negating int.MinValue while it is still an int.
- Forgetting modulo after multiplication.
- Using a negative exponent in a modular-power method without computing an inverse.
- Ignoring multiplication overflow for a large modulus.
