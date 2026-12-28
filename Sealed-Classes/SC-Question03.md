# Question 3 - Sealed Classes

## What is the difference between a sealed class and an unsealed class in C#?

An ordinary unsealed class can serve as a base when accessibility and construction permit it. Its ordinary methods are nonvirtual by default. A sealed class cannot have subclasses.

```csharp
public class Message
{
    public string Id() => "message";
    public virtual string Text() => "Hello";
}
public sealed class Welcome : Message
{
    public override string Text() => "Welcome";
}
```

`Welcome` inherits `Id` and overrides `Text`. Removing `sealed` would permit further derivation without making `Id` virtual.

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
