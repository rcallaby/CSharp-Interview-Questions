# Question 6 - Events

## What are called combinable delegates?

Combining delegate values of the same runtime delegate type creates a multicast delegate. The original delegates remain unchanged.

```csharp
System.Func<int> first = () => 1;
System.Func<int> last = () => 2;
var both = first + last;
System.Console.WriteLine(both()); // 2
System.Console.WriteLine(first()); // 1
```

Direct synchronous invocation runs the entries in order. The final successful entry supplies the return value when the list completes. An uncaught exception stops the remaining entries. To handle failures independently, enumerate `GetInvocationList()` and define an explicit error policy.

Subtraction removes the last matching contiguous invocation sequence. Assignment compatibility through variance alone does not make two different runtime delegate types combinable.

### Official references

- [Delegates - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/delegates)
- [How to combine delegates (Multicast Delegates) - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/how-to-combine-delegates-multicast-delegates)
- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
- [Delegate.Combine Method (System)](https://learn.microsoft.com/en-us/dotnet/api/system.delegate.combine)
- [Delegate.Remove(Delegate, Delegate) Method (System)](https://learn.microsoft.com/en-us/dotnet/api/system.delegate.remove)
- [Covariance and Contravariance in Generics - .NET](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance)
