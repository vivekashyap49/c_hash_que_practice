# 05 — Array Reachability and Resource Greedy

These problems maintain a compact summary of what can still be achieved.

## 1. Jump Game — farthest reachable index
At each index, update the farthest position reachable from any index scanned so far. If the current index is beyond that boundary, it cannot be reached.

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

## 2. Jump Game II — expand one jump range
Maintain:
- currentEnd: farthest index covered by the current number of jumps.
- farthest: farthest index reachable from any position in the current range.
- jumps: number of ranges already committed.

~~~csharp
public int Jump(int[] nums)
{
    if (nums.Length <= 1) return 0;

    int jumps = 0;
    int currentEnd = 0;
    int farthest = 0;

    for (int i = 0; i < nums.Length - 1; i++)
    {
        farthest = Math.Max(farthest, i + nums[i]);

        if (i == currentEnd)
        {
            jumps++;
            currentEnd = farthest;

            if (currentEnd >= nums.Length - 1)
                break;
        }
    }

    return jumps;
}
~~~

This standard version assumes the destination is reachable, as guaranteed by LeetCode #45. For arbitrary inputs, add explicit unreachable detection.

## 3. Gas Station — eliminate impossible starts
If total gas is less than total cost, no complete circuit exists. Otherwise, scan once. When the running tank becomes negative at i, no start between the current candidate and i can work, so try i + 1.

~~~csharp
public int CanCompleteCircuit(int[] gas, int[] cost)
{
    long total = 0, tank = 0;
    int start = 0;

    for (int i = 0; i < gas.Length; i++)
    {
        long diff = (long)gas[i] - cost[i];
        total += diff;
        tank += diff;

        if (tank < 0)
        {
            start = i + 1;
            tank = 0;
        }
    }

    return total >= 0 ? start : -1;
}
~~~

Time O(n), extra space O(1). Uses long for accumulated balances. The arrays are assumed to have equal non-zero length.

## 4. Stock II — collect every positive rise
If unlimited transactions are allowed and there is no fee/cooldown, sum every positive day-to-day price increase.

~~~csharp
public int MaxProfit(int[] prices)
{
    int profit = 0;

    for (int i = 1; i < prices.Length; i++)
        if (prices[i] > prices[i - 1])
            profit += prices[i] - prices[i - 1];

    return profit;
}
~~~

This works because every increasing run can be bought at its beginning and sold at its end, and the sum of its daily rises equals the total rise.

## 5. Resource allocation
- Assign Cookies: smallest adequate cookie to the least demanding child.
- Lemonade Change: preserve larger bills where possible because they are more useful as change.
- Can Place Flowers: plant only when both adjacent positions are empty, then mark the new plant immediately.

## 6. Local feasibility vs global feasibility
A greedy scan often tracks a total balance or farthest boundary. Explain why a local failure rules out a whole range of candidates; otherwise the algorithm may skip a valid answer.

## 7. Common mistakes
- Updating the running reach after checking the wrong condition.
- Forgetting the final index need not be processed in Jump Game II.
- Returning a start index when total gas is negative.
- Using Stock II logic for problems with cooldown, transaction limits or fees.
