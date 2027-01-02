# Question 23 - Design Patterns

## How would you use design patterns to develop a simple to-do app?

A small console application can use **Model–View–Controller**. The model owns valid task changes. The controller translates actions into model calls. The view formats a snapshot. Here calls stand in for user input.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

var controller = new Controller(new TodoList(), new View());
controller.Add("Read");
controller.Add("Read");
controller.Complete(1);
controller.Remove(2);
controller.Show();

sealed record Todo(int Id, string Text, bool Done);
sealed class TodoList
{
    private readonly Dictionary<int, Todo> items = new();
    private int next;
    public void Add(string text)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(text);
        int id = checked(++next);
        items.Add(id, new Todo(id, text.Trim(), false));
    }
    public void Complete(int id) => items[id] = items[id] with { Done = true };
    public bool Remove(int id) => items.Remove(id);
    public Todo[] Snapshot() => items.Values.OrderBy(t => t.Id).ToArray();
}
sealed class View
{
    public void Render(Todo[] items)
    {
        foreach (var t in items)
            Console.WriteLine($"{t.Id} {t.Text} {(t.Done ? "done" : "open")}");
    }
}
sealed class Controller(TodoList model, View view)
{
    public void Add(string text) => model.Add(text);
    public void Complete(int id) => model.Complete(id);
    public bool Remove(int id) => model.Remove(id);
    public void Show() => view.Render(model.Snapshot());
}
```

Expected output

```text
1 Read done
```

IDs distinguish duplicate titles. Completing an absent ID throws and removing one returns false. A real input loop should handle both outcomes. The list is in memory. Separating the view is valuable if presentation changes independently. A short script may need only functions.

### References

- [MVC](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview)
