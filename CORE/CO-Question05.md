# CORE - Question 05 - What are the benefits of JIT compilation in .NET Core?

A just-in-time (JIT) compiler translates Common Intermediate Language (CIL) into native instructions while the program runs. On CoreCLR, a method without suitable precompiled code is typically compiled when first needed. Later calls can reuse the generated code.

## What can the JIT optimize?

* **Hardware selection.** The JIT can use available CPU instructions for supported vector operations. A scalar loop alone does not guarantee SIMD.
* **Inlining.** The JIT can substitute a small method body into its caller, exposing further simplifications.
* **Hot code.** Tiered compilation lets the runtime start with quick JIT or ReadyToRun code and recompile selected methods with more optimization. It is enabled by default on CoreCLR from .NET Core 3.0. Dynamic profile-guided optimization (PGO), enabled by default in .NET 8, uses observations such as branch frequencies to guide later optimization.

```csharp
using System.Numerics;

public static class VectorMath
{
    public static Vector<float> Multiply(Vector<float> a, Vector<float> b) => a * b;
}
```

This method explicitly requests element-wise multiplication with `Vector<float>`. Single instruction, multiple data (SIMD) instructions can process several elements at once. `Vector.IsHardwareAccelerated` reports general support for accelerated vector operations. To verify the instructions used by a particular method or loop, inspect the generated machine code for that build and CPU.

## Is an expression tree already a delegate?

An expression tree represents code as data. You can inspect its operations or pass it to a query provider for translation. A delegate is a callable value. The target type of the same lambda determines which one the C# compiler creates.

```csharp
using System;
using System.Linq.Expressions;

public static class SquareExample
{
    public static void Run()
    {
        Func<int, int> direct = x => x * x;
        Expression<Func<int, int>> tree = x => x * x;

        Console.WriteLine(tree.Body.NodeType); // Multiply
        Func<int, int> fromTree = tree.Compile();
        Console.WriteLine(direct(5));          // 25
        Console.WriteLine(fromTree(5));        // 25
    }
}
```

`tree.Compile()` returns a delegate. The delegate executes the calculation when invoked. On runtimes that support dynamic code generation, the implementation can generate code at runtime. `Compile(preferInterpretation: true)` requests interpretation when available. Native AOT uses the interpreter for `System.Linq.Expressions`. A call to `Compile()` alone therefore tells you neither that the JIT ran nor which delegate is faster.

## How do JIT, ReadyToRun and Native AOT differ?

These options describe modern .NET. The original .NET Core releases predate Native AOT publishing.

| Publishing choice | Consequence |
| --- | --- |
| IL with JIT | Compiling methods consumes CPU time and can delay first use. The runtime can adapt code to actual execution. |
| ReadyToRun | Native code alongside IL can reduce startup work and increase file size. The JIT can compile uncovered methods, and tiered compilation can replace frequently used precompiled code. |
| Native AOT | The published program includes native code and runtime services such as GC. The app runs without a JIT. Dynamic code emission via Reflection.Emit is unavailable. |

## How would you compare performance?

For the square example, measure tree construction and delegate creation separately from repeated invocation. To measure steady-state calls, create both delegates before timing, warm them up, supply the same varying inputs and consume the results. Exclude console output from the timed work. Report the measured results with the runtime, CPU and build configuration.

For a command-line tool, measure time to first result. For a service, measure both startup and sustained throughput. Keep the workload, architecture and runtime version fixed. Compare published sizes with equivalent dependencies.

### Official references

- [Compilation config settings - .NET](https://learn.microsoft.com/en-us/dotnet/core/runtime-config/compilation)
- [What's new in .NET 8 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/runtime)
- [Use SIMD and hardware intrinsics in .NET - .NET](https://learn.microsoft.com/en-us/dotnet/standard/simd)
- [ReadyToRun deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/ready-to-run)
- [Native AOT deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
- [Executing expression trees](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/expression-trees/expression-trees-execution)
- [Expression&lt;TDelegate&gt;.Compile overloads](https://learn.microsoft.com/en-us/dotnet/api/system.linq.expressions.expression-1.compile)
- [Vector.IsHardwareAccelerated](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.vector.ishardwareaccelerated)
- [Managed execution process](https://learn.microsoft.com/en-us/dotnet/standard/managed-execution-process)
