# CORE - Question 05 - What are the benefits of JIT compilation in .NET Core?

A just-in-time compiler translates Common Intermediate Language (CIL) into native instructions while the program runs. On CoreCLR, a method without suitable precompiled code is typically compiled when first needed. Later calls can reuse the generated code.

## What can the JIT optimize?

* **Hardware selection.** The JIT can use available CPU instructions for supported vector operations. A scalar loop alone does not guarantee SIMD.
* **Inlining.** The JIT can substitute a small method body into its caller, exposing further simplifications.
* **Hot code.** Tiered compilation lets the runtime start with quick JIT or ReadyToRun code and recompile selected methods with more optimization. It is enabled by default on CoreCLR from .NET Core 3.0. Dynamic profile-guided optimization became enabled by default in .NET 8.

```csharp
using System.Numerics;

static Vector<float> Multiply(Vector<float> a, Vector<float> b) => a * b;
```

This method explicitly multiplies corresponding vector elements. Check `Vector.IsHardwareAccelerated` for hardware support and inspect generated instructions to verify a particular optimization. Neither inlining nor recompilation follows a fixed request count.

## What does compilation cost?

| Publishing choice | Consequence |
| --- | --- |
| IL with JIT | Compiling methods consumes CPU time and can delay first use. The runtime can adapt code to actual execution. |
| ReadyToRun | Native code alongside IL can reduce startup work and increase file size. Some methods still need JIT compilation. |
| Native AOT | The published program includes native code and runtime services such as GC. No runtime JIT is required. Dynamic code emission via Reflection.Emit is unavailable. |

For a command-line tool, measure time to first result. For a service, measure both startup and sustained throughput. Keep the workload, architecture and runtime version fixed. Compare published sizes with equivalent dependencies and make sure a benchmark consumes its result so the optimizer cannot simply discard the work.

### Official references

- [Compilation config settings - .NET](https://learn.microsoft.com/en-us/dotnet/core/runtime-config/compilation)
- [What's new in .NET 8 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/runtime)
- [Use SIMD and hardware intrinsics in .NET - .NET](https://learn.microsoft.com/en-us/dotnet/standard/simd)
- [ReadyToRun deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/ready-to-run)
- [Native AOT deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
