# Question 4 - Inheritance

## How can you use inheritance to extend an existing class in C#?

Derive from an accessible, unsealed class. Add new operations freely within the usual access rules. To specialize an inherited operation for base-typed callers, override an accessible virtual member whose override chain is still open.

```csharp
public class Report
{
    public virtual string Title() => "Sales";
}
public class WeeklyReport : Report
{
    public override string Title() => "Weekly " + base.Title();
    public int Days => 7;
}
```

A `Report` variable holding a `WeeklyReport` returns `"Weekly Sales"` from `Title()`. The `Days` property is only available through a type that exposes it.

### Official references

- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
- [Knowing When to Use Override and New Keywords - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
