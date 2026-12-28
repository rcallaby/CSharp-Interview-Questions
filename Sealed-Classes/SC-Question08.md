# Question 8 - Sealed Classes

## Is it possible for a non-child class to define sealed methods in C#? 

Ordinary class methods are nonvirtual by default. A class method can use `sealed` only together with `override`. Even a class with no written base clause can override a virtual member of `object`.

```csharp
public class Ticket
{
    public sealed override string ToString() => "Ticket";
}
public class Pass : Ticket
{
    public new string ToString() => "Pass";
}
```

For `Pass p = new Pass();`, `p.ToString()` returns `"Pass"` and `((object)p).ToString()` returns `"Ticket"`. The inherited virtual implementation remains sealed.

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
- [Knowing When to Use Override and New Keywords - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
