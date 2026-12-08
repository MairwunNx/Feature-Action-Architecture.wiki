# Tradeoffs

FAA is practical, not dogmatic. These compromises are fine when the code says so and someone plans the fix:

| Situation | Compromise | Condition |
|---|---|---|
| Two features need the same helper today | Keep it in one feature and import it from the other | **Temporary.** Move it down into an entity or shared soon |
| A formula serves 3+ features | Put it into `shared/lib/` | Even when it looks like business logic |
| A tiny feature runs no queries | Skip `db/` | Not every feature needs every folder |
| An entity needs data of another entity | Join them in the action | The entities stay apart, the feature orchestrates |

> [!CAUTION]
> Breaking a rule is fine when you say so and plan the fix. Silent violations grow into the tangle FAA exists to prevent.

## What FAA doesn’t solve

- **Transactions across actions.** When two actions must commit together, wrap them in one action, or pass a unit of work from `app/`. FAA has no rule of its own for it.
- **Distributed systems.** FAA lays out one service. How services talk, through queues or HTTP, stays outside it.
- **Visibility in some languages.** Kotlin `internal`, C# `internal`, and PHP can’t hide a folder inside one module, so “no feature imports a feature” there is a convention. A review or a lint rule checks it, or you split features into modules.
- **Tiny services.** A service with two endpoints gains little from four layers. Start flat, and adopt FAA when the second scenario of a domain arrives.
