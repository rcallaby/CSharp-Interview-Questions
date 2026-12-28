# Question 5 - Sealed Classes

## What are the benefits of using a sealed class in C#?

Sealing tells maintainers that derived classes cannot depend on protected extension points or override behavior. It can simplify reasoning about invariants and sometimes helps the runtime determine the exact call target.

A sealed class may still expose writable properties, return mutable objects or accept untrusted input. Validate data and enforce access separately. Measure before claiming a performance gain.

If only one operation must stay fixed, consider `sealed override` on that member while leaving the class open.

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
