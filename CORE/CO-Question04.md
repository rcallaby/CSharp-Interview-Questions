# CORE - Question 04 - How do finalization and disposal differ?

**Disposal** lets the owner release a resource when work finishes. **Finalization** gives a type a fallback for directly owned native resources if explicit cleanup was missed. Neither operation directly reclaims the managed object.

## Who owns what?

| Example | Cleanup responsibility |
| --- | --- |
| Ordinary `List<int>` | The GC can reclaim unreachable managed storage. The list has no `Dispose` method. |
| A `StreamWriter` you create for a file | Dispose the writer to flush buffered text and close its underlying stream. The writer is managed. The OS file handle is native. |
| A writer supplied by a caller | Follow the ownership agreement. Leave a borrowed writer open. |
| An owned native handle | Prefer an appropriate `SafeHandle` subclass. Dispose it promptly. Its finalizer supplies fallback release. |

## How does using work?

```csharp
using System;
using System.IO;

public sealed class FileLogger : IDisposable
{
    private readonly StreamWriter writer;
    private bool disposed;

    public FileLogger(string path) => writer = new StreamWriter(path);

    public void Log(string message) => writer.WriteLine(message);

    public void Dispose()
    {
        if (disposed) return;
        disposed = true;
        writer.Dispose();
    }
}
```

Use the logger in a method like this.

```csharp
using (var logger = new FileLogger("log.txt"))
{
    logger.Log("Order accepted");
}
```

After successful acquisition, `using` arranges a `finally` that calls `Dispose` on normal exit, return or exception unwinding. A C# 8 `using var` declaration disposes at the end of its enclosing scope. For a resource implementing `IAsyncDisposable`, C# 8 introduced `await using` to await `DisposeAsync` in an async context.

The sealed logger owns a disposable managed object, so it forwards cleanup and needs no finalizer. Repeated disposal is harmless in this single-threaded example. The GC never calls `IDisposable.Dispose` merely because an object became unreachable.

## When would I write a finalizer?

Only consider one when the class directly owns a native resource that cannot reasonably be wrapped in a safe handle. C# syntax is `~TypeName()`. The compiler generates the override of `Object.Finalize`. You cannot invoke it directly.

In the conventional pattern, public `Dispose()` calls `Dispose(true)`, then `GC.SuppressFinalize(this)` after successful cleanup. The finalizer calls `Dispose(false)`. Both paths release directly owned native resources at most once. Only the explicit path disposes managed collaborators. The fallback must tolerate partial construction and must not throw.

An unreachable finalizable object may stay alive until finalization runs and a later collection reclaims it, assuming it remains unreachable. The runtime chooses the timing. Assigning `null` or calling `GC.Collect()` does not guarantee completed cleanup.

**Shutdown differs by runtime.** .NET Framework makes a best effort to run pending finalizers at shutdown. .NET Core and .NET 5+ do not run finalizers as a shutdown step. Use explicit disposal for work such as flushing a log.

### Official references

- [Implement a Dispose method - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)
- [StreamWriter](https://learn.microsoft.com/en-us/dotnet/api/system.io.streamwriter)
- [Cleaning up unmanaged resources - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/unmanaged)
- [Object.Finalize Method (System)](https://learn.microsoft.com/en-us/dotnet/api/system.object.finalize)
- [Finalizers - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/finalizers)
- [using statement - ensure the correct use of disposable objects - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)
- [Implement a DisposeAsync method - .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-disposeasync)
- [GC.Collect Method (System)](https://learn.microsoft.com/en-us/dotnet/api/system.gc.collect)
