# CORE - Question 03 - How does CoreCLR differ from the .NET Framework CLR?

**CLR** stands for Common Language Runtime. In this comparison, the Framework CLR is the Windows runtime shipped with .NET Framework. CoreCLR is the cross-platform implementation used by .NET Core and many modern .NET applications.

| Topic | .NET Framework CLR | CoreCLR |
| --- | --- | --- |
| Deployment | Installed as part of .NET Framework on Windows | Shared runtime or a runtime bundled with the app on supported platforms |
| Code execution | JIT compilation or precompiled native images | JIT compilation, including configurable tiering, and ReadyToRun images |
| Loading | Multiple application domains are supported | One application domain. Collectible assembly load contexts support unloading |
| Managed memory | Generational GC, workstation or server | Generational GC, workstation or server |

Both runtimes load types, process exceptions and track managed references. For example, an array kept in a live static field can survive repeated collections on either runtime. Switching to server GC cannot fix that retention. Remove the reference when the application no longer needs the array.

## How can I tell what is running?

```csharp
using System;
using System.Runtime;
using System.Runtime.InteropServices;

Console.WriteLine(RuntimeInformation.FrameworkDescription);
Console.WriteLine(GCSettings.IsServerGC);
```

This snippet uses C# 9 top-level statements. The first line of output describes the framework product and version. The second reports whether server GC is active. A product string such as `.NET 10.0.0` alone does not identify the engine. For example, .NET 10 mobile targets such as Android used Mono by default.

For an interview, name the target and deployment before discussing performance. A Native AOT application runs without a JIT and still uses runtime services such as GC. Startup, throughput and memory use depend on the workload.

### Official references

- [Common Language Runtime (CLR) overview - .NET](https://learn.microsoft.com/en-us/dotnet/standard/clr)
- [Ngen.exe (Native Image Generator) - .NET Framework](https://learn.microsoft.com/en-us/dotnet/framework/tools/ngen-exe-native-image-generator)
- [Breaking change - CoreCLR replaces Mono runtime for .NET mobile apps - .NET](https://learn.microsoft.com/en-us/dotnet/core/compatibility/maui/11/mobile-runtime-replacement)
- [GCSettings.IsServerGC Property (System.Runtime)](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.gcsettings.isservergc)
- [RuntimeInformation.FrameworkDescription Property (System.Runtime.InteropServices)](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.runtimeinformation.frameworkdescription)
- [Workstation vs. server garbage collection (GC) - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/workstation-server-gc)
- [.NET Framework technologies unavailable on .NET 6+](https://learn.microsoft.com/en-us/dotnet/core/porting/net-framework-tech-unavailable)
- [ReadyToRun deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/ready-to-run)
- [Native AOT deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
