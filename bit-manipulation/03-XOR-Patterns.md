# 03 — XOR Patterns for DSA

XOR is one of the most useful operators in array and bit-manipulation problems.

## 1. Core XOR properties
- `a ^ 0 = a`
- `a ^ a = 0`
- `a ^ b = b ^ a` (commutative)
- `(a ^ b) ^ c = a ^ (b ^ c)` (associative)
- `a ^ b ^ a = b`

The order of XOR operations can be rearranged. Equal pairs cancel.

## 2. Single Number
Every value occurs twice except one. XOR all values; duplicate pairs cancel.
~~~csharp
public int SingleNumber(int[] nums)
{
    int answer = 0;
    foreach (int value in nums)
        answer ^= value;

    return answer;
}
~~~
Time O(n), space O(1).

## 3. Missing Number
For values from 0 through n with one missing, XOR all indices and values. Matching values cancel, leaving the missing one.
~~~csharp
public int MissingNumber(int[] nums)
{
    int answer = nums.Length;

    for (int i = 0; i < nums.Length; i++)
        answer ^= i ^ nums[i];

    return answer;
}
~~~

## 4. Find the extra character
XOR every character in both strings. Equal characters cancel; the extra one remains.
~~~csharp
public char FindTheDifference(string s, string t)
{
    char answer = '\0';

    foreach (char ch in s) answer ^= ch;
    foreach (char ch in t) answer ^= ch;

    return answer;
}
~~~

## 5. XOR of a range using prefix XOR
Define `prefix[i] = nums[0] ^ ... ^ nums[i]`.
Then XOR from l through r:
- If l == 0: `prefix[r]`
- Otherwise: `prefix[r] ^ prefix[l - 1]`

~~~csharp
public int[] XorQueries(int[] arr, int[][] queries)
{
    int n = arr.Length;
    int[] prefix = new int[n + 1];

    for (int i = 0; i < n; i++)
        prefix[i + 1] = prefix[i] ^ arr[i];

    int[] answer = new int[queries.Length];

    for (int i = 0; i < queries.Length; i++)
    {
        int left = queries[i][0];
        int right = queries[i][1];
        answer[i] = prefix[right + 1] ^ prefix[left];
    }

    return answer;
}
~~~

## 6. Two unique numbers
If exactly two values occur once and all others occur twice:
1. XOR all values to get `x = a ^ b`.
2. Choose any set bit in x; a and b differ at that bit.
3. Partition values by that bit and XOR each group.

See Single Number III in the P1 solution file.

## 7. XOR subarray equals K
Use prefix XOR and a frequency dictionary:
- Let current prefix XOR be p.
- A previous prefix q forms a subarray XOR K when `p ^ q = K`.
- Therefore `q = p ^ K`.
- Add the frequency of `p ^ K` to the answer, then record p.

~~~csharp
public long CountSubarraysWithXorK(int[] nums, int k)
{
    var frequency = new Dictionary<int, long>();
    frequency[0] = 1;

    int prefix = 0;
    long answer = 0;

    foreach (int value in nums)
    {
        prefix ^= value;

        if (frequency.TryGetValue(prefix ^ k, out long count))
            answer += count;

        frequency[prefix] = frequency.GetValueOrDefault(prefix) + 1;
    }

    return answer;
}
~~~
Time O(n) expected, space O(n). `GetValueOrDefault` is available in modern .NET; use TryGetValue for older runtimes.

## 8. XOR of all numbers from 0 to n
The result repeats every four values:
- n % 4 == 0 → n
- n % 4 == 1 → 1
- n % 4 == 2 → n + 1
- n % 4 == 3 → 0

~~~csharp
public int XorFromZeroToN(int n)
{
    return (n % 4) switch
    {
        0 => n,
        1 => 1,
        2 => n + 1,
        _ => 0
    };
}
~~~

## 9. Important warning
XOR cancellation works only when the multiplicities and problem constraints support it. It does not solve a general find-a-duplicate problem when values can occur arbitrary numbers of times.
