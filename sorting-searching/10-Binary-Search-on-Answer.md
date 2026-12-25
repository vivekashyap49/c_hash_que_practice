# 10 — Binary Search on the Answer

## 1. Core idea

Sometimes the problem does not ask for an index in a sorted array. It asks for the minimum capacity, speed, divisor, days or maximum possible minimum distance.

If feasibility is monotonic, binary search the answer.

For minimum feasible value:

false false false true true true

For maximum feasible value:

true true true false false false

The most important work is designing and proving the Can(mid) function.

## 2. Koko Eating Bananas — #875

Find the minimum integer speed k such that all piles can be eaten within h hours.

~~~csharp
public int MinEatingSpeed(int[] piles, int h)
{
    int left = 1;
    int right = piles.Max();

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        long hours = 0;

        foreach (int pile in piles)
            hours += (pile - 1L) / mid + 1;

        if (hours <= h)
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}
~~~

Time O(N log M), space O(1), where M is the maximum pile size.

## 3. Capacity to Ship Packages Within D Days — #1011

Find the minimum ship capacity that can deliver packages in order within the given number of days.

~~~csharp
public int ShipWithinDays(int[] weights, int days)
{
    long left = weights.Max();
    long right = weights.Sum(x => (long)x);

    while (left < right)
    {
        long mid = left + (right - left) / 2;

        if (CanShip(weights, days, mid))
            right = mid;
        else
            left = mid + 1;
    }

    return (int)left;
}

private bool CanShip(int[] weights, int days, long capacity)
{
    int usedDays = 1;
    long currentLoad = 0;

    foreach (int weight in weights)
    {
        if (currentLoad + weight > capacity)
        {
            usedDays++;
            currentLoad = 0;
        }

        currentLoad += weight;
    }

    return usedDays <= days;
}
~~~

Time O(N log(sum(weights))), space O(1).

## 4. Split Array Largest Sum — #410

Split a non-negative array into exactly k non-empty contiguous subarrays, minimizing the largest subarray sum.

The feasibility check asks whether the array can be split into at most k parts under capacity mid. If it can be split into fewer than k parts, it can be split further because all values are non-negative and k <= N.

~~~csharp
public int SplitArray(int[] nums, int k)
{
    long left = nums.Max();
    long right = nums.Sum(x => (long)x);

    while (left < right)
    {
        long mid = left + (right - left) / 2;

        if (RequiredParts(nums, mid) <= k)
            right = mid;
        else
            left = mid + 1;
    }

    return (int)left;
}

private int RequiredParts(int[] nums, long limit)
{
    int parts = 1;
    long sum = 0;

    foreach (int value in nums)
    {
        if (sum + value > limit)
        {
            parts++;
            sum = 0;
        }

        sum += value;
    }

    return parts;
}
~~~

Time O(N log(sum(nums))), space O(1).

## 5. Minimum Number of Days to Make m Bouquets — #1482

Each bouquet needs k adjacent flowers. Find the minimum day when at least m bouquets can be made.

~~~csharp
public int MinDays(int[] bloomDay, int m, int k)
{
    if ((long)m * k > bloomDay.Length)
        return -1;

    int left = bloomDay.Min();
    int right = bloomDay.Max();

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (CanMakeBouquets(bloomDay, m, k, mid))
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}

private bool CanMakeBouquets(
    int[] bloomDay, int m, int k, int day)
{
    int bouquets = 0;
    int consecutive = 0;

    foreach (int bloom in bloomDay)
    {
        if (bloom <= day)
        {
            consecutive++;

            if (consecutive == k)
            {
                bouquets++;
                consecutive = 0;
            }
        }
        else
        {
            consecutive = 0;
        }
    }

    return bouquets >= m;
}
~~~

Time O(N log(maxDay-minDay)), space O(1).

## 6. Find the Smallest Divisor Given a Threshold — #1283

~~~csharp
public int SmallestDivisor(int[] nums, int threshold)
{
    int left = 1;
    int right = nums.Max();

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        long sum = 0;

        foreach (int value in nums)
            sum += (value - 1L) / mid + 1;

        if (sum <= threshold)
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}
~~~

Time O(N log M), space O(1).

## 7. Aggressive Cows — classic placement problem

Sort stall positions. Maximize the minimum distance between any two placed cows.

~~~csharp
public int MaxMinDistance(int[] stalls, int cows)
{
    Array.Sort(stalls);

    if (cows <= 1)
        return 0;

    int left = 0;
    int right = stalls[stalls.Length - 1] - stalls[0];

    while (left < right)
    {
        int mid = left + (right - left + 1) / 2;

        if (CanPlace(stalls, cows, mid))
            left = mid;
        else
            right = mid - 1;
    }

    return left;
}

private bool CanPlace(int[] stalls, int cows, int distance)
{
    int placed = 1;
    int lastPosition = stalls[0];

    for (int i = 1; i < stalls.Length; i++)
    {
        if ((long)stalls[i] - lastPosition >= distance)
        {
            placed++;
            lastPosition = stalls[i];

            if (placed >= cows)
                return true;
        }
    }

    return placed >= cows;
}
~~~

Time O(N log(range) + N log N) including sorting, space O(1) extra apart from sorting.

## 8. Allocate Minimum Number of Pages — classic problem

Allocate contiguous books in order to students, minimizing the maximum pages assigned to any student. Every student must receive at least one book.

~~~csharp
public long AllocatePages(int[] pages, int students)
{
    if (students > pages.Length || students <= 0)
        return -1;

    long left = pages.Max();
    long right = pages.Sum(x => (long)x);

    while (left < right)
    {
        long mid = left + (right - left) / 2;

        if (StudentsRequired(pages, mid) <= students)
            right = mid;
        else
            left = mid + 1;
    }

    return left;
}

private int StudentsRequired(int[] pages, long limit)
{
    int students = 1;
    long current = 0;

    foreach (int pageCount in pages)
    {
        if (current + pageCount > limit)
        {
            students++;
            current = 0;
        }

        current += pageCount;
    }

    return students;
}
~~~

Time O(N log(sum(pages))), space O(1). Assumes non-negative page counts.

## 9. Answer-space checklist

1. Define the candidate answer range.
2. Write Can(mid) independently.
3. Prove monotonicity.
4. Use long for accumulated sums if necessary.
5. Decide whether searching for first true or last true.
6. Ensure the final range contains a feasible answer.
7. Test minimum and maximum possible answers.

## 10. Common mistakes

- Binary searching an answer without a monotonic feasibility condition.
- Using a wrong lower or upper bound.
- Forgetting to reset the current load / consecutive count.
- Using int for a large sum.
- Confusing exactly k groups with at most k groups.
- Using the wrong midpoint for maximum feasible answer.
