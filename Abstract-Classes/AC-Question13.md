# Question 13 - Abstract Class

## Is it possible in C# that a class inherit from multiple abstract classes?

No. An abstract class occupies the single class base position. Use separate interfaces for additional capabilities.

```csharp
public abstract class Document { public abstract string Title { get; } }
public interface ISave { void Save(); }
public interface IPrint { void Print(); }
public class Memo : Document, ISave, IPrint
{
    public override string Title => "Memo";
    public void Save() { }
    public void Print() { }
}
```

C# 8 default interface members allow some shared behavior on compatible runtimes. They do not supply multiple base constructors or per-instance storage.

### Official references

- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
