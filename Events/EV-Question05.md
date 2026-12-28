# Question 5 - Events

## Can you explain the difference between an event and a delegate in C#?

Anyone holding a delegate can invoke it. A public writable delegate field also allows callers to replace all handlers. A public event restricts callers to adding and removing handlers.

```csharp
#nullable enable
public sealed class Channel
{
    private System.Action? listeners;
    public event System.Action Received
    {
        add => listeners += value;
        remove => listeners -= value;
    }
    public void Publish() => listeners?.Invoke();
}
```

Custom accessors have no automatic event backing field. This single-threaded example invokes `listeners`. A concurrent implementation would need to coordinate updates. A field-like event is simpler for normal subscription storage.

### Official references

- [The `event` keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)
- [Delegates - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/delegates)
- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
