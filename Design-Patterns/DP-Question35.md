# Question 35 - Design Patterns

## Can you design a blockchain in C# using design patterns? What design pattern would be ideal for such a project?

There is no single ideal pattern. For a local **hash-linked log**, use a **Strategy** for the rule deciding which entries are admissible. Keep the link format stable. A private creation helper alone is not the subclass-based Factory Method pattern, and a process-local Singleton cannot coordinate network participants.

```csharp
using System;
using System.Collections.Generic;
using System.Security.Cryptography;
using System.Text;

var log = new Ledger(text => !string.IsNullOrWhiteSpace(text));
log.Append("First");
log.Append("Second");
Console.WriteLine(log.IsConsistent());

sealed record Block(string Previous, string Text, string Digest);
sealed class Ledger(Func<string, bool> accept)
{
    private static readonly string Start = new string('0', 64);
    private readonly List<Block> blocks = new();
    private static string Hash(string previous, string text)
    {
        byte[] bytes = new UTF8Encoding(false, true).GetBytes(previous + text);
        return Convert.ToHexString(SHA256.HashData(bytes));
    }
    public void Append(string text)
    {
        if (!accept(text)) throw new ArgumentException(nameof(text));
        string previous = blocks.Count == 0 ? Start : blocks[^1].Digest;
        blocks.Add(new Block(previous, text, Hash(previous, text)));
    }
    public bool IsConsistent()
    {
        string previous = Start;
        foreach (var b in blocks)
        {
            if (b.Previous != previous || b.Digest != Hash(previous, b.Text))
                return false;
            previous = b.Digest;
        }
        return true;
    }
}
```

Expected output

```text
True
```

Each input begins with a fixed-width 64-character hexadecimal predecessor followed by the payload. Validation starts at the first entry and checks every link and recorded digest. The single-writer example checks internal consistency only. It establishes neither trusted history nor agreement across nodes.

A distributed blockchain also needs a protocol for validation and consensus. Different nodes cannot freely choose conflicting admission policies. This example omits networking, persistent storage, transaction authorization and balances. For a single trusted writer, a transactional database is often simpler.

### References

- [NIST blockchain overview](https://csrc.nist.gov/pubs/ir/8202/final)
- [SHA256.HashData](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.sha256.hashdata)
- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
