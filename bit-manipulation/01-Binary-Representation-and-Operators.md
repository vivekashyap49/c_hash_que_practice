# 01 — Binary Representation and Bitwise Operators in C#

## 1. What is bit manipulation?
Every integer is stored as a pattern of bits. Bit manipulation directly checks or changes those bits using operators such as AND, OR, XOR, NOT and shifts.

A bit is either 0 or 1. In an 8-bit example:
- Decimal 5 = binary 00000101
- Decimal 6 = binary 00000110
- Decimal 7 = binary 00000111

Bit positions are numbered from 0 at the right (least significant bit).

## 2. Bitwise operators

Let a = 5 (0101) and b = 3 (0011).

| Operator | C# | Result in binary | Decimal |
|---|---|---|---:|
| AND | `a & b` | 0001 | 1 |
| OR | `a | b` | 0111 | 7 |
| XOR | `a ^ b` | 0110 | 6 |
| NOT | `~a` | bitwise complement | -6 for signed int |
| Left shift | `a << 1` | 1010 | 10 |
| Right shift | `a >> 1` | 0010 | 2 for positive a |

### AND (&)
A result bit is 1 only when both corresponding input bits are 1.
- `x & 1` checks the least significant bit.
- `x & (1 << i)` checks bit i.
- `x & (x - 1)` clears the lowest set bit.

### OR (|)
A result bit is 1 when either input bit is 1.
- `x | (1 << i)` sets bit i.

### XOR (^)
A result bit is 1 when the two corresponding bits differ.
- `x ^ x = 0`
- `x ^ 0 = x`
- XOR is commutative and associative.
- `a ^ b ^ a = b`

### NOT (~)
Flips every bit in the fixed-width representation. In C#, `int` is a signed 32-bit two's-complement value, so `~5` equals `-6`.

### Shifts
- `x << k`: shift bits left by k positions; zeros enter from the right.
- `x >> k`: arithmetic right shift for signed integers; sign bit is replicated.
- `uint` and `ulong` right shifts are logical: zeros enter from the left.
- C# 11+ also supports the unsigned right-shift operator `>>>` for integral types.

## 3. Signed vs unsigned types

| C# type | Width | Range |
|---|---:|---|
| `byte` | 8 | 0 to 255 |
| `sbyte` | 8 | -128 to 127 |
| `short` | 16 | -32,768 to 32,767 |
| `ushort` | 16 | 0 to 65,535 |
| `int` | 32 | -2³¹ to 2³¹-1 |
| `uint` | 32 | 0 to 2³²-1 |
| `long` | 64 | -2⁶³ to 2⁶³-1 |
| `ulong` | 64 | 0 to 2⁶⁴-1 |

Use `uint` when the problem asks about all 32 bits as an unsigned pattern, such as Reverse Bits or Number of 1 Bits.

## 4. Convert an integer to binary for debugging
~~~csharp
string binary = Convert.ToString(13, 2); // "1101"
string padded = Convert.ToString(13, 2).PadLeft(8, '0'); // "00001101"
~~~
`Convert.ToString(int, 2)` displays a signed value's two's-complement representation for negative numbers. For unsigned values, use an appropriate helper for the target runtime.

## 5. Important binary identities
- `x & 0 = 0`
- `x & allOnes = x`
- `x | 0 = x`
- `x | allOnes = allOnes`
- `x ^ 0 = x`
- `x ^ x = 0`
- `~~x = x`
- `x & (x - 1)` removes the lowest set bit for positive x.
- `x & -x` isolates the lowest set bit in two's-complement arithmetic.

## 6. When is bit manipulation useful?
- A number is represented by a fixed set of flags.
- You need parity or the number of set bits.
- Every value occurs twice except one.
- You need to represent a small subset as a mask.
- You need fast membership checks for a small universe.
- XOR or prefix XOR simplifies a range/subarray problem.

## 7. Quick practice
1. Write 9 in 8-bit binary.
2. Evaluate 6 & 3.
3. Evaluate 6 | 3.
4. Evaluate 6 ^ 3.
5. What does `n & 1` tell you?
6. Why is `~5` equal to -6 for a C# `int`?
7. What is the difference between `int >> 1` and `uint >> 1` for a value with the top bit set?
