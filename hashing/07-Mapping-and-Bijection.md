# 07 — Mapping and Bijection Patterns

## 1. Isomorphic Strings — #205
Two strings are isomorphic when each character in the first maps consistently to one character in the second, and no two source characters map to the same target character.

Use two dictionaries:
- source -> target
- target -> source

Checking only one direction is insufficient.

## 2. Word Pattern — #290
Map each pattern character to one word and each word back to one pattern character. This enforces a one-to-one relationship.

## 3. Grouping by a canonical key
Examples:
- Group Anagrams: sorted characters or frequency signature.
- Equal Row and Column Pairs: serialize each row and column consistently.
- Group words by length: use length as a dictionary key.

A canonical key must be identical for objects that belong in the same group.

## 4. Custom key choices
- Primitive key: int, long, char or string.
- Composite key: ValueTuple such as (row, column).
- Sequence key: a stable serialized representation or a custom immutable key with correct equality and hash code.

Do not use an array directly as a dictionary key when you expect element-by-element equality. Arrays normally use reference equality.

## 5. String comparer
~~~csharp
var map = new Dictionary<string, int>(StringComparer.Ordinal);
var caseInsensitive = new Dictionary<string, int>(
    StringComparer.OrdinalIgnoreCase);
~~~

## 6. Common mistakes
- Checking only source -> target.
- Splitting a sentence without considering repeated spaces if input permits them.
- Using ambiguous serialization such as joining integers without a delimiter.
- Assuming two arrays compare equal because they contain the same values.
- Forgetting that a key must remain stable while stored in a hash collection.
