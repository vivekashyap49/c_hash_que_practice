# 01 — Recursion Fundamentals

## 1. What is recursion?
A method is recursive when it calls itself on a smaller or simpler input until it reaches a base case.

Every correct recursive method needs:
- A base case that stops recursion.
- Progress toward that base case.
- A recursive call with a smaller or changed state.
- A return/combination step when the method returns a value.

## 2. Basic example — print 1 to N
~~~csharp
public void PrintOneToN(int n)
{
    if (n <= 0) return;
    PrintOneToN(n - 1);
    Console.WriteLine(n);
}
~~~
This prints in ascending order because the output happens while calls return.

## 3. Print N to 1
~~~csharp
public void PrintNToOne(int n)
{
    if (n <= 0) return;
    Console.WriteLine(n);
    PrintNToOne(n - 1);
}
~~~

## 4. Factorial
n! = n × (n-1) × ... × 1, with 0! = 1.
~~~csharp
public long Factorial(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n <= 1) return 1;
    return n * Factorial(n - 1);
}
~~~
Use a suitable numeric type and check the problem's constraints; factorial grows quickly.

## 5. Sum of first N natural numbers
~~~csharp
public int SumToN(int n)
{
    if (n <= 0) return 0;
    return n + SumToN(n - 1);
}
~~~

## 6. Fibonacci
~~~csharp
public int Fibonacci(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n <= 1) return n;
    return Fibonacci(n - 1) + Fibonacci(n - 2);
}
~~~
This direct version is exponential, approximately O(2^n). Use memoization or iterative DP for larger n.

## 7. Recursion vs iteration
| Recursion | Iteration |
|---|---|
| Uses method call stack | Uses loops |
| Often expresses divide-and-conquer naturally | Often uses less call-stack memory |
| Can be concise for trees/backtracking | Often easier to bound memory |
| Deep recursion can overflow stack | No recursive call-stack growth |

## 8. Call stack
Each recursive call has its own local variables and parameters. Calls return in last-in, first-out order.

## 9. Two placements of work
- Before recursive call: work happens while going deeper.
- After recursive call: work happens while returning.

Example: print before the call gives descending order; print after gives ascending order.

## 10. Must-remember rules
- Define the base case first.
- Make progress on every recursive call.
- Do not change shared state unless you know how to restore it.
- Trace a tiny input manually.
- Check recursion depth constraints.
