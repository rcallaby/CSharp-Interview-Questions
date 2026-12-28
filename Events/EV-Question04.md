# Question 4 - Events

## How can you subscribe and unsubscribe to an event in C#?

For a field-like event, add a handler with `+=` and remove it with `-=`. Keep a delegate if you plan to remove a lambda. In a method with an accessible `publisher.Changed` event of type `System.EventHandler`, use the following pattern.

```csharp
System.EventHandler log = (sender, args) => System.Console.WriteLine("Changed");
publisher.Changed += log;
try
{
    publisher.Run();
}
finally
{
    publisher.Changed -= log;
}
```

Assume `Run()` performs the observed work. A fresh lambda with the same text is unreliable for removal. If the same handler was added twice, one removal leaves one subscription. An invocation already in progress may have captured the previous list.

### Official references

- [How to subscribe to and unsubscribe from events - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
- [Delegates - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/delegates)
- [Delegate.Remove(Delegate, Delegate) Method (System)](https://learn.microsoft.com/en-us/dotnet/api/system.delegate.remove)
