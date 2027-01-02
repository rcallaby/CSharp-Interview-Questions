# Question 1 - Design Patterns

## What are design patterns in C# and why are they important?

A **design pattern** describes a recurring problem, the roles involved in one solution and the consequences of choosing it. C# supplies building blocks such as interfaces, delegates and events. A pattern explains how those pieces collaborate.

| Family | Decision | Example |
| --- | --- | --- |
| Creational | Who chooses what to construct? | Factory Method |
| Structural | How can objects be combined? | Decorator |
| Behavioral | Who handles a request? | Chain of Responsibility |

Suppose a checkout must apply one of several pricing rules. Strategy gives the rules a common signature and lets the checkout invoke whichever rule was selected. A `Func<decimal, decimal>` can fill that role. A separate class per rule is optional.

Pattern names help teams discuss decisions. Each extra layer also creates another place to look when tracing a call. For one stable calculation, a named method may be enough. Measure throughput or allocations before claiming a performance improvement.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
