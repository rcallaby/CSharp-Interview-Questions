# Question33 - General Questions

## Which improvements did .NET 9 introduce and how can C# developers use them?

.NET 9 introduces several key features that can greatly enhance the performance and flexibility of C# applications. Some of the notable improvements include:

1. **Enhanced JIT optimization**: The .NET 9 JIT can inline additional shared generic calls. Its 64-bit compiler can also reverse suitable loop counters. Both are optimization opportunities.

2. **NuGet Package Security Improvements**: .NET 9 introduces expanded auditing for NuGet packages, including the ability to scan for vulnerabilities in transitive dependencies. This feature helps developers better secure their projects by providing detailed insights into the security status of the libraries they rely on.

3. **Profile-guided optimization (PGO)**: Dynamic PGO was enabled by default in .NET 8. The .NET 9 JIT can use observed type frequencies to specialize selected checks and casts.

4. **Improvements to .NET Libraries**: Updates to libraries like `System.Text.Json` now include nullable reference type annotations, improving code clarity and reducing potential runtime issues. Additionally, LINQ has been updated with new methods for better data aggregation.

5. **Thread-local statics**: .NET 9 Native AOT can inline thread-local storage lookups on Windows x64, Linux x64 and Linux Arm64.

By leveraging these improvements in your C# code, you can significantly enhance performance, security, and maintainability:
- **Keep methods clear** and let the JIT decide when to inline. Verify hot paths with measurements.
- **Write straightforward loops**. The 64-bit JIT can reverse a counter used only to control the iteration count.
- **Ensure package security** by taking advantage of the improved NuGet auditing features, keeping your project free from known vulnerabilities.
- **Refactor code with nullable reference types** and take advantage of new LINQ methods to simplify data aggregation and handle nullability issues more safely.

These changes make .NET 9 an attractive update for projects requiring better performance, security, and modern development practices.

### Source Code Examples

Here are code examples that demonstrate some of the key improvements introduced in .NET 9 for C# developers:

### 1. **Enhanced JIT Inlining with Shared Generics**  
The .NET 9 JIT can inline more shared generic methods that require runtime lookups.

```csharp
// Example of a generic method that can now be inlined in .NET 9
public static bool Test<T>()
{
    return Callee<T>();
}

public static bool Callee<T>()
{
    return typeof(T) == typeof(int);
}

// In .NET 9, the JIT compiler can inline Callee<T> directly into Test<T>
```

Earlier JITs had restrictions on inlining shared generic code with runtime lookups. Whether this call is inlined depends on the type argument and compilation context.

### 2. **Optimized Loop Counter Direction**  
When a loop counter only controls the iteration count, the .NET 9 64-bit JIT may count down to zero to avoid a separate comparison instruction.

```csharp
// Typical loop in C#
for (int i = 0; i < 100; i++)
{
    DoSomething();
}

// Equivalent illustration of a possible 64-bit JIT transformation
for (int i = 100; i > 0; i--)
{
    DoSomething();
}
```

By changing the loop's counting direction, the compiler can optimize performance for certain architectures by reducing instruction cycles.

### 3. **Profile-Guided Optimization (PGO) for Type Checks**  
.NET 9 improves type checking by using profiling data from runtime execution to optimize type checks and casts. This reduces the overhead of dynamic type inspections.

```csharp
// A type test, with no guarantee of a particular optimization
public static void ProcessObject(object obj)
{
    if (obj is string s)
    {
        Console.WriteLine(s);
    }
    else
    {
        Console.WriteLine("Not a string");
    }
}
```

The string example illustrates a type test. It does not prove specialization. The JIT may already know how to check a sealed type efficiently.

### 4. **Thread-Local Static Optimization**  
.NET 9 optimizes access to thread-local static fields, reducing the need for additional instructions when accessing thread-specific data.

```csharp
public static class ThreadLocalExample
{
    // Thread-local storage (ThreadStatic attribute ensures each thread has its own copy)
    [ThreadStatic] public static int _counter;

    public static void IncrementCounter()
    {
        _counter++;
    }
}
```

The attribute gives each thread its own field. Inlining the storage lookup depends on the compiler and target listed above.

### 5. **NuGet Package Security Improvements**  
.NET 9 enhances the security of your projects by auditing transitive dependencies in NuGet packages, ensuring that your application doesn't rely on insecure libraries.

```bash
# To view transitive dependency vulnerabilities
dotnet nuget security report
```

This command gives you a security report detailing known vulnerabilities within your project's dependencies.

### Summary  
.NET 9 brings several performance optimizations that can significantly improve both runtime efficiency and security. By using these features in your C# code, you can see improved performance in method inlining, loop optimization, type checks, and thread-local storage. Additionally, leveraging the enhanced NuGet package auditing can help secure your application dependencies.

For more information, refer to the official .NET 9 updates:
- [What's new in .NET 9](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-9).

### Official references

- [What's new in .NET 9 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-9/runtime)
- [What's new in .NET 8 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/runtime)
- [ThreadStaticAttribute Class (System)](https://learn.microsoft.com/en-us/dotnet/api/system.threadstaticattribute)
