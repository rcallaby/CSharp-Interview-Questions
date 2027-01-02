# Question 8 - LINQ

## How does the Liskov Substitution Principle (LSP) apply to LINQ code?

**Liskov Substitution** requires implementations to preserve the observable contract that clients rely on. Different data can legitimately yield different answers. Suppose an invoice source promises every open invoice ID exactly once in ascending order.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

IInvoiceSource source = new InMemory(new[] { 3, 1, 3 });
Console.WriteLine(string.Join(", ", source.OpenIds()));

interface IInvoiceSource { IEnumerable<int> OpenIds(); }
sealed class InMemory(int[] openIds) : IInvoiceSource
{
    public IEnumerable<int> OpenIds() => openIds.Distinct().OrderBy(id => id);
}
```

Expected output

```text
1, 3
```

A replacement returning `3, 1, 3` for the same input would violate this contract even though the return type matches. Test each provider with the same fixtures, including empty input and duplicates. `IEnumerable<T>` alone promises neither sort order nor repeatable snapshots. Require those properties only when needed. `IQueryable<T>` providers can differ in supported translations.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [LINQ queries](https://learn.microsoft.com/en-us/dotnet/csharp/linq/get-started/introduction-to-linq-queries)
- [Standard query operators](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)
