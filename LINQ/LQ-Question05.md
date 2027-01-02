# Question 5 - LINQ

## Can you explain the SOLID design principles and how they relate to writing maintainable code?

SOLID guides the design of contracts and responsibilities around a query. LINQ supplies operators for describing the query. Consider a report of active customers.

| Principle | Design question | Example |
| --- | --- | --- |
| Single Responsibility | Which requirements change together? | Keep eligibility rules separate from CSV formatting. |
| Open/Closed | Which change should leave the reporting algorithm intact? | Supply a new eligibility rule to an existing filter. |
| Liskov Substitution | What must every implementation preserve? | Each data source honors the same inclusion, ordering and failure guarantees. |
| Interface Segregation | What does this caller actually use? | A report reader need not depend on customer deletion. |
| Dependency Inversion | Who defines the dependency? | The reporting policy defines a reading contract that a database adapter satisfies. |

With LINQ to Objects, `Where` takes a delegate. With `IQueryable<T>`, a query provider may need to translate an expression tree. A C# expression that runs locally can fail translation or behave differently at the data source.

Extract boundaries where you can name a real change or client need. Wrapping every operator can obscure a short query. SOLID compliance does not predict database round trips, memory use or execution time. Inspect the resulting query and measure representative workloads.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [LINQ queries](https://learn.microsoft.com/en-us/dotnet/csharp/linq/get-started/introduction-to-linq-queries)
- [Standard query operators](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)
