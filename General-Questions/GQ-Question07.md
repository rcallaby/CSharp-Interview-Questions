# Question 7 - General Questions

## Can you explain the difference between an abstract class and an interface in C#?

| Capability | Abstract class | Interface |
| --- | --- | --- |
| Inheritance | One direct class base | Can inherit multiple interfaces |
| State | Instance and static fields | Static fields only |
| Initialization | Instance and static constructors | No instance constructors |
| Behavior | Abstract and implemented members | Required members and, since C# 8, default implementations |
| Access | Class accessibility rules | Public contracts and explicitly scoped members such as private helpers |

For example, an abstract document owns a title and a separate contract supplies printing behavior.

```csharp
public abstract class Document
{
    protected Document(string title) => Title = title;
    public string Title { get; }
}
public interface IPrintable
{
    string Title { get; }
    public void Print() => System.Console.WriteLine(Title);
}
public sealed class Memo : Document, IPrintable
{
    public Memo() : base("Minutes") { }
}
```

On a runtime supporting default interface members, `IPrintable item = new Memo();` followed by `item.Print()` prints `Minutes`. The inherited property satisfies the contract. Calling `new Memo().Print()` directly fails because the default implementation belongs to the interface.

### Official references

- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [Explicit Interface Implementation - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces/explicit-interface-implementation)
- [The history of C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)
- [Safely update interfaces using default interface methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)
