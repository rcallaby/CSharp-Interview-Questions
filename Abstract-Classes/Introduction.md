# Abstract Classes - Introduction

An abstract class can own state, initialize it in a constructor and share implemented operations. It can declare zero or more abstract members. A concrete descendant must complete the remaining abstract contract. Intermediate abstract types can pass that responsibility along.

Choose a base class when several types share implementation and invariants. Choose an interface when unrelated types need the same capability. Since C# 8, a supported runtime can execute default interface methods. Instance fields still belong to the implementing type.

### Table of Contents

- [Q1. What is an abstract class in C#, and how does it differ from an interface?](AC-Question01.md)
- [Q2. How can abstract classes be used to implement the Template Method design pattern?](AC-Question02.md)
- [Q3. Can you give an example of how abstract classes can lead to implementation of anti-patterns such as the God Object pattern?](AC-Question03.md)
- [Q4. How can abstract classes be used to implement the Factory Method pattern?](AC-Question04.md)
- [Q5. Can you explain the SOLID principle of Single Responsibility and how it relates to abstract classes in C#?](AC-Question05.md)
- [Q6. How can abstract classes be used to implement the Dependency Inversion principle?](AC-Question06.md)
- [Q7. Can you explain the SOLID principle of Liskov Substitution and how it relates to abstract classes in C#?](AC-Question07.md)
- [Q8. What is the difference between an abstract class and a concrete class in C#, and how does this relate to the Open-Closed principle?](AC-Question08.md)
- [Q9. Can you give an example of how abstract classes can help to enforce the Interface Segregation principle?](AC-Question09.md)
- [Q10. How can abstract classes be used to implement the Strategy design pattern?](AC-Question10.md)
- [Q11. Is it possible to declare abstract methods as private in C#?](AC-Question11.md)
- [Q12. Is it possible for an abstract class to contain a main method in C#?](AC-Question12.md)
- [Q13. Is it possible in C# that a class inherit from multiple abstract classes?](AC-Question13.md)

### Official references

- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
