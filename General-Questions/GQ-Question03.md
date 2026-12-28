# Question 3 - General Questions

## What is inheritance in C# and how does it work?

A class can extend a single direct base class and implement multiple interfaces. Base constructors initialize the base portion of each object. They are never inherited.

```csharp
public interface ITrackable { int Id { get; } }
public class Entity
{
    public Entity(int id) => Id = id;
    public int Id { get; }
}
public class Order : Entity, ITrackable
{
    public Order(int id) : base(id) { }
}
```

The inherited public property satisfies `ITrackable`. A private field on `Entity` would normally be inaccessible to `Order`.

### Official references

- [Object-oriented programming - inheritance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance)
- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
