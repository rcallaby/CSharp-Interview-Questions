# Question 1 - Inheritance

## What is inheritance in C# and how does it work?

A derived class specializes one base class. The language specification includes private members in inheritance, but an ordinary derived class cannot name a private base field directly. An accessible base member can still work with that field. Instance constructors, static constructors and finalizers are excluded.

```csharp
public class Account
{
    private int balance;
    protected void Credit(int amount) => balance += amount;
    public int Balance => balance;
}
public class Savings : Account
{
    public void AddInterest(int amount) => Credit(amount);
}
```

`Savings` can use `Credit` and callers can read `Balance`. The base class controls the field.

### Official references

- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
- [Object-oriented programming - inheritance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance)
