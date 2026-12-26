# 13 — C# Bit Manipulation Pitfalls and Edge Cases

## 1. Shift counts in C#
For `int` and `uint`, only the lower 5 bits of the shift count are used. For `long` and `ulong`, only the lower 6 bits are used.

This means shifting a 32-bit integer by 32 behaves like shifting by 0, not like shifting every bit out.

Do not assume `1 << 32` creates a 32-bit-wide mask.

## 2. The sign bit
For a signed 32-bit `int`, bit 31 is the sign bit.
- `1 << 31` is `int.MinValue` (negative).
- Use `1u << 31` when you need the top bit as an unsigned mask.
- For 64-bit masks, use `1UL << bit`.

## 3. Signed vs unsigned right shift
- `int >> k` preserves the sign bit.
- `uint >> k` shifts in zeros.
- `int >>> k` performs an unsigned right shift in C# 11 and later.

If the HackerRank compiler/runtime is older, use `uint` to express logical right-shift behavior.

## 4. NOT operator
`~n` flips all bits of the underlying fixed-width type. For a 32-bit signed integer:
- `~5` is `-6`.
- It is not the same as a positive-width complement such as Number Complement.
For Number Complement, build a mask only up to the highest relevant set bit.

## 5. Overflow and checked context
Bitwise operations work on fixed-width values. Arithmetic used to build masks or values may overflow:
- `1 << bit` can become negative at bit 31.
- `mask << 1` can overflow.
- `-int.MinValue` cannot be represented as an `int`.

Use `uint`/`ulong` for bit-pattern operations when appropriate. Be explicit about casts and the problem's constraints.

## 6. Zero cases
- Zero is not a power of two.
- Popcount of zero is zero.
- Number Complement of zero is one under the common problem definition.
- `x & -x` is zero when x is zero.
- Submask enumeration must stop after processing zero.

## 7. Negative values
Do not assume a non-negative problem when using:
- `1 << bit`
- right shifts
- arithmetic comparisons of masks
- array indexes derived from bit patterns

For a 32-bit bit-count problem that accepts negative values, `uint` preserves all 32 bits.

## 8. Runtime and API compatibility
`System.Numerics.BitOperations` is available in modern .NET. For assessments with an unknown compiler version, manual loops such as Brian Kernighan are portable.

`Dictionary.GetValueOrDefault` and newer syntax may also depend on runtime version. Use `TryGetValue` for broad compatibility.

## 9. Edge-case test checklist
- n = 0
- n = 1
- n = 2
- n = int.MaxValue
- Negative values if allowed
- Bit position 0
- Highest valid bit
- Duplicate values
- Exactly one / exactly two unique values
- Empty or single-element arrays if constraints allow
- Shift count at the type width
- Prefix query beginning at index 0
- Mask enumeration with n = 0

## 10. Debugging strategy
1. Write the number in binary.
2. Mark the bit position from the right, starting at zero.
3. Apply the operator to one bit at a time.
4. Check the signed/unsigned type.
5. Test the highest bit and zero.
6. Verify complexity against the constraints.


## 11. 64-bit results and shifts

Some bitwise problems return a value larger than Int32 even when every input is an int.
- Cast before shifting: (long)value << k, not (long)(value << k).
- Use ulong when treating all 64 bits as an unsigned mask.
- Do not shift a 32-bit value by 32 to create a 64-bit mask.
- Check the maximum result from the constraints before choosing the return type.

## 12. Distinct values versus array occurrences

Some counting problems ask for pairs of distinct values, even when the input array contains duplicates. Build a HashSet<int> first if the problem defines the candidate universe as distinct values. Then check whether pairs are ordered and whether pairing a value with itself is allowed.
