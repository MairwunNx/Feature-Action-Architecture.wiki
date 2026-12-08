# 🍕 Feature-Action Architecture

Feature-Action Architecture (FAA) is an architecture for backends. You slice the code by feature instead of by technical role, and each user scenario becomes one action: a function that gets its dependencies explicitly. FAA fits any language and any framework.

This wiki holds the guide: why FAA exists, the rules, where each piece of code goes, and how to wire, test, and migrate. Every page uses one example, a link shortener, and [nine working projects](Examples) show it in nine stacks.

## One picture

Four layers, and every import points down. A feature never imports another feature, and an entity never imports another entity.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/layers-dark.svg">
  <img alt="The four layers: App assembles everything, Features hold one user scenario each, Entities own domain data and CRUD, Shared holds infrastructure and helpers. Imports go down only, never sideways between features or between entities" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/layers-light.svg">
</picture>

## Where to go

Read the pages in this order the first time. Each one takes three to five minutes.

| Page | What you learn |
|---|---|
| [Why](Why) | The pain of service classes, and what FAA changes |
| [Five rules](Five-rules) | Every rule with a broken and a fixed example |
| [Layers](Layers) | What each layer holds and what it may import |
| [Structure](Structure) | The files of a feature and an entity, and how to name them |
| [Where code goes](Where-code-goes) | Eight questions that place any new code |
| [Dependency injection](Dependency-injection) | Explicit dependencies in each stack, typed-inject done right |
| [Testing](Testing) | Test an action with fakes, the wiring with one end-to-end test |
| [Anti-patterns](Anti-patterns) | The usual mistakes and their fixes |
| [Migrating](Migrating) | Split a service into actions without changing behaviour |
| [Examples](Examples) | The link shortener in nine stacks |
| [AI agents](AI-agents) | The skills that teach your agent FAA |
| [Comparison](Comparison) | FAA next to layered architecture, Clean Architecture, Vertical Slice Architecture, and Feature-Sliced Design |
| [Edge cases](Edge-cases) | Transactions, side effects, jobs, auth, caching, and other cases the rules leave open |
| [Tradeoffs](Tradeoffs) | When to bend the rules, and what FAA doesn’t solve |

## About the examples

Code samples are TypeScript with Bun and typed-inject, taken from [examples/ts-bun](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/ts-bun). The ideas don’t depend on it: [Examples](Examples) shows the same code in Go, Kotlin, Java, Python, C#, F#, PHP, and Rust.
