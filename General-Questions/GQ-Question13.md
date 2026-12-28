# Question 13 - General Questions

## What is an event in C# and how is it different from a delegate?

A delegate value can be passed to another method and invoked by the recipient. An event exposes subscription operations. Code outside the declaring type can subscribe or unsubscribe when accessible but cannot directly invoke or replace the event.

```csharp
#nullable enable
public sealed class Publisher
{
    public event System.Action<string>? Message;
    public void Send(string text) => Message?.Invoke(text);
}
```

For `var p = new Publisher();`, `p.Message += System.Console.WriteLine;` subscribes an overload accepting a string. `p.Send("Ready");` raises the event. Remove the handler with `p.Message -= System.Console.WriteLine;` when finished. A custom event can implement its own storage through `add` and `remove`.

### Official references

- [The `event` keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)
- [How to subscribe to and unsubscribe from events - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
- [Delegates - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/delegates)
