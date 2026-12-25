# 07 — Binary Trie and Maximum XOR

## 1. What is a Binary Trie?
A binary trie stores integer bits rather than letters. Every node has at most two children:
- Child 0 represents a zero bit.
- Child 1 represents a one bit.

For maximum XOR, process bits from the most significant bit to the least significant bit.

## 2. Why choose the opposite bit?
At a bit position, XOR becomes 1 when the two bits differ. A 1 in a more significant position contributes more to the final number than all lower positions combined. Therefore, greedily choose the opposite bit whenever possible, starting at the highest relevant bit.

## 3. Binary trie implementation

~~~csharp
public class BinaryTrie
{
    private class Node
    {
        public Node[] Children = new Node[2];
    }

    private readonly Node root = new Node();

    public void Insert(int value)
    {
        Node node = root;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;

            if (node.Children[current] == null)
                node.Children[current] = new Node();

            node = node.Children[current];
        }
    }

    public int GetMaximumXor(int value)
    {
        Node node = root;
        int answer = 0;

        for (int bit = 30; bit >= 0; bit--)
        {
            int current = (value >> bit) & 1;
            int opposite = 1 - current;

            if (node.Children[opposite] != null)
            {
                answer |= 1 << bit;
                node = node.Children[opposite];
            }
            else
            {
                node = node.Children[current];
            }
        }

        return answer;
    }
}
~~~

This version assumes non-negative values that fit in bits 0 through 30. For all 32-bit patterns, use `uint` and start at bit 31.

## 4. Maximum XOR of Two Numbers — LeetCode #421

~~~csharp
public int FindMaximumXOR(int[] nums)
{
    var trie = new BinaryTrie();

    foreach (int value in nums)
        trie.Insert(value);

    int answer = 0;

    foreach (int value in nums)
        answer = Math.Max(answer, trie.GetMaximumXor(value));

    return answer;
}
~~~

Time O(31N), space O(31N).

## 5. Count values with XOR less than K

For an inserted value y, count how many satisfy `(x XOR y) < k`.
At each bit:
- If the corresponding bit of k is 0, the XOR bit must be 0 to remain smaller.
- If the bit of k is 1, choosing XOR bit 0 makes the remaining suffix automatically smaller; choosing XOR bit 1 keeps equality and continues.

A node needs a count of how many inserted values pass through it.

## 6. Common binary-trie problems

- Maximum XOR pair.
- Maximum XOR under a value threshold.
- Count pairs with XOR in a range.
- Maximum genetic difference query.
- Prefix XOR combined with a binary trie.

## 7. Complexity

For B relevant bits:
- Insert: O(B).
- Query maximum XOR: O(B).
- Count XOR values below K: O(B).
- Space: O(B × number of inserted values) worst case.

## 8. Pitfalls

- Confirm the highest relevant bit from the constraints.
- Do not use a 26-child character trie for integer XOR.
- Do not query an empty binary trie.
- Use `uint` when the sign bit is part of the required bit pattern.
- For an offline threshold query, insert only values allowed by that query's limit.
