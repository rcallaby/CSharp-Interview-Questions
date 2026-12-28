# Question 9 -General Questions

## What is a sealed class in C# and why is it used?

A sealed class forbids subclasses. A sealed override permits further subclasses of an open class but ends overriding for the selected member.

```csharp
public class Shape { public virtual int Sides => 0; }
public class Triangle : Shape { public sealed override int Sides => 3; }
public sealed class RedTriangle : Triangle { }
```

`RedTriangle` can inherit `Sides` but cannot override it. No class can derive from `RedTriangle`. Sealing alone provides no guarantee of immutability.

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
