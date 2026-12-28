# Question 16 - General Questions

## What is a generic type in C# and why is it used?

Generic classes, structs, interfaces and delegates declare type parameters. Methods can also declare their own type parameters. Instead of specifying a concrete type, generics enable you to create more flexible, reusable, and type-safe code.

### Why Generics Are Used:

1. **Type Safety**: With generics, you can define a data structure that enforces type consistency. This helps catch errors at compile time rather than runtime.
2. **Code Reusability**: Generics allow you to create classes or methods that work with type arguments satisfying their constraints, reducing the need for duplicating code.
3. **Performance**: A `List<int>` stores integers without boxing each element. Generic code can still box a value, for example when a method converts its `int` argument to `object`. The collection and its backing storage can still allocate.

### Explanation with a Real-World Example

Imagine a scenario where you're developing an inventory management system. You need to manage various types of items: raw materials, products, packaging, etc. Without generics, you might be forced to create specific classes for each type of item, leading to code duplication.

#### Non-Generic Approach:
```csharp
class ProductInventory {
    private List<Product> _products = new List<Product>();

    public void AddProduct(Product product) {
        _products.Add(product);
    }

    public Product GetProduct(int index) {
        return _products[index];
    }
}

class MaterialInventory {
    private List<Material> _materials = new List<Material>();

    public void AddMaterial(Material material) {
        _materials.Add(material);
    }

    public Material GetMaterial(int index) {
        return _materials[index];
    }
}
```

This approach becomes tedious and repetitive. To solve this, we can use a **generic type**.

#### Generic Approach:
```csharp
class Inventory<T> {
    private List<T> _items = new List<T>();

    public void AddItem(T item) {
        _items.Add(item);
    }

    public T GetItem(int index) {
        return _items[index];
    }
}
```

With this generic `Inventory<T>`, you can manage any type of item (e.g., `Product`, `Material`, `Packaging`) using a single class definition:
```csharp
Inventory<Product> productInventory = new Inventory<Product>();
Inventory<Material> materialInventory = new Inventory<Material>();

productInventory.AddItem(new Product());
materialInventory.AddItem(new Material());
```

### Contravariance in payment processing 

Consider an e-commerce platform where you're dealing with different types of payments (credit card, PayPal, etc.). You want to implement a system that can handle various payment types without violating the **Open/Closed Principle**.

#### Generic Payment Processing System:
```csharp
interface IPaymentProcessor<in T> {
    void ProcessPayment(T payment);
}

class CreditCardPayment {
    public string CardNumber { get; set; } = string.Empty;
    public double Amount { get; set; }
}

class PayPalPayment {
    public string Email { get; set; } = string.Empty;
    public double Amount { get; set; }
}

class CreditCardPaymentProcessor : IPaymentProcessor<CreditCardPayment> {
    public void ProcessPayment(CreditCardPayment payment) {
        Console.WriteLine($"Processing credit card payment for {payment.Amount}");
    }
}

class PayPalPaymentProcessor : IPaymentProcessor<PayPalPayment> {
    public void ProcessPayment(PayPalPayment payment) {
        Console.WriteLine($"Processing PayPal payment for {payment.Amount}");
    }
}
```

The `in T` annotation allows an `IPaymentProcessor<object>` to serve as an `IPaymentProcessor<CreditCardPayment>` because it accepts every credit card payment. The reverse assignment is unsafe. In contrast, `Inventory<T>` both consumes and produces items and is an invariant class. This design scales easily if a new payment method is added (e.g., cryptocurrency). Just implement the interface for the new type without changing existing code, showcasing both the **power of generics** and adherence to **SOLID principles**.

### Key Benefits in an Interview:
- **Scalability**: You can explain how this pattern is easily scalable for various payment types or inventory systems.
- **Maintainability**: Highlight that this approach reduces code duplication and enhances maintainability.
- **Type Safety and Performance**: Emphasize the compile-time type checking that helps avoid runtime errors, especially when dealing with complex or high-performance systems.

Presenting this knowledge in an interview setting shows a deep understanding of C#'s generics and their real-world benefits.

### Official references

- [Generic Collections in .NET - .NET](https://learn.microsoft.com/en-us/dotnet/standard/generics/collections)
- [Boxing and Unboxing - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)
- [Constraints on type parameters - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [Covariance and Contravariance - C#](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
- [Covariance and Contravariance in Generics - .NET](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance)
