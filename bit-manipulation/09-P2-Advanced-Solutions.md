# 09 — P2 and Advanced Bit Manipulation Solutions (Questions 27–40)

These problems add tries, prefix XOR, greedy bit selection and pair-frequency techniques.

## 27. Maximum XOR of Two Numbers in an Array — #421

**Idea:** A binary trie stores bits from most significant to least significant. At each bit, choose the opposite bit if possible.
~~~csharp
private class TrieNode
{
    public TrieNode[] Next = new TrieNode[2];
}

public int FindMaximumXOR(int[] nums)
{
    var root = new TrieNode();

    void Insert(int value)
    {
        TrieNode node = root;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;

            if (node.Next[current] == null)
                node.Next[current] = new TrieNode();

            node = node.Next[current];
        }
    }

    int BestXor(int value)
    {
        TrieNode node = root;
        int result = 0;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;
            int wanted = 1 - current;

            if (node.Next[wanted] != null)
            {
                result |= (1 << bit);
                node = node.Next[wanted];
            }
            else
            {
                node = node.Next[current];
            }
        }

        return result;
    }

    foreach (int value in nums)
        Insert(value);

    int answer = 0;

    foreach (int value in nums)
        answer = Math.Max(answer, BestXor(value));

    return answer;
}
~~~
Time O(31n), space O(31n). The problem's values are non-negative and fit in 31 bits.

## 28. Maximum XOR With an Element From Array — #1707

**Idea:** Sort nums and queries by the allowed maximum m. Insert only values <= m into a binary trie, then query the best XOR.
~~~csharp
private class TrieNode
{
    public TrieNode[] Next = new TrieNode[2];
}

public int[] MaximizeXor(int[] nums, int[][] queries)
{
    Array.Sort(nums);

    var ordered = new (int X, int M, int Index)[queries.Length];

    for (int i = 0; i < queries.Length; i++)
        ordered[i] = (queries[i][0], queries[i][1], i);

    Array.Sort(ordered, (a, b) => a.M.CompareTo(b.M));

    var root = new TrieNode();

    void Insert(int value)
    {
        TrieNode node = root;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;

            if (node.Next[current] == null)
                node.Next[current] = new TrieNode();

            node = node.Next[current];
        }
    }

    int Query(int value)
    {
        TrieNode node = root;
        int result = 0;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;
            int wanted = 1 - current;

            if (node.Next[wanted] != null)
            {
                result |= 1 << bit;
                node = node.Next[wanted];
            }
            else
            {
                node = node.Next[current];
            }
        }

        return result;
    }

    int[] answer = new int[queries.Length];
    int index = 0;

    foreach (var query in ordered)
    {
        while (index < nums.Length && nums[index] <= query.M)
        {
            Insert(nums[index]);
            index++;
        }

        answer[query.Index] = index == 0 ? -1 : Query(query.X);
    }

    return answer;
}
~~~
Time O((n + q) log(n + q) + 31(n + q)), space O(31n + q).

## 29. Decode XORed Array — #1720

**Idea:** Since encoded[i] = original[i] XOR original[i+1], recover the next value by XORing with the previous value.
~~~csharp
public int[] Decode(int[] encoded, int first)
{
    int[] original = new int[encoded.Length + 1];
    original[0] = first;

    for (int i = 0; i < encoded.Length; i++)
        original[i + 1] = original[i] ^ encoded[i];

    return original;
}
~~~
Time O(n), space O(n).

## 30. Decode XORed Permutation — #1734

**Idea:** XOR of 1..n gives XOR of all permutation values. XOR encoded elements at odd indices to isolate the first permutation value.
~~~csharp
public int[] Decode(int[] encoded)
{
    int n = encoded.Length + 1;
    int total = 0;

    for (int value = 1; value <= n; value++)
        total ^= value;

    int oddEncoded = 0;

    for (int i = 1; i < encoded.Length; i += 2)
        oddEncoded ^= encoded[i];

    int[] permutation = new int[n];
    permutation[0] = total ^ oddEncoded;

    for (int i = 0; i < encoded.Length; i++)
        permutation[i + 1] = permutation[i] ^ encoded[i];

    return permutation;
}
~~~
Time O(n), space O(n). The problem guarantees odd n and a permutation of 1..n.

## 31. Find Kth Largest XOR Coordinate Value — #1738

**Idea:** Build a 2D prefix-XOR matrix. Each cell stores the XOR of the rectangle from (0,0) to that cell.
~~~csharp
public int KthLargestValue(int[][] matrix, int k)
{
    int rows = matrix.Length;
    int cols = matrix[0].Length;
    int[,] prefix = new int[rows + 1, cols + 1];
    var values = new List<int>(rows * cols);

    for (int r = 1; r <= rows; r++)
    {
        for (int c = 1; c <= cols; c++)
        {
            prefix[r, c] =
                matrix[r - 1][c - 1] ^
                prefix[r - 1, c] ^
                prefix[r, c - 1] ^
                prefix[r - 1, c - 1];

            values.Add(prefix[r, c]);
        }
    }

    values.Sort((a, b) => b.CompareTo(a));
    return values[k - 1];
}
~~~
Time O(rows × cols × log(rows × cols)), space O(rows × cols).

## 32. Count Subarrays With XOR K — Custom

**Idea:** For current prefix XOR p, a previous prefix q forms XOR k when q = p XOR k.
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

        if (frequency.TryGetValue(prefix, out long old))
            frequency[prefix] = old + 1;
        else
            frequency[prefix] = 1;
    }

    return answer;
}
~~~
Time O(n) expected, space O(n).

## 33. Longest Subarray With XOR K — Custom

**Idea:** Store the first index at which each prefix XOR appears. The earliest index gives the longest matching subarray.
~~~csharp
public int LongestSubarrayWithXorK(int[] nums, int k)
{
    var firstIndex = new Dictionary<int, int>();
    firstIndex[0] = -1;

    int prefix = 0;
    int best = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        prefix ^= nums[i];

        if (firstIndex.TryGetValue(prefix ^ k, out int previous))
            best = Math.Max(best, i - previous);

        if (!firstIndex.ContainsKey(prefix))
            firstIndex[prefix] = i;
    }

    return best;
}
~~~
Time O(n) expected, space O(n).

## 34. Subsets — #78

**Idea:** Each bit in a mask determines whether the corresponding array element belongs to the subset.
~~~csharp
public IList<IList<int>> Subsets(int[] nums)
{
    int n = nums.Length;
    var answer = new List<IList<int>>();

    for (int mask = 0; mask < (1 << n); mask++)
    {
        var subset = new List<int>();

        for (int bit = 0; bit < n; bit++)
        {
            if ((mask & (1 << bit)) != 0)
                subset.Add(nums[bit]);
        }

        answer.Add(subset);
    }

    return answer;
}
~~~
Time O(n × 2^n), output space O(n × 2^n).

## 35. Maximum XOR After Operations — #2317

**Idea:** The maximum achievable XOR equals the bitwise OR of all values.
~~~csharp
public int MaximumXOR(int[] nums)
{
    int answer = 0;

    foreach (int value in nums)
        answer |= value;

    return answer;
}
~~~
Time O(n), space O(1).

## 36. Smallest Subarrays With Maximum Bitwise OR — #2411

**Idea:** For every index, the shortest suffix must reach the last occurrence of every bit that appears anywhere to its right.
~~~csharp
public int[] SmallestSubarrays(int[] nums)
{
    int n = nums.Length;
    int[] answer = new int[n];
    int[] last = new int[31];

    Array.Fill(last, -1);

    for (int i = n - 1; i >= 0; i--)
    {
        for (int bit = 0; bit < 31; bit++)
        {
            if ((nums[i] & (1 << bit)) != 0)
                last[bit] = i;
        }

        int farthest = i;

        for (int bit = 0; bit < 31; bit++)
            farthest = Math.Max(farthest, last[bit]);

        answer[i] = farthest - i + 1;
    }

    return answer;
}
~~~
Time O(31n), space O(31) auxiliary.

## 37. Triples with Bitwise AND Equal To Zero — #982

**Idea:** Count every ordered pair AND. For each x, enumerate submasks of its 16-bit complement; these are exactly the pair-AND values compatible with x.
~~~csharp
public int CountTriplets(int[] nums)
{
    const int LIMIT = 1 << 16;
    const int MASK = LIMIT - 1;

    int[] pairCount = new int[LIMIT];

    foreach (int a in nums)
        foreach (int b in nums)
            pairCount[a & b]++;

    long answer = 0;

    foreach (int x in nums)
    {
        int allowed = (~x) & MASK;

        for (int sub = allowed; ; sub = (sub - 1) & allowed)
        {
            answer += pairCount[sub];

            if (sub == 0)
                break;
        }
    }

    return (int)answer;
}
~~~
Time O(n² + n × 2^16) worst case, often less with submask enumeration; space O(2^16). The problem constrains values to fewer than 16 bits.

## 38. Find XOR Sum of All Pairs Bitwise AND — #1835

**Idea:** For a bit to appear in the XOR of all pairwise AND values, the number of pairs with that bit set must be odd. That happens exactly when both arrays have an odd count of that bit.
~~~csharp
public int GetXORSum(int[] arr1, int[] arr2)
{
    uint answer = 0;

    for (int bit = 0; bit < 31; bit++)
    {
        uint mask = 1u << bit;
        int count1 = 0;
        int count2 = 0;

        foreach (int value in arr1)
            if (((uint)value & mask) != 0)
                count1++;

        foreach (int value in arr2)
            if (((uint)value & mask) != 0)
                count2++;

        if ((count1 & 1) == 1 && (count2 & 1) == 1)
            answer |= mask;
    }

    return (int)answer;
}
~~~
Time O(31 × (n + m)), space O(1).

## 39. Maximum XOR for Each Query — #1829

**Idea:** XOR all values once. For each query, choose the complement within the allowed maximumBit-width mask.
~~~csharp
public int[] GetMaximumXor(int[] nums, int maximumBit)
{
    int totalXor = 0;

    foreach (int value in nums)
        totalXor ^= value;

    int mask = (1 << maximumBit) - 1;
    int[] answer = new int[nums.Length];

    for (int i = nums.Length - 1; i >= 0; i--)
    {
        answer[nums.Length - 1 - i] = mask ^ totalXor;
        totalXor ^= nums[i];
    }

    return answer;
}
~~~
Time O(n + maximumBit), space O(n). The problem constraints keep maximumBit below 31.

## 40. Check if Bitwise OR Has Trailing Zeros — #2980

**Idea:** An OR has a trailing zero exactly when its least significant bit is zero. This requires both selected numbers to be even.
~~~csharp
public bool HasTrailingZeros(int[] nums)
{
    int evenCount = 0;

    foreach (int value in nums)
    {
        if ((value & 1) == 0)
            evenCount++;

        if (evenCount == 2)
            return true;
    }

    return false;
}
~~~
Time O(n), space O(1).

## Advanced review
- Trie problems: build/query from the highest bit down.
- Offline XOR queries: sort by threshold and insert eligible values.
- Prefix XOR: use a frequency map for counting, first index for longest length.
- 2D XOR: use inclusion-exclusion with XOR.
- Pairwise AND/XOR: reason about the parity of how often each bit appears.
