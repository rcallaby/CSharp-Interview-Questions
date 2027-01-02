# Question 24 - Design Patterns

## Can you develop a program using design patterns that implements AES Encryption/Decryption?

Use a **Facade** to keep authenticated encryption and decryption behind two operations. Each operation owns its `AesGcm` instance. Sharing one disposable, mutable provider as a Singleton creates ownership and concurrency problems. This .NET 8+ example uses one fresh key per demonstration and encrypts exactly one message with it.

```csharp
using System;
using System.Security.Cryptography;
using System.Text;

if (!AesGcm.IsSupported) throw new PlatformNotSupportedException();
byte[] key = RandomNumberGenerator.GetBytes(32);
try
{
    var packet = Messages.Seal(key, Encoding.UTF8.GetBytes("Hello"));
    Console.WriteLine(Encoding.UTF8.GetString(Messages.Open(key, packet)));
    packet.Tag[0] ^= 1;
    try
    {
        Messages.Open(key, packet);
        throw new InvalidOperationException("Expected authentication failure");
    }
    catch (AuthenticationTagMismatchException)
    {
        Console.WriteLine("Rejected");
    }
}
finally { CryptographicOperations.ZeroMemory(key); }

sealed record Packet(byte[] Nonce, byte[] Body, byte[] Tag);
static class Messages
{
    public static Packet Seal(byte[] key, byte[] data)
    {
        byte[] nonce = RandomNumberGenerator.GetBytes(12);
        byte[] body = new byte[data.Length];
        byte[] tag = new byte[16];
        using var aes = new AesGcm(key, 16);
        aes.Encrypt(nonce, data, body, tag);
        return new Packet(nonce, body, tag);
    }
    public static byte[] Open(byte[] key, Packet packet)
    {
        byte[] result = new byte[packet.Body.Length];
        using var aes = new AesGcm(key, 16);
        aes.Decrypt(packet.Nonce, packet.Body, packet.Tag, result);
        return result;
    }
}
```

Expected output

```text
Hello
Rejected
```

The second call tests authentication failure. Only return plaintext after successful verification. Store the nonce and tag with the ciphertext and keep the key separate. Never reuse a nonce with the same key. This demonstration does not implement a long-lived key or nonce management scheme. Use a managed key service and a reviewed uniqueness policy for repeated encryption.

A Strategy interface is useful only when the caller genuinely needs interchangeable implementations with equivalent protection. A design pattern cannot establish cryptographic safety.

### References

- [AesGcm.Encrypt](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.aesgcm.encrypt?view=net-10.0)
- [AesGcm.Decrypt](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.aesgcm.decrypt)
- [Cross-platform cryptography](https://learn.microsoft.com/en-us/dotnet/standard/security/cross-platform-cryptography)
