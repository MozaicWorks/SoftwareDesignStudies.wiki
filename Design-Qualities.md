## Design Qualities

When working on a design study, it's important to clarify what design qualities you want to achieve. The design qualities depend on the production context. So it's partly your choice, because you often need to use existing tools, systems or structures that are your constraints.

If you don't know where to start, here is a list of design qualities to start from:

### Changeability
   * If a user comes and asks you for a change in 3 months, how easy it is to add it?
   * What kind of changes does your design allow?
   * Changeability can typically be achieved through:
      * Clean Code
      * [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
      * [The Four Elements of Simple Design](https://martinfowler.com/bliki/BeckDesignRules.html)
### Simplicity and Conciseness
   * Can you make the code shorter while maintaining clarity?
   * Can you reduce to solutions that involve fewer parts, fewer code constructs, fewer conditionals?
   * Can you use immutable data?
### Performance
Are there simple ways to improve the performance without affecting the other qualities? (Hint: a common one is to transform collections in parallel)

## Just exploring

Sometimes, a design study is useful to just explore an idea. For example, check a design study on [functional composability](https://github.com/alexboly/composabilityDesignStudy), and another one on [property based testing and immutability](https://github.com/alexboly/pacmanKataPropertyBasedGroovy). Check also the [React Design Study](https://hackernoon.com/the-react-state-museum-a278c726315) that has more examples and details.