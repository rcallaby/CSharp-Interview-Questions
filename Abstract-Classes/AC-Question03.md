# Question 3 - Abstract Classes

## Can you give an example of how abstract classes can lead to implementation of anti-patterns such as the God Object pattern?

Suppose `Animal` declares `Move()`. If every animal must move, different implementations are a good use of overrides. Now add mandatory `Fly()`, `Swim()` and `Burrow()` operations. A concrete penguin would need to satisfy `Fly()` even when flying is meaningless.

Repeated empty overrides or exceptions are warning signs. A base class accumulating unrelated responsibilities can grow into a God Object. A large number of overrides alone does not establish that diagnosis.

```csharp
public abstract class Animal { public abstract void Move(); }
public interface ISwimmer { void Swim(); }
public class Penguin : Animal, ISwimmer
{
    public override void Move() => Swim();
    public void Swim() => System.Console.WriteLine("Swimming");
}
```

A swimming client can now request `ISwimmer` without requiring every animal to swim.

### Official references

- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
