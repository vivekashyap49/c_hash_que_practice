# 10 — Fractions and Numeric Conversions

## 1. Fraction to Recurring Decimal — LeetCode #166

The key observation: if the same remainder appears again during long division, the decimal digits from its first occurrence repeat.

Store each remainder's first position in the output string.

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

The casts to long before Math.Abs are essential for int.MinValue.

## 2. Multiply Strings — LeetCode #43

Multiply two non-negative integers represented as strings without converting the entire strings to numeric types.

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

## 3. Integer to Roman — LeetCode #12

Use greedy subtraction with values in descending order, including the special subtractive forms.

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

The standard problem constrains num to 1 through 3999.

## 4. Roman to Integer — LeetCode #13

Subtract a symbol when it is smaller than the symbol immediately after it; otherwise add it.

~~~csharp
public int RomanToInt(string s)
{
    int Value(char c)
    {
        return c switch
        {
            'I' => 1,
            'V' => 5,
            'X' => 10,
            'L' => 50,
            'C' => 100,
            'D' => 500,
            'M' => 1000,
            _ => 0
        };
    }

    int answer = 0;

    for (int i = 0; i < s.Length; i++)
    {
        int current = Value(s[i]);

        if (i + 1 < s.Length &&
            current < Value(s[i + 1]))
        {
            answer -= current;
        }
        else
        {
            answer += current;
        }
    }

    return answer;
}
~~~

This assumes a valid Roman numeral input as specified by the problem.

## 5. Excel Sheet Column Number — LeetCode #171

Treat the letters as a base-26 number where A=1, B=2, ..., Z=26.

~~~csharp
public int TitleToNumber(string columnTitle)
{
    long answer = 0;

    foreach (char c in columnTitle)
    {
        answer = answer * 26 + (c - 'A' + 1);
    }

    return (int)answer;
}
~~~

## 6. Excel column number to title

~~~csharp
public string ConvertToTitle(int columnNumber)
{
    var result = new StringBuilder();

    while (columnNumber > 0)
    {
        columnNumber--;
        int remainder = columnNumber % 26;
        result.Append((char)('A' + remainder));
        columnNumber /= 26;
    }

    char[] chars = result.ToString().ToCharArray();
    Array.Reverse(chars);

    return new string(chars);
}
~~~

Subtract one before taking modulo because the alphabet is 1-indexed.

## 7. Pitfalls

- Handle zero numerator before fraction division.
- Promote int values to long before taking absolute values.
- Use a remainder map for recurring decimals.
- Avoid parsing huge numeric strings into long.
- Excel columns are not ordinary zero-indexed base 26.
