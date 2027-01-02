# Sealed Classes - Introduction

The C# modifier `sealed` controls inheritance. Apply it to a class to prevent other classes from deriving from it. The sealed class can still derive from a base class, override eligible members and implement interfaces.

## What does sealing a member do?

Use `sealed override` to end the override chain for one inherited virtual member while leaving the class open to inheritance. Descendants can still override other eligible members. Ordinary nonvirtual methods already disallow overriding.

A descendant can hide an accessible sealed override by declaring a member with `new`. A call through the original base type still reaches the sealed override. [Question 8](SC-Question08.md) demonstrates the difference.

## Can a sealed object change?

Yes. Run this example in a C# console project.

```csharp
using System;

public sealed class Counter
{
    public int Value { get; private set; }
    public void Increment() => Value++;
}

public static class Program
{
    public static void Main()
    {
        var counter = new Counter();
        Console.WriteLine(counter.Value); // 0
        counter.Increment();
        Console.WriteLine(counter.Value); // 1
    }
}
```

The same instance changes from 0 to 1. The private setter prevents callers from assigning `Value` directly, but `Increment()` can still update it. Declaring `class SpecialCounter : Counter` would fail to compile.

**Immutability** means an object's observable state cannot change after construction. An immutable counter could expose a get-only value and return a new counter on each increment. For objects containing mutable collections, also consider whether callers can change the contents through a shared reference.

**Security** requires separate controls. Sealing does not authorize callers, protect confidential data or validate input. Anyone with access to the counter can call its public `Increment()` method.

## When should you use sealed?

- **Seal a class** when you intend callers to use it as supplied and have no supported customization points. This limits the subclass behavior maintainers must account for.
- **Seal one override** when a specific operation must keep its implementation throughout the hierarchy while other operations remain customizable.
- **Keep the class open** when callers need to specialize behavior through documented virtual members. Sealing an existing public base class breaks consumers that derive from it. A wrapper can add behavior, but it cannot stand in for the sealed class where an API requires that exact type.

Choose the extension model first. Any performance benefit depends on the runtime and call site and should be measured.

### Table of Contents

- [Q1. What is a sealed class in C# and why is it used?](SC-Question01.md)
- [Q2. Can you give an example of how to declare a sealed class in C#?](SC-Question02.md)
- [Q3. What is the difference between a sealed class and an unsealed class in C#?](SC-Question03.md)
- [Q4. How can you use a sealed class to prevent inheritance in C#?](SC-Question04.md)
- [Q5. What are the benefits of using a sealed class in C#?](SC-Question05.md)
- [Q6. Is it possible for a sealed class to be used as a base class in C#?](SC-Question06.md)
- [Q7. Is it possible for a sealed class in C# to define virtual methods?](SC-Question07.md)
- [Q8. Is it possible for a non-child class to define sealed methods in C#?](SC-Question08.md)

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
- [Knowing when to use override and new](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
- [Auto-implemented properties and immutability](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/auto-implemented-properties)
