# 03 — Array and String Recursion

## 1. The index-based idea

An index often represents progress through an array or string. Instead of creating a new smaller array on every call, pass the next index.

~~~csharp
public int SumArray(int[] nums, int index)
{
    if (index == nums.Length)
        return 0;

    return nums[index] + SumArray(nums, index + 1);
}
~~~

Time O(n), call-stack space O(n). This avoids allocating a new array for each recursive call.

## 2. Find the maximum

~~~csharp
public int MaxArray(int[] nums, int index)
{
    if (nums == null || nums.Length == 0)
        throw new ArgumentException("Array must not be empty.");

    if (index == nums.Length - 1)
        return nums[index];

    return Math.Max(nums[index], MaxArray(nums, index + 1));
}
~~~

The base case returns the final element. Every earlier call compares its value with the maximum of the remaining suffix.

## 3. Check whether an array is sorted

~~~csharp
public bool IsSorted(int[] nums, int index)
{
    if (nums == null)
        return false;

    if (index >= nums.Length - 1)
        return true;

    if (nums[index] > nums[index + 1])
        return false;

    return IsSorted(nums, index + 1);
}
~~~

For an empty or one-element array, the loop of comparisons is effectively complete. Decide how null should be handled according to the problem contract.

## 4. Reverse an array or character array

~~~csharp
public void Reverse(char[] chars, int left, int right)
{
    if (left >= right)
        return;

    (chars[left], chars[right]) = (chars[right], chars[left]);
    Reverse(chars, left + 1, right - 1);
}
~~~

State: left and right boundaries. Choice: swap the two endpoints. Progress: move both pointers inward. Base case: pointers meet or cross.

## 5. Palindrome check

~~~csharp
public bool IsPalindrome(string s, int left, int right)
{
    if (left >= right)
        return true;

    if (s[left] != s[right])
        return false;

    return IsPalindrome(s, left + 1, right - 1);
}
~~~

Time O(n), stack O(n). If the task ignores spaces or case, normalize or compare accordingly; do not assume this unless the prompt says so.

## 6. Recursive binary search

~~~csharp
public int BinarySearch(int[] nums, int left, int right, int target)
{
    if (left > right)
        return -1;

    int mid = left + (right - left) / 2;

    if (nums[mid] == target)
        return mid;

    if (nums[mid] > target)
        return BinarySearch(nums, left, mid - 1, target);

    return BinarySearch(nums, mid + 1, right, target);
}
~~~

Requires sorted input. Time O(log n), stack O(log n). The midpoint expression avoids overflow from adding left and right directly.

## 7. Generate binary strings

Each position has two choices: 0 or 1.

~~~csharp
public IList<string> GenerateBinaryStrings(int n)
{
    var answer = new List<string>();
    var path = new StringBuilder();

    void Dfs()
    {
        if (path.Length == n)
        {
            answer.Add(path.ToString());
            return;
        }

        path.Append('0');
        Dfs();
        path.Length--;

        path.Append('1');
        Dfs();
        path.Length--;
    }

    Dfs();
    return answer;
}
~~~

There are 2^n strings. The StringBuilder is shared by all branches, so its length is restored after each branch.

## 8. String immutability in C#

A C# string is immutable. Operations such as concatenation create new strings. Repeated concatenation inside deep recursion can create unnecessary allocations.

Use:
- StringBuilder for append / undo.
- char[] when each position is assigned directly.
- A List<char> or List<string> when the path is naturally a sequence of choices.

When using StringBuilder, remember the previous length or remove exactly the characters appended by the current branch.

## 9. Two-pointer recursion vs index recursion

| Pattern | State | Common use |
|---|---|---|
| Single index | index | Sum, scan, subsequence |
| Two pointers | left, right | Reverse, palindrome |
| Start/end | start, end | Binary search, partitioning |
| Multiple indices | i, j | Two-dimensional DP or string matching |

Choose the smallest state that completely describes the unfinished work.

## 10. Divide-and-conquer recursion

Some recursive algorithms split the input into independent parts:
- Merge sort divides an array into halves, sorts both halves and merges.
- Quick sort partitions around a pivot and sorts the two sides.
- Binary search discards half the search interval.

This is conceptually different from backtracking. Divide-and-conquer combines independent subproblem results; backtracking explores alternative choices and usually undoes state.

## 11. Common mistakes

- Calling with index + 1 when the current element must still be considered.
- Using index == length - 1 as a base case when empty input is possible.
- Forgetting sorted-input requirements for binary search.
- Returning a mutable char array or list without copying when multiple answers are stored.
- Repeated string concatenation in a deep recursion.
- Failing to restore a StringBuilder length.
- Using an invalid midpoint or off-by-one boundary.

## 12. Practice

Implement:
1. Sum array from index.
2. Find maximum in an array.
3. Check sorted array.
4. Reverse a char array.
5. Check palindrome.
6. Recursive binary search.
7. Generate binary strings of length N.
8. Generate strings of length N with no adjacent 1s.

For each, explain the state and why the recursive call moves toward the base case.
