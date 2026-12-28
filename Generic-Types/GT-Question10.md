# Question 10 - Generic Types

## Can you explain the difference between a generic class and a class that uses a generic type as a parameter?

A generic class declares a type parameter. A non-generic class can use a closed generic type in a method signature without introducing any parameter of its own.

```csharp
public class Store<T>
{
    private readonly System.Collections.Generic.List<T> items =
        new System.Collections.Generic.List<T>();
    public void Add(T item) => items.Add(item);
}
public class DirectoryPrinter
{
    public void Print(System.Collections.Generic.IEnumerable<string> names)
    {
        foreach (string name in names) System.Console.WriteLine(name);
    }
}
```

`Store<int>` and `Store<string>` are different constructed types. `DirectoryPrinter` has one fixed signature. It accepts any implementation of `IEnumerable<string>`.

### Official references

- [Generic types and methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)
- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
