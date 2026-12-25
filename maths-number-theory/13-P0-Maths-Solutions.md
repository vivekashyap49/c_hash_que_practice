# 13 — P0 Maths Solutions (Questions 1–10)

Each method is intended for a LeetCode-style C# solution class. Add the required using directives for the collections you use.

## 1. Palindrome Number — #9

**Idea:** Reverse only half the digits to avoid overflow.
~~~csharp
public bool IsPalindrome(int x)
{
    if (x < 0)
        return false;

    if (x != 0 && x % 10 == 0)
        return false;

    int reversedHalf = 0;

    while (x > reversedHalf)
    {
        reversedHalf = reversedHalf * 10 + x % 10;
        x /= 10;
    }

    return x == reversedHalf ||
           x == reversedHalf / 10;
}
~~~
Time O(log10 N), space O(1).

## 2. Reverse Integer — #7

**Idea:** Extract the last digit and append it to a long accumulator. Return zero if the result exceeds int range.
~~~csharp
public int Reverse(int x)
{
    long reversed = 0;

    while (x != 0)
    {
        int digit = x % 10;
        reversed = reversed * 10 + digit;
        x /= 10;

        if (reversed > int.MaxValue ||
            reversed < int.MinValue)
            return 0;
    }

    return (int)reversed;
}
~~~
Time O(log10 N), space O(1).

## 3. Sqrt(x) — #69

**Idea:** Binary search the largest integer whose square is at most x. Use division to avoid overflow.
~~~csharp
public int MySqrt(int x)
{
    if (x < 2)
        return x;

    int left = 1;
    int right = x / 2;
    int answer = 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;

        if (mid <= x / mid)
        {
            answer = mid;
            left = mid + 1;
        }
        else
        {
            right = mid - 1;
        }
    }

    return answer;
}
~~~
Time O(log N), space O(1).

## 4. Pow(x, n) — #50

**Idea:** Binary exponentiation. Promote exponent to long before negating it.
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
Time O(log |n|), space O(1).

## 5. Count Primes — #204

**Idea:** Sieve all numbers below n. Start marking at p × p.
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
Time O(N log log N), space O(N).

## 6. Happy Number — #202

**Idea:** Sum squares of digits repeatedly. HashSet detects a cycle.
~~~csharp
public bool IsHappy(int n)
{
    var seen = new HashSet<int>();

    while (n != 1 && !seen.Contains(n))
    {
        seen.Add(n);
        int sum = 0;

        while (n > 0)
        {
            int digit = n % 10;
            sum += digit * digit;
            n /= 10;
        }

        n = sum;
    }

    return n == 1;
}
~~~
Time depends on the number of states visited; space O(number of distinct states).

## 7. Factorial Trailing Zeroes — #172

**Idea:** Count factors of 5 in n!.
~~~csharp
public int TrailingZeroes(int n)
{
    int count = 0;

    while (n > 0)
    {
        n /= 5;
        count += n;
    }

    return count;
}
~~~
Time O(log5 N), space O(1).

## 8. Ugly Number — #263

**Idea:** Remove every factor of 2, 3 and 5. The remaining value must be 1.
~~~csharp
public bool IsUgly(int n)
{
    if (n <= 0)
        return false;

    int[] primes = { 2, 3, 5 };

    foreach (int prime in primes)
    {
        while (n % prime == 0)
            n /= prime;
    }

    return n == 1;
}
~~~
Time O(log N), space O(1).

## 9. Power of Two — #231

**Idea:** A positive power of two has exactly one set bit.
~~~csharp
public bool IsPowerOfTwo(int n)
{
    return n > 0 && (n & (n - 1)) == 0;
}
~~~
Time O(1), space O(1).

## 10. Power of Three — #326

**Idea:** Repeatedly divide by 3 while divisible.
~~~csharp
public bool IsPowerOfThree(int n)
{
    if (n < 1)
        return false;

    while (n % 3 == 0)
        n /= 3;

    return n == 1;
}
~~~
Time O(log3 N), space O(1).

## P0 pattern recap

- Palindrome: reverse half.
- Reverse integer: digit loop + overflow guard.
- Square root: binary search + division comparison.
- Power: binary exponentiation.
- Prime count: sieve.
- Happy number: state-cycle detection.
- Factorial zeroes: count factors of 5.
- Ugly number: remove allowed prime factors.
- Power of two: bit trick.
- Power of three: repeated division.
