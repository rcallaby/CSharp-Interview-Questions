# Question 6 - Generic Types

## What are the restrictions for using generic types in C#?

Without a constraint the compiler must accept the method body for every legal argument. Specify only the operations the algorithm needs.

| Form | Meaning |
| --- | --- |
| `class` or `class?` | Reference type, with non-nullable or nullable intent in a nullable context |
| `struct` | Non-nullable value type, excluding `Nullable<T>` |
| `unmanaged` | Non-nullable value type containing no managed references, implies `struct` |
| `notnull` | Non-nullable value or reference type. Violations normally produce nullable warnings in a nullable context |
| `Base` or `IFoo` | Must satisfy the named base class or interface requirement |
| `new()` | Non-abstract with a public parameterless constructor, or an eligible value type |

Choose at most one of `class`, `class?`, `struct`, `unmanaged` and `notnull`. It comes first and cannot accompany a base-class constraint. Put a base class before interfaces. Put `new()` after other ordinary constraints and omit it with `struct` or `unmanaged`.

C# 7.3 introduced `unmanaged` and enabled `System.Enum` and `System.Delegate` constraints. C# 8 added `notnull`. C# 9 added `default` for resolving unconstrained nullable type parameters on overrides and explicit interface implementations.

C# 13 with runtime support such as .NET 9 allows `where T : allows ref struct`. This anti-constraint permits ref-like arguments and requires ref-safe code. It follows all constraints, including `new()`, and cannot accompany `class` or `class?`.

### Official references

- [Constraints on type parameters - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [where (generic type constraint) - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint)
- [The history of C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)
