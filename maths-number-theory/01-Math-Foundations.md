# 01 — Math Foundations and Numeric Safety

## 1. Why mathematics appears in DSA

Mathematical observations can replace expensive simulation:
- GCD reduces fraction and divisibility problems.
- Prime factorization solves divisor and factor-count questions.
- Modular arithmetic keeps huge values manageable.
- Binary exponentiation reduces repeated multiplication from O(N) to O(log N).
- Digit formulas avoid converting numbers to strings when numeric processing is expected.

## 2. Integer types in C#

| Type | Approximate range |
|---|---|
| int | -2.1 billion to 2.1 billion |
| long | -9.22 × 10^18 to 9.22 × 10^18 |
| BigInteger | Arbitrary precision, limited by available memory |

Use long for:
- Products of two int values.
- Differences between two int coordinates.
- Large factorial-related counters.
- Exponent calculations when negating int.MinValue.

Use System.Numerics.BigInteger when even a long may overflow.

~~~csharp
using System.Numerics;

BigInteger huge = BigInteger.Pow(2, 100);
Console.WriteLine(huge);
~~~

## 3. Integer division and remainder

C# integer division truncates toward zero.

~~~csharp
Console.WriteLine(7 / 3);    // 2
Console.WriteLine(-7 / 3);   // -2
Console.WriteLine(7 % 3);    // 1
Console.WriteLine(-7 % 3);   // -1
~~~

For a non-negative modulo result with positive modulus:

~~~csharp
public long NormalizeMod(long value, long mod)
{
    if (mod <= 0)
        throw new ArgumentOutOfRangeException(nameof(mod));

    return ((value % mod) + mod) % mod;
}
~~~

The double-modulo form is safe for ordinary positive moduli, but if the modulus approaches long.MaxValue, use BigInteger to avoid overflow in the addition.

## 4. Overflow traps

### Trap A: multiply before dividing

Risky:
~~~csharp
long lcm = (a * b) / gcd;
~~~

Safer ordering:
~~~csharp
long lcm = (a / gcd) * b;
~~~

This reduces the chance of overflow, but the final answer can still exceed long. Use BigInteger if the result is not bounded.

### Trap B: square in a loop condition

Risky:
~~~csharp
for (int i = 2; i * i <= n; i++)
~~~

Safer:
~~~csharp
for (int i = 2; i <= n / i; i++)
~~~

### Trap C: absolute value of minimum integer

Math.Abs(int.MinValue) cannot fit in int. Promote first:

~~~csharp
long value = Math.Abs((long)int.MinValue);
~~~

Math.Abs(long.MinValue) also cannot fit in long. Use BigInteger for fully general signed 64-bit input.

## 5. Checked arithmetic

C# can detect overflow in a checked context:

~~~csharp
checked
{
    int result = int.MaxValue + 1;
}
~~~

For contest code, use wider types and constraint-based reasoning rather than relying on overflow behaviour.

## 6. Complexity reminders

| Operation | Typical complexity |
|---|---|
| Arithmetic, remainder | O(1) |
| Euclidean GCD | O(log min(a,b)) |
| Trial-division prime check | O(sqrt(N)) |
| Sieve up to N | O(N log log N) |
| Binary exponentiation | O(log exponent) |
| Digit traversal | O(number of digits) |
| Binary search over numeric range | O(log range) |

## 7. Questions to ask before coding

1. What are the maximum input values?
2. Can the result exceed int or long?
3. Can the input be negative or zero?
4. Is the answer exact or modulo M?
5. Does the problem use integer division or real division?
6. Is the endpoint inclusive?
