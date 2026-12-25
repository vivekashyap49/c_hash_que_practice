# 14 — P1 Maths Solutions (Questions 11–20)

## 11. Integer to Roman — #12

**Idea:** Greedily subtract the largest Roman value that fits.
~~~csharp
public string IntToRoman(int num)
{
    int[] values =
    {
        1000, 900, 500, 400, 100, 90,
        50, 40, 10, 9, 5, 4, 1
    };

    string[] symbols =
    {
        "M", "CM", "D", "CD", "C", "XC",
        "L", "XL", "X", "IX", "V", "IV", "I"
    };

    var result = new StringBuilder();

    for (int i = 0; i < values.Length; i++)
    {
        while (num >= values[i])
        {
            result.Append(symbols[i]);
            num -= values[i];
        }
    }

    return result.ToString();
}
~~~
Time O(1) for the fixed Roman symbol set.

## 12. Roman to Integer — #13

**Idea:** Subtract a symbol if it is smaller than the next symbol; otherwise add it.
~~~csharp
public int RomanToInt(string s)
{
    int Value(char c)
    {
        return c switch
        {
            'I' => 1, 'V' => 5,
            'X' => 10, 'L' => 50,
            'C' => 100, 'D' => 500,
            'M' => 1000, _ => 0
        };
    }

    int answer = 0;

    for (int i = 0; i < s.Length; i++)
    {
        int current = Value(s[i]);

        if (i + 1 < s.Length &&
            current < Value(s[i + 1]))
            answer -= current;
        else
            answer += current;
    }

    return answer;
}
~~~
Time O(N), space O(1).

## 13. Excel Sheet Column Number — #171

**Idea:** Convert a 1-indexed base-26 string to an integer.
~~~csharp
public int TitleToNumber(string columnTitle)
{
    long answer = 0;

    foreach (char c in columnTitle)
        answer = answer * 26 + (c - 'A' + 1);

    return (int)answer;
}
~~~
Time O(N), space O(1). The problem constraints keep the answer within int.

## 14. Greatest Common Divisor of Strings — #1071

**Idea:** If the strings share a repeating base, concatenating them in either order produces the same string. The base length is the GCD of lengths.
~~~csharp
public string GcdOfStrings(string str1, string str2)
{
    if (str1 + str2 != str2 + str1)
        return "";

    int length = Gcd(str1.Length, str2.Length);
    return str1.Substring(0, length);
}

private int Gcd(int a, int b)
{
    while (b != 0)
    {
        int remainder = a % b;
        a = b;
        b = remainder;
    }

    return a;
}
~~~
Time O(N + M), space O(N + M) for concatenation in this straightforward version.

## 15. Multiply Strings — #43

**Idea:** Multiply digit by digit and carry into the previous position.
~~~csharp
public string Multiply(string num1, string num2)
{
    if (num1 == "0" || num2 == "0")
        return "0";

    int m = num1.Length;
    int n = num2.Length;
    int[] result = new int[m + n];

    for (int i = m - 1; i >= 0; i--)
    {
        for (int j = n - 1; j >= 0; j--)
        {
            int product =
                (num1[i] - '0') * (num2[j] - '0');

            int sum = product + result[i + j + 1];

            result[i + j + 1] = sum % 10;
            result[i + j] += sum / 10;
        }
    }

    int index = 0;

    while (index < result.Length && result[index] == 0)
        index++;

    var answer = new StringBuilder();

    while (index < result.Length)
        answer.Append(result[index++]);

    return answer.ToString();
}
~~~
Time O(M × N), space O(M + N).

## 16. The Kth Factor of n — #1492

**Idea:** Enumerate divisor pairs up to sqrt(n). Keep smaller factors in one list and larger factors in reverse order.
~~~csharp
public int KthFactor(int n, int k)
{
    var small = new List<int>();
    var large = new List<int>();

    for (int i = 1; i <= n / i; i++)
    {
        if (n % i != 0)
            continue;

        small.Add(i);

        if (i != n / i)
            large.Add(n / i);
    }

    if (k <= small.Count)
        return small[k - 1];

    large.Reverse();

    int index = k - small.Count - 1;

    return index < large.Count ? large[index] : -1;
}
~~~
Time O(sqrt(N)), space O(number of divisors).

## 17. Nth Digit — #400

**Idea:** Skip complete digit-length blocks: 1-digit numbers, 2-digit numbers, 3-digit numbers, and so on.
~~~csharp
public int FindNthDigit(int n)
{
    long position = n;
    long digits = 1;
    long start = 1;
    long count = 9;

    while (position > count * digits)
    {
        position -= count * digits;
        digits++;
        start *= 10;
        count *= 10;
    }

    long number = start + (position - 1) / digits;
    int index = (int)((position - 1) % digits);

    string text = number.ToString();
    return text[index] - '0';
}
~~~
Time O(log N), space O(log N) for the number string.

## 18. Water and Jug Problem — #365

**Idea:** A target amount is measurable exactly when it is no greater than the total capacity and is divisible by GCD(x, y).
~~~csharp
public bool CanMeasureWater(int x, int y, int target)
{
    if ((long)x + y < target)
        return false;

    if (target == 0)
        return true;

    int gcd = Gcd(x, y);
    return gcd != 0 && target % gcd == 0;
}

private int Gcd(int a, int b)
{
    while (b != 0)
    {
        int remainder = a % b;
        a = b;
        b = remainder;
    }

    return a;
}
~~~
Time O(log min(x,y)), space O(1).

## 19. Add Digits — #258

**Idea:** Use the digital-root formula.
~~~csharp
public int AddDigits(int num)
{
    if (num == 0)
        return 0;

    return 1 + (num - 1) % 9;
}
~~~
Time O(1), space O(1). Input is non-negative as specified by the problem.

## 20. Perfect Squares — #279

**Idea:** Dynamic programming. dp[i] is the minimum number of perfect squares that sum to i.
~~~csharp
public int NumSquares(int n)
{
    int[] dp = new int[n + 1];
    Array.Fill(dp, int.MaxValue);
    dp[0] = 0;

    for (int value = 1; value <= n; value++)
    {
        for (int root = 1; root <= value / root; root++)
        {
            int square = root * root;
            dp[value] = Math.Min(
                dp[value],
                dp[value - square] + 1);
        }
    }

    return dp[n];
}
~~~
Time O(N sqrt(N)), space O(N).

## P1 pattern recap

- Roman numerals: greedy values and look-ahead.
- Excel column: base conversion.
- GCD strings: concatenate test + GCD of lengths.
- Multiply strings: digit-array arithmetic.
- Kth factor: divisor pairs.
- Nth digit: digit-length blocks.
- Water jug: GCD theorem.
- Add digits: digital root.
- Perfect squares: DP.
