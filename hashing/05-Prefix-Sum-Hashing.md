# 05 — Prefix Sum + Hashing

## 1. Prefix sum definition
Let prefix[i] be the sum of elements from index 0 through i. The sum of a subarray from l through r is:

sum(l..r) = prefix[r] - prefix[l-1]

For l = 0, treat the prefix before the array as zero.

## 2. Why use a hash map?
For a current prefix sum P, a previous prefix sum P-k means the subarray between those positions has sum k. A dictionary can store how often each previous prefix occurred.

## 3. Subarray Sum Equals K — #560
~~~csharp
public int SubarraySum(int[] nums, int k)
{
    var frequency = new Dictionary<long, int>();
    frequency[0] = 1;
    long prefix = 0;
    int answer = 0;

    foreach (int x in nums)
    {
        prefix += x;
        if (frequency.TryGetValue(prefix - k, out int count))
            answer += count;

        if (frequency.TryGetValue(prefix, out int old))
            frequency[prefix] = old + 1;
        else
            frequency[prefix] = 1;
    }
    return answer;
}
~~~
Important: count matches before inserting the current prefix. This avoids counting an empty subarray.

## 4. Longest subarray with sum K
Store the earliest index where each prefix sum occurred. If current prefix is P and P-k was first seen at index j, the subarray after j has sum k. Keep the earliest index because it gives the longest range.

Initialize prefix 0 at index -1.

## 5. Contiguous Array — #525
Convert each 0 to -1 and each 1 to +1. A subarray has equal zeroes and ones exactly when its transformed sum is zero. Store the earliest index for each prefix sum.

## 6. Count subarrays divisible by K — #974
If two prefix sums have the same remainder modulo k, their difference is divisible by k. Store the frequency of each normalized remainder.

For negative prefix sums, normalize with:
~~~csharp
long remainder = ((prefix % k) + k) % k;
~~~
Assume k is positive as required by the problem.

## 7. Count binary subarrays with sum — #930
Use prefix-sum frequency counting exactly like Subarray Sum Equals K. The binary restriction is not needed for the hash-map approach.

## 8. Critical distinction: count vs longest
- Count subarrays: store how many times a prefix state appeared.
- Longest subarray: store the earliest index for a prefix state.
- Shortest subarray: often store the latest useful index, depending on the condition.

## 9. Why sliding window can fail
A shrinking sliding window based only on sum is not generally valid when negative numbers are allowed. Negative values can make the sum increase or decrease unpredictably. Prefix-sum hashing handles positive, zero and negative values.
