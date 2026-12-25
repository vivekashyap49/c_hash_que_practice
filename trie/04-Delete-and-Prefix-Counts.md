# 04 — Delete, Duplicate Words and Prefix Counts

## 1. Why deletion is more complicated than insertion
When deleting a word, remove only nodes that are no longer needed. A node must remain if:
- It marks the end of another word.
- It has children that form longer words.

Example: if both `car` and `care` are inserted, deleting `car` must not remove the shared path used by `care`.

## 2. Delete a word — dictionary trie

~~~csharp
public bool Delete(string word)
{
    return DeleteFrom(root, word, 0);
}

// Returns true when the word existed and was deleted.
private bool DeleteFrom(Node node, string word, int index)
{
    if (index == word.Length)
    {
        if (!node.IsWord)
            return false;

        node.IsWord = false;
        return true;
    }

    char ch = word[index];

    if (!node.Children.TryGetValue(ch, out Node child))
        return false;

    bool deleted = DeleteFrom(child, word, index + 1);

    if (deleted && !child.IsWord && child.Children.Count == 0)
        node.Children.Remove(ch);

    return deleted;
}
~~~

## 3. Trie with prefix count and exact-word count

This version supports duplicate insertions and count queries. `PassCount` counts inserted words that pass through a node; `EndCount` counts inserted copies that end at that node.

~~~csharp
public class Trie
{
    private class Node
    {
        public Dictionary<char, Node> Children =
            new Dictionary<char, Node>();

        public int PassCount;
        public int EndCount;
    }

    private readonly Node root = new Node();

    public void Insert(string word)
    {
        Node node = root;
        node.PassCount++;

        foreach (char ch in word)
        {
            if (!node.Children.TryGetValue(ch, out Node next))
            {
                next = new Node();
                node.Children[ch] = next;
            }

            node = next;
            node.PassCount++;
        }

        node.EndCount++;
    }

    public int CountWordsEqualTo(string word)
    {
        Node node = FindNode(word);
        return node == null ? 0 : node.EndCount;
    }

    public int CountWordsStartingWith(string prefix)
    {
        Node node = FindNode(prefix);
        return node == null ? 0 : node.PassCount;
    }

    public bool Erase(string word)
    {
        Node node = root;

        if (CountWordsEqualTo(word) == 0)
            return false;

        node.PassCount--;

        foreach (char ch in word)
        {
            node = node.Children[ch];
            node.PassCount--;
        }

        node.EndCount--;

        node = root;

        foreach (char ch in word)
        {
            Node child = node.Children[ch];

            if (child.PassCount == 0)
            {
                node.Children.Remove(ch);
                break;
            }

            node = child;
        }

        return true;
    }

    private Node FindNode(string text)
    {
        Node node = root;

        foreach (char ch in text)
        {
            if (!node.Children.TryGetValue(ch, out Node next))
                return null;

            node = next;
        }

        return node;
    }
}
~~~

## 4. Example

Insert:
- `apple`
- `app`
- `apple` again

Then:
- CountWordsEqualTo(`apple`) = 2.
- CountWordsEqualTo(`app`) = 1.
- CountWordsStartingWith(`app`) = 3.

Erase(`apple`) once:
- CountWordsEqualTo(`apple`) = 1.
- CountWordsStartingWith(`app`) = 2.

## 5. Complexity

For a word/prefix of length L:
- Insert: O(L) expected.
- Exact count: O(L) expected.
- Prefix count: O(L) expected.
- Erase: O(L) expected.
- Space: O(total characters) nodes worst case.

## 6. Important distinction

A basic Trie with only `IsWord` cannot answer how many times a word or prefix was inserted. Add `EndCount` and `PassCount` only when the question requires multiplicity or prefix scoring.

## 7. Pitfalls

- Do not delete a path shared by another word.
- Do not decrement counts if the word does not exist.
- Decide whether duplicate insertions are allowed.
- For a set-style Trie, inserting the same word twice should not increase counts unless the problem explicitly asks for a multiset.
