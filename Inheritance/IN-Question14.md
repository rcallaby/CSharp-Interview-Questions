# Question 14 - Inheritance

## How do you handle constructor inheritance in C#, and what is the role of the base keyword in constructor inheritance?

Constructors belong to their declaring class. Overloads can delegate to another constructor on the same type with `this(...)`. The chain eventually calls a base constructor.

```csharp
public class User
{
    public string Name { get; }
    protected User(string name) => Name = name;
}
public class Guest : User
{
    public Guest() : this("Visitor") { }
    public Guest(string name) : base(name) { }
}
```

`new Guest()` delegates to `Guest(string)`. The body of `User(string)` completes before control returns to the derived constructor bodies. A constructor cannot specify both initializers or form a cycle.

### Official references

- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
- [The base keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)
