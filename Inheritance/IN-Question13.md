# Question 13 - Inheritance

## Can you discuss the differences between virtual methods and abstract methods in C#, and when each should be used?

A virtual class method supplies a default implementation. An abstract class method has no body and is implicitly virtual. An intermediate abstract class can defer implementation. A concrete descendant needs an implementation for every remaining abstract member.

```csharp
public abstract class Exporter
{
    public virtual string Format() => "text";
    public abstract string Export();
}
public abstract class Structured : Exporter
{
    public abstract override string Format();
}
public class JsonExporter : Structured
{
    public sealed override string Format() => "json";
    public override string Export() => "{}";
}
```

`Structured` makes `Format` abstract again. `JsonExporter` closes that override chain. Since C# 9 on supporting runtimes, an overriding class method may return a more specific reference type. Changing the parameter types creates a different signature.

### Official references

- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
- [The history of C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)
