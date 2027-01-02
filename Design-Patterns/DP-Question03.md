# Question 3 - Design Patterns

## What is the factory method and how is it used?

**Factory Method** lets a creator defer one construction decision to subclasses while retaining the workflow that uses the product. Here the inherited export operation calls the overridden factory.

```csharp
using System;

Exporter exporter = new TextExporter();
Console.WriteLine(exporter.Export("  draft  "));

interface IWriter { string Write(string text); }
sealed class TextWriter : IWriter
{
    public string Write(string text) => text.ToUpperInvariant();
}
abstract class Exporter
{
    protected abstract IWriter CreateWriter();
    public string Export(string input) => CreateWriter().Write(input.Trim());
}
sealed class TextExporter : Exporter
{
    protected override IWriter CreateWriter() => new TextWriter();
}
```

Expected output

```text
DRAFT
```

The creator depends on the product contract. Each creation variant may require another subclass. If only the constructor varies, injecting a factory delegate may be simpler. A static method containing a switch is commonly called a simple factory.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
