# Question 6 - Inheritance

## How can you use the "base" keyword in C# to call the base class constructor?

Write `: base(arguments)` after the constructor parameter list and before its body. The base constructor body runs before the derived constructor body.

```csharp
public class Item
{
    public string Name { get; }
    protected Item(string name) => Name = name;
}
public class Book : Item
{
    public Book(string title) : base(title) { }
}
```

Without an explicit initializer, an ordinary derived class constructor implicitly calls `base()`. Here that would fail because `Item` requires a name.

### Official references

- [The base keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)
- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
