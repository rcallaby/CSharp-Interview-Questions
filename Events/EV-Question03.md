# Question 3 - Events

## What is a delegate in C# and how is it related to events?

A delegate type specifies the call signature. A delegate value can refer to one or more compatible methods and their targets. An event uses a delegate type to constrain subscriptions.

```csharp
public class Screen
{
    public void Refresh(object? sender, System.EventArgs args) =>
        System.Console.WriteLine("Refresh");
}
```

In a nullable-enabled project, `System.EventHandler handler = new Screen().Refresh;` creates a delegate bound to one screen. A publisher declaring `event System.EventHandler? Changed` can accept that handler. The subscriber cannot invoke `Changed` directly.

### Official references

- [Delegates - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/delegates)
- [The `event` keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)
- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
