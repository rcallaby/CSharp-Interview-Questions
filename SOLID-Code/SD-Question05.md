# Question 5 - SOLID

## How do you identify duplicated code in C#, and what techniques can be used to remove it?

Look for a business decision that has to be updated in several places. Similar text is a clue. Check change history, tests and the people responsible for the rule before merging implementations.

For example, if checkout and invoicing must use the same free-shipping threshold, extract a shared shipping policy. Add tests just below, at and above the threshold. Replace one use at a time and compare outcomes.

```csharp
using System;

foreach (decimal total in new[] { 49m, 50m, 51m })
    Console.WriteLine(Shipping.Fee(total));

static class Shipping
{
    public static decimal Fee(decimal subtotal) => subtotal >= 50m ? 0m : 5m;
}
```

Expected output

```text
5
0
0
```

A marketing promotion may coincidentally start at 50 but change on a different schedule. Sharing that threshold would couple two policies. DRY addresses duplicated knowledge. SRP asks whose changes a module should absorb. A clone detector cannot decide either question.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
