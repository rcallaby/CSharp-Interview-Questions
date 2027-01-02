# Question 2 - Design Patterns

## How does a design pattern differ from an architectural pattern?

The difference is usually the **scope of the decision**. A design pattern describes a collaboration among objects or functions. An architectural pattern shapes boundaries, dependencies and communication across a substantial part of an application.

For example, a layered application might separate presentation, business policy and persistence. Inside its presentation layer, an Adapter could convert a legacy response into the model a view expects. The adapter can change without reorganizing all the layers.

The boundary is contextual. MVC may organize an entire small application or just the presentation layer of a larger one. Ask which responsibilities the pattern separates and what must change together. Extra layers can isolate changes but also add mapping and navigation costs. A small, stable application may need fewer boundaries.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
- [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
- [MVC](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview)
