# 08 — Square Root and Numeric Binary Search

## 1. Integer square root

The integer square root of N is the largest integer x such that x² <= N.

Example:
- sqrt(16) = 4.
- floor(sqrt(20)) = 4.

## 2. Sqrt(x) — LeetCode #69

Binary search over the answer.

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

        // Avoid mid * mid overflow.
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

## 3. Perfect Square — LeetCode #367

~~~csharp
public bool IsPerfectSquare(int num)
{
    if (num < 1)
        return false;

    int left = 1;
    int right = num;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;

        if (mid == num / mid && num % mid == 0)
            return true;

        if (mid > num / mid)
            right = mid - 1;
        else
            left = mid + 1;
    }

    return false;
}
~~~

The equality check uses quotient and remainder rather than multiplying mid by itself.

## 4. Newton's method

Newton's method can converge quickly to a square root.

~~~csharp
public int MySqrtNewton(int x)
{
    if (x < 2)
        return x;

    long current = x;

    while (current > x / current)
    {
        current = (current + x / current) / 2;
    }

    return (int)current;
}
~~~

## 5. Binary search on the answer

Some mathematical problems ask for:
- Minimum speed to finish within a deadline.
- Minimum capacity to ship packages.
- Smallest divisor satisfying a condition.
- Minimum days or operations needed.

If a condition is monotonic, binary search the smallest or largest answer that satisfies it.

Template:

~~~csharp
long left = minimumPossible;
long right = maximumPossible;

while (left < right)
{
    long mid = left + (right - left) / 2;

    if (Can(mid))
        right = mid;
    else
        left = mid + 1;
}

return left;
~~~

## 6. Common mistakes

- Multiplying mid by mid in an int expression.
- Using an incorrect upper bound.
- Forgetting the floor requirement.
- Failing to prove that the feasibility condition is monotonic.
- Infinite loops caused by incorrect mid updates.
