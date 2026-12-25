# 11 — Geometry and Slope Normalization

## 1. Why geometry is a number-theory topic

Many coordinate problems reduce to:
- Differences between x and y coordinates.
- Ratios and fractions.
- GCD normalization.
- Comparing slopes without floating-point precision.

## 2. Slope between two points

For points (x1, y1) and (x2, y2):

slope = (y2 - y1) / (x2 - x1)

Do not compare slopes using double when exact integer coordinates are given. Normalize the numerator and denominator using GCD.

## 3. Max Points on a Line — LeetCode #149

For each anchor point:
1. Count duplicate points separately.
2. Compute dx and dy for every other point.
3. Divide both values by GCD(abs(dx), abs(dy)).
4. Normalize the sign so equivalent slopes have the same key.
5. Count the most frequent normalized slope.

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
        int bestForAnchor = 0;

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
            {
                dy = 1;
            }
            else if (dy == 0)
            {
                dx = 1;
            }
            else if (dx < 0)
            {
                dx = -dx;
                dy = -dy;
            }

            var key = (dy, dx);

            if (!slopes.ContainsKey(key))
                slopes[key] = 0;

            slopes[key]++;

            bestForAnchor =
                Math.Max(bestForAnchor, slopes[key]);
        }

        answer = Math.Max(
            answer, bestForAnchor + duplicates);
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

Time O(N² log C), where C is the coordinate difference magnitude. Space O(N) per anchor.

## 4. Why normalize the sign?

These slopes are equal:
- 2/3
- -2/-3

After normalization, the denominator is positive. Vertical lines use a single special representation, and horizontal lines use another.

## 5. Avoid floating-point slope keys

Risky:
~~~csharp
double slope = (double)dy / dx;
~~~

Different fractions can be rounded to the same floating-point value. GCD normalization gives exact integer keys.

## 6. Common mistakes

- Dividing by zero for vertical lines.
- Forgetting duplicate points.
- Not normalizing signs.
- Subtracting int coordinates before casting to long.
- Using floating-point equality for exact collinearity.
