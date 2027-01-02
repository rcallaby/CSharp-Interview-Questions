# Question 7 - LINQ

## Can you demonstrate the use of LINQ to implement the Open-Closed Principle (OCP)?

Use **Open/Closed** to protect the aggregation from one anticipated change, the addition of a new shape. Each shape supplies its area. LINQ combines the results.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

IShape[] shapes = { new Rectangle(3, 4), new Square(2) };
Console.WriteLine(TotalArea(shapes));

static decimal TotalArea(IEnumerable<IShape> source) => source.Sum(s => s.Area);

interface IShape { decimal Area { get; } }
sealed record Rectangle(decimal Width, decimal Height) : IShape
{
    public decimal Area => Width * Height;
}
sealed record Square(decimal Side) : IShape
{
    public decimal Area => Side * Side;
}
```

Expected output

```text
16
```

Assume valid dimensions in common units. `Square` is an independent implementation. Adding it changes the input and tests while `TotalArea` stays fixed. Polymorphism creates the extension point. `Sum` performs the aggregation. A database provider may not translate these computed properties. Keep a simple formula if there is only one shape.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [LINQ queries](https://learn.microsoft.com/en-us/dotnet/csharp/linq/get-started/introduction-to-linq-queries)
- [Standard query operators](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)
