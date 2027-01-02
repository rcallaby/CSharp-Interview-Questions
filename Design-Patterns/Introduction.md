# Design Patterns

## Why should you know about Design Patterns in a technical interview?

A pattern gives a name to a recurring design decision. Explain the problem first, identify the part likely to change and trace one request through the objects involved. Then describe the cost of that choice.

| Family | Central question | Examples |
| --- | --- | --- |
| Creational | How should the program create or copy objects? | Factory Method, Builder, Prototype, Singleton |
| Structural | How should components fit together? | Adapter, Bridge, Composite, Decorator, Facade, Flyweight |
| Behavioral | How should objects divide work or communicate? | Command, Observer, State, Strategy, Visitor |

A checkout illustrates the distinction. An Adapter translates a payment API. A Strategy selects a discount. A Decorator adds gift wrapping. If the shop offers a single fixed price, implementing all three may make the calculation harder to follow. A pattern can isolate a particular change while increasing object count and call depth.

### Running the examples

Each C# block is an independent console program. Replace `Program.cs` in a .NET 10 console project with one example at a time and run `dotnet run`. The lock example uses C# 13 and .NET 9 or later. The encryption example needs platform support for AES-GCM. Sample outputs illustrate behavior. They are not timing or memory benchmarks.

See the [design pattern catalog](https://refactoring.guru/design-patterns/catalog) for comparisons. The final questions explore combinations of patterns in applications.

### Table of Contents

- [Q1. What are design patterns in C# and why are they important?](DP-Question01.md)
- [Q2. How does a design pattern differ from an architectural pattern?](DP-Question02.md)
- [Q3. What is the factory method and how is it used?](DP-Question03.md)
- [Q4. Can you give an example of how to implement the singleton pattern in C#?](DP-Question04.md)
- [Q5. Can you please tell me what is the Observer Pattern in C# and how does it work?](DP-Question05.md)
- [Q6. How can you use the Decorator Pattern in C# to extend the behavior of an object dynamically?](DP-Question06.md)
- [Q7. What is the Command Pattern in C# and how is it used?](DP-Question07.md)
- [Q8. Can you explain the use of the builder pattern for constructing complex objects?](DP-Question08.md)
- [Q9. What is the Prototype pattern in C# and how does it differ from the Factory Method pattern?](DP-Question09.md)
- [Q10. How can you use the Facade pattern in C# to simplify a complex system?](DP-Question10.md)
- [Q11. How does the Adapter pattern integrate an existing API with a C# client?](DP-Question11.md)
- [Q12. Can you give an example of how to implement the Composite pattern in C# for creating a tree-like structure?](DP-Question12.md)
- [Q13. What is the State pattern in C# and how does it differ from a state machine?](DP-Question13.md)
- [Q14. How can you use the Template Method pattern in C# to define the steps of an algorithm and allow subclasses to provide their own implementation?](DP-Question14.md)
- [Q15. What is the Flyweight pattern in C# and how is it used to optimize memory usage?](DP-Question15.md)
- [Q16. Can you explain the use of the Bridge pattern in C# to separate the abstraction from its implementation?](DP-Question16.md)
- [Q17. What is the Chain of Responsibility pattern in C# and how is it used to handle events in a loosely coupled manner?](DP-Question17.md)
- [Q18. How can you use the Mediator pattern in C# to reduce coupling between objects?](DP-Question18.md)
- [Q19. What is the Interpreter pattern in C# and how is it used for language interpretation?](DP-Question19.md)
- [Q20. Can you explain the use of the Visitor pattern in C# for adding new operations to existing objects without modifying their source code?](DP-Question20.md)
- [Q21. How can .NET 9 and C# 13 affect the implementation of design patterns?](DP-Question21.md)
- [Q22. How would you use design patterns to create a shopping cart?](DP-Question22.md)
- [Q23. How would you use design patterns to develop a simple to-do app?](DP-Question23.md)
- [Q24. Can you develop a program using design patterns that implements AES Encryption/Decryption?](DP-Question24.md)
- [Q35. Can you design a blockchain in C# using design patterns? What design pattern would be ideal for such a project?](DP-Question35.md)
