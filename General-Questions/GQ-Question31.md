# Question 31 - General Questions

## How does assembly language differ from CIL and the CLR?

**Assembly language** uses mnemonics for a particular instruction set. An assembler encodes those instructions as machine code. The CPU executes the encoded instructions.

**Common Intermediate Language (CIL or IL)** is an instruction set used in .NET assemblies. An assembly can contain both method bodies and metadata describing types and members. The **CLR** is the runtime that loads and executes managed code. It provides services including garbage collection and exception handling.

### How does the same addition look at each level?

C# method inside a class, using unchecked integer addition.

```csharp
public static int Add(int a, int b) => unchecked(a + b);
```

One possible CIL method body.

```cil
.maxstack 2
ldarg.0
ldarg.1
add
ret
```

The loads push two integers onto the CIL evaluation stack. The addition consumes them and pushes one result. The return consumes that result. This abstract stack does not require physical stack storage for each value.

One possible x64 instruction sequence when the arguments arrive in ECX and EDX and the result goes in EAX.

```asm
mov eax, ecx
add eax, edx
ret
```

The JIT could emit different instructions or inline the method into its caller. Neither example requires a managed heap allocation for the sum.

### What changes at deployment?

CoreCLR can JIT-compile IL as needed. ReadyToRun can supply native method bodies and still use JIT compilation. Native AOT produces target-specific machine code before execution and retains managed runtime services, including GC.

The presence of native instructions does not tell you whether a program uses GC. Similarly, portable IL can depend on platform-specific APIs. Compare measured results for a particular build, CPU and workload.

### Official references

- [Managed Execution Process - .NET](https://learn.microsoft.com/en-us/dotnet/standard/managed-execution-process)
- [Common Language Runtime (CLR) overview - .NET](https://learn.microsoft.com/en-us/dotnet/standard/clr)
- [OpCodes.Ldarg_0 Field (System.Reflection.Emit)](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.ldarg_0)
- [OpCodes.Add Field (System.Reflection.Emit)](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.add)
- [ReadyToRun deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/ready-to-run)
- [Native AOT deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
