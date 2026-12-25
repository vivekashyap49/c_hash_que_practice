# 02 — Essential Bit Tricks and Patterns

## 1. Check whether bit i is set
~~~csharp
bool IsBitSet(int n, int i)
{
    return (n & (1 << i)) != 0;
}
~~~
The mask has only bit i set. AND preserves that bit and clears all others.

## 2. Set bit i
~~~csharp
n |= (1 << i);
~~~

## 3. Clear bit i
~~~csharp
n &= ~(1 << i);
~~~

## 4. Toggle bit i
~~~csharp
n ^= (1 << i);
~~~

## 5. Remove the lowest set bit
~~~csharp
n &= n - 1;
~~~
Example: 12 = 1100; 11 = 1011; AND gives 1000 (8).

## 6. Isolate the lowest set bit
~~~csharp
int lowest = n & -n;
~~~
For unsigned values, use `uint lowest = n & (0u - n);`.

## 7. Check whether a number is a power of two
~~~csharp
bool IsPowerOfTwo(int n)
{
    return n > 0 && (n & (n - 1)) == 0;
}
~~~
A positive power of two has exactly one set bit. The positivity check is essential.

## 8. Check even or odd
~~~csharp
bool isOdd = (n & 1) == 1;
bool isEven = (n & 1) == 0;
~~~

## 9. Multiply or divide by powers of two
For non-negative values where overflow and signed behavior are not an issue:
- `n << k` corresponds to multiplying by 2^k.
- `n >> k` corresponds to integer division by 2^k for non-negative n.

Do not use shifts as a substitute for multiplication/division when negative values or overflow matter.

## 10. Swap two integers using XOR — educational only
~~~csharp
a ^= b;
b ^= a;
a ^= b;
~~~
Prefer a temporary variable in production code. XOR swap is less readable and can fail when both variables refer to the same storage location.

## 11. Count set bits — Brian Kernighan
~~~csharp
public int CountSetBits(uint n)
{
    int count = 0;

    while (n != 0)
    {
        n &= n - 1;
        count++;
    }

    return count;
}
~~~
Time O(number of set bits), space O(1).

## 12. Get the lowest set-bit position
~~~csharp
int LowestSetBitIndex(uint n)
{
    if (n == 0) return -1;

    int index = 0;
    while ((n & 1u) == 0)
    {
        n >>= 1;
        index++;
    }

    return index;
}
~~~

## 13. Keep only the lowest k bits
For 0 <= k < 32:
~~~csharp
uint mask = (1u << k) - 1u;
uint result = n & mask;
~~~
Special-case k == 32 because shifting a 32-bit value by 32 behaves like shifting by zero in C#.

## 14. Common mistakes
- Forgetting `n > 0` in a power-of-two check.
- Using `1 << i` without checking that i is in range.
- Confusing `&` with `&&`, or `|` with `||`.
- Assuming `~n` produces a positive number.
- Using signed right shift when logical shift is required.
- Ignoring overflow in `n << k`.
