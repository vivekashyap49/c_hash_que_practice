# 17 — Maths & Number Theory Revision Sheet

## 1. Pattern recognition

| Problem clue | First technique |
|---|---|
| Common divisor | Euclidean GCD |
| Least common multiple | LCM = (a / GCD) × b |
| Prime check | Trial division up to sqrt(N) |
| Many prime checks | Sieve |
| Repeated prime factorization | Smallest prime factor |
| Huge power | Binary exponentiation |
| Huge result modulo M | Modular arithmetic |
| Modular division | Modular inverse |
| Trailing zeroes in factorial | Sum of floor(n / 5^k) |
| Reverse digits | Modulo 10 and division by 10 |
| Integer square root | Binary search |
| Number of arrangements | Permutations / combinations |
| Recurring decimal | Remainder-position dictionary |
| Collinear points | GCD-normalized slope |
| Consecutive sum | Arithmetic progression |
| Shared prime factors | Factorization + DSU |

## 2. GCD template

~~~csharp
public long Gcd(long a, long b)
{
    while (b != 0)
    {
        long remainder = a % b;
        a = b;
        b = remainder;
    }

    return Math.Abs(a);
}
~~~

This compact version assumes inputs are not long.MinValue. Use BigInteger for fully general signed 64-bit input.

## 3. Prime-check template

~~~csharp
public bool IsPrime(int n)
{
    if (n < 2)
        return false;

    for (int divisor = 2;
         divisor <= n / divisor;
         divisor++)
    {
        if (n % divisor == 0)
            return false;
    }

    return true;
}
~~~

## 4. Sieve template

~~~csharp
bool[] isPrime = new bool[n + 1];
Array.Fill(isPrime, true);

isPrime[0] = false;
if (n >= 1)
    isPrime[1] = false;

for (int p = 2; p <= n / p; p++)
{
    if (!isPrime[p])
        continue;

    for (long j = (long)p * p; j <= n; j += p)
        isPrime[(int)j] = false;
}
~~~

## 5. Fast power template

~~~csharp
public double MyPow(double x, int n)
{
    long exponent = n;

    if (exponent < 0)
    {
        x = 1.0 / x;
        exponent = -exponent;
    }

    double answer = 1;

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

## 6. Modular power template

~~~csharp
public long PowMod(long a, long exponent, long mod)
{
    long result = 1 % mod;
    a = ((a % mod) + mod) % mod;

    while (exponent > 0)
    {
        if ((exponent & 1) == 1)
            result = result * a % mod;

        a = a * a % mod;
        exponent >>= 1;
    }

    return result;
}
~~~

This long multiplication template assumes the normalized products fit in long. Use BigInteger.ModPow for arbitrary large moduli.

## 7. Digit loop template

~~~csharp
while (n > 0)
{
    int digit = n % 10;
    // Process digit.
    n /= 10;
}
~~~

## 8. Integer square root template

~~~csharp
int left = 0;
int right = n;
int answer = 0;

while (left <= right)
{
    int mid = left + (right - left) / 2;

    if (mid == 0 || mid <= n / mid)
    {
        answer = mid;
        left = mid + 1;
    }
    else
    {
        right = mid - 1;
    }
}
~~~

## 9. Factorial trailing zeroes

~~~csharp
public int TrailingZeroes(int n)
{
    int answer = 0;

    while (n > 0)
    {
        n /= 5;
        answer += n;
    }

    return answer;
}
~~~

## 10. Numeric safety checklist

1. Promote before multiplying.
2. Promote before Math.Abs when input can be int.MinValue.
3. Avoid mid * mid in square-root search.
4. Use BigInteger when long is not sufficient.
5. Do not compare floating-point slopes for exact collinearity.
6. Check division by zero.
7. Check negative exponent handling.
8. Normalize negative modulo results.
9. Do not use Fermat inverse for a composite modulus.
10. Check if a modular inverse exists before using it.
11. Check the exact endpoint and inclusive/exclusive rules.
12. Verify whether the answer is expected as int, long, string or modulo M.

## 11. Complexity cheat sheet

| Algorithm | Time | Extra space |
|---|---|---|
| GCD | O(log N) | O(1) |
| Trial prime check | O(sqrt N) | O(1) |
| Prime factorization by trial division | O(sqrt N) | O(log N) factors |
| Sieve | O(N log log N) | O(N) |
| Fast exponentiation | O(log N) | O(1) |
| Digit traversal | O(log10 N) | O(1) |
| Integer square root | O(log N) | O(1) |
| Factorial trailing zeroes | O(log5 N) | O(1) |
| Max points on a line | O(N² log C) | O(N) |
| DSU with factorization | Depends on max value and N | O(max value + N) |

## 12. Last-minute revision order

1. GCD and LCM.
2. Prime check and sieve.
3. Reverse integer and palindrome.
4. Integer square root.
5. Binary exponentiation.
6. Trailing zeroes.
7. Modular arithmetic.
8. Fraction-to-decimal remainder map.
9. Number of divisors and prime factorization.
10. Advanced problems only after the above patterns are clear.
