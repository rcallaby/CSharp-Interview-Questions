# Question 18 - Design Patterns

## How can you use the Mediator pattern in C# to reduce coupling between objects?

A **Mediator** coordinates interactions among colleagues. A component reports an action to the mediator instead of knowing which other component should react.

```csharp
using System;

var label = new Label();
var dialog = new Dialog(label);
var button = new Button(dialog);
button.Click();
Console.WriteLine(label.Text);

interface IMediator { void Submit(); }
sealed class Button(IMediator mediator)
{
    public void Click() => mediator.Submit();
}
sealed class Label { public string Text { get; set; } = "Waiting"; }
sealed class Dialog(Label label) : IMediator
{
    public void Submit() => label.Text = "Submitted";
}
```

Expected output

```text
Submitted
```

The button knows nothing about the label. The dialog owns their coordination rule. Too many unrelated workflows can turn the mediator into a large central dependency. For one simple interaction, a callback may be clearer.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
