# 07 — Digit Manipulation

## 1. Extract digits

For a non-negative integer:
- Last digit = n % 10.
- Remove last digit = n / 10.

~~~csharp
while (n > 0)
{
    int digit = n % 10;
    // Process digit.
    n /= 10;
}
~~~

For negative input, decide whether to use absolute value or preserve the sign. Promote to long before taking an absolute value.

## 2. Sum of digits

~~~csharp
public int SumDigits(int n)
{
    long value = Math.Abs((long)n);
    int sum = 0;

    while (value > 0)
    {
        sum += (int)(value % 10);
        value /= 10;
    }

    return sum;
}
~~~

For n = 0, the sum is 0.

## 3. Reverse Integer — LeetCode #7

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
        {
            return 0;
        }
    }

    return (int)reversed;
}
~~~

Using long prevents overflow during intermediate reversal. The method returns 0 if the reversed result is outside the int range.

## 4. Palindrome Number — LeetCode #9

Avoid converting to a string. Reverse only half the digits.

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

For an odd number of digits, the middle digit is ignored by dividing reversedHalf by 10.

## 5. Happy Number — LeetCode #202

Repeatedly replace a number with the sum of squares of its digits. It is happy if the sequence reaches 1.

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

HashSet detects a repeated state and therefore a cycle.

## 6. Add Digits — LeetCode #258

For positive n, the digital root is:

1 + (n - 1) mod 9

~~~csharp
public int AddDigits(int num)
{
    if (num == 0)
        return 0;

    return 1 + (num - 1) % 9;
}
~~~

## 7. Count digits

~~~csharp
public int CountDigits(long n)
{
    n = Math.Abs(n);

    if (n == 0)
        return 1;

    int count = 0;

    while (n > 0)
    {
        count++;
        n /= 10;
    }

    return count;
}
~~~

This assumes n is not long.MinValue. Use BigInteger for that extreme value.

## 8. Common mistakes

- Forgetting negative numbers in palindrome checks.
- Reversing all digits when only half is needed.
- Using int for an intermediate reversed number.
- Treating zero as having zero digits.
- Modifying the original input when it is needed later.
