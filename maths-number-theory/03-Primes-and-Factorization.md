# 03 — Primes and Prime Factorization

## 1. Prime number

A prime number is an integer greater than 1 with exactly two positive divisors: 1 and itself.

- 0 and 1 are not prime.
- 2 is the smallest prime and the only even prime.
- A number greater than 2 that is even is not prime.

## 2. Prime check by trial division

If N has a divisor larger than sqrt(N), it must also have a divisor smaller than sqrt(N). Therefore, test divisors only up to the square root.

~~~csharp
public bool IsPrime(int n)
{
    if (n < 2)
        return false;

    if (n == 2)
        return true;

    if (n % 2 == 0)
        return false;

    for (int divisor = 3;
         divisor <= n / divisor;
         divisor += 2)
    {
        if (n % divisor == 0)
            return false;
    }

    return true;
}
~~~

Time O(sqrt(N)), space O(1).

## 3. Prime factorization

Represent a positive integer as a product of primes.

Example:
360 = 2 × 2 × 2 × 3 × 3 × 5 = 2^3 × 3^2 × 5.

~~~csharp
public List<(int Prime, int Power)> PrimeFactorization(int n)
{
    var factors = new List<(int Prime, int Power)>();

    for (int p = 2; p <= n / p; p++)
    {
        if (n % p != 0)
            continue;

        int power = 0;

        while (n % p == 0)
        {
            n /= p;
            power++;
        }

        factors.Add((p, power));
    }

    if (n > 1)
        factors.Add((n, 1));

    return factors;
}
~~~

Input must be positive. Time O(sqrt(N)) in the worst case.

## 4. Count divisors using prime factorization

If:

N = p1^a1 × p2^a2 × ... × pk^ak

Then the number of positive divisors is:

(a1 + 1)(a2 + 1)...(ak + 1)

Example:
360 = 2^3 × 3^2 × 5^1

Number of divisors = 4 × 3 × 2 = 24.

~~~csharp
public long CountDivisors(int n)
{
    long answer = 1;

    for (int p = 2; p <= n / p; p++)
    {
        if (n % p != 0)
            continue;

        int power = 0;

        while (n % p == 0)
        {
            n /= p;
            power++;
        }

        answer *= power + 1;
    }

    if (n > 1)
        answer *= 2;

    return answer;
}
~~~

The answer can exceed int for larger input ranges.

## 5. Generate all divisors

Iterate only up to sqrt(N). When i divides N, add both i and N/i, avoiding a duplicate for perfect squares.

~~~csharp
public List<int> GetDivisors(int n)
{
    var result = new List<int>();

    for (int i = 1; i <= n / i; i++)
    {
        if (n % i != 0)
            continue;

        result.Add(i);

        if (i != n / i)
            result.Add(n / i);
    }

    result.Sort();
    return result;
}
~~~

## 6. Prime vs composite

| Number | Classification |
|---:|---|
| 1 | Neither prime nor composite |
| 2 | Prime |
| 9 | Composite |
| 17 | Prime |
| 21 | Composite |

## 7. Recognition clues

- "Is this number prime?" → trial division.
- "Find all primes up to N" → sieve.
- "Find prime factors" → trial factorization or smallest-prime-factor sieve.
- "Count divisors" → prime factor exponents.
- "Find common prime factors" → factorization + GCD / set.
