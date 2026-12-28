# Question 1 - Generic Types

## What is a generic type in C#?

A generic type declares one or more type parameters. Each constructed type supplies arguments. The compiler checks uses against those arguments even before an instance exists.

```csharp
public class Box<T>
{
    public Box(T value) => Value = value;
    public T Value { get; }
}
```

`Box<int>` and `Box<string>` are different types. `new Box<int>(42).Value` is an `int`. Constraints can narrow the permitted arguments.

### Official references

- [Generic types and methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)
- [Constraints on type parameters - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
