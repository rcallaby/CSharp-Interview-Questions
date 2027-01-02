# Question 10 - LINQ

## Can you explain the Dependency Inversion Principle (DIP) and how it relates to LINQ code?

**Dependency Inversion** puts the required reading contract next to the reporting policy. A data adapter implements it. In a multi-project application the adapter references the policy contract. The application entry point selects the implementation.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

var data = new[] { new Customer("Ada", "London"), new Customer("Sam", "York") };
var report = new Report(new LocalCustomers(data));
Console.WriteLine(report.ForCity("London"));

interface ICustomerNames
{
    IReadOnlyList<string> InCity(string city);
}
sealed class Report(ICustomerNames source)
{
    public string ForCity(string city) => string.Join(", ", source.InCity(city));
}
sealed record Customer(string Name, string City);
sealed class LocalCustomers(Customer[] rows) : ICustomerNames
{
    public IReadOnlyList<string> InCity(string city) =>
        rows.Where(c => c.City == city)
            .Select(c => c.Name)
            .OrderBy(name => name, StringComparer.Ordinal)
            .ToArray();
}
```

Expected output

```text
Ada
```

Constructor injection supplies the dependency. LINQ implements the lookup inside the adapter. A database replacement should agree on case sensitivity, ordering and empty results. It can evaluate the query before its context is disposed. Materializing results costs memory. For large reports design a paging or streaming contract explicitly. Returning `IQueryable<T>` instead would expose provider behavior to the caller.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
- [Dependency injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
- [LINQ queries](https://learn.microsoft.com/en-us/dotnet/csharp/linq/get-started/introduction-to-linq-queries)
- [Standard query operators](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)
