# Question 1 - Abstract Classes

## What is an abstract class in C#, and how does it differ from an interface?

A class has one direct class base at most. It can implement several interfaces. An abstract base can store per-object state and require constructor arguments. An interface can declare instance behavior and static members, including static fields, but cannot store instance fields.

```csharp
public interface ILabel
{
    string Name { get; }
    public string Display() => "[" + Name + "]";
}
public abstract class Product : ILabel
{
    protected Product(string name) => Name = name;
    public string Name { get; }
    public abstract decimal Price { get; }
}
public sealed class Book : Product
{
    public Book() : base("Guide") { }
    public override decimal Price => 12m;
}
```

With C# 8 and a supporting runtime, `ILabel label = new Book();` followed by `label.Display()` returns `"[Guide]"`. A `Book` variable does not acquire a callable `Display` member from the interface alone.

### Official references

- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
- [The history of C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)
- [Safely update interfaces using default interface methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)
