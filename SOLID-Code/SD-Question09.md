# Question 9 - SOLID

## How can you use Interfaces in C# to reduce coupling and improve maintainability?

An interface can let a client express the smallest capability it uses. Here the client controls a trip without depending on how a vehicle stores fuel or changes gears.

```csharp
using System;

Trip(new Car());
Trip(new Bicycle());

static void Trip(IVehicle vehicle)
{
    vehicle.Start();
    vehicle.Stop();
}

interface IVehicle { void Start(); void Stop(); }
sealed class Car : IVehicle
{
    public void Start() => Console.WriteLine("Drive");
    public void Stop() => Console.WriteLine("Brake");
}
sealed class Bicycle : IVehicle
{
    public void Start() => Console.WriteLine("Pedal");
    public void Stop() => Console.WriteLine("Brake");
}
```

Expected output

```text
Drive
Brake
Pedal
Brake
```

The contract here means start and stop movement. If `Start` meant start an engine, a bicycle would be a poor substitute. ISP favors contracts shaped by client needs. Adding a `Refuel` member would burden clients and implementers that have no use for it. An interface mirroring every concrete member may offer little separation.

### References

- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
