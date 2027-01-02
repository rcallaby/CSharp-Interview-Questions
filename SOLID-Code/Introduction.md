# SOLID Code - Introduction

## SOLID Principles

Use SOLID to reason about what can change independently and what promises must survive a change. The same language feature can support more than one principle.

| Principle | What to check | Common mistake |
| --- | --- | --- |
| Single Responsibility | Group code that changes for the same business reason. Separate independently governed policies. | Splitting a cohesive calculation into a class per step |
| Open/Closed | Identify the client that should remain stable when one expected variation is added. | Prohibiting all edits, including corrections |
| Liskov Substitution | Check that replacements accept promised inputs and preserve results, invariants and failure guarantees required by the contract. | Treating matching signatures as sufficient |
| Interface Segregation | Give a client a contract suited to the operations it needs. | Creating one interface per method regardless of callers |
| Dependency Inversion | Express high-level policy in terms of capabilities it needs. Have details depend on those abstractions. | Assuming a dependency injection container determines dependency direction |

## Why Mastering SOLID Principles is Important for Technical Interviews

Consider a report that reads customer data. Constructor injection lets the caller supply a reader. A policy-owned reading contract keeps database details outside the report. A narrower contract can also avoid requiring the report to depend on delete operations. Each decision answers a different question.

Ask what change the additional boundary makes easier. If the change is unlikely, extra contracts can increase navigation and testing costs. Removing duplication and modeling domain values are related design practices outside the five principles.

Use independent console projects or replace `Program.cs` for each example. The example in Question 8 defines types for callers to exercise. The other runnable examples can be used directly with the .NET 10 SDK.

See [SOLID Relevance](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html) and [Microsoft architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles).

### Table of Contents

- [Q1. Can you explain the Single Responsibility Principle in your own words, and how it applies to C# code?](SD-Question01.md)
- [Q2. How would you refactor C# code that is tightly coupled between multiple classes?](SD-Question02.md)
- [Q3. How do you avoid Primitive Obsession when designing C# classes, and what are the benefits of doing so?](SD-Question03.md)
- [Q4. Can you describe the difference between Inheritance and Composition in C#, and how you would choose between them for a given scenario?](SD-Question04.md)
- [Q5. How do you identify duplicated code in C#, and what techniques can be used to remove it?](SD-Question05.md)
- [Q6. Can you explain the Open-Closed Principle in C#, and provide an example of how it can be implemented in code?](SD-Question06.md)
- [Q7. What is Dependency Injection, and how can it help to reduce tight coupling in C# code?](SD-Question07.md)
- [Q8. Can you explain the Liskov Substitution Principle in your own words, and provide an example of how it can be violated in C# code?](SD-Question08.md)
- [Q9. How can you use Interfaces in C# to reduce coupling and improve maintainability?](SD-Question09.md)
- [Q10. Can you describe the difference between Structural and Behavioral design patterns in C#, and provide an example of each?](SD-Question10.md)
