# Question 30 - General Questions

## What is Dynamic Dispatch in C# and how is it used?

Dynamic dispatch in C# refers to the process where the decision about which method to invoke is made at runtime, rather than compile time. It is used to enable polymorphism, allowing different implementations of a method to be executed depending on the runtime type of the object.

### **How Dynamic Dispatch Works**
Distinguish two forms of dispatch from runtime binding in C#.
1. **Virtual Methods**: Methods are declared with the `virtual` keyword in a base class and overridden in a derived class using the `override` keyword.
2. **Interfaces**: An instance call through an interface selects its mapped implementation. Static abstract interface calls use a constrained type parameter.
3. **Dynamic binding**: With a `dynamic` receiver, member lookup and overload resolution can occur at runtime. This can select even a nonvirtual member.

For a statically typed receiver, overload resolution normally occurs at compile time. A virtual call then uses the override for the actual instance. A nonvirtual call uses the selected member even when a derived type hides it.

### **Key Features**
- **Achieves Polymorphism**: Allows derived classes to provide specific implementations of a method that is defined in a base class.
- **Late Binding**: The actual method to execute is determined at runtime.

---

### **Example: Using Virtual Methods**

```csharp
using System;

public class Animal
{
    public virtual void Speak()
    {
        Console.WriteLine("Animal speaks");
    }
}

public class Dog : Animal
{
    public override void Speak()
    {
        Console.WriteLine("Dog barks");
    }
}

public class Cat : Animal
{
    public override void Speak()
    {
        Console.WriteLine("Cat meows");
    }
}

class Program
{
    static void Main()
    {
        Animal myAnimal = new Dog();
        myAnimal.Speak(); // Output: Dog barks

        myAnimal = new Cat();
        myAnimal.Speak(); // Output: Cat meows
    }
}
```

Here, `myAnimal.Speak()` uses dynamic dispatch to call the appropriate `Speak` method depending on the runtime type of `myAnimal`.

---

### What changes with method hiding?

If `Dog` instead declared `public new void Speak()`, then `Animal a = new Dog();` followed by `a.Speak();` would print `Animal speaks`. Calling `Speak()` through a `Dog` variable would print `Dog barks`. The hidden method leaves the original virtual chain intact.

### **Example: Using the `dynamic` Keyword**

The `dynamic` keyword allows method resolution at runtime, bypassing compile-time type checking.

```csharp
using System;

class Program
{
    static void Main()
    {
        dynamic value = "Hello";
        Console.WriteLine(value.Length); // Output: 5
        
        value = 42;
        Console.WriteLine(value + 10); // Output: 52
    }
}
```

In this example, the `dynamic` keyword defers type checking and method resolution to runtime.

---

### **When to Use Dynamic Dispatch**
1. **Virtual Methods and Polymorphism**: Use when designing a system with a shared base class and specific behaviors in derived classes.
2. **Dynamic Typing**: Use `dynamic` when interacting with objects whose types are not known at compile time, such as data from external libraries (e.g., COM objects, reflection).
3. **Interfaces**: Use when working with interface references to invoke methods implemented by the underlying runtime type.

### **Caveats**
1. **Performance**: The JIT can sometimes turn a virtual call into a direct call when it can determine the target. Runtime binding with `dynamic` has different costs. Measure before assuming a fixed penalty.
2. **Type Safety**: Using `dynamic` can introduce runtime errors that would otherwise be caught at compile time.

Dynamic dispatch is a powerful mechanism in C# for writing flexible and extensible code, but it should be used judiciously to balance performance and type safety.

### Official references

- [virtual keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual)
- [Using type dynamic - C#](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interop/using-type-dynamic)
- [Performance improvements in .NET 8](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/)
- [Knowing When to Use Override and New Keywords - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
