# 09 — Combinatorics and Factorials

## 1. Factorial

n! = n × (n-1) × ... × 2 × 1

Examples:
- 0! = 1.
- 5! = 120.

Factorial grows extremely quickly. Even 21! exceeds long.MaxValue. Use BigInteger for exact larger factorials.

~~~csharp
using System.Numerics;

public BigInteger Factorial(int n)
{
    if (n < 0)
        throw new ArgumentOutOfRangeException(nameof(n));

    BigInteger answer = BigInteger.One;

    for (int i = 2; i <= n; i++)
        answer *= i;

    return answer;
}
~~~

## 2. Permutations

Number of ways to arrange r objects selected from n distinct objects:

P(n, r) = n! / (n-r)!

## 3. Combinations

Number of ways to select r objects from n distinct objects:

C(n, r) = n! / (r! × (n-r)!)

Use symmetry: C(n, r) = C(n, min(r, n-r)).

~~~csharp
using System.Numerics;

public BigInteger NCr(int n, int r)
{
    if (r < 0 || r > n)
        return BigInteger.Zero;

    r = Math.Min(r, n - r);

    BigInteger answer = BigInteger.One;

    for (int i = 1; i <= r; i++)
    {
        answer = answer * (n - r + i) / i;
    }

    return answer;
}
~~~

The division is exact at each iteration for this recurrence.

## 4. Pascal's triangle

Each entry is the sum of the two entries above it.

~~~csharp
public IList<IList<int>> Generate(int numRows)
{
    var result = new List<IList<int>>();

    for (int row = 0; row < numRows; row++)
    {
        var current = new List<int>();

        for (int col = 0; col <= row; col++)
        {
            if (col == 0 || col == row)
                current.Add(1);
            else
                current.Add(
                    result[row - 1][col - 1] +
                    result[row - 1][col]);
        }

        result.Add(current);
    }

    return result;
}
~~~

The int implementation is suitable only while values fit in int. Use BigInteger for larger rows.

## 5. Factorial Trailing Zeroes — LeetCode #172

A trailing zero is created by a factor pair 2 × 5. In n!, there are always more factors of 2 than 5, so count factors of 5.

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

For n = 25:
- floor(25/5) = 5
- floor(25/25) = 1
- Total = 6 trailing zeroes.

## 6. Modular combinations

If the answer is required modulo a prime M, precompute factorials and inverse factorials. Then:

C(n, r) = fact[n] × invFact[r] × invFact[n-r] mod M.

This requires n < M and uses Fermat's theorem to compute modular inverses.

## 7. Common mistakes

- Using long for factorials without checking the limit.
- Forgetting 0! = 1.
- Computing n! directly when only trailing zeroes are required.
- Using factorial division under modulo without modular inverses.
- Forgetting that combinations are zero when r > n.
