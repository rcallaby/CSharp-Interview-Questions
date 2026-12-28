# Question 8 - SOLID

## Can you explain the Liskov Substitution Principle in your own words, and provide an example of how it can be violated in C# code?

Suppose the contract of a mutable rectangle promises that width and height can change independently. A subtype must preserve that promise through a `Rectangle` reference. Here the square overrides both setters so that changing either dimension changes both.

```csharp
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}
public class Square : Rectangle
{
    public override int Width
    {
        get => base.Width;
        set => base.Width = base.Height = value;
    }
    public override int Height
    {
        get => base.Height;
        set => base.Height = base.Width = value;
    }
}
public static class Client
{
    public static int Resize(Rectangle r)
    {
        r.Width = 5;
        r.Height = 4;
        return r.Area;
    }
}
```

`Client.Resize(new Rectangle())` returns 20. `Client.Resize(new Square())` returns 16 because the second setter changes both dimensions. With `new` hiding instead, the base-typed caller would bypass the square setters and return 20, breaking the square invariant. An alternative is to expose a shared read-only area contract and keep resizing specific to each shape.

### Official references

- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
- [Knowing When to Use Override and New Keywords - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
