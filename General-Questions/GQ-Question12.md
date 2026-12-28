# Question 12 - General Questions 

## What is a delegate in C# and how is it used?

A delegate is a reference type describing a compatible call signature. A value can bind a static method or an instance method and its receiver. Generic delegate variance supports useful conversions.

```csharp
System.Func<string> label = () => "hello";
System.Func<object> produce = label; // covariant result
System.Action<object> log = x => System.Console.WriteLine(x);
System.Action<string> consume = log; // contravariant input
consume(label());
log(produce());
```

Both calls print `hello`. These conversions depend on reference types and declared variance. An `Action<int>` cannot be obtained from `Action<object>` this way. Combining delegates additionally requires matching runtime delegate types.

### Official references

- [Delegates - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/delegates)
- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
- [How to combine delegates (Multicast Delegates) - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/how-to-combine-delegates-multicast-delegates)
