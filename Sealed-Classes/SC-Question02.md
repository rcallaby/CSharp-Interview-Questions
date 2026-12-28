# Question 2 - Sealed Classes

## Can you give an example of how to declare a sealed class in C#?

Place `sealed` before `class`. A sealed type can implement interfaces and derive from an unsealed base.

```csharp
public interface IClock { System.DateTime Now { get; } }
public sealed class UtcClock : IClock
{
    public System.DateTime Now => System.DateTime.UtcNow;
}
```

A caller can still substitute a different implementation of `IClock`.

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
