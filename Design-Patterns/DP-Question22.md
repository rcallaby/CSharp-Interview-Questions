# Question 22 - Design Patterns

## How would you use design patterns to create a shopping cart?

Use **Strategy** for a replaceable discount, **Decorator** for optional charges and **Observer** for a view that follows changes. The same cart backs both the notification and the decorated price.

```csharp
using System;
using System.Globalization;

var cart = new Cart(subtotal => decimal.Round(subtotal * 0.90m, 2));
IPrice checkout = new GiftWrap(cart);
void Display() => Console.WriteLine(checkout.Total.ToString("F2", CultureInfo.InvariantCulture));
cart.Changed += Display;
cart.Add(20m);
cart.Add(10m);
cart.Changed -= Display;

interface IPrice { decimal Total { get; } }
sealed class Cart(Func<decimal, decimal> discount) : IPrice
{
    private decimal subtotal;
    public event Action? Changed;
    public void Add(decimal price)
    {
        if (price < 0) throw new ArgumentOutOfRangeException(nameof(price));
        subtotal += price;
        Changed?.Invoke();
    }
    public decimal Total => discount(subtotal);
}
sealed record GiftWrap(IPrice Inner) : IPrice
{
    public decimal Total => Inner.Total + 2m;
}
```

Expected output

```text
20.00
29.00
```

The strategy returns the discounted subtotal. Gift wrapping adds a flat 2 after discount. This assumes one currency, a pure discount function and no taxes. Notification is synchronous and happens after mutation. For fixed pricing and one caller, a single pricing function may be enough.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
- [Observer in .NET](https://learn.microsoft.com/en-us/dotnet/standard/events/observer-design-pattern)
