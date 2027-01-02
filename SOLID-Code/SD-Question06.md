# Question 6 - SOLID

## Can you explain the Open-Closed Principle in C#, and provide an example of how it can be implemented in code?

**Open/Closed** protects a stable part of a system from edits when a specific kind of variation is added. Here the stable operation prints area. The anticipated variation is a new shape.

```csharp
using System;

PrintArea(new Rectangle(3, 4));
PrintArea(new Triangle(3, 4));

static void PrintArea(IShape shape) => Console.WriteLine(shape.Area);

interface IShape { decimal Area { get; } }
sealed record Rectangle(decimal Width, decimal Height) : IShape
{
    public decimal Area => Width * Height;
}
sealed record Triangle(decimal Base, decimal Height) : IShape
{
    public decimal Area => Base * Height / 2m;
}
```

Expected output

```text
12
6
```

Assume valid positive dimensions in consistent units. Adding the triangle leaves `PrintArea` unchanged. Construction, selection and tests still change. If the set of shapes is fixed and new operations are frequent, a switch or Visitor might be simpler. The interface is the extension mechanism. The stable client is the design outcome.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
