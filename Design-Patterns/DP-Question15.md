# Question 15 - Design Patterns

## What is the Flyweight pattern in C# and how is it used to optimize memory usage?

**Flyweight** shares stable, intrinsic state across many logical objects. The caller supplies extrinsic state that varies per use. A factory or cache may manage sharing.

```csharp
using System;

var style = new Style("Mono", 12);
var first = new Glyph('A', 0, style);
var next = new Glyph('B', 8, style);
Console.WriteLine(ReferenceEquals(first.Style, next.Style));

sealed record Style(string Font, int Size);
readonly record struct Glyph(char Character, int X, Style Style);
```

Expected output

```text
True
```

The two positions and characters differ. The style is shared and immutable. This proves identity only. Compare retained memory for representative data, including references and cache overhead. Mostly unique styles or an unbounded cache can cost more memory than they save.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
