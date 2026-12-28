# Question 8 - Generic Types

## Can you explain the concept of type constraints in C#?

Use `where` to give a generic implementation access to required members. With C# 11 and .NET 7 or later a contract can also require a static operation.

```csharp
public interface ICreate<TSelf> where TSelf : ICreate<TSelf>
{
    static abstract TSelf Create();
}
public sealed class Ticket : ICreate<Ticket>
{
    public static Ticket Create() => new Ticket();
}
public static class Factory
{
    public static T Make<T>() where T : ICreate<T> => T.Create();
}
```

`Factory.Make<Ticket>()` calls the static factory through the constrained type parameter. A `new()` constraint would only enable parameterless construction. It would not promise a `Create` method.

### Official references

- [Constraints on type parameters - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
- [The history of C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)
- [Generic math - .NET](https://learn.microsoft.com/en-us/dotnet/standard/generics/math)
