# Question 3 - Inheritance

## What is the difference between single inheritance and multiple inheritance in C#?

A class may have one direct base class and implement several interfaces. An interface can itself inherit several interfaces. This lets unrelated types share contracts without combining the instance state and constructors of multiple base classes.

```csharp
public class Device { }
public interface IScan { void Scan(); }
public interface IPrint { void Print(); }
public interface ICopier : IScan, IPrint { }
public class Copier : Device, ICopier
{
    public void Scan() { }
    public void Print() { }
}
```

The base class comes first. `Copier` must satisfy both inherited interface requirements.

### Official references

- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
