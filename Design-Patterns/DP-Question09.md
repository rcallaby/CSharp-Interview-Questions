# Question 9 - Design Patterns

## What is the Prototype pattern in C# and how does it differ from the Factory Method pattern?

**Prototype** creates an object by copying a configured example. **Factory Method** delegates creation to an overridable operation. A factory method can itself clone a prototype.

```csharp
using System;
using System.Collections.Generic;

var original = new Drawing();
original.Labels.Add("A");
var copy = original.Copy();
copy.Labels.Add("B");
Console.WriteLine($"{original.Labels.Count}, {copy.Labels.Count}");

sealed class Drawing
{
    public List<string> Labels { get; } = new();
    public Drawing Copy()
    {
        var copy = new Drawing();
        copy.Labels.AddRange(Labels);
        return copy;
    }
}
```

Expected output

```text
1, 2
```

`MemberwiseClone()` alone would share the list. Here the two lists share only immutable strings. Mutable elements would need a separate copy policy. Avoid cloning when resources, identity or object graphs make ownership ambiguous. Copying is not necessarily cheaper than construction.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
- [MemberwiseClone](https://learn.microsoft.com/en-us/dotnet/api/system.object.memberwiseclone)
