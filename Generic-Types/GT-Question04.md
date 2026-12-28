# Question 4 - Generic Types

## What are the benefits of using generic types in C#?

Generics express relationships between inputs and outputs. A `List<string>` accepts strings and returns strings, so callers need no downcast. A `List<int>` stores integers without boxing each element. Converting an element to `object` can still box it.

A constraint also makes an algorithm reusable within a known contract.

```csharp
public static class Choice
{
    public static T Larger<T>(T a, T b) where T : System.IComparable<T>
        => a.CompareTo(b) >= 0 ? a : b;
}
```

For non-null comparable values, `Choice.Larger(3, 8)` returns 8. Performance depends on the operations and workload.

### Official references

- [Generic types and methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)
- [Constraints on type parameters - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
