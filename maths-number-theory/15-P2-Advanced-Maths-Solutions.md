# 15 — P2 Advanced Maths Solutions (Questions 21–30)

Complete the core GCD, sieve, modular arithmetic and binary-search chapters before attempting these. The DSU solution uses System.Linq for Max; several methods use System.Collections.Generic and System.Text.

## 21. Fraction to Recurring Decimal — #166

**Idea:** When a remainder repeats, the decimal digits from its first position repeat.
~~~csharp
public string FractionToDecimal(int numerator, int denominator)
{
    if (denominator == 0)
        throw new DivideByZeroException();

    if (numerator == 0)
        return "0";

    bool negative = (numerator < 0) ^ (denominator < 0);

    long n = Math.Abs((long)numerator);
    long d = Math.Abs((long)denominator);

    var result = new StringBuilder();

    if (negative)
        result.Append('-');

    result.Append(n / d);

    long remainder = n % d;

    if (remainder == 0)
        return result.ToString();

    result.Append('.');

    var seen = new Dictionary<long, int>();

    while (remainder != 0)
    {
        if (seen.TryGetValue(remainder, out int position))
        {
            result.Insert(position, '(');
            result.Append(')');
            break;
        }

        seen[remainder] = result.Length;

        remainder *= 10;
        result.Append(remainder / d);
        remainder %= d;
    }

    return result.ToString();
}
~~~
Time O(number of generated decimal digits), space O(number of distinct remainders).

## 22. Divide Two Integers — #29

**Idea:** Subtract the largest shifted divisor that fits into the remaining dividend. Do not use multiplication or division operators for the division itself.
~~~csharp
public int Divide(int dividend, int divisor)
{
    if (divisor == 0)
        throw new DivideByZeroException();

    if (dividend == int.MinValue && divisor == -1)
        return int.MaxValue;

    long a = Math.Abs((long)dividend);
    long b = Math.Abs((long)divisor);

    long quotient = 0;

    for (int shift = 31; shift >= 0; shift--)
    {
        if ((a >> shift) >= b)
        {
            a -= b << shift;
            quotient += 1L << shift;
        }
    }

    bool negative = (dividend < 0) ^ (divisor < 0);

    if (negative)
        quotient = -quotient;

    return (int)quotient;
}
~~~
Time O(32), space O(1). The special overflow case is required by the problem.

## 23. Number of Digit One — #233

**Idea:** Process each decimal place independently. Count how many numbers from 1 to n have digit 1 at that place.
~~~csharp
public int CountDigitOne(int n)
{
    long number = n;
    long factor = 1;
    long answer = 0;

    while (factor <= number)
    {
        long lower = number % factor;
        long current = (number / factor) % 10;
        long higher = number / (factor * 10);

        if (current == 0)
            answer += higher * factor;
        else if (current == 1)
            answer += higher * factor + lower + 1;
        else
            answer += (higher + 1) * factor;

        factor *= 10;
    }

    return (int)answer;
}
~~~
Time O(log10 N), space O(1).

## 24. Nth Magical Number — #878

**Idea:** A number is magical if divisible by a or b. Count such numbers up to mid using inclusion-exclusion and binary search the smallest mid with count at least n.
~~~csharp
public int NthMagicalNumber(int n, int a, int b)
{
    const long MOD = 1000000007;

    long gcd = Gcd(a, b);
    long lcm = (long)a / gcd * b;

    long left = 1;
    long right = (long)n * Math.Min(a, b);

    while (left < right)
    {
        long mid = left + (right - left) / 2;

        long count =
            mid / a + mid / b - mid / lcm;

        if (count >= n)
            right = mid;
        else
            left = mid + 1;
    }

    return (int)(left % MOD);
}

private long Gcd(long a, long b)
{
    while (b != 0)
    {
        long remainder = a % b;
        a = b;
        b = remainder;
    }

    return a;
}
~~~
Time O(log(n × min(a,b))), space O(1).

## 25. Consecutive Numbers Sum — #829

**Idea:** For a sequence of length k starting at x:

N = kx + k(k-1)/2

A valid positive integer x exists when the remainder is divisible by k and x > 0.
~~~csharp
public int ConsecutiveNumbersSum(int n)
{
    long number = n;
    int answer = 0;

    for (long length = 1;
         length * (length - 1) / 2 < number;
         length++)
    {
        long remainder =
            number - length * (length - 1) / 2;

        if (remainder % length == 0)
            answer++;
    }

    return answer;
}
~~~
Time O(sqrt(N)), space O(1).

## 26. Largest Component Size by Common Factor — #952

**Idea:** Factor each number. Union indices that share a prime factor. The largest DSU component is the answer.
~~~csharp
public int LargestComponentSize(int[] nums)
{
    int n = nums.Length;
    int maxValue = nums.Max();

    int[] spf = new int[maxValue + 1];

    for (int i = 0; i <= maxValue; i++)
        spf[i] = i;

    for (int p = 2; p <= maxValue / p; p++)
    {
        if (spf[p] != p)
            continue;

        for (long multiple = (long)p * p;
             multiple <= maxValue;
             multiple += p)
        {
            if (spf[(int)multiple] == multiple)
                spf[(int)multiple] = p;
        }
    }

    int[] parent = new int[n];
    int[] size = new int[n];

    for (int i = 0; i < n; i++)
    {
        parent[i] = i;
        size[i] = 1;
    }

    int Find(int x)
    {
        if (parent[x] != x)
            parent[x] = Find(parent[x]);

        return parent[x];
    }

    void Union(int a, int b)
    {
        int rootA = Find(a);
        int rootB = Find(b);

        if (rootA == rootB)
            return;

        if (size[rootA] < size[rootB])
        {
            int temp = rootA;
            rootA = rootB;
            rootB = temp;
        }

        parent[rootB] = rootA;
        size[rootA] += size[rootB];
    }

    var firstIndex = new Dictionary<int, int>();

    for (int i = 0; i < n; i++)
    {
        int value = nums[i];

        while (value > 1)
        {
            int prime = spf[value];

            if (firstIndex.TryGetValue(prime, out int previous))
                Union(i, previous);
            else
                firstIndex[prime] = i;

            while (value % prime == 0)
                value /= prime;
        }
    }

    int answer = 1;

    for (int i = 0; i < n; i++)
        answer = Math.Max(answer, size[Find(i)]);

    return answer;
}
~~~
Time O(M log log M + N log M × α(N)) approximately, where M is max(nums). Space O(M + N).

## 27. Preimage Size of Factorial Zeroes Function — #793

**Idea:** Find the first x for which the number of trailing zeroes in x! is at least k. The answer is the difference between lower bounds for k+1 and k.
~~~csharp
public int PreimageSizeFZF(int k)
{
    long LowerBound(long target)
    {
        long left = 0;
        long right = 5 * (target + 1);

        while (left < right)
        {
            long mid = left + (right - left) / 2;

            if (TrailingZeroes(mid) >= target)
                right = mid;
            else
                left = mid + 1;
        }

        return left;
    }

    return (int)(LowerBound((long)k + 1) -
                 LowerBound(k));
}

private long TrailingZeroes(long n)
{
    long count = 0;

    while (n > 0)
    {
        n /= 5;
        count += n;
    }

    return count;
}
~~~
Time O(log² K), space O(1).

## 28. Super Pow — #372

**Idea:** Process exponent digits from left to right. If the current result is a^prefix, the next result is result^10 × a^digit modulo 1337.
~~~csharp
public int SuperPow(int a, int[] b)
{
    const int MOD = 1337;

    int PowMod(int value, int exponent)
    {
        int result = 1;
        value %= MOD;

        while (exponent > 0)
        {
            if ((exponent & 1) == 1)
                result = result * value % MOD;

            value = value * value % MOD;
            exponent >>= 1;
        }

        return result;
    }

    int answer = 1;
    a %= MOD;

    foreach (int digit in b)
    {
        answer =
            PowMod(answer, 10) * PowMod(a, digit) % MOD;
    }

    return answer;
}
~~~
Time O(number of exponent digits), since the exponents 10 and each digit are bounded. Space O(1).

## 29. Max Points on a Line — #149

**Idea:** For every anchor, count exact normalized slopes. GCD removes common factors; sign normalization makes equivalent slopes identical.
~~~csharp
public int MaxPoints(int[][] points)
{
    int n = points.Length;

    if (n <= 2)
        return n;

    int answer = 0;

    for (int i = 0; i < n; i++)
    {
        var slopes = new Dictionary<(long Dy, long Dx), int>();
        int duplicates = 1;
        int best = 0;

        for (int j = i + 1; j < n; j++)
        {
            long dx = (long)points[j][0] - points[i][0];
            long dy = (long)points[j][1] - points[i][1];

            if (dx == 0 && dy == 0)
            {
                duplicates++;
                continue;
            }

            long gcd = Gcd(Math.Abs(dx), Math.Abs(dy));
            dx /= gcd;
            dy /= gcd;

            if (dx == 0)
                dy = 1;
            else if (dy == 0)
                dx = 1;
            else if (dx < 0)
            {
                dx = -dx;
                dy = -dy;
            }

            var key = (dy, dx);

            if (!slopes.ContainsKey(key))
                slopes[key] = 0;

            slopes[key]++;
            best = Math.Max(best, slopes[key]);
        }

        answer = Math.Max(answer, best + duplicates);
    }

    return answer;
}

private long Gcd(long a, long b)
{
    while (b != 0)
    {
        long remainder = a % b;
        a = b;
        b = remainder;
    }

    return a;
}
~~~
Time O(N² log C), space O(N).

## 30. Smallest Good Base — #483

**Idea:** A good base represents n as 1 + b + b² + ... + b^(m-1). Try the largest possible number of terms first. Binary-search the base and stop geometric-sum evaluation before overflow.
~~~csharp
public string SmallestGoodBase(string n)
{
    long value = long.Parse(n);

    for (int terms = 63; terms >= 2; terms--)
    {
        long left = 2;
        long right = value - 1;

        while (left <= right)
        {
            long baseValue =
                left + (right - left) / 2;

            int comparison =
                CompareGeometricSum(baseValue, terms, value);

            if (comparison == 0)
                return baseValue.ToString();

            if (comparison < 0)
                left = baseValue + 1;
            else
                right = baseValue - 1;
        }
    }

    return (value - 1).ToString();
}

private int CompareGeometricSum(
    long baseValue, int terms, long target)
{
    long sum = 1;

    for (int i = 1; i < terms; i++)
    {
        // If sum * base + 1 would exceed target,
        // report greater without overflowing.
        if (sum > (target - 1) / baseValue)
            return 1;

        sum = sum * baseValue + 1;
    }

    return sum.CompareTo(target);
}
~~~
Time O(log³ N) with this straightforward search: O(log N) term counts, each using a binary search and an O(log N) geometric-sum check. Space O(1).

## P2 pattern recap

- Recurring decimal: map remainder to output position.
- Divide integers: shifted subtraction.
- Digit one: place-value counting.
- Nth magical number: LCM + inclusion-exclusion + binary search.
- Consecutive sums: arithmetic progression.
- Largest component: prime factors + DSU.
- Factorial zero preimage: monotonic binary search.
- Super Pow: modular exponentiation by exponent digits.
- Max points: normalized rational slopes.
- Smallest good base: geometric series + guarded binary search.
