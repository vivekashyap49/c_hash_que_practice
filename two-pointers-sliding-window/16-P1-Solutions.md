# 16 — P1 Solutions: Questions 11–20

## 11. Max Consecutive Ones III — #1004
**Pattern:** variable window with at most K zeroes.

Time O(n), extra space O(1).
~~~csharp
public int LongestOnes(int[] nums, int k)
{
    int left = 0, zeros = 0, best = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        if (nums[right] == 0) zeros++;

        while (zeros > k)
        {
            if (nums[left] == 0) zeros--;
            left++;
        }

        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~

## 12. 3Sum Closest — #16
**Pattern:** sort + fix one index + two pointers.

Time O(n²).
~~~csharp
public int ThreeSumClosest(int[] nums, int target)
{
    Array.Sort(nums);
    long best = (long)nums[0] + nums[1] + nums[2];

    for (int i = 0; i < nums.Length - 2; i++)
    {
        int left = i + 1, right = nums.Length - 1;

        while (left < right)
        {
            long sum = (long)nums[i] + nums[left] + nums[right];

            if (Math.Abs(sum - target) < Math.Abs(best - target))
                best = sum;

            if (sum < target) left++;
            else if (sum > target) right--;
            else return target;
        }
    }
    return (int)best;
}
~~~

## 13. 4Sum — #18
**Pattern:** sort + two fixed indices + two pointers.

Time O(n³), excluding output.
~~~csharp
public IList<IList<int>> FourSum(int[] nums, int target)
{
    Array.Sort(nums);
    var result = new List<IList<int>>();
    int n = nums.Length;

    for (int i = 0; i < n - 3; i++)
    {
        if (i > 0 && nums[i] == nums[i - 1]) continue;

        for (int j = i + 1; j < n - 2; j++)
        {
            if (j > i + 1 && nums[j] == nums[j - 1]) continue;

            int left = j + 1, right = n - 1;

            while (left < right)
            {
                long sum = (long)nums[i] + nums[j] +
                           nums[left] + nums[right];

                if (sum < target) left++;
                else if (sum > target) right--;
                else
                {
                    result.Add(new List<int>
                    {
                        nums[i], nums[j], nums[left], nums[right]
                    });

                    left++;
                    right--;

                    while (left < right && nums[left] == nums[left - 1])
                        left++;
                    while (left < right && nums[right] == nums[right + 1])
                        right--;
                }
            }
        }
    }
    return result;
}
~~~

## 14. Trapping Rain Water — #42
**Pattern:** two pointers + leftMax/rightMax.

Time O(n), extra space O(1).
~~~csharp
public int Trap(int[] height)
{
    int left = 0, right = height.Length - 1;
    int leftMax = 0, rightMax = 0, water = 0;

    while (left < right)
    {
        if (height[left] < height[right])
        {
            leftMax = Math.Max(leftMax, height[left]);
            water += leftMax - height[left];
            left++;
        }
        else
        {
            rightMax = Math.Max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
~~~

## 15. Permutation in String — #567
**Pattern:** fixed-size frequency window.

Time O(26n) = O(n), extra space O(1). Add `using System.Linq;`.
~~~csharp
public bool CheckInclusion(string s1, string s2)
{
    if (s1.Length > s2.Length) return false;

    int[] need = new int[26];
    int[] window = new int[26];

    foreach (char c in s1) need[c - 'a']++;

    for (int right = 0; right < s2.Length; right++)
    {
        window[s2[right] - 'a']++;

        if (right >= s1.Length)
            window[s2[right - s1.Length] - 'a']--;

        if (right >= s1.Length - 1 && need.SequenceEqual(window))
            return true;
    }
    return false;
}
~~~

## 16. Find All Anagrams in a String — #438
**Pattern:** fixed-size frequency window.

Time O(26n) = O(n), extra space O(1). Add `using System.Linq;`.
~~~csharp
public IList<int> FindAnagrams(string s, string p)
{
    var result = new List<int>();
    if (p.Length > s.Length) return result;

    int[] need = new int[26];
    int[] window = new int[26];
    foreach (char c in p) need[c - 'a']++;

    for (int right = 0; right < s.Length; right++)
    {
        window[s[right] - 'a']++;

        if (right >= p.Length)
            window[s[right - p.Length] - 'a']--;

        if (right >= p.Length - 1 && need.SequenceEqual(window))
            result.Add(right - p.Length + 1);
    }
    return result;
}
~~~

## 17. Longest Repeating Character Replacement — #424
**Pattern:** frequency + variable window. Input is uppercase English letters.
~~~csharp
public int CharacterReplacement(string s, int k)
{
    int[] count = new int[26];
    int left = 0, maxFrequency = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        int index = s[right] - 'A';
        count[index]++;
        maxFrequency = Math.Max(maxFrequency, count[index]);

        while (right - left + 1 - maxFrequency > k)
        {
            count[s[left] - 'A']--;
            left++;
        }

        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~
The maximum frequency is intentionally not recomputed after shrinking. This is a standard valid optimization for this problem.

## 18. Subarray Product Less Than K — #713
**Pattern:** variable product window. All numbers are positive.
~~~csharp
public int NumSubarrayProductLessThanK(int[] nums, int k)
{
    if (k <= 1) return 0;

    int left = 0, answer = 0;
    long product = 1;

    for (int right = 0; right < nums.Length; right++)
    {
        product *= nums[right];

        while (product >= k)
            product /= nums[left++];

        answer += right - left + 1;
    }
    return answer;
}
~~~

## 19. Fruit Into Baskets — #904
**Pattern:** longest window with at most two distinct values.
~~~csharp
public int TotalFruit(int[] fruits)
{
    var count = new Dictionary<int, int>();
    int left = 0, best = 0;

    for (int right = 0; right < fruits.Length; right++)
    {
        int fruit = fruits[right];
        count[fruit] = count.TryGetValue(fruit, out int old) ? old + 1 : 1;

        while (count.Count > 2)
        {
            int outgoing = fruits[left++];
            if (--count[outgoing] == 0)
                count.Remove(outgoing);
        }

        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~

## 20. Sliding Window Maximum — #239
**Pattern:** decreasing deque of indices.

Time O(n), extra space O(k).
~~~csharp
public int[] MaxSlidingWindow(int[] nums, int k)
{
    if (nums.Length == 0 || k <= 0) return Array.Empty<int>();

    var deque = new LinkedList<int>();
    var answer = new int[nums.Length - k + 1];

    for (int i = 0; i < nums.Length; i++)
    {
        while (deque.Count > 0 && deque.First.Value <= i - k)
            deque.RemoveFirst();

        while (deque.Count > 0 &&
               nums[deque.Last.Value] <= nums[i])
            deque.RemoveLast();

        deque.AddLast(i);

        if (i >= k - 1)
            answer[i - k + 1] = nums[deque.First.Value];
    }
    return answer;
}
~~~
