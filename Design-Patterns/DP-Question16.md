# Question 16 - Design Patterns

## Can you explain the use of the Bridge pattern in C# to separate the abstraction from its implementation?

**Bridge** separates two dimensions that vary independently. Here a shape determines what to draw and delegates the rendering details to a renderer.

```csharp
using System;

Shape[] shapes = { new Circle(new Screen()), new Square(new Paper()) };
foreach (var shape in shapes) Console.WriteLine(shape.Draw());

interface IRenderer { string Render(string shape); }
sealed class Screen : IRenderer
{
    public string Render(string shape) => $"Pixels: {shape}";
}
sealed class Paper : IRenderer
{
    public string Render(string shape) => $"Ink: {shape}";
}
abstract class Shape(IRenderer renderer)
{
    protected abstract string Name { get; }
    public string Draw() => renderer.Render(Name);
}
sealed class Circle(IRenderer r) : Shape(r)
{
    protected override string Name => "circle";
}
sealed class Square(IRenderer r) : Shape(r)
{
    protected override string Name => "square";
}
```

Expected output

```text
Pixels: circle
Ink: square
```

A circle can also use paper without a new shape subclass. Bridge works when the renderer contract serves both families. If the only variation is a color value, a property may be enough.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
