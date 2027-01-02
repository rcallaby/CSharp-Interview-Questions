# Question 7 - Design Patterns

## What is the Command Pattern in C# and how is it used?

**Command** packages a request with the information required to execute it. The invoker can store or schedule a command without knowing the receiver’s details. Undo is an additional contract.

```csharp
using System;

var calculator = new Calculator();
ICommand add = new Add(calculator, 5);
add.Execute();
Console.WriteLine(calculator.Value);
add.Undo();
Console.WriteLine(calculator.Value);

interface ICommand { void Execute(); void Undo(); }
sealed class Calculator { public int Value { get; set; } }
sealed class Add(Calculator target, int amount) : ICommand
{
    private int? previous;
    public void Execute()
    {
        if (previous.HasValue) throw new InvalidOperationException();
        int next = checked(target.Value + amount);
        previous = target.Value;
        target.Value = next;
    }
    public void Undo()
    {
        target.Value = previous ?? throw new InvalidOperationException();
        previous = null;
    }
}
```

Expected output

```text
5
0
```

This snapshot assumes exclusive access and reverse-order undo. Restoring an old value after an unrelated edit would erase that edit. External actions may require compensation. For a one-shot callback, an `Action` often suffices.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
