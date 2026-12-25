# 04 — Sieve of Eratosthenes and Prime Queries

## 1. When trial division is not enough

Checking each number independently can be expensive when there are many prime queries up to a maximum N. Precompute all primes once using a sieve.

## 2. Sieve of Eratosthenes

~~~csharp
public bool[] BuildSieve(int n)
{
    bool[] isPrime = new bool[n + 1];
    Array.Fill(isPrime, true);

    if (n >= 0)
        isPrime[0] = false;

    if (n >= 1)
        isPrime[1] = false;

    for (int p = 2; p <= n / p; p++)
    {
        if (!isPrime[p])
            continue;

        for (long multiple = (long)p * p;
             multiple <= n;
             multiple += p)
        {
            isPrime[(int)multiple] = false;
        }
    }

    return isPrime;
}
~~~

Why start marking at p × p? Smaller multiples have already been marked by smaller prime factors.

Time O(N log log N), space O(N).

## 3. Count Primes — LeetCode #204

Count primes strictly less than n.

~~~csharp
public int CountPrimes(int n)
{
    if (n <= 2)
        return 0;

    bool[] isPrime = new bool[n];
    Array.Fill(isPrime, true);

    isPrime[0] = false;
    isPrime[1] = false;

    for (int p = 2; p <= (n - 1) / p; p++)
    {
        if (!isPrime[p])
            continue;

        for (long multiple = (long)p * p;
             multiple < n;
             multiple += p)
        {
            isPrime[(int)multiple] = false;
        }
    }

    int count = 0;

    for (int i = 2; i < n; i++)
    {
        if (isPrime[i])
            count++;
    }

    return count;
}
~~~

## 4. Smallest Prime Factor (SPF)

SPF[x] stores the smallest prime factor of x. It supports fast factorization of many numbers after preprocessing.

~~~csharp
public int[] BuildSmallestPrimeFactor(int n)
{
    int[] spf = new int[n + 1];

    for (int i = 0; i <= n; i++)
        spf[i] = i;

    for (int p = 2; p <= n / p; p++)
    {
        if (spf[p] != p)
            continue;

        for (long multiple = (long)p * p;
             multiple <= n;
             multiple += p)
        {
            if (spf[(int)multiple] == multiple)
                spf[(int)multiple] = p;
        }
    }

    return spf;
}
~~~

Factorize using SPF:

~~~csharp
public List<int> FactorizeWithSpf(int value, int[] spf)
{
    var factors = new List<int>();

    while (value > 1)
    {
        int prime = spf[value];
        factors.Add(prime);
        value /= prime;
    }

    return factors;
}
~~~

## 5. Segmented sieve — idea

If the range [L, R] is large but its width is manageable, do not allocate a sieve up to R.

1. Generate all base primes up to sqrt(R).
2. Create a boolean array for the range L through R.
3. For every base prime p, mark multiples starting at max(p × p, ceil(L/p) × p).
4. The unmarked values greater than 1 are prime.

Use long for products and starting multiples. Check memory constraints before allocating R-L+1 elements.

## 6. Common mistakes

- Count Primes asks for primes less than n, not less than or equal to n.
- Start marking at p × p.
- Use long for p × p and loop multiples.
- Handle 0 and 1 explicitly.
- A full sieve can use too much memory when the upper bound is huge.
