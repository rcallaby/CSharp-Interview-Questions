# Question 3 - SOLID

## How do you avoid Primitive Obsession when designing C# classes, and what are the benefits of doing so?

**Primitive obsession** describes a domain concept whose meaning and rules keep getting reconstructed from raw values. A value object can put the rules in one place. This is a modeling technique, separate from the five SOLID principles.

```csharp
using System;

var amount = new Money(20m, "USD") + new Money(5m, "USD");
Console.WriteLine($"{amount.Amount} {amount.Currency}");

sealed record Money
{
    public decimal Amount { get; }
    public string Currency { get; }
    public Money(decimal amount, string currency)
    {
        if (currency is not ("USD" or "EUR"))
            throw new ArgumentException("Unsupported currency", nameof(currency));
        Amount = amount;
        Currency = currency;
    }
    public static Money operator +(Money a, Money b) =>
        a.Currency == b.Currency
            ? new Money(a.Amount + b.Amount, a.Currency)
            : throw new InvalidOperationException("Convert currencies first");
}
```

Expected output

```text
25 USD
```

The model permits negative amounts and only two currencies. It prevents accidental addition across currencies. Exchange rates and rounding need separate policy decisions. A value object also adds mapping work at storage and API boundaries. Keep a primitive when it already expresses everything the caller needs.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
