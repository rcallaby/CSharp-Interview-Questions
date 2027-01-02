# Question 6 - LINQ

## How does the Single Responsibility Principle (SRP) apply to LINQ code?

A query can filter, order and project data for one reporting policy. **SRP** asks whether independent requirements, such as invoice eligibility and display formatting, are tangled together. It does not prescribe one method per LINQ operator.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

var rows = new[] { new Invoice(3, false), new Invoice(1, false), new Invoice(2, true) };
int[] ids = UnpaidIds(rows).ToArray();
Console.WriteLine(string.Join(", ", ids));

static IEnumerable<int> UnpaidIds(IEnumerable<Invoice> invoices) =>
    invoices.Where(i => !i.Paid).OrderBy(i => i.Id).Select(i => i.Id);

sealed record Invoice(int Id, bool Paid);
```

Expected output

```text
1, 3
```

The query defines the report contents. The caller chooses presentation and materializes one snapshot. Here sorting buffers input and `ToArray` stores results. Deferred work can throw during enumeration. Handle failures where recovery is possible. For a single pass over a large source, avoid needless materialization.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [LINQ queries](https://learn.microsoft.com/en-us/dotnet/csharp/linq/get-started/introduction-to-linq-queries)
- [Standard query operators](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)
