# CORE - Question 01 - Please explain the differences between .Net and the .Net Framework?

The terms **.NET** and **.NET Framework** are closely related, but they refer to **different generations and implementations** of the .NET platform. This confusion is common—so let's break it down clearly with comparisons, history, examples, and visuals (if you’d like one later).

---

## Summary: What’s the Difference?

| Feature               | **.NET Framework**                           | **.NET (Core / 5 and later)**                     |
| --------------------- | -------------------------------------------- | ------------------------------------------------- |
| **Platform**          | Windows-only                                 | Cross-platform (Windows, Linux, macOS)            |
| **Release Year**      | 2002                                         | .NET Core: 2016; .NET 5+: 2020+                   |
| **Current Status**    | Legacy (maintenance mode)                    | Actively developed and recommended                |
| **Deployment** | Installed framework, with private or shared assemblies | Framework-dependent or self-contained |
| **App Models**        | WinForms, WPF, ASP.NET, WCF                  | ASP.NET Core, WinForms/WPF (Windows only), Blazor |
| **Open Source?**      | Partially                                    | Fully Open Source (.NET Foundation)               |
| **Unified Platform?** | No – multiple versions for different targets | Yes – “One .NET” for all workloads                |

---

## Historical Context

### .NET Framework

* Introduced in **2002** with .NET 1.0
* Built **only for Windows**
* Supports:

  * ASP.NET (WebForms, MVC)
  * WinForms
  * WPF
  * WCF
  * WF (Workflow)
  * Entity Framework (classic)
* Latest version: **.NET Framework 4.8.1** (still supported, but **no new features** planned)

### .NET (aka .NET Core / .NET 5+)

* Introduced as **.NET Core** in **2016**
* Evolved into unified **.NET 5** in **2020**
* Fully **cross-platform**
* Modular, cloud-friendly, open-source
* Supports:

  * ASP.NET Core (Web APIs, Blazor, SignalR)
  * Console apps
  * WinForms/WPF (Windows only)
  * MAUI (cross-platform UI)
  * gRPC, microservices, cloud-native apps

---

##  Example Scenarios

### Example 1: Web Application

* **.NET Framework**

  ```csharp
  public class HomeController : Controller
  {
      public ActionResult Index() => View();
  }
  ```

  * Runs only on Windows
  * Uses classic ASP.NET MVC/WebForms

* **.NET 6+**

  ```csharp
  var builder = WebApplication.CreateBuilder(args);
  var app = builder.Build();
  app.MapGet("/", () => "Hello from .NET!");
  app.Run();
  ```

  * Minimal API
  * Cross-platform
  * High-performance server (Kestrel)

---

## Technical Differences

| Category            | .NET Framework                    | .NET (Core / 5+)                       |
| ------------------- | --------------------------------- | -------------------------------------- |
| Runtime | .NET Framework CLR | Typically CoreCLR on desktop and server, with alternatives by target |
| Packaging | Private assemblies or shared assemblies in the GAC | App dependencies and shared frameworks |
| Project files       | `.csproj` (old MSBuild format)    | Modern SDK-style `.csproj`             |
| GC & JIT | Generational GC and JIT, with native images possible | Generational GC on CoreCLR, configurable tiered JIT, Native AOT available for supported targets |
| Deployment          | Requires full framework installed | Can bundle everything (self-contained) |
| Mobile support      | ❌ No                              | ✅ via MAUI/Xamarin                     |
| WebAssembly support | ❌ No                              | ✅ via Blazor WASM                      |

---

## When to Use Each?

| If you’re…                                    | Use…                                     |
| --------------------------------------------- | ---------------------------------------- |
| Maintaining a large legacy Windows app        | .NET Framework                           |
| Building new apps (web, cloud, microservices) | A supported modern .NET release |
| Targeting Linux/macOS or containers           | .NET                                     |
| Comparing runtime performance | Measure startup, throughput and memory for the target workload |
| Using Windows Forms or WPF                    | .NET 6+ (Windows only) or .NET Framework |

---

## Does a unified platform mean one runtime?

Modern .NET shares an SDK and libraries across workloads. The execution engine can vary. For example, .NET 10 Android projects used Mono by default, while typical desktop applications used CoreCLR. .NET Framework remains a separate Windows product. Check target APIs and native dependencies before assuming a library is portable.

### Official references

- [Overview of .NET Framework - .NET Framework](https://learn.microsoft.com/en-us/dotnet/framework/get-started/overview)
- [Breaking change - CoreCLR replaces Mono runtime for .NET mobile apps - .NET](https://learn.microsoft.com/en-us/dotnet/core/compatibility/maui/11/mobile-runtime-replacement)
- [.NET application publishing overview - .NET](https://learn.microsoft.com/en-us/dotnet/core/deploying/)
- [Compilation config settings - .NET](https://learn.microsoft.com/en-us/dotnet/core/runtime-config/compilation)
