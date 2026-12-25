# 03 — Fixed-Size Sliding Window

## 1. Recognition
Look for:
- Every K consecutive elements.
- Maximum/minimum sum of a subarray of length K.
- Average over every window of size K.
- Number of vowels/ones in every substring of length K.

## 2. Core template
~~~csharp
int windowSum = 0;

// Build the first window.
for (int i = 0; i < k; i++)
    windowSum += nums[i];

int best = windowSum;

// Slide: add the new value, remove the outgoing value.
for (int right = k; right < nums.Length; right++)
{
    windowSum += nums[right];
    windowSum -= nums[right - k];
    best = Math.Max(best, windowSum);
}
~~~

Time: O(n), extra space: O(1).

## 3. Maximum Average Subarray I — #643
~~~csharp
public double FindMaxAverage(int[] nums, int k)
{
    long sum = 0;
    for (int i = 0; i < k; i++)
        sum += nums[i];

    long best = sum;

    for (int right = k; right < nums.Length; right++)
    {
        sum += nums[right] - nums[right - k];
        best = Math.Max(best, sum);
    }

    return (double)best / k;
}
~~~

## 4. Maximum Number of Vowels in a Substring of Given Length — #1456
Count vowels in the first K characters. On each move, add the entering character and remove the leaving character.

~~~csharp
private bool IsVowel(char c)
{
    return c == 'a' || c == 'e' || c == 'i' ||
           c == 'o' || c == 'u';
}

public int MaxVowels(string s, int k)
{
    int count = 0;
    for (int i = 0; i < k; i++)
        if (IsVowel(s[i])) count++;

    int best = count;
    for (int right = k; right < s.Length; right++)
    {
        if (IsVowel(s[right])) count++;
        if (IsVowel(s[right - k])) count--;
        best = Math.Max(best, count);
    }
    return best;
}
~~~

## 5. Window update order
A safe mental model:
1. Build the initial window.
2. Record its answer.
3. Add the incoming element.
4. Remove the outgoing element.
5. Update the answer.

You can use another order, but the window boundaries must remain clear.

## 6. Edge cases
- K = 1.
- K = array/string length.
- K = 0 only if the problem explicitly permits it.
- Input shorter than K.
- Negative numbers when calculating maximum sum.
- Character case sensitivity.

## 7. Why not recalculate every window?
Recomputing each K-length sum costs O(nK). Updating by one entering and one leaving element costs O(1) per window, giving O(n).
