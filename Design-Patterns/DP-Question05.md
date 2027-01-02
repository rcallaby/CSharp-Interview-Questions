# Question 5 - Design Patterns

## Can you please tell me what is the Observer Pattern in C# and how does it work?

**Observer** lets a publisher announce a change to subscribers without naming their concrete types. A C# event is one way to implement the subscription boundary.

```csharp
using System;

var meter = new Meter();
Action<int> display = n => Console.WriteLine(n);
meter.Changed += display;
meter.Set(7);
meter.Set(7);
meter.Changed -= display;
meter.Set(8);

sealed class Meter
{
    private int value;
    public event Action<int>? Changed;
    public void Set(int next)
    {
        if (next == value) return;
        value = next;
        Changed?.Invoke(next);
    }
}
```

Expected output

```text
7
```

Only a changed reading raises the event. Direct invocation is synchronous. A slow subscriber delays the caller and an uncaught exception prevents later handlers from running. Remove subscriptions when their lifetime ends. For one required response, a direct call is easier to trace.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
- [Observer in .NET](https://learn.microsoft.com/en-us/dotnet/standard/events/observer-design-pattern)
