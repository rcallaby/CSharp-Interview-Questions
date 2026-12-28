# Question 2 - Inheritance

## Can you give an example of inheritance in C#?

A derived class can reuse accessible base members and add members of its own. Constructors and finalizers are excluded from inheritance. Private base fields remain accessible to the base implementation.

Here is an example of inheritance in C#:

```csharp
// base class
public class Animal
{
    public string Name { get; set; }
    public int Age { get; set; }
    
    public void Eat()
    {
        Console.WriteLine("The animal is eating.");
    }
}

// derived class
public class Cat : Animal
{
    public void Meow()
    {
        Console.WriteLine("The cat is meowing.");
    }
}

```

Inside a method in the same project

```csharp
// usage
Cat cat = new Cat();
cat.Name = "Fluffy";
cat.Age = 3;
cat.Eat(); // output: "The animal is eating."
cat.Meow(); // output: "The cat is meowing."

```
In this example, the Cat class is a derived class of the Animal class. The Cat class inherits the Name and Age properties, as well as the Eat() method from the Animal class. It also has its own Meow() method that is specific to cats.

When an instance of the Cat class is created, it can access both the inherited members from the Animal class and its own members, as shown in the usage section.

### Official references

- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
- [Object-oriented programming - inheritance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance)
