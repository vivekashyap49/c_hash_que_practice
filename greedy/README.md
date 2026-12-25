# Greedy Algorithms — C# DSA Practice

Greedy takes a locally optimal choice. A correct greedy algorithm needs a proof: exchange argument, stays-ahead argument or structural property. Passing examples is not proof.

## P0
[Assign Cookies #455](https://leetcode.com/problems/assign-cookies/), [Lemonade Change #860](https://leetcode.com/problems/lemonade-change/), [Jump Game #55](https://leetcode.com/problems/jump-game/), [Jump Game II #45](https://leetcode.com/problems/jump-game-ii/), [Gas Station #134](https://leetcode.com/problems/gas-station/), [Stock II #122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/).

## P1
[Non-overlapping Intervals #435](https://leetcode.com/problems/non-overlapping-intervals/), [Partition Labels #763](https://leetcode.com/problems/partition-labels/), [Boats #881](https://leetcode.com/problems/boats-to-save-people/), [Can Place Flowers #605](https://leetcode.com/problems/can-place-flowers/), [Minimum Arrows #452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/), [Candy #135](https://leetcode.com/problems/candy/).

## P2
[Task Scheduler #621](https://leetcode.com/problems/task-scheduler/), [Huffman Coding — GFG](https://www.geeksforgeeks.org/huffman-coding-greedy-algo-3/), [Connect Sticks #1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks/), [Course Schedule III #630](https://leetcode.com/problems/course-schedule-iii/).

## C# Jump Game — O(n)
~~~csharp
public bool CanJump(int[] nums)
{
    int farthest = 0;
    for (int i = 0; i < nums.Length; i++)
    {
        if (i > farthest) return false;
        farthest = Math.Max(farthest, i + nums[i]);
        if (farthest >= nums.Length - 1) return true;
    }
    return nums.Length <= 1;
}
~~~
Before coding, state the greedy choice and explain why an optimal solution can include it.
