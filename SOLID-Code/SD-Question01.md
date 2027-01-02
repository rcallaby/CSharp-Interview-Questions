# Question 1 - SOLID

## Can you explain the Single Responsibility Principle in your own words, and how it applies to C# code?

**Single Responsibility** asks which stakeholder or policy gives a module a reason to change. A module may contain several operations that enforce the same policy. Counting methods is a poor test.

Suppose finance determines invoice totals and the communications team controls the layout. Keep the calculation independent of the presentation.

```csharp
using System;
using System.Globalization;

var total = InvoicePolicy.Total(100m, 10m);
Console.WriteLine(InvoiceText.Render(total));

static class InvoicePolicy
{
    public static decimal Total(decimal subtotal, decimal discount)
    {
        if (discount < 0 || discount > subtotal)
            throw new ArgumentOutOfRangeException(nameof(discount));
        return subtotal - discount;
    }
}
static class InvoiceText
{
    public static string Render(decimal amount) =>
        "Due: " + amount.ToString("F2", CultureInfo.InvariantCulture);
}
```

Expected output

```text
Due: 90.00
```

A layout change should leave the discount rules alone. Splitting every arithmetic step into a separate class scatters a cohesive policy. Look at which changes actually occur together.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
