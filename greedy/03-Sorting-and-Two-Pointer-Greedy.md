# 03 — Sorting and Two-Pointer Greedy

Sorting often makes a safe greedy choice easy to identify. After sorting, one or two scans can solve the problem.

## 1. Sort by the quantity that controls feasibility
Examples:
- Assign Cookies: sort children by greed and cookies by size.
- Activity selection: sort activities by finish time.
- Non-overlapping Intervals: sort intervals by end.
- Minimum Arrows: sort balloons by end coordinate.
- Boats to Save People: sort weights.

Do not automatically sort by the first column. Identify the quantity that determines whether a choice leaves maximum room for future choices.

## 2. Assign Cookies — smallest sufficient resource
Sort greed factors and cookie sizes. Start with the least greedy child and give them the smallest cookie that is large enough.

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

Time O(n log n + m log m), extra space depends on the sorting implementation.

## 3. Pair smallest with largest
For Boats to Save People, sort weights. If the lightest and heaviest fit together, pair them; otherwise send the heaviest alone. In either case, the heaviest person must be placed on the current boat.

~~~csharp
public int NumRescueBoats(int[] people, int limit)
{
    Array.Sort(people);
    int left = 0, right = people.Length - 1;
    int boats = 0;

    while (left <= right)
    {
        if (people[left] + people[right] <= limit)
            left++;

        right--;
        boats++;
    }

    return boats;
}
~~~

Time O(n log n), extra space O(1) excluding sorting.

## 4. Sorting ties matter
When sorting by two keys, explicitly state the tie-break:
- Queue Reconstruction: height descending, then k ascending.
- Course Schedule III: deadline ascending; use a max-heap of durations.
- Two City Scheduling: cost difference ascending.

## 5. C# comparison safety
Prefer CompareTo instead of subtraction in comparers. Subtraction can overflow for extreme integers.

~~~csharp
Array.Sort(items, (a, b) => a[1].CompareTo(b[1]));
~~~

For long values, compare as long. For ratios, compare carefully or use double only when constraints and precision permit it.

## 6. When two pointers fit
A sorted array often lets one pointer represent the smallest remaining item and the other the largest. Move the pointer whose item has been resolved by the current decision.

Do not move a pointer unless you can justify that the corresponding element cannot improve a later solution.

## 7. Common mistakes
- Sorting the wrong field.
- Forgetting tie-breaking.
- Comparing intervals with the wrong strict/non-strict boundary.
- Sorting input when the method must preserve its original order.
- Using subtraction in a comparator.
- Assuming sorting itself proves the greedy rule.
