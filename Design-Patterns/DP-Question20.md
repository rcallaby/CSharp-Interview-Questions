# Question 20 - Design Patterns

## Can you explain the use of the Visitor pattern in C# for adding new operations to existing objects without modifying their source code?

**Visitor** moves operations into visitor objects. Existing element types must already provide an entry point such as `Accept`. The first dispatch selects the element implementation. Inside it, the concrete type of `this` selects the visitor overload, which dispatches to the visitor implementation.

```csharp
using System;

IElement[] elements = { new Text("Hi"), new Break() };
IVisitor visitor = new Render();
foreach (var element in elements) Console.Write(element.Accept(visitor));

interface IElement { string Accept(IVisitor visitor); }
sealed record Text(string Value) : IElement
{
    public string Accept(IVisitor visitor) => visitor.Visit(this);
}
sealed class Break : IElement
{
    public string Accept(IVisitor visitor) => visitor.Visit(this);
}
interface IVisitor
{
    string Visit(Text text);
    string Visit(Break line);
}
sealed class Render : IVisitor
{
    public string Visit(Text text) => text.Value;
    public string Visit(Break line) => "|";
}
```

Expected output

```text
Hi|
```

Another operation can implement `IVisitor` without editing these elements. Adding an element type generally requires another overload and changes to existing visitors. Prefer Visitor when the element family is stable and operations change frequently.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
