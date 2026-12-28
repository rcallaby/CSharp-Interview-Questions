# Generic Types - Introduction

A generic declaration names type parameters. A constraint specifies which arguments are admissible and which operations the implementation can use. Variance answers a different question. Can a value of one constructed type be used as another?

For reference types, `IEnumerable<string>` converts to `IEnumerable<object>` because it produces elements. An `Action<object>` can serve as an `Action<string>` because it accepts every string. A mutable `List<string>` stays invariant. Treating it as a `List<object>` would allow insertion of a non-string.

C# 4 introduced declaration-site variance for generic interfaces and delegates. See Questions 6–8 for constraints and both conversion directions.

### Table of Contents

- [Q1. What is a generic type in C#?](GT-Question01.md)
- [Q2. How can you create a generic class in C#?](GT-Question02.md)
- [Q3. Can you explain the difference between a generic class and a non-generic class in C#?](GT-Question03.md)
- [Q4. What are the benefits of using generic types in C#?](GT-Question04.md)
- [Q5. Can you give an example of a generic method in C#?](GT-Question05.md)
- [Q6. What are the restrictions for using generic types in C#?](GT-Question06.md)
- [Q7. How can you create a generic interface in C#?](GT-Question07.md)
- [Q8. Can you explain the concept of type constraints in C#?](GT-Question08.md)
- [Q9. How can you implement generic algorithms in C#?](GT-Question09.md)
- [Q10. Can you explain the difference between a generic class and a class that uses a generic type as a parameter?](GT-Question10.md)

### Official references

- [Generic types and methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)
- [Constraints on type parameters - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
