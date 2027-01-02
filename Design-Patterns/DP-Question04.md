# Question 4 - Design Patterns

## Can you give an example of how to implement the singleton pattern in C#?

A **Singleton** controls construction and provides a shared access point. This example uses the default thread-safe initialization policy of `Lazy<T>`.

```csharp
using System;

Console.WriteLine(ReferenceEquals(Settings.Instance, Settings.Instance));

sealed class Settings
{
    private static readonly Lazy<Settings> Shared = new(() => new Settings());
    private Settings() { }
    public static Settings Instance => Shared.Value;
}
```

Expected output

```text
True
```

The static field belongs to this loaded type. Separate processes or isolated loads can have separate instances. Safe initialization does not protect mutable operations. Avoid global access for request-specific state. A container-managed singleton can make dependencies explicit and has the lifetime of its registration in that provider.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
- [Lazy initialization](https://learn.microsoft.com/en-us/dotnet/framework/performance/lazy-initialization)
- [Dependency injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
