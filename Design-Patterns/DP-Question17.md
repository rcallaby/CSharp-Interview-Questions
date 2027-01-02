# Question 17 - Design Patterns

## What is the Chain of Responsibility pattern in C# and how is it used to handle events in a loosely coupled manner?

**Chain of Responsibility** passes a request along ordered handlers. In this version the first handler that recognizes an event consumes it. Other chains allow handlers to continue after partial processing.

```csharp
using System;

var chain = new Handler("open", new Handler("save", null));
Console.WriteLine(chain.Handle("save"));
Console.WriteLine(chain.Handle("close"));

sealed record Handler(string Name, Handler? Next)
{
    public string Handle(string command)
    {
        if (Name == command) return $"Handled by {Name}";
        return Next?.Handle(command) ?? "Unhandled";
    }
}
```

Expected output

```text
Handled by save
Unhandled
```

The sender only needs the head. Handler order is observable, since a catch-all placed first can mask later entries. Test the unhandled path. Use broadcast notification when every listener must have an opportunity to react.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
