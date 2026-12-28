# Sealed Classes - Introduction

A sealed class closes inheritance for the whole type. A `sealed override` closes only one inherited virtual member. A derived class can hide an accessible sealed override with a new declaration, but calls through the base contract still reach the sealed implementation.

Sealing makes a design decision about extension. It does not guarantee immutability, confidentiality or a measurable speedup.

### Table of Contents

- [Q1. What is a sealed class in C# and why is it used?](SC-Question01.md)
- [Q2. Can you give an example of how to declare a sealed class in C#?](SC-Question02.md)
- [Q3. What is the difference between a sealed class and an unsealed class in C#?](SC-Question03.md)
- [Q4. How can you use a sealed class to prevent inheritance in C#?](SC-Question04.md)
- [Q5. What are the benefits of using a sealed class in C#?](SC-Question05.md)
- [Q6. Is it possible for a sealed class to be used as a base class in C#?](SC-Question06.md)
- [Q7. Is it possible for a sealed class in C# to define virtual methods?](SC-Question07.md)
- [Q8. Is it possible for a non-child class to define sealed methods in C#?](SC-Question08.md)

### Official references

- [sealed modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
