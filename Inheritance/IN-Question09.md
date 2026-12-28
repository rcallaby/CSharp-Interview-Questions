# Question 9 - Inheritance

## What is an interface in C# and how is it related to inheritance?

An interface defines a contract. An implementing type can supply behavior itself, inherit a suitable implementation or use an available default implementation.

Inheritance answers “what this type **is**.” An interface answers “what this type **can do**.” That distinction matters in C# because a class can inherit from only one other class, but it can implement many interfaces. Structs cannot inherit from a class at all, so an interface is how a value type joins a shared contract.

### What an interface can declare

Interfaces can declare methods, properties, events, indexers, constants, nested types and static members, including static fields. Instance fields and instance constructors are prohibited. A private helper with a body is internal to the interface implementation.

```mermaid
classDiagram
    class ILogger {
        <<interface>>
        +Name string
        +Log(string message) void
    }
    class ConsoleLogger {
        +Name string
        +Log(string message) void
    }
    class FileLogger {
        +Name string
        +Log(string message) void
    }
    ILogger <|.. ConsoleLogger
    ILogger <|.. FileLogger
```

The dashed line is *implements*, not *inherits*. `ConsoleLogger` is not a kind of `ILogger` in the class-hierarchy sense. It promises to satisfy the `ILogger` contract.

### A contract and two implementations

```csharp
public interface ILogger
{
    string Name { get; }
    void Log(string message);
}

public class ConsoleLogger : ILogger
{
    public string Name => "Console";

    public void Log(string message) =>
        Console.WriteLine($"[{Name}] {message}");
}

public class FileLogger : ILogger
{
    public string Name => "File";

    public void Log(string message) =>
        Console.WriteLine($"[{Name}] Writing to file: {message}");
}
```

Callers program to the interface:

```csharp
void WriteStartup(ILogger logger)
{
    logger.Log("Application started");
}

WriteStartup(new ConsoleLogger());
WriteStartup(new FileLogger());
```

`WriteStartup` does not know or care which class arrived. It only needs `Log`. That is the flexibility interfaces exist for: swap implementations without changing the consuming code.

### Multiple interfaces, plus a base class

A class can reuse one base type **and** take on several contracts. When both appear in the declaration, the class comes first:

```csharp
public abstract class Notification
{
    public string Recipient { get; }

    protected Notification(string recipient) => Recipient = recipient;

    public void LogAttempt() =>
        Console.WriteLine($"Notifying {Recipient}");

    public abstract Task SendAsync();
}

public interface IRetryable
{
    int MaxAttempts { get; }
}

public interface IPrioritized
{
    int Priority { get; }
}

public class EmailNotification : Notification, IRetryable, IPrioritized
{
    public EmailNotification(string recipient) : base(recipient) { }

    public int MaxAttempts => 3;
    public int Priority => 1;

    public override Task SendAsync()
    {
        LogAttempt();
        Console.WriteLine($"Email sent to {Recipient}");
        return Task.CompletedTask;
    }
}
```

`EmailNotification` **is a** `Notification` (shared state, constructor, `LogAttempt`, required `SendAsync`). It **can be retried** and **can be prioritized** because it implements those interfaces. Code that only needs retry policy can accept `IRetryable` and never mention email.

### Interfaces can form their own hierarchy

```csharp
public interface IDrawable
{
    void Draw();
}

public interface IShape : IDrawable
{
    double Area { get; }
}

public class Circle : IShape
{
    public Circle(double radius) => Radius = radius;

    public double Radius { get; }
    public double Area => Math.PI * Radius * Radius;

    public void Draw() =>
        Console.WriteLine($"Drawing circle, area {Area:F2}");
}
```

A `Circle` can be used as `IShape` or as `IDrawable`. Implementing `IShape` includes the members of `IDrawable`.

### Explicit implementation

One public method can satisfy two compatible contracts. Use explicit implementations for different behavior or to keep a member off the public class surface. The example accesses each implementation through its interface.

```csharp
public interface IMetric { double GetDistance(); }
public interface IImperial { double GetDistance(); }

public class Runway : IMetric, IImperial
{
    private readonly double _meters;
    public Runway(double meters) => _meters = meters;

    double IMetric.GetDistance() => _meters;
    double IImperial.GetDistance() => _meters * 3.28084;
}

```

Inside a method in the same project

```csharp
var runway = new Runway(100);
// runway.GetDistance();                 // does not compile
double meters = ((IMetric)runway).GetDistance();
double feet   = ((IImperial)runway).GetDistance();
```

### Interface vs class inheritance

| | Class inheritance | Interface |
|---|---|---|
| Relationship | “is-a” | “can-do” |
| How many | One base class | Many interfaces |
| Shared state | Fields, constructors | No instance fields |
| Shared code | Implemented methods | Optional default members |
| Who can use it | Classes, records | Classes, records, **and structs** |
| Instantiation | Concrete classes yes | Never |
| Access to members | Through the class or base type | Through the interface (and through the class if implemented implicitly) |

Use a base class for shared state. Use a capability such as `IDisposable` across unrelated types such as `FileStream` and `MemoryStream`.

C# 8 added default interface implementations on supporting runtimes such as .NET Core 3.0+. Access a default through the interface when the class supplies no such member. C# 11 added static abstract and static virtual interface members, supported on .NET 7+. Generic algorithms can call them through a constrained type parameter.

Design around interfaces when you want callers to depend on a small, stable capability. Keep each interface focused. Combine that contract with class inheritance only when there is a genuine shared base underneath.

### Official references

- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
- [Explicit Interface Implementation - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces/explicit-interface-implementation)
- [The history of C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)
- [Safely update interfaces using default interface methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)
