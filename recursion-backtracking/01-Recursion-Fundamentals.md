# 01 — Recursion Fundamentals

## 1. What is recursion?

A method is recursive when it calls itself on a smaller or simpler problem. Each call handles one part of the work and relies on another call to solve the remaining part.

Every correct recursive method needs four things:

1. **Base case:** the condition that stops further calls.
2. **Progress:** each call moves closer to a base case.
3. **Recursive call:** the smaller or changed subproblem.
4. **Combine/return step:** how the current call uses the result, if a value is returned.

If one of these is missing, the method may not terminate or may return the wrong result.

## 2. First example — print 1 to N

~~~csharp
public void PrintOneToN(int n)
{
    if (n <= 0)
        return;

    PrintOneToN(n - 1);
    Console.WriteLine(n);
}
~~~

For n = 3, the calls go down first: Print(3) → Print(2) → Print(1) → Print(0). The base case returns. Then output happens while calls return: 1, 2, 3.

## 3. Print N to 1

~~~csharp
public void PrintNToOne(int n)
{
    if (n <= 0)
        return;

    Console.WriteLine(n);
    PrintNToOne(n - 1);
}
~~~

The output is 3, 2, 1 because printing occurs before the recursive call.

**Key distinction:** code before recursion runs while going deeper. Code after recursion runs while returning.

## 4. Trace a recursive method

Consider SumToN(3):

~~~csharp
public int SumToN(int n)
{
    if (n == 0)
        return 0;

    return n + SumToN(n - 1);
}
~~~

| Call | Waiting calculation |
|---|---|
| SumToN(3) | 3 + SumToN(2) |
| SumToN(2) | 2 + SumToN(1) |
| SumToN(1) | 1 + SumToN(0) |
| SumToN(0) | returns 0 |

Unwinding: 1 + 0 = 1; 2 + 1 = 3; 3 + 3 = 6.

## 5. Factorial

Mathematical definition: n! = n × (n − 1) × ... × 1, and 0! = 1.

~~~csharp
public long Factorial(int n)
{
    if (n < 0)
        throw new ArgumentOutOfRangeException(nameof(n));

    if (n <= 1)
        return 1;

    return n * Factorial(n - 1);
}
~~~

Time O(n), call-stack space O(n). The result grows quickly; check constraints and numeric overflow. A long is not enough for large factorials.

## 6. Power using recursion

~~~csharp
public long Power(long x, int n)
{
    if (n < 0)
        throw new ArgumentOutOfRangeException(nameof(n));

    if (n == 0)
        return 1;

    return x * Power(x, n - 1);
}
~~~

This basic version takes O(n) time. A faster exponentiation-by-squaring version is:

~~~csharp
public long FastPower(long x, int n)
{
    if (n == 0)
        return 1;

    long half = FastPower(x, n / 2);
    long result = half * half;

    return n % 2 == 0 ? result : result * x;
}
~~~

This takes O(log n) recursive calls. The sample still needs overflow handling for large values.

## 7. Fibonacci and repeated work

~~~csharp
public int Fibonacci(int n)
{
    if (n < 0)
        throw new ArgumentOutOfRangeException(nameof(n));

    if (n <= 1)
        return n;

    return Fibonacci(n - 1) + Fibonacci(n - 2);
}
~~~

This direct version is exponential because the same Fibonacci values are calculated repeatedly. Recursion is clear here, but it is not efficient for large n. Use memoization or iterative DP.

## 8. What is the call stack?

Each method call gets its own stack frame containing its parameters, local variables and return location. A new frame is pushed when a method is called. It is removed when that method returns.

The last call made is the first one to return: Last In, First Out (LIFO).

For a chain of n calls:
- Number of calls: O(n).
- Maximum active stack frames: O(n).
- Work per call may be O(1), giving O(n) time.

Do not confuse total number of calls with maximum recursion depth.

## 9. Types of recursion

- **Direct recursion:** a method calls itself.
- **Indirect recursion:** method A calls B, and B eventually calls A.
- **Linear recursion:** each call makes at most one recursive call.
- **Multiple recursion:** a call makes two or more recursive calls, as in Fibonacci.
- **Head recursion:** recursive call occurs before most work.
- **Tail recursion:** recursive call is the final operation.

C# does not guarantee tail-call optimization in the way a learner should rely on. Do not assume a deep tail-recursive method will avoid stack growth.

## 10. Recursion vs iteration

| Recursion | Iteration |
|---|---|
| Uses method calls and stack frames | Uses loops |
| Often natural for trees and decisions | Often uses less stack memory |
| Can make state transitions easy to express | Often easier to control memory and depth |
| Deep calls may cause stack overflow | No recursive call-stack growth |

Neither is always superior. Choose the clearest correct approach that fits constraints.

## 11. How to design a recursive method

Ask these questions in order:

1. What does one call mean?
2. What is the smallest valid input?
3. What result should the base case return?
4. How can the current input become smaller?
5. What does the recursive call return?
6. How do I combine that result with current work?

Do not start by writing recursive calls randomly. Define the meaning of the function first.

## 12. Correctness by induction

A useful way to reason about correctness:

- **Base:** show the method works for the smallest input.
- **Inductive assumption:** assume it works for a smaller input.
- **Step:** show the current call uses the smaller correct result to produce the correct answer.

This is the reasoning behind many recursive proofs.

## 13. Common mistakes

- Base case does not cover the smallest valid input.
- Recursive call does not change the state.
- Moving the print or update before/after recursion changes the order.
- Using int when multiplication or sums may overflow.
- Forgetting that local variables belong to separate calls.
- Assuming every recursive algorithm is exponential.
- Ignoring stack depth.

## 14. Practice before moving on

Implement without looking:
1. Print 1 to N.
2. Print N to 1.
3. Sum 1 to N.
4. Factorial.
5. Power.
6. Sum an array from an index.
7. Reverse a string using two pointers.
8. Fibonacci, then explain why the naive version is slow.

For every method, state its base case, progress rule, time complexity and maximum stack depth.
