# Question 7 - Generic Types

## How can you create a generic interface in C#?

Declare type parameters after the interface name. Use `out` for a producer and `in` for a consumer when their signatures are variance-safe.

```csharp
public interface ISource<out T> { T Read(); }
public interface ISink<in T> { void Write(T value); }

public static class Transfer
{
    public static void Copy(ISource<string> source, ISink<object> sink)
    {
        ISource<object> objects = source; // covariance
        ISink<string> strings = sink;     // contravariance
        strings.Write(source.Read());
        sink.Write(objects.Read());
    }
}
```

A producer of strings always produces objects. A consumer of objects accepts every string. Reversing either assignment would lose that guarantee.

Generic interfaces and delegates can declare variance. Generic classes and methods cannot. The conversions require reference types. Boxing an `int` does not convert `IEnumerable<int>` to `IEnumerable<object>`. A read/write interface that both accepts and returns `T` directly must leave `T` invariant.

### Official references

- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
- [Interfaces - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/interfaces)
- [Generic types and methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)
- [Covariance and Contravariance in Generics - .NET](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance)
