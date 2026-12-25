# 02 — Stack Operations and Applications

## 1. Reverse a string
Push each character, then pop all characters into the answer. Time O(n), extra space O(n).

~~~csharp
public string ReverseString(string s)
{
    var stack = new Stack<char>();
    foreach (char ch in s) stack.Push(ch);

    var result = new System.Text.StringBuilder();
    while (stack.Count > 0)
        result.Append(stack.Pop());

    return result.ToString();
}
~~~

## 2. Balanced parentheses
For every opening bracket, push it. For a closing bracket, the stack must be non-empty and its top must be the matching opening bracket. At the end, the stack must be empty.

~~~csharp
public bool IsValid(string s)
{
    var stack = new Stack<char>();
    foreach (char ch in s)
    {
        if (ch == '(' || ch == '[' || ch == '{')
            stack.Push(ch);
        else
        {
            if (stack.Count == 0) return false;
            char top = stack.Pop();
            if ((ch == ')' && top != '(') ||
                (ch == ']' && top != '[') ||
                (ch == '}' && top != '{'))
                return false;
        }
    }
    return stack.Count == 0;
}
~~~

## 3. Min Stack
Store each value together with the minimum at that point, or maintain a second stack of minimums. This allows GetMin in O(1).

## 4. Remove adjacent duplicates
Treat the stack top as the last character retained. If the next character equals the top, pop; otherwise push.

## 5. Evaluate Reverse Polish Notation
When an operator appears, pop right operand first, then left operand. Compute left operator right and push the result. Operand order matters for subtraction and division.

## 6. Undo / backtracking
Push the current state or inverse operation. Pop to undo the most recent action.

## 7. DFS and recursion
A recursive call stack behaves like a stack. An explicit Stack<T> can replace recursion when iterative traversal is preferable.

## 8. Common errors
- Pop before checking Count.
- For subtraction/division, reverse operand order.
- Forget the final stack-size condition for parentheses.
- Treat every character as a bracket when the problem also contains ordinary text.
- Confuse character indices with values when using a stack of indices.
