# Question 12 - Inheritance

## Can you give an example of how to use the is operator and the as operator with inheritance in C#?

Use an `is` pattern to test and bind the derived instance together. Use `as` when a failed reference conversion should produce null.

```csharp
#nullable enable
public class Animal { }
public class Cat : Animal
{
    public void Purr() => System.Console.WriteLine("Purr");
}
public class Demo
{
    public static void Check(Animal? animal)
    {
        if (animal is Cat cat) cat.Purr();
        Cat? second = animal as Cat;
        second?.Purr();
    }
}
```

This illustrates two alternatives side by side. A cat prints twice, while null or a plain animal prints nothing.

### Official references

- [Type-testing operators and cast expressions test the runtime type of an object - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast)
