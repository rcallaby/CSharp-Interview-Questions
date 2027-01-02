# Question 21 - Design Patterns

## How can .NET 9 and C# 13 affect the implementation of design patterns?

A new runtime can change the tools used to implement a pattern. For example, .NET 9 introduced `System.Threading.Lock`. C# 13 recognizes this exact static type in a `lock` statement. A synchronized **Decorator** can use it to serialize calls to an existing counter.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

ICounter counter = new Synchronized(new Counter());
Parallel.For(0, 1000, _ => counter.Increment());
Console.WriteLine(counter.Value);

interface ICounter { void Increment(); int Value { get; } }
sealed class Counter : ICounter
{
    public int Value { get; private set; }
    public void Increment() => Value++;
}
sealed class Synchronized(ICounter inner) : ICounter
{
    private readonly Lock gate = new();
    public void Increment() { lock (gate) inner.Increment(); }
    public int Value { get { lock (gate) return inner.Value; } }
}
```

Expected output

```text
1000
```

All callers must share the wrapper. Bypassing it or wrapping the same counter with different locks loses the guarantee. A lock around each call does not make a sequence of calls atomic. Contention can reduce throughput.

Another example is cache-aside. The `Microsoft.Extensions.Caching.Hybrid` package supplies `HybridCache.GetOrCreateAsync`. A secondary distributed cache is optional. Expiration, invalidation and acceptable staleness remain application decisions. Using the minimal hosting model for dependency injection predates .NET 9. Neither shorter registration syntax nor runtime changes establish a speedup for a particular workload.

### References

- [C# lock statement](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock)
- [HybridCache](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)
- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
