# 06 — Binary Search Fundamentals

## 1. What is binary search?

Binary search repeatedly halves a sorted search space.

For a sorted ascending array:
- If nums[mid] == target, return mid.
- If nums[mid] < target, search the right half.
- Otherwise, search the left half.

Time O(log N), space O(1) for iterative binary search.

## 2. Standard iterative binary search

~~~csharp
public int Search(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target)
            return mid;

        if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid - 1;
    }

    return -1;
}
~~~

## 3. Why use this midpoint?

Risky:
~~~csharp
int mid = (left + right) / 2;
~~~

Safer:
~~~csharp
int mid = left + (right - left) / 2;
~~~

The safer expression avoids overflow from adding two large positive indices.

## 4. Recursive binary search

~~~csharp
public int BinarySearchRecursive(
    int[] nums, int target, int left, int right)
{
    if (left > right)
        return -1;

    int mid = left + (right - left) / 2;

    if (nums[mid] == target)
        return mid;

    if (nums[mid] < target)
        return BinarySearchRecursive(
            nums, target, mid + 1, right);

    return BinarySearchRecursive(
        nums, target, left, mid - 1);
}
~~~

Time O(log N), recursion stack O(log N). Iterative is generally preferable in assessments because it avoids recursion overhead.

## 5. Binary search loop templates

Closed interval [left, right]:
- Use while (left <= right).
- On a failed midpoint, discard it using mid+1 or mid-1.

Half-open interval [left, right):
- Use while (left < right).
- Commonly used for lower bound and first feasible answer.

Do not mix the two templates without understanding their invariants.

## 6. Search Insert Position — #35

Return the first index where target can be inserted without breaking ascending order.

~~~csharp
public int SearchInsert(int[] nums, int target)
{
    int left = 0;
    int right = nums.Length;

    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid;
    }

    return left;
}
~~~

This is lower bound.

## 7. When binary search is not appropriate

- Data is unsorted and no monotonic predicate exists.
- The search space cannot be reduced safely.
- A linear scan is simpler and already fast enough.
- The problem requires all matching values and no sorted structure is available.

## 8. Debug checklist

- Does the loop terminate?
- Does every iteration reduce the search interval?
- Is mid always inside the valid range before indexing?
- Are duplicates handled according to the question?
- Does the method return -1, insertion index, or boundary index as required?
