# Question 19 - Design Patterns

## What is the Interpreter pattern in C# and how is it used for language interpretation?

**Interpreter** represents the rules of a small language with expression objects. A literal evaluates to itself. An addition or subtraction evaluates its children and combines their results. The example builds the expression tree for `(1 + 2) - (3 + 4)` directly.

```csharp
using System;

Expr expression = new Subtract(
    new Add(new Number(1), new Number(2)),
    new Add(new Number(3), new Number(4)));
Console.WriteLine(expression.Evaluate());

abstract record Expr { public abstract int Evaluate(); }
record Number(int Value) : Expr
{
    public override int Evaluate() => Value;
}
record Add(Expr A, Expr B) : Expr
{
    public override int Evaluate() => checked(A.Evaluate() + B.Evaluate());
}
record Subtract(Expr A, Expr B) : Expr
{
    public override int Evaluate() => checked(A.Evaluate() - B.Evaluate());
}
```

Expected output

```text
-4
```

Parsing text, checking syntax and enforcing precedence are separate tasks. A growing grammar may justify a parser library. Bound input size and nesting depth before evaluating externally supplied trees.

### References

- [Interpreter in C#](https://www.dofactory.com/net/interpreter-design-pattern)
