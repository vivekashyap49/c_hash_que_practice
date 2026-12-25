# 05 — Modular Arithmetic

## 1. What does modulo mean?

a mod m is the remainder after dividing a by m.

Example:
- 17 mod 5 = 2.
- 23 mod 7 = 2.

In coding problems, a huge answer is often requested modulo a large number such as 1,000,000,007.

## 2. Basic properties

For positive modulus M:

- (a + b) mod M = ((a mod M) + (b mod M)) mod M
- (a - b) mod M = ((a mod M) - (b mod M) + M) mod M
- (a × b) mod M = ((a mod M) × (b mod M)) mod M

~~~csharp
const long MOD = 1000000007;

long Normalize(long value, long mod)
{
    return ((value % mod) + mod) % mod;
}

long AddMod(long a, long b)
{
    a = Normalize(a, MOD);
    b = Normalize(b, MOD);
    return (a + b) % MOD;
}

long SubtractMod(long a, long b)
{
    a = Normalize(a, MOD);
    b = Normalize(b, MOD);
    return (a - b + MOD) % MOD;
}

long MultiplyMod(long a, long b)
{
    a = Normalize(a, MOD);
    b = Normalize(b, MOD);
    return (a * b) % MOD;
}
~~~

For this common modulus, normalized products are below long.MaxValue. For arbitrary large moduli, use BigInteger to avoid overflow.

## 3. Normalize negative values

C# remainder can be negative. Normalize when the problem expects a value in [0, M-1].

~~~csharp
long Normalize(long value, long mod)
{
    return ((value % mod) + mod) % mod;
}
~~~

This helper assumes a positive modulus small enough that the addition does not overflow long.

## 4. Modular division is not ordinary division

You cannot generally divide both sides by a number under modulo arithmetic.

Instead, multiply by the modular inverse when it exists.

An inverse of a modulo M exists only when GCD(a, M) = 1.

## 5. Fermat's little theorem

If M is prime and a is not divisible by M:

a^(M-1) mod M = 1

Therefore:

a^(-1) mod M = a^(M-2) mod M

~~~csharp
public long ModInversePrime(long a, long primeMod)
{
    if (a % primeMod == 0)
        throw new ArgumentException("Inverse does not exist.");

    return PowMod(a, primeMod - 2, primeMod);
}
~~~

Use only when the modulus is prime and a is non-zero modulo it.

## 6. Modular inverse with extended GCD

For a general positive modulus M, an inverse exists if GCD(a, M) = 1. Use the Extended Euclidean algorithm from chapter 02.

## 7. Common mistakes

- Applying modulo only at the end of a huge multiplication.
- Forgetting to normalize a negative remainder.
- Dividing directly under modulo.
- Applying Fermat's theorem when the modulus is not prime.
- Assuming a modular inverse always exists.
- Using long multiplication when the product can exceed long.MaxValue.
