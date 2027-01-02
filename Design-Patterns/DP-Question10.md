# Question 10 - Design Patterns

## How can you use the Facade pattern in C# to simplify a complex system?

A **Facade** offers a focused entry point to a subsystem. It hides the sequence of calls needed for a common task while allowing specialized clients to use lower-level APIs.

```csharp
using System;

var reports = new Reports(new Reader(), new Formatter());
Console.WriteLine(reports.Summary());

sealed class Reader { public int Count() => 3; }
sealed class Formatter { public string Render(int count) => $"Orders: {count}"; }
sealed class Reports(Reader reader, Formatter formatter)
{
    public string Summary() => formatter.Render(reader.Count());
}
```

Expected output

```text
Orders: 3
```

A Facade simplifies a workflow. An Adapter translates an existing API to a required contract. Keep the facade narrow. A single class coordinating every subsystem becomes another source of coupling.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
