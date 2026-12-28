# Question 5 - Inheritance

## Can you explain the concept of polymorphism and how it relates to inheritance in C#?

For a statically typed call, the declared type controls member lookup. Virtual dispatch then selects the most derived override of the chosen member.

```csharp
public class Animal
{
    public virtual string Speak() => "animal";
    public string Label() => "Animal";
}
public class Dog : Animal
{
    public override string Speak() => "woof";
    public new string Label() => "Dog";
}
public static class Example
{
    public static void Run()
    {
        Dog dog = new Dog();
        Animal animal = dog;
        System.Console.WriteLine(animal.Speak()); // woof
        System.Console.WriteLine(animal.Label()); // Animal
        System.Console.WriteLine(dog.Label());    // Dog
    }
}
```

`new` documents intentional hiding. Omitting it here normally generates a warning and still hides the member. A `new virtual` declaration can start a separate virtual chain.

### Official references

- [Polymorphism - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism)
- [Knowing When to Use Override and New Keywords - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
