# Question 2 - Events

## Can you give an example of how to declare and raise an event in C#?

Declare the event on the publisher and raise it when the state actually changes.

```csharp
#nullable enable
using System;
public sealed class Switch
{
    public bool IsOn { get; private set; }
    public event EventHandler? Changed;
    public void TurnOn()
    {
        if (IsOn) return;
        IsOn = true;
        Changed?.Invoke(this, EventArgs.Empty);
    }
}
public static class Program
{
    public static void Main()
    {
        var device = new Switch();
        EventHandler log = (sender, args) => Console.WriteLine("On");
        device.Changed += log;
        device.TurnOn();
        device.TurnOn();
        device.Changed -= log;
    }
}
```

This prints `On` once. The second call makes no change. With no subscribers, conditional invocation does nothing.

### Official references

- [The `event` keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)
- [How to subscribe to and unsubscribe from events - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
