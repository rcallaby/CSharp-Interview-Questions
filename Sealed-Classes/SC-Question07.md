# Question 7 - Sealed Class

## Is it possible for a sealed class in C# to define virtual methods?

A sealed class cannot introduce a new virtual method (CS0549). It can inherit virtual methods and override eligible methods from a base class.

```csharp
public class Document
{
    public virtual string Kind() => "Document";
}
public sealed class Invoice : Document
{
    public override string Kind() => "Invoice";
    // public virtual void Export() { }  // CS0549 if uncommented
}
```

Calling `Kind()` through a `Document` reference to an invoice returns `"Invoice"`.

### Official references

- [Compiler Error CS0549 - C#](https://learn.microsoft.com/en-us/dotnet/csharp/misc/cs0549)
- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
