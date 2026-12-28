# Question 5 - General Questions

## What is an abstract class in C# and when is it used?

An abstract class defines a base that cannot be instantiated directly. It may combine state and shared behavior with abstract members.

An intermediate class can defer remaining abstract members by declaring itself `abstract`. A concrete class needs a valid implementation for each one.

Here is an example of an abstract class in C#:

```csharp
public abstract class Shape
{
    public abstract double GetArea();
    public abstract double GetPerimeter();
}

public class Rectangle : Shape
{
    private double length;
    private double width;
    
    public Rectangle(double length, double width)
    {
        this.length = length;
        this.width = width;
    }
    
    public override double GetArea()
    {
        return length * width;
    }
    
    public override double GetPerimeter()
    {
        return 2 * (length + width);
    }
}

```
`Rectangle` implements both required operations from `Shape`. Its descendants may reuse those implementations.

Abstract classes are useful when you want to define a common interface and shared implementation for a group of related classes, but you also want to allow for individual implementation in each subclass. They are commonly used in frameworks and APIs to define a base class that provides common functionality for a set of related classes.

### Official references

- [abstract keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
