# Question 8 - Abstract Classes

## What is the difference between an abstract class and a concrete class in C#, and how does this relate to the Open-Closed principle?

An abstract class cannot be instantiated directly. It may provide complete operations alongside abstract members, or even have no abstract members. A concrete class must have implementations for every inherited abstract member, including implementations inherited from intermediate types.

For example, a checkout service can call `Discount.Apply` without knowing every discount policy.

```csharp
public abstract class Discount
{
    public abstract decimal Apply(decimal price);
}
public class TenPercent : Discount
{
    public override decimal Apply(decimal price) => price * 0.90m;
}
```

Adding another policy can leave callers unchanged if they already accept `Discount`. The open/closed principle depends on that stable contract.

### Official references

- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
