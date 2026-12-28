# Question 4 - General Questions

## Can you explain polymorphism and how it is achieved in C#?

Polymorphism is a concept in object-oriented programming (OOP) that allows objects of different types to be treated as if they were the same type, providing a way to write code that is more flexible and reusable.

In C#, polymorphism can be achieved in several ways, including:

**Overloading** supplies different signatures. For statically typed calls, the compiler uses the available argument and receiver types to select an overload.

**Overriding** specializes an inherited virtual or abstract member. A call through the base contract dispatches to the most derived override. A `new` member hides the inherited name.

**Interface dispatch** uses the implementation mapped to the interface member. An implementation may be implicit, explicit or provided by a supported default interface member.

Here's an example that shows how polymorphism can be achieved using method overriding in C#:

```csharp
public class Animal {
    public virtual void MakeSound() {
        Console.WriteLine("Animal makes a sound.");
    }
}

public class Cat : Animal {
    public override void MakeSound() {
        Console.WriteLine("Meow.");
    }
}

public class Dog : Animal {
    public override void MakeSound() {
        Console.WriteLine("Woof.");
    }
}

```

Inside a method in the same project

```csharp
// Usage
Animal animal1 = new Cat();
animal1.MakeSound(); // outputs "Meow."

Animal animal2 = new Dog();
animal2.MakeSound(); // outputs "Woof."

```
In this example, we have a base class Animal with a virtual MakeSound() method. The Cat and Dog classes inherit from Animal and override the MakeSound() method with their own implementation. We can then create instances of Cat and Dog, but store them in variables of type Animal. When we call the MakeSound() method on these variables, the overridden version of the method in the corresponding subclass is executed.

### Official references

- [Polymorphism - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism)
- [Knowing When to Use Override and New Keywords - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
- [interface keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)
