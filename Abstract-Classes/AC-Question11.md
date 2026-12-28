# Question 11 - Abstract Class

## Is it possible to declare abstract methods as private in C#?

No. A private abstract class method would require an override while denying access to the derived class. A private helper can call an accessible abstract hook.

```csharp
public abstract class Job
{
    public void Run() => Prepare();
    private void Prepare() => Execute();
    protected abstract void Execute();
}
```

A concrete subclass overrides `Execute`. It cannot override `Prepare`. The separate access modifier `private protected` permits access in derived types within the same assembly.

### Official references

- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
