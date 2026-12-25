# 02 — Bubble, Selection and Insertion Sort

These algorithms are important for understanding sorting mechanics and basic PRA questions. For large production arrays, prefer Array.Sort.

## 1. Bubble sort

Repeatedly compare adjacent elements and swap them when out of order. After each pass, the largest unsorted value reaches the end.

~~~csharp
public void BubbleSort(int[] nums)
{
    int n = nums.Length;

    for (int i = 0; i < n - 1; i++)
    {
        bool swapped = false;

        for (int j = 0; j < n - 1 - i; j++)
        {
            if (nums[j] > nums[j + 1])
            {
                int temp = nums[j];
                nums[j] = nums[j + 1];
                nums[j + 1] = temp;
                swapped = true;
            }
        }

        if (!swapped)
            break;
    }
}
~~~

- Best O(N) with the swapped flag.
- Average / worst O(N²).
- Extra space O(1).
- Stable when equal values are not swapped.

## 2. Selection sort

Find the smallest value in the unsorted suffix and place it at the current position.

~~~csharp
public void SelectionSort(int[] nums)
{
    int n = nums.Length;

    for (int i = 0; i < n - 1; i++)
    {
        int minIndex = i;

        for (int j = i + 1; j < n; j++)
        {
            if (nums[j] < nums[minIndex])
                minIndex = j;
        }

        if (minIndex != i)
        {
            int temp = nums[i];
            nums[i] = nums[minIndex];
            nums[minIndex] = temp;
        }
    }
}
~~~

- Best / average / worst O(N²).
- Extra space O(1).
- Usually not stable because a distant swap can change the relative order of equal values.
- Performs at most N-1 swaps.

## 3. Insertion sort

Build a sorted prefix. Insert each next element into its correct position by shifting larger values right.

~~~csharp
public void InsertionSort(int[] nums)
{
    for (int i = 1; i < nums.Length; i++)
    {
        int key = nums[i];
        int j = i - 1;

        while (j >= 0 && nums[j] > key)
        {
            nums[j + 1] = nums[j];
            j--;
        }

        nums[j + 1] = key;
    }
}
~~~

- Best O(N) on already sorted input.
- Average / worst O(N²).
- Extra space O(1).
- Stable because the loop shifts only values strictly greater than key.
- Useful for small or nearly sorted arrays.

## 4. Compare the three

| Feature | Bubble | Selection | Insertion |
|---|---|---|---|
| Main action | Swap adjacent inversions | Select minimum | Shift and insert |
| Stable | Yes, with strict comparison | Usually no | Yes |
| Adaptive | Yes, with early exit | No | Yes |
| Best time | O(N) | O(N²) | O(N) |
| Worst time | O(N²) | O(N²) | O(N²) |
| Extra space | O(1) | O(1) | O(1) |

## 5. Dry run: insertion sort

Input: [5, 3, 4, 1]

- Insert 3: [3, 5, 4, 1]
- Insert 4: [3, 4, 5, 1]
- Insert 1: [1, 3, 4, 5]

## 6. Common mistakes

- Bubble sort's inner loop should stop before the already sorted suffix.
- In insertion sort, save key before shifting.
- In insertion sort, check j >= 0 before accessing nums[j].
- Selection sort must update minIndex, not swap at every comparison.
- Use > rather than >= in insertion sort if stability matters.

## 7. PRA practice

1. Implement all three algorithms.
2. Count the number of swaps in bubble sort.
3. Count comparisons in selection sort.
4. Modify insertion sort to sort descending.
5. Explain why insertion sort is faster on nearly sorted input.
