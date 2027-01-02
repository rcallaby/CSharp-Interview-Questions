# Question 2 - SOLID

## How would you refactor C# code that is tightly coupled between multiple classes?

First identify a change that propagates unnecessarily. If a shipping rule constructs a database client just to look up a fee, a database change can disturb the pricing logic.

1. Capture the current behavior in tests, including missing data and failure cases.
2. Define what the pricing policy needs in business terms.
3. Supply that capability where the application is assembled.
4. Replace one caller at a time, comparing behavior before removing the old path.

For a single lookup a delegate may be enough.

```csharp
using System;

var quote = new Quote(zone => zone == "local" ? 2m : 5m);
Console.WriteLine(quote.Total(10m, "local"));

sealed class Quote(Func<string, decimal> feeFor)
{
    public decimal Total(decimal goods, string zone) => goods + feeFor(zone);
}
```

Expected output

```text
12
```

The caller supplies the lookup by constructor injection. Dependency inversion concerns which side defines the contract. If a dependency is stable and inexpensive, wrapping it solely to increase the interface count adds maintenance work.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
- [Dependency injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
