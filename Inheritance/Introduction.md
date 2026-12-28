# Inheritance - Introduction

Ask three questions about a call such as `animal.Speak()`.

1. Which members are accessible through the declared type? A derived class normally cannot access the private fields of its base.
2. Which signature does overload resolution select? For an ordinary statically typed call, the compiler uses the types available at the call site.
3. Is the selected member virtual? If so, the most derived override runs. A `new` declaration hides a member and starts a separate lookup path.

A class has at most one direct base class and can implement multiple interfaces. Constructors and finalizers are excluded from inheritance. The derived constructor selects a base constructor directly or through a chain of constructors.

### Table of Contents

- [Q1. What is inheritance in C# and how does it work?](IN-Question01.md)
- [Q2. Can you give an example of inheritance in C#?](IN-Question02.md)
- [Q3. What is the difference between single inheritance and multiple inheritance in C#?](IN-Question03.md)
- [Q4. How can you use inheritance to extend an existing class in C#?](IN-Question04.md)
- [Q5. Can you explain the concept of polymorphism and how it relates to inheritance in C#?](IN-Question05.md)
- [Q6. How can you use the "base" keyword in C# to call the base class constructor?](IN-Question06.md)
- [Q7. What is an abstract class in C# and how does it differ from a regular class?](IN-Question07.md)
- [Q8. Can you give an example of how to use inheritance to create a hierarchy of classes in C#?](IN-Question08.md)
- [Q9. What is an interface in C# and how is it related to inheritance?](IN-Question09.md)
- [Q10. How can you use inheritance and polymorphism together to achieve dynamic dispatch in C#?](IN-Question10.md)
- [Q11. What is the purpose of the base keyword in C#, and how is it used in inheritance?](IN-Question11.md)
- [Q12. Can you give an example of how to use the is operator and the as operator with inheritance in C#?](IN-Question12.md)
- [Q13. Can you discuss the differences between virtual methods and abstract methods in C#, and when each should be used?](IN-Question13.md)
- [Q14. How do you handle constructor inheritance in C#, and what is the role of the base keyword in constructor inheritance?](IN-Question14.md)
- [Q15. What is the difference between inheritance and composition in C# and when should you use each one?](IN-Question15.md)

### Official references

- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
- [Knowing When to Use Override and New Keywords - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
- [The base keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)
