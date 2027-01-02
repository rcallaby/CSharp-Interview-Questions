# Question 4 - SOLID

## Can you describe the difference between Inheritance and Composition in C#, and how you would choose between them for a given scenario?

**Inheritance** creates a subtype. A derived object must satisfy the promises callers rely on through its base type. **Composition** lets an object use a collaborator without taking on the collaborator’s entire contract.

A report exporter may need to change how it formats text independently of where it sends the result. Combining those choices through subclasses could require a class for each pairing.

```csharp
using System;

var report = new Report(text => text.ToUpperInvariant(), Console.WriteLine);
report.Publish("ready");

sealed class Report(Func<string, string> format, Action<string> send)
{
    public void Publish(string text) => send(format(text));
}
```

Expected output

```text
READY
```

Composition requires wiring and can obscure the call path. An abstract base with a fixed workflow and a few well-defined hooks can be clearer for a genuine family of substitutable types. Inheritance and composition are both techniques. Liskov substitution is the behavioral test for subtyping.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
