# Question 13 - Design Patterns

## What is the State pattern in C# and how does it differ from a state machine?

A **state machine** specifies states, events and transitions. The **State pattern** implements state-dependent behavior by delegating to an object representing the current state. The two can be used together.

```csharp
using System;

var door = new Door();
Console.WriteLine(door.Status);
door.Toggle();
Console.WriteLine(door.Status);

interface IState { string Name { get; } IState Toggle(); }
sealed class Closed : IState
{
    public string Name => "Closed";
    public IState Toggle() => new Open();
}
sealed class Open : IState
{
    public string Name => "Open";
    public IState Toggle() => new Closed();
}
sealed class Door
{
    private IState state = new Closed();
    public string Status => state.Name;
    public void Toggle() => state = state.Toggle();
}
```

Expected output

```text
Closed
Open
```

This two-state example favors an enum in everyday code. State objects become useful when several operations vary together. Distributed transition logic can make the full graph harder to inspect, so test each valid and invalid transition.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
