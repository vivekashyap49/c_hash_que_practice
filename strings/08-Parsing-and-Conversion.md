# 08 — String Parsing and Conversion

Parsing problems require careful handling of signs, spaces, digits and overflow.

## 1. String to Integer (atoi) — #8
Typical rules:
1. Ignore leading spaces.
2. Read optional + or -.
3. Read consecutive ASCII digits.
4. Stop at the first non-digit.
5. Return zero if no digit was read.
6. Clamp to Int32 range.

Do not use int.Parse for atoi; the input may contain invalid characters or overflow.

## 2. Add Strings — #415
Add non-negative integer strings from right to left. Append sum % 10, carry sum / 10, then reverse the result. No BigInteger is needed.

## 3. Multiply Strings — #43
Use grade-school multiplication. m-digit and n-digit inputs produce at most m+n digits. Store intermediate sums in an int array.

## 4. Roman to Integer — #13
If a smaller symbol precedes a larger symbol, subtract it; otherwise add it.

## 5. Integer to Roman — #12
Use descending value-symbol pairs, including IV, IX, XL, XC, CD and CM.

## 6. Decode String — #394
For input like 3[a2[c]]:
- Stack one stores repeat counts.
- Stack two stores previous StringBuilder states.
- On ], repeat the current segment and append it to the previous segment.

## 7. Compare Version Numbers — #165
Compare numeric sections separated by dots. Leading zeroes do not change numeric value. Avoid int parsing if a section can exceed the integer range.

## 8. Parsing checklist
- Are spaces allowed?
- Is a sign allowed?
- Are leading zeroes allowed?
- What happens on overflow?
- Does parsing stop at the first invalid character?
- Is input guaranteed to contain only ASCII digits?
- What is the required return type?
