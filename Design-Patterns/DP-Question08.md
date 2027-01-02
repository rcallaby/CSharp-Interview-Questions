# Question 8 - Design Patterns

## Can you explain the use of the builder pattern for constructing complex objects?

A **Builder** separates construction steps from the finished product. A director can package a common sequence of steps. Here the builder collects choices and produces a fresh snapshot each time.

```csharp
using System;
using System.Collections.Generic;

var builder = new SandwichBuilder();
var first = builder.Add("cheese").Build();
var second = builder.Add("tomato").Build();
Console.WriteLine(first.Filling);
Console.WriteLine(second.Filling);

sealed record Sandwich(string Filling);
sealed class SandwichBuilder
{
    private readonly List<string> fillings = new();
    public SandwichBuilder Add(string item)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(item);
        fillings.Add(item);
        return this;
    }
    public Sandwich Build()
    {
        if (fillings.Count == 0) throw new InvalidOperationException();
        return new Sandwich(string.Join(", ", fillings));
    }
}
```

Expected output

```text
cheese
cheese, tomato
```

This builder retains choices. The first product contains an immutable string and cannot change as the builder evolves. Document reuse or reset behavior. For a small set of required inputs, a constructor usually communicates the contract better.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
