# Question 10 - SOLID

## Can you describe the difference between Structural and Behavioral design patterns in C#, and provide an example of each?

**Structural patterns** describe how classes and objects fit together. **Behavioral patterns** describe how they divide work, select behavior or communicate. Classify by intent, since either family can use delegation.

| Question | Structural example | Behavioral example |
| --- | --- | --- |
| What changes? | Adapter translates a legacy payment API into the checkout contract. | Strategy selects a discount rule at checkout. |
| What stays stable? | The units and signature expected by checkout. | The calculation workflow that invokes the rule. |
| What can go wrong? | Unrepresentable values or incompatible error handling. | Rules that disagree about whether they return savings or a final total. |

See [Adapter](../Design-Patterns/DP-Question11.md) and [the shopping cart](../Design-Patterns/DP-Question22.md) for working examples. If both payment APIs already agree or there is only one fixed discount, a direct call may suffice. Using a named pattern alone establishes no SOLID guarantee.

### References

- [Design pattern catalog](https://refactoring.guru/design-patterns/catalog)
- [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
