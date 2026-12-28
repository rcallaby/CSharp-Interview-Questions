# Question 3 - Generic Types

## Can you explain the difference between a generic class and a non-generic class in C#?

In C#, a generic class is a class that is parameterized by one or more type parameters. These type parameters are defined within angle brackets (<>) after the class name, and can be used to specify the type of data that the class will operate on. For example, the following is an example of a generic class in C# that operates on a type parameter T:

```csharp
public class MyGenericClass<T>
{
    private T myVariable;

    public MyGenericClass(T value)
    {
        myVariable = value;
    }

    public T MyMethod()
    {
        return myVariable;
    }
}

```
A non-generic class declares no type parameters of its own. It can still use several data types or declare generic methods. This example fixes its stored value to `int`.

```csharp
public class MyNonGenericClass
{
    private int myVariable;

    public MyNonGenericClass(int value)
    {
        myVariable = value;
    }

    public int MyMethod()
    {
        return myVariable;
    }
}

```
The distinction is whether the class declares type parameters. Only the example non-generic class fixes its stored value to `int`. A generic declaration can restrict type arguments with `where`.

### Official references

- [Generic types and methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)
