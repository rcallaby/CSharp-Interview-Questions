# Question 7 - SOLID

## What is Dependency Injection, and how can it help to reduce tight coupling in C# code?

**Dependency injection (DI)** means supplying a collaborator from outside the consumer. **Dependency inversion (DIP)** concerns the direction of source dependencies. A high-level policy can define the capability it needs and a low-level adapter can implement it.

```csharp
using System;

var service = new UserService(new ExampleUsers());
Console.WriteLine(service.Greeting(1));
Console.WriteLine(service.Greeting(2));

interface IUserNames { string? Find(int id); }
sealed class UserService(IUserNames users)
{
    public string Greeting(int id) => $"Hello, {users.Find(id) ?? "guest"}";
}
sealed class ExampleUsers : IUserNames
{
    public string? Find(int id) => id == 1 ? "Ada" : null;
}
```

Expected output

```text
Hello, Ada
Hello, guest
```

The first line wires the dependency manually. Injecting a concrete database client would still be DI while leaving the policy tied to that database. A container can help coordinate lifetimes in larger applications. It also introduces configuration and lifetime errors that simple explicit wiring avoids.

### References

- [Dependency injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
