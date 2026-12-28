# Summary: .NET Core Interview Questions in the Context of C# Development

Modern .NET continues .NET Core under the .NET name from version 5 onward. .NET Framework remains a separate Windows implementation. A shared platform name does not imply a single execution engine.

The core distinction between **.NET Core** and the **.NET Framework** lies in flexibility, performance, and cross-platform capabilities. Unlike the Windows-only .NET Framework, .NET Core is platform-agnostic and open-source, allowing developers to build and deploy applications across Windows, macOS, and Linux. Understanding these differences is critical during interviews, especially for backend or full-stack roles involving ASP.NET Core.

**.NET Standard** specifies APIs shared by compatible implementations. Choose a modern .NET target for new applications and consider .NET Standard 2.0 for a library that must also run on compatible .NET Framework versions.

Another important concept is the **dependency injection (DI)** model in .NET Core, which is built into the framework by default. In contrast to .NET Framework, where DI must be manually integrated via third-party libraries like Autofac or Unity, .NET Core simplifies service management through its built-in `IServiceCollection` and `IServiceProvider`. This feature is central to ASP.NET Core and is often assessed in architectural or design-pattern questions.

Middleware is another topic where .NET Core differentiates itself. Unlike the old pipeline model of HttpModules and HttpHandlers in the .NET Framework, **middleware in .NET Core** is modular, composable, and linear. Candidates are frequently asked to describe how middleware components are used in the request pipeline to manage tasks like logging, authentication, and routing.

For deployment, distinguish **framework-dependent** apps from **self-contained** apps that carry their runtime. A runtime identifier such as `win-x64` selects a target. It does not select Native AOT. CoreCLR commonly JIT-compiles methods, ReadyToRun can supply precompiled code, and Native AOT publishes native code with runtime support including GC.

Modern ASP.NET Core applications use `appsettings.json` and environment variables for configuration, replacing the rigid and centralized `web.config`. This decoupled configuration system, along with dependency injection, gives developers fine-grained control over environment-specific behavior.

**Workstation and server GC** are two collector configurations. Background collection is a separate option for generation 2 that allows younger generations to be collected while it runs. .NET Framework 4 supported background workstation GC and 4.5 added background server GC. Both configurations are also available on modern CoreCLR.

Interviewers also often assess familiarity with performance-focused features like `Span<T>` and `Memory<T>`, which enable low-allocation, high-performance memory access—especially relevant in high-throughput systems like APIs or real-time applications.

Additionally, a candidate may be asked to explain the role of **`IHostedService`** and background services in .NET Core, which are used for long-running tasks outside the context of a request/response lifecycle. This is particularly important in microservice architectures or systems that require scheduled processing.

The shift from **IIS to Kestrel** as the default web server in ASP.NET Core is another noteworthy topic. Kestrel is lightweight, high-performance, and cross-platform. Candidates are expected to understand how it can be used alone or with a reverse proxy like IIS or Nginx for enhanced security and load balancing.

In summary, these interview questions collectively probe a candidate's understanding of the architecture, tooling, and philosophy behind modern .NET Core and C# development. A strong grasp of these concepts not only demonstrates technical competency but also shows readiness for modern enterprise application development in the evolving .NET ecosystem.


### Table of Contents

- [Question 01 - Please explain the differences between .Net and the .Net Framework?](https://github.com/rcallaby/CSharp-Interview-Questions/blob/main/CORE/CO-Question01.md)
- [Question 02 - Please tell me what is included in .Net and the reasons why some components aren't included in .Net Core](https://github.com/rcallaby/CSharp-Interview-Questions/blob/main/CORE/CO-Question02.md)
- [Question 03 - How does CoreCLR differ from the .NET Framework CLR?](CO-Question03.md)
- [Question 04 - How do finalization and disposal differ?](CO-Question04.md)
- [Question 05 - What are the benefits of JIT compilation?](CO-Question05.md)

### Official references

- [.NET Standard overview - .NET](https://learn.microsoft.com/en-us/dotnet/standard/net-standard)
- [Introduction to .NET - .NET](https://learn.microsoft.com/en-us/dotnet/core/introduction)
- [.NET application publishing overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/)
- [Workstation vs. server garbage collection (GC) - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/workstation-server-gc)
- [Background garbage collection - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/background-gc)
- [Native AOT deployment overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
