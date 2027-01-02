# Question 14 - Design Patterns

## How can you use the Template Method pattern in C# to define the steps of an algorithm and allow subclasses to provide their own implementation?

**Template Method** puts the algorithm order in a base method. Abstract steps require concrete implementations and virtual hooks supply optional defaults.

```csharp
using System;

Processor processor = new Uppercase();
Console.WriteLine(processor.Run(" hello "));

abstract class Processor
{
    public string Run(string input) => Format(Transform(input.Trim()));
    protected abstract string Transform(string input);
    protected virtual string Format(string result) => result;
}
sealed class Uppercase : Processor
{
    protected override string Transform(string input) => input.ToUpperInvariant();
    protected override string Format(string result) => "[" + result + "]";
}
```

Expected output

```text
[HELLO]
```

Calls through `Processor` always use the nonvirtual workflow. A subclass could hide its name but cannot override it. If the steps need independent runtime selection, prefer composing strategies to multiplying subclasses.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
