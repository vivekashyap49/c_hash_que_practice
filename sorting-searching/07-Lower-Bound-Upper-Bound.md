# 07 — Lower Bound, Upper Bound and Boundary Search

Boundary binary search is more reusable than exact-match binary search.

## 1. Lower bound

Lower bound = first index whose value is greater than or equal to target.

~~~csharp
public int LowerBound(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Return value can be nums.Length when all values are smaller than target.

## 2. Upper bound

Upper bound = first index whose value is strictly greater than target.

~~~csharp
public int UpperBound(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] <= target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

## 3. First and last position — #34

~~~csharp
public int[] SearchRange(int[] nums, int target)
{
    int first = LowerBound(nums, target);

    if (first == nums.Length || nums[first] != target)
        return new int[] { -1, -1 };

    int last = UpperBound(nums, target) - 1;

    return new int[] { first, last };
}

private int LowerBound(int[] nums, int target)
{
    int left = 0, right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}

private int UpperBound(int[] nums, int target)
{
    int left = 0, right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] <= target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

Time O(log N), extra space O(1).

## 4. Count occurrences

For a sorted array:

count(target) = upperBound(target) - lowerBound(target)

~~~csharp
public int CountOccurrences(int[] nums, int target)
{
    return UpperBound(nums, target) -
           LowerBound(nums, target);
}
~~~

## 5. First value greater than or equal to target

This is lower bound. Check that returned index is less than nums.Length before reading nums[index].

## 6. Last value less than or equal to target

This is upper bound minus one. Check that the result is at least zero before indexing.

## 7. Binary search on a monotonic predicate

Suppose a boolean predicate changes from false to true:

false false false true true true

The first true can be found with:

~~~csharp
int FirstTrue(int left, int right)
{
    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (Can(mid))
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}
~~~

This assumes the range contains at least one true value. Otherwise, add a sentinel or return a separate not-found result.

## 8. Common mistakes

- Using <= target in lower bound instead of upper bound.
- Returning right instead of left in a half-open search.
- Reading nums[nums.Length].
- Forgetting that upper bound points after the last equal value.
- Confusing first occurrence with any occurrence.
