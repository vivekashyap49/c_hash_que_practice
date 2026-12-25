# 08 — P0 Greedy Solutions in C# (Questions 1–10)

All methods are intended for LeetCode-style Solution classes. Add `using System;` and `using System.Collections.Generic;` as needed. Unless stated otherwise, the method may reorder or mutate its input array.

## 1. Assign Cookies — #455
**Pattern:** sort both arrays; satisfy the least greedy child with the smallest adequate cookie.
~~~csharp
public int FindContentChildren(int[] g, int[] s)
{
    Array.Sort(g);
    Array.Sort(s);

    int child = 0, cookie = 0;

    while (child < g.Length && cookie < s.Length)
    {
        if (s[cookie] >= g[child])
            child++;

        cookie++;
    }

    return child;
}
~~~
Time O(n log n + m log m), extra space depends on sorting.

## 2. Lemonade Change — #860
**Pattern:** keep $5 and $10 bills. For a $20 bill, prefer one $10 + one $5 because it preserves three $5 bills for future change.
~~~csharp
public bool LemonadeChange(int[] bills)
{
    int five = 0, ten = 0;

    foreach (int bill in bills)
    {
        if (bill == 5)
        {
            five++;
        }
        else if (bill == 10)
        {
            if (five == 0) return false;
            five--;
            ten++;
        }
        else // bill == 20
        {
            if (ten > 0 && five > 0)
            {
                ten--;
                five--;
            }
            else if (five >= 3)
            {
                five -= 3;
            }
            else
            {
                return false;
            }
        }
    }

    return true;
}
~~~
Time O(n), extra space O(1).

## 3. Jump Game — #55
**Pattern:** maintain the farthest reachable index.
~~~csharp
public bool CanJump(int[] nums)
{
    int farthest = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        if (i > farthest) return false;

        farthest = Math.Max(farthest, i + nums[i]);

        if (farthest >= nums.Length - 1)
            return true;
    }

    return nums.Length <= 1;
}
~~~
Time O(n), extra space O(1).

## 4. Jump Game II — #45
**Pattern:** greedy BFS-level/range expansion. Commit to one more jump when the scan reaches the end of the current range.
~~~csharp
public int Jump(int[] nums)
{
    if (nums.Length <= 1) return 0;

    int jumps = 0;
    int currentEnd = 0;
    int farthest = 0;

    for (int i = 0; i < nums.Length - 1; i++)
    {
        if (i > farthest) return -1;

        farthest = Math.Max(farthest, i + nums[i]);

        if (i == currentEnd)
        {
            if (farthest == currentEnd) return -1;

            jumps++;
            currentEnd = farthest;

            if (currentEnd >= nums.Length - 1)
                return jumps;
        }
    }

    return -1;
}
~~~
Time O(n), extra space O(1). LeetCode guarantees the destination is reachable; this version also returns -1 if an arbitrary input is unreachable.

## 5. Gas Station — #134
**Pattern:** total balance proves whether a solution exists; a negative running tank eliminates every candidate start up to the current index.
~~~csharp
public int CanCompleteCircuit(int[] gas, int[] cost)
{
    long total = 0, tank = 0;
    int start = 0;

    for (int i = 0; i < gas.Length; i++)
    {
        long difference = (long)gas[i] - cost[i];
        total += difference;
        tank += difference;

        if (tank < 0)
        {
            start = i + 1;
            tank = 0;
        }
    }

    return total >= 0 ? start : -1;
}
~~~
Time O(n), extra space O(1). Assumes gas and cost have equal lengths.

## 6. Best Time to Buy and Sell Stock II — #122
**Pattern:** add every positive adjacent price difference. This is valid only because unlimited transactions are allowed without fee or cooldown.
~~~csharp
public int MaxProfit(int[] prices)
{
    int profit = 0;

    for (int i = 1; i < prices.Length; i++)
    {
        if (prices[i] > prices[i - 1])
            profit += prices[i] - prices[i - 1];
    }

    return profit;
}
~~~
Time O(n), extra space O(1).

## 7. Can Place Flowers — #605
**Pattern:** greedily plant at the earliest empty plot whose immediate neighbors are empty.
~~~csharp
public bool CanPlaceFlowers(int[] flowerbed, int n)
{
    for (int i = 0; i < flowerbed.Length && n > 0; i++)
    {
        if (flowerbed[i] != 0) continue;

        bool emptyLeft = i == 0 || flowerbed[i - 1] == 0;
        bool emptyRight = i == flowerbed.Length - 1 ||
                          flowerbed[i + 1] == 0;

        if (emptyLeft && emptyRight)
        {
            flowerbed[i] = 1;
            n--;
        }
    }

    return n == 0;
}
~~~
Time O(n), extra space O(1). The input flowerbed is modified.

## 8. Maximum Units on a Truck — #1710
**Pattern:** sort box types by units per box descending and take as many as capacity allows.
~~~csharp
public int MaximumUnits(int[][] boxTypes, int truckSize)
{
    Array.Sort(boxTypes, (a, b) => b[1].CompareTo(a[1]));

    int total = 0;

    foreach (int[] box in boxTypes)
    {
        int take = Math.Min(truckSize, box[0]);
        total += take * box[1];
        truckSize -= take;

        if (truckSize == 0) break;
    }

    return total;
}
~~~
Time O(n log n), extra space depends on sorting.

## 9. Maximize Sum After K Negations — #1005
**Pattern:** flip negative values first. If an odd number of flips remains, flip the value with the smallest absolute magnitude.
~~~csharp
public int LargestSumAfterKNegations(int[] nums, int k)
{
    Array.Sort(nums);

    int index = 0;

    while (index < nums.Length && k > 0 && nums[index] < 0)
    {
        nums[index] = -nums[index];
        index++;
        k--;
    }

    int sum = 0;
    int minAbs = int.MaxValue;

    foreach (int value in nums)
    {
        sum += value;
        minAbs = Math.Min(minAbs, Math.Abs(value));
    }

    if (k % 2 == 1)
        sum -= 2 * minAbs;

    return sum;
}
~~~
Time O(n log n), extra space depends on sorting. LeetCode constraints keep values and sum within int.

## 10. Maximum Ice Cream Bars — #1833
**Pattern:** buy the cheapest bars first to maximize the number purchased.
~~~csharp
public int MaxIceCream(int[] costs, int coins)
{
    Array.Sort(costs);

    int bought = 0;

    foreach (int cost in costs)
    {
        if (cost > coins) break;

        coins -= cost;
        bought++;
    }

    return bought;
}
~~~
Time O(n log n), extra space depends on sorting.

## P0 recap
- Sort + two pointers: Assign Cookies.
- Keep the most useful change: Lemonade Change.
- Maintain farthest reach: Jump Game.
- Expand reachable ranges: Jump Game II.
- Eliminate impossible starts: Gas Station.
- Sum positive gains: Stock II.
- Plant at the earliest feasible position: Can Place Flowers.
- Sort by value per resource: Maximum Units.
- Handle sign parity: K Negations.
- Take cheapest resources first: Ice Cream Bars.
