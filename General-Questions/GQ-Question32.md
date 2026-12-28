# Question 32 - General Questions

## Can you please describe the features of C# and the CLR in the .Net framework?

C# targets both .NET Framework and modern .NET. The examples below illustrate language features and runtime services. Framework-specific behavior is identified separately.

---

### **C# Features**

#### 1. **Object-Oriented Programming (OOP)**
C# fully supports OOP concepts like encapsulation, inheritance, and polymorphism.

```csharp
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

```

Inside a method in the same project

```csharp
// Usage
Animal animal = new Dog();
animal.Speak(); // Dog barks, because Dog overrides the virtual Animal.Speak method
```

#### 2. **Strongly Typed Language**
C# ensures type safety, reducing errors at compile time.

```csharp
int num = 10; // Strongly typed
// num = "Hello"; // Compile-time error
```

#### 3. **Automatic Memory Management**
The runtime tracks reachable managed objects. Resource ownership is a separate concern.

```csharp
using (var reader = System.IO.File.OpenText("notes.txt"))
{
    Console.WriteLine(reader.ReadLine());
}
```

Assuming the file opens, leaving this block disposes the reader and closes its file even if reading throws. Managed memory can be reclaimed later. Clearing a variable only removes one reference. `GC.Collect()` neither calls `Dispose` nor waits for all finalizers. A class that only owns this reader needs no custom finalizer.

#### 4. **LINQ (Language Integrated Query)**
C# allows querying of data collections using SQL-like syntax.

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
var evenNumbers = numbers.Where(n => n % 2 == 0);

foreach (var num in evenNumbers)
{
    Console.WriteLine(num); // Output: 2, 4
}
```

#### 5. **Asynchronous Programming**
With `async` and `await`, C# simplifies asynchronous code.

```csharp
public async Task FetchData()
{
    Console.WriteLine("Fetching...");
    await Task.Delay(1000); // Simulates a delay
    Console.WriteLine("Data fetched");
}

// Usage
await FetchData();
```

#### 6. **Generics**
Generic classes and methods accept permitted type arguments that satisfy their declared constraints. A `where T : System.IComparable<T>` constraint, for example, lets the body call `CompareTo`.

```csharp
public class Box<T>
{
    public T Value { get; set; }
}

```

Inside a method in the same project

```csharp
Box<int> intBox = new Box<int> { Value = 10 };
Console.WriteLine(intBox.Value); // Output: 10
```

#### 7. **Properties**
C# provides properties to encapsulate fields with get and set accessors.

```csharp
public class Person
{
    public string Name { get; set; }
    public int Age { get; private set; }

    public Person(int age)
    {
        Age = age;
    }
}

// Usage
Person p = new Person(25);
p.Name = "John";
// p.Age = 30; // Compile-time error
```

---

### **Features of the CLR**

#### 1. **Common Type System (CTS)**
The CLR ensures that types used across languages are interoperable.

```csharp
int a = 10;   // CTS equivalent: System.Int32
string b = "Hello"; // CTS equivalent: System.String
```

#### 2. **Garbage Collection**
The GC traces references from roots such as live locals and static fields. Unreachable objects become candidates for reclamation, subject to finalization. A long-lived publisher can keep a subscriber reachable through an event handler. Unsubscribe when the subscription should end.

Small objects typically start in generation 0. Survivors may move to generation 1 and then 2. A generation 2 collection includes younger generations and the large object heap. Collections can compact memory, so object addresses can change. The GC does not directly release raw native allocations or operating system handles.

#### 3. **Just-In-Time (JIT) Compilation**
The Framework CLR can compile IL to native instructions on demand or use precompiled native images. Modern .NET also supports Native AOT on selected targets.

#### 4. **Code Access Security (CAS)**
CAS is a legacy .NET Framework mechanism. Modern .NET does not enforce CAS policy. Use OS process isolation and appropriate permissions for untrusted code.

#### 5. **Interoperability**
P/Invoke calls native exports. This example requires Windows and the System.Runtime.InteropServices namespace.

```csharp
[DllImport("user32.dll", CharSet = CharSet.Auto)]
public static extern int MessageBox(IntPtr hWnd, string text, string caption, uint type);

// Usage
MessageBox(IntPtr.Zero, "Hello, World!", "Title", 0);
```

#### 6. **Exception Handling**
CLR manages exceptions, providing a unified mechanism for error handling.

```csharp
try
{
    int x = 0;
    int y = 10 / x;
}
catch (DivideByZeroException ex)
{
    Console.WriteLine($"Exception: {ex.Message}");
}
```

#### 7. **Metadata and Reflection**
CLR uses metadata to provide runtime information about assemblies, classes, and methods.

```csharp
Type type = typeof(Person);
Console.WriteLine("Methods in Person class:");
foreach (var method in type.GetMethods())
{
    Console.WriteLine(method.Name);
}
```

#### 8. **Language Interoperability**
The CLR allows multiple languages (C#, VB.NET, F#, etc.) to coexist and interoperate.

---

### **Conclusion**

C# is a feature-rich language that integrates deeply with the CLR to provide a robust platform for building scalable and secure applications. Understanding these features with practical examples will demonstrate your technical acumen in an interview.

### Official references

- [Fundamentals of garbage collection - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)
- [File.OpenText(String) Method (System.IO)](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.opentext)
- [GC.Collect Method (System)](https://learn.microsoft.com/en-us/dotnet/api/system.gc.collect)
- [How to subscribe to and unsubscribe from events - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
- [using statement - ensure the correct use of disposable objects - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)
- [Finalizers - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/finalizers)
- [.NET Framework technologies unavailable on .NET 6+](https://learn.microsoft.com/en-us/dotnet/core/porting/net-framework-tech-unavailable)
- [Native AOT deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
- [Constraints on type parameters - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [override modifier - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)
