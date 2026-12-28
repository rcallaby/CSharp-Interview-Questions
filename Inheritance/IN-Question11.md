# Question 11 - Inheritance

## What is the purpose of the base keyword in C#, and how is it used in inheritance?

`base` selects a constructor in an initializer or accesses an accessible base member from an instance context. A direct `base.Format()` call bypasses virtual dispatch for that call.

```csharp
public class Message
{
    private readonly string text;
    public Message(string text) => this.text = text;
    public virtual string Format() => text;
}
public class Warning : Message
{
    public Warning(string text) : base(text) { }
    public override string Format() => "Warning: " + base.Format();
}
```

Casting `this` to `Message` and calling `Format()` would still dispatch virtually and could recurse. An abstract base method has no implementation to call.

### Official references

- [The base keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
