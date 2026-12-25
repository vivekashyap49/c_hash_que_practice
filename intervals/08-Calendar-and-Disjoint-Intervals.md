# 08 — Calendar Booking and Disjoint Intervals

## 1. My Calendar I — LeetCode #729

Bookings are half-open intervals [start, end). Reject a booking if it overlaps any accepted booking.

~~~csharp
public class MyCalendar
{
    private readonly List<int[]> bookings =
        new List<int[]>();

    public bool Book(int start, int end)
    {
        foreach (int[] booking in bookings)
        {
            bool overlaps =
                start < booking[1] &&
                booking[0] < end;

            if (overlaps)
                return false;
        }

        bookings.Add(new int[] { start, end });
        return true;
    }
}
~~~

Time O(N) per booking, space O(N). This simple scan is sufficient for the problem constraints.

## 2. My Calendar II — LeetCode #731

Allow double bookings, but reject any booking that would cause a triple booking.

Maintain:
- bookings: all accepted bookings.
- overlaps: ranges that are already booked twice.

For a new booking:
1. If it intersects any existing double-booked range, reject it.
2. Otherwise, record its intersection with every existing booking.
3. Add the new booking.

~~~csharp
public class MyCalendarTwo
{
    private readonly List<int[]> bookings =
        new List<int[]>();

    private readonly List<int[]> overlaps =
        new List<int[]>();

    public bool Book(int start, int end)
    {
        // First check: avoid triple booking.
        foreach (int[] range in overlaps)
        {
            if (start < range[1] && range[0] < end)
                return false;
        }

        // Record new double-booked portions.
        foreach (int[] booking in bookings)
        {
            int left = Math.Max(start, booking[0]);
            int right = Math.Min(end, booking[1]);

            if (left < right)
                overlaps.Add(new int[] { left, right });
        }

        bookings.Add(new int[] { start, end });
        return true;
    }
}
~~~

The first pass must finish before changing overlaps. Otherwise, a rejected booking could leave partial updates behind.

## 3. My Calendar III — LeetCode #732

Return the maximum number of simultaneous bookings after each new booking.

A sweep-line delta map stores:
- +1 at booking start.
- -1 at booking end.

~~~csharp
public class MyCalendarThree
{
    private readonly SortedDictionary<int, int> delta =
        new SortedDictionary<int, int>();

    public int Book(int start, int end)
    {
        if (!delta.ContainsKey(start))
            delta[start] = 0;

        if (!delta.ContainsKey(end))
            delta[end] = 0;

        delta[start]++;
        delta[end]--;

        int active = 0;
        int maximum = 0;

        foreach (var item in delta)
        {
            active += item.Value;
            maximum = Math.Max(maximum, active);
        }

        return maximum;
    }
}
~~~

This implementation scans all event coordinates after each booking. It is straightforward and suitable for the original small booking limit. A balanced segment tree is preferable for much larger online workloads.

## 4. Data Stream as Disjoint Intervals — LeetCode #352

A simple C# implementation uses SortedSet. Add is O(log N); producing all disjoint ranges takes O(N).

~~~csharp
public class SummaryRanges
{
    private readonly SortedSet<int> values =
        new SortedSet<int>();

    public void AddNum(int value)
    {
        values.Add(value);
    }

    public int[][] GetIntervals()
    {
        var result = new List<int[]>();

        if (values.Count == 0)
            return result.ToArray();

        int start = -1;
        int end = -1;

        foreach (int value in values)
        {
            if (start == -1)
            {
                start = end = value;
            }
            else if ((long)value == (long)end + 1)
            {
                end = value;
            }
            else
            {
                result.Add(new int[] { start, end });
                start = end = value;
            }
        }

        result.Add(new int[] { start, end });
        return result.ToArray();
    }
}
~~~

## 5. Calendar vs SummaryRanges

| Structure | Stores | Main operation |
|---|---|---|
| MyCalendar I | Accepted time bookings | Reject overlap |
| MyCalendar II | Bookings and double-booked intersections | Prevent triple booking |
| MyCalendar III | Event deltas | Maximum active bookings |
| SummaryRanges | Unique integer points | Return consecutive ranges |

## 6. Pitfalls

- Calendar bookings are half-open: a booking may start exactly when another ends.
- For My Calendar II, check all existing double-booked segments before mutating state.
- In My Calendar III, process the sorted delta values cumulatively.
- SummaryRanges must ignore duplicate inserted values; SortedSet does this automatically.
