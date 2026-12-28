# Question 14 - General Questions

## What is an anonymous method in C# and how is it used?

An anonymous method uses `delegate` to create a compatible delegate value. A lambda is another way to write this operation.

```csharp
System.Func<int, int, int> add = delegate(int x, int y) { return x + y; };
System.Func<int, int, int> sum = (x, y) => x + y;
System.Console.WriteLine(add(3, 4)); // 7
System.Console.WriteLine(sum(3, 4)); // 7
```

Both forms can capture local variables. An anonymous method cannot be converted to an expression tree. A compatible expression lambda can. Keep the delegate value when you need to remove an anonymous event handler later.

### Official references

- [delegate operator - Create an anonymous method that can be converted to a delegate type. - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/delegate-operator)
- [How to subscribe to and unsubscribe from events - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
