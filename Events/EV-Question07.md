# Question 7 - Events

## How to use Delegates with Events? 

With `EventHandler<TEventArgs>`, the delegate signature already includes a sender and typed data. A custom delegate declaration is optional.

```csharp
#nullable enable
using System;
public sealed class ProgressEventArgs : EventArgs
{
    public ProgressEventArgs(int percent) => Percent = percent;
    public int Percent { get; }
}
public sealed class Job
{
    public event EventHandler<ProgressEventArgs>? Progress;
    public void Report(int percent) =>
        Progress?.Invoke(this, new ProgressEventArgs(percent));
}
public static class Observer
{
    public static void Watch(Job job)
    {
        EventHandler<ProgressEventArgs> show =
            (sender, e) => Console.WriteLine(e.Percent);
        job.Progress += show;
        try { job.Report(50); }
        finally { job.Progress -= show; }
    }
}
```

`Observer.Watch(new Job())` prints 50. The publisher decides when to notify. The observer owns its subscription lifetime.

### Official references

- [The `event` keyword - C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)
- [How to subscribe to and unsubscribe from events - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
- [How to raise base class events in derived classes - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-raise-base-class-events-in-derived-classes)
