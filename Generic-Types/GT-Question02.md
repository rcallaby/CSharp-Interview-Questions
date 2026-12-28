# Question 2 - Generic Types

## How can you create a generic class in C#?

Put the parameter list after the class name. The constructed type `MyGenericClass<int>` fixes `T` as `int` even when used only in a declaration.

```csharp
public class MyGenericClass<T>
{
    private T myVariable;

    public MyGenericClass(T variable)
    {
        myVariable = variable;
    }

    public T GetVariable()
    {
        return myVariable;
    }
}

```
The constructor accepts a `T` and `GetVariable()` returns the same type.

To use this generic class, you can create an instance of it with a specific type, like this:

```csharp
MyGenericClass<int> myIntClass = new MyGenericClass<int>(42);
int myInt = myIntClass.GetVariable(); // returns 42

```
In this example, we've instantiated the MyGenericClass with the type parameter int, and passed in the value 42 to the constructor. We then call the GetVariable method to retrieve the value, which is returned as an int.

### Official references

- [Generic types and methods - C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)
