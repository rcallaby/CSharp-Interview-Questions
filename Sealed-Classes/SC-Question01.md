# Question 1 - Sealed Classes

## What is a sealed class in C# and why is it used?

Seal a class when its contract has no supported subclass extension points. Consumers can still construct it if an accessible constructor exists, implement the same interfaces or wrap an instance.

```csharp
public sealed class Counter
{
    public int Value { get; private set; }
    public void Increment() => Value++;
}
```

The counter is mutable. The modifier prevents subclasses from deriving from it.

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
