# Question 12 - Design Patterns

## Can you give an example of how to implement the Composite pattern in C# for creating a tree-like structure?

**Composite** lets a client perform a common operation on a leaf or a group. A group performs the operation recursively on its children. Keep child management off the leaf contract.

```csharp
using System;

INode root = new Branch(new Leaf(2), new Branch(new Leaf(3), new Leaf(4)));
Console.WriteLine(root.Total());

interface INode { int Total(); }
record Leaf(int Value) : INode
{
    public int Total() => Value;
}
record Branch(INode Left, INode Right) : INode
{
    public int Total() => checked(Left.Total() + Right.Total());
}
```

Expected output

```text
9
```

This binary tree sums every occurrence, including repeated references. A general graph may require cycle detection or deduplication. Deep recursion can exhaust the stack. For a flat collection, use a simple aggregation.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
