# 03 — Array and String Recursion

## 1. Sum an array recursively
~~~csharp
public int SumArray(int[] nums, int index)
{
    if (index == nums.Length) return 0;
    return nums[index] + SumArray(nums, index + 1);
}
~~~
Time O(n), call-stack space O(n).

## 2. Find maximum recursively
~~~csharp
public int MaxArray(int[] nums, int index)
{
    if (index == nums.Length - 1) return nums[index];
    return Math.Max(nums[index], MaxArray(nums, index + 1));
}
~~~
Assumes the array is non-empty.

## 3. Check whether an array is sorted
~~~csharp
public bool IsSorted(int[] nums, int index)
{
    if (index >= nums.Length - 1) return true;
    if (nums[index] > nums[index + 1]) return false;
    return IsSorted(nums, index + 1);
}
~~~

## 4. Reverse a character array
~~~csharp
public void Reverse(char[] chars, int left, int right)
{
    if (left >= right) return;

    (chars[left], chars[right]) = (chars[right], chars[left]);
    Reverse(chars, left + 1, right - 1);
}
~~~

## 5. Palindrome string
~~~csharp
public bool IsPalindrome(string s, int left, int right)
{
    if (left >= right) return true;
    if (s[left] != s[right]) return false;
    return IsPalindrome(s, left + 1, right - 1);
}
~~~

## 6. Binary search recursively
~~~csharp
public int BinarySearch(int[] nums, int left, int right, int target)
{
    if (left > right) return -1;

    int mid = left + (right - left) / 2;
    if (nums[mid] == target) return mid;

    if (nums[mid] > target)
        return BinarySearch(nums, left, mid - 1, target);

    return BinarySearch(nums, mid + 1, right, target);
}
~~~
Requires a sorted array. Time O(log n), call-stack space O(log n).

## 7. Generate all binary strings of length N
~~~csharp
public IList<string> GenerateBinaryStrings(int n)
{
    var answer = new List<string>();
    var path = new System.Text.StringBuilder();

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
There are 2^n strings; output size itself is exponential.

## 8. Avoid repeated string concatenation
For many recursive append operations, prefer StringBuilder or a mutable char array. Remember to undo a change after returning from a branch.

## 9. Index-based recursion
An index often represents progress through an array or string. Make sure every recursive call moves the index forward or otherwise changes state toward termination.
