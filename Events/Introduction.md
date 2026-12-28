# Events - Introduction

A delegate value represents an invocation list. An event exposes add and remove operations for a delegate type. A field-like event gives the declaring type compiler-managed storage. Custom accessors decide where subscriptions go.

For a typical synchronous notification, the publisher calls `Changed?.Invoke(this, EventArgs.Empty)`. Subscribers run in invocation-list order on the calling thread until completion or an uncaught exception. An event alone creates no background work.

If a publisher outlives the observer, remove the subscription when the observer is finished. The usual strong reference to an instance handler can otherwise retain its target.

### Table of Contents

- [Q1. What is an event in C# and how does it work?](EV-Question01.md)
- [Q2. Can you give an example of how to declare and raise an event in C#?](EV-Question02.md)
- [Q3. What is a delegate in C# and how is it related to events?](EV-Question03.md)
- [Q4. How can you subscribe and unsubscribe to an event in C#?](EV-Question04.md)
- [Q5. Can you explain the difference between an event and a delegate in C#?](EV-Question05.md)
- [Q6. What are called combinable delegates?](EV-Question06.md)
- [Q7. How to use Delegates with Events?](EV-Question07.md)

### Official references

- [The `event` keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)
- [Delegates - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/delegates)
- [How to subscribe to and unsubscribe from events - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
