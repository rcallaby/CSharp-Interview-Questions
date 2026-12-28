# Question 4 - Sealed Classes

## How can you use a sealed class to prevent inheritance in C#?

Declare the class `sealed` to reject attempts to derive from it. If another type needs to use its functionality, store an instance and delegate calls to it.

```csharp
public sealed class Formatter
{
    public string Format(int n) => n.ToString("D3");
}
public class Printer
{
    private readonly Formatter formatter = new Formatter();
    public string Print(int n) => formatter.Format(n);
}
```

`Printer` can use `Formatter` through composition. Declaring `class Printer : Formatter` would fail.

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
