# Question 12 - Abstract Class

## Is it possible for an abstract class to contain a main method in C#?

Yes. A static entry point needs no instance of its containing class. In an executable without top-level statements, an abstract, non-generic class can contain a valid `Main`.

```csharp
public abstract class Shape
{
    public abstract int Sides { get; }
    public static void Main() => System.Console.WriteLine(new Triangle().Sides);
}
public sealed class Triangle : Shape
{
    public override int Sides => 3;
}
```

The program constructs a triangle and prints 3. With top-level statements, the compiler generates the entry point instead.

### Official references

- [Main() and command-line arguments - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/main-command-line)
- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
