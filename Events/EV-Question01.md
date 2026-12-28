# Question 1 - Events

## What is an event in C# and how does it work?

Subscribers use `+=` and `-=`. The declaring type can invoke its field-like event. A derived type normally raises it through a protected method supplied by the base.

```csharp
#nullable enable
public class Document
{
    public event System.EventHandler? Changed;
    protected virtual void OnChanged() =>
        Changed?.Invoke(this, System.EventArgs.Empty);
}
public class Draft : Document
{
    public void Save() => OnChanged();
}
```

A subclass overriding `OnChanged` should call the base implementation when existing subscribers must receive the notification.

### Official references

- [The `event` keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)
- [How to raise base class events in derived classes - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-raise-base-class-events-in-derived-classes)
