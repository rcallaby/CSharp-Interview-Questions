# Question 9 - LINQ

## Can you give an example of using LINQ to implement the Interface Segregation Principle (ISP)?

**Interface Segregation** keeps callers from depending on operations they never use. A swimming lesson should need only a swimming capability. In a mixed collection, LINQ can select the participants that supply it.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

object[] animals = { new Dolphin(), new Eagle(), new Penguin() };
Lesson(animals.OfType<ISwimmer>());

static void Lesson(IEnumerable<ISwimmer> swimmers)
{
    foreach (var swimmer in swimmers) swimmer.Swim();
}
interface ISwimmer { void Swim(); }
interface IFlyer { void Fly(); }
sealed class Dolphin : ISwimmer
{
    public void Swim() => Console.WriteLine("Dolphin");
}
sealed class Penguin : ISwimmer
{
    public void Swim() => Console.WriteLine("Penguin");
}
sealed class Eagle : IFlyer
{
    public void Fly() => Console.WriteLine("Eagle");
}
```

Expected output

```text
Dolphin
Penguin
```

The narrow lesson parameter expresses ISP. `OfType` performs runtime filtering and silently excludes incompatible or null entries. If every entry must swim, require a typed collection at the boundary or validate explicitly. Avoid splitting operations that always belong together for the same clients.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [LINQ queries](https://learn.microsoft.com/en-us/dotnet/csharp/linq/get-started/introduction-to-linq-queries)
- [Standard query operators](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)
