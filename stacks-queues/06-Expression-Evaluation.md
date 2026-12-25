# 06 — Expression Evaluation

## 1. Infix, postfix and prefix
- Infix: 2 + 3.
- Postfix / Reverse Polish: 2 3 +.
- Prefix: + 2 3.

Postfix evaluation is straightforward with a stack.

## 2. Evaluate Reverse Polish Notation — LC 150
For an operator, pop right operand first and then left operand.

~~~csharp
public int EvalRPN(string[] tokens)
{
    var stack = new Stack<int>();

    foreach (string token in tokens)
    {
        if (token == "+" || token == "-" ||
            token == "*" || token == "/")
        {
            int right = stack.Pop();
            int left = stack.Pop();

            switch (token)
            {
                case "+": stack.Push(left + right); break;
                case "-": stack.Push(left - right); break;
                case "*": stack.Push(left * right); break;
                case "/": stack.Push(left / right); break;
            }
        }
        else
        {
            stack.Push(int.Parse(token));
        }
    }

    return stack.Pop();
}
~~~
C# integer division truncates toward zero. The problem guarantees valid tokens and no division by zero.

## 3. Parentheses matching
Push opening delimiters. On a closing delimiter, verify and pop the matching opener. At end, no opener should remain.

## 4. Decode String — LC 394
For nested repetition, store the previous string and repeat count when encountering '['. On ']', pop the previous context and append the repeated current segment.

## 5. Simplify Path — LC 71
Split path by '/', ignore empty segments and '.', pop for '..' when possible, and push normal directory names. Join with '/' and prefix root.

## 6. Operator precedence
For full infix evaluation, an operator stack usually holds operators while an operand stack holds values. Before pushing an operator, process operators with higher precedence (and equal precedence for left-associative operators).

## 7. Integer parsing and overflow
Read constraints. Use long if intermediate results can exceed int range. Validate token formats only if the problem does not guarantee valid input.

## 8. Common mistakes
- Reverse operand order for subtraction and division.
- Forget nested brackets.
- Treat unary minus as binary subtraction unless the input format defines it.
- Ignore integer division semantics.
- Pop an empty stack on malformed input if validation is required.
