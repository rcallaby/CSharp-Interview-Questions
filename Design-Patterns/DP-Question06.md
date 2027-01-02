# Question 6 - Design Patterns

## How can you use the Decorator Pattern in C# to extend the behavior of an object dynamically?

A **Decorator** implements the wrapped component’s contract, delegates to that component and adds behavior. The caller can select the wrappers at runtime.

```csharp
using System;

IMessage message = new Plain(" update ");
message = new Trimmed(message);
message = new Bracketed(message);
Console.WriteLine(message.Read());

interface IMessage { string Read(); }
record Plain(string Text) : IMessage
{
    public string Read() => Text;
}
record Trimmed(IMessage Inner) : IMessage
{
    public string Read() => Inner.Read().Trim();
}
record Bracketed(IMessage Inner) : IMessage
{
    public string Read() => "[" + Inner.Read() + "]";
}
```

Expected output

```text
[update]
```

Reversing the wrappers leaves the spaces inside the brackets. Test the order and preserve the contract expected by callers. A long stack of wrappers makes debugging harder. A single fixed transformation may deserve just one function.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
