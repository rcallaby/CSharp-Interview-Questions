# Question 10 - General Questions

## What is the difference between a value type and a reference type in C#?

In C#, data types are categorized into two main categories: value types and reference types. The distinction between these two types is crucial because it affects how data is stored and manipulated in memory.

Value Types:

A value-type variable contains a value. Ordinary assignment and passing by value copy it. For a struct, that copies its fields, including any references. Two copies can therefore still refer to the same mutable object. A ref parameter can alias the original variable.

Examples of value types include:

Numeric Types:
```csharp
int x = 5;
int y = x; // y gets a copy of the value in x
y = 10;    // Changing y does not affect x

```
Enumerations:

```csharp
Color color1 = Color.Red;
Color color2 = color1; // color2 gets a copy of color1
color2 = Color.Green;  // Changing color2 does not affect color1

enum Color { Red, Green, Blue }
```
Structures:

```csharp
Point p1 = new Point { X = 2, Y = 3 };
Point p2 = p1;         // p2 gets a copy of p1
p2.X = 5;              // Changing p2 does not affect p1

struct Point { public int X; public int Y; }
```
Reference Types:

A reference-type variable holds a reference or null. Assignment copies the reference. Two variables can observe mutations to one object, but reassigning one variable leaves the other unchanged. A managed reference does not promise a fixed address because the GC can move objects.

Examples of reference types include:

Classes:
```csharp
Person person1 = new Person { Name = "Alice" };
Person person2 = person1;  // person2 references the same object as person1
person2.Name = "Bob";      // Changing person2 also changes person1

class Person { public string Name = string.Empty; }
```
Arrays:

```csharp
int[] arr1 = new int[] { 1, 2, 3 };
int[] arr2 = arr1;      // arr2 references the same array as arr1
arr2[0] = 5;            // Changing arr2 also changes arr1

```
Strings:

```csharp
string str1 = "Hello";
string str2 = str1;     // str2 references the same string as str1
str2 = "Hi";            // Changing str2 does not affect str1

```
### Does a value type always live on the stack?

No. An `int` field lives inside its containing object, and an `int[]` stores its elements inline in the array. A local may use a register or a stack slot, or be optimized away. A reference can itself be a local or a field.

```csharp
int count = 3;
object snapshot = count;  // Boxing copies the integer.
count++;
Console.WriteLine(snapshot); // 3
```

Boxing normally creates a managed object. Some JITs can eliminate a nonescaping allocation. The copy semantics remain the same.

### Official references

- [Value types - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types)
- [Reference types - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/reference-types)
- [Boxing and Unboxing - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)
- [Fundamentals of garbage collection - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)
- [What's new in .NET 9 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-9/runtime)
