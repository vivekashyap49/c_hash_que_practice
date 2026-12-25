# 07 — Interval Intersections and Two Pointers

## 1. Interval List Intersections — LeetCode #986

Two input lists are already sorted and internally non-overlapping. Find their intersections.

For current intervals A and B:
- Intersection start = max(A.start, B.start).
- Intersection end = min(A.end, B.end).
- If start <= end, an intersection exists.
- Advance the interval that ends first.

~~~csharp
public int[][] IntervalIntersection(
    int[][] firstList, int[][] secondList)
{
    var result = new List<int[]>();
    int i = 0;
    int j = 0;

    while (i < firstList.Length && j < secondList.Length)
    {
        int start = Math.Max(
            firstList[i][0], secondList[j][0]);

        int end = Math.Min(
            firstList[i][1], secondList[j][1]);

        if (start <= end)
            result.Add(new int[] { start, end });

        if (firstList[i][1] < secondList[j][1])
            i++;
        else
            j++;
    }

    return result.ToArray();
}
~~~

Time O(N + M), output space O(K), where K is the number of intersections.

## 2. Why advance the interval that ends first?

Suppose A ends before B. A cannot intersect any later interval in B because B is sorted and later intervals start at or after the current B interval's start. Moving A is therefore safe.

If both intervals end at the same point, advancing either one is safe. The code advances B in the tie case.

## 3. Example

First list:
~~~text
[0,2], [5,10], [13,23], [24,25]
~~~

Second list:
~~~text
[1,5], [8,12], [15,24], [25,26]
~~~

The result is:
~~~text
[1,2], [5,5], [8,10], [15,23], [24,24], [25,25]
~~~

## 4. Intersection vs merge

- Merge combines intervals from one collection into disjoint coverage ranges.
- Intersection finds common coverage between two collections.
- Merge generally sorts by start and scans one list.
- Intersection can use two pointers when both lists are already sorted and internally disjoint.

## 5. Other two-pointer interval patterns

- Compare availability windows from two people.
- Find common free time between schedules.
- Intersect sorted time ranges.
- Compare one interval against another while advancing the one with the earlier end.

## 6. Pitfalls

- Use max of starts and min of ends.
- Do not advance the interval with the later end.
- Do not sort if the problem already guarantees sorted lists and linear time is expected.
- Preserve single-point intersections when endpoints are inclusive.
