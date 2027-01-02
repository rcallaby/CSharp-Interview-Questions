# Question 11 - Design Patterns

## How does the Adapter pattern integrate an existing API with a C# client?

An **Adapter** translates the interface a client expects into calls understood by an existing component. Translation can include units and error semantics.

```csharp
using System;

IPayment payment = new PaymentAdapter(new LegacyGateway());
Console.WriteLine(payment.Charge(12.34m));

interface IPayment { string Charge(decimal dollars); }
sealed class LegacyGateway
{
    public string Pay(int cents) => $"Received {cents} cents";
}
sealed class PaymentAdapter(LegacyGateway gateway) : IPayment
{
    public string Charge(decimal dollars)
    {
        if (dollars <= 0 || decimal.Round(dollars, 2) != dollars)
            throw new ArgumentOutOfRangeException(nameof(dollars));
        return gateway.Pay(checked((int)(dollars * 100m)));
    }
}
```

Expected output

```text
Received 1234 cents
```

This simulated gateway assumes a single two-decimal currency and rejects fractional cents. Do not silently round or pretend the provider offers guarantees it cannot meet. If both sides already agree, an adapter adds little.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
