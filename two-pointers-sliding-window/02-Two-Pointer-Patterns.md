# 02 — Two-Pointer Patterns

## 1. Opposite-direction pointers
Start one pointer at the beginning and one at the end.

~~~csharp
int left = 0, right = nums.Length - 1;
while (left < right)
{
    // Inspect nums[left] and nums[right].
    // Move one or both pointers using the problem's proof.
}
~~~

Use for:
- Pair sum in a sorted array.
- Palindrome validation.
- Container With Most Water.
- Trapping Rain Water (one of the standard approaches).

### Example: pair sum in a sorted array
If sum is too small, move left rightward to increase the sum. If sum is too large, move right leftward to decrease the sum.

## 2. Same-direction read/write pointers
Use one pointer to inspect values and another to place retained values.

~~~csharp
int write = 0;
for (int read = 0; read < nums.Length; read++)
{
    if (/* keep nums[read] */)
        nums[write++] = nums[read];
}
~~~

Use for:
- Remove Duplicates from Sorted Array.
- Move Zeroes.
- Removing selected values in-place.

## 3. Fast and slow pointers
Both pointers move in the same direction, but at different speeds or according to different rules.

~~~csharp
slow = slow.Next;
fast = fast.Next.Next;
~~~

Use for:
- Detect a cycle in a linked list.
- Find the middle of a linked list.
- Find the start of a cycle (Floyd's algorithm).

This is related to two pointers but is not a sliding window.

## 4. Partitioning pointers
Pointers divide an array into regions, often for quicksort partitioning or moving values by category. Carefully define what each region represents before coding.

## 5. Example: Valid Palindrome
~~~csharp
public bool IsPalindrome(string s)
{
    int left = 0, right = s.Length - 1;

    while (left < right)
    {
        while (left < right && !char.IsLetterOrDigit(s[left]))
            left++;
        while (left < right && !char.IsLetterOrDigit(s[right]))
            right--;

        if (char.ToLowerInvariant(s[left]) !=
            char.ToLowerInvariant(s[right]))
            return false;

        left++;
        right--;
    }
    return true;
}
~~~

## 6. Example: Move Zeroes
~~~csharp
public void MoveZeroes(int[] nums)
{
    int write = 0;

    for (int read = 0; read < nums.Length; read++)
    {
        if (nums[read] != 0)
        {
            (nums[write], nums[read]) = (nums[read], nums[write]);
            write++;
        }
    }
}
~~~

## 7. Pointer movement must be justified
Do not move a pointer just because a loop needs progress. Explain why discarded candidates cannot form a better answer. For sorted pair sum, the sorted order gives that proof; for arbitrary arrays, it may not.

## 8. Common mistakes
- Using left <= right when the problem requires two distinct indices.
- Forgetting to skip duplicates in 3Sum/4Sum.
- Moving both pointers when only one can be proven safe.
- Overwriting values before reading them in an in-place algorithm.
- Confusing a subsequence with a contiguous subarray.
