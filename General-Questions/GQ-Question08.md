# Question 8 - General Questions

## What is a constructor in C# and what are its different types?

In C#, a constructor is a special method that is called when an object of a class is created. The purpose of a constructor is to initialize the state of an object with some initial values.

Class constructors are instance or static. Neither kind is inherited. An instance constructor can delegate with `this(...)` or select a base constructor with `base(...)`.

Instance Constructors: An instance constructor is used to initialize the instance variables of a class. It is called when an object of the class is created using the new keyword. An instance constructor has the same name as the class and does not have a return type.
Here is an example of an instance constructor:

```
public class MyClass {
    public int x;
    public int y;

    public MyClass(int x, int y) {
        this.x = x;
        this.y = y;
    }
}

```
An explicit static constructor has no parameters or access modifier. It runs automatically at most once per closed type in a given application domain. Merely declaring a variable need not trigger it.
Here is an example of a static constructor:

```
public class MyClass {
    public static int x;
    public static int y;

    static MyClass() {
        x = 10;
        y = 20;
    }
}
```
Instance constructors can be overloaded using distinct signatures. A class has at most one static constructor.

### Official references

- [The base keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)
- [Static Constructors - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-constructors)
- [Classes - C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)
