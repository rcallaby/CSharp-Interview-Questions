# Question 9 - Abstract Classes

## Can you give an example of how abstract classes can help to enforce the Interface Segregation principle?

An abstract class that lists an interface must account for its required members. It can declare matching public abstract members for concrete descendants to implement. Merely omitting required members is invalid. Split the interface where client needs differ.

```csharp
public interface IEater { void Eat(); }
public interface IFlyer { void Fly(); }
public abstract class Bird : IEater
{
    public abstract void Eat();
}
public class Sparrow : Bird, IFlyer
{
    public override void Eat() { }
    public void Fly() { }
}
public class Penguin : Bird
{
    public override void Eat() { }
}
```

A feeding operation accepts `IEater`. A flying operation accepts `IFlyer`. The penguin has no meaningless flight method.

### Official references

- [Interfaces - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/interfaces)
- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
