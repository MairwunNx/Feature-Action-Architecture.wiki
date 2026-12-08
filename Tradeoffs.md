# Tradeoffs

FAA puts pragmatism above formality. When no other way works, you may break a rule: when following it would need a refactor out of proportion to the change, or the shared part doesn’t exist yet. The rule that bends most often is “no feature imports another feature”:

```ts
// FAA exception: the price rule has no home yet, move to entities/order/lib
import { orderTotal } from "#features/create-order/lib/total.ts";
```

- **Mark it at the import** with a comment that says why and where the code moves.
- **Keep it narrow:** one function or type, never the whole feature.
- **Remove it** the next time you touch that code.

The same escape hatch applies to every rule. `faa-review` reports a marked exception as a note, and an unmarked one as a violation.

| Situation | What you do | Condition |
|---|---|---|
| A tiny feature runs no queries | Skip `db/` | Not every feature needs every folder |
| An ORM needs a relation for its joins | The model of one entity references the model of another | Model to model only: no DAL, no lib, no logic. A string reference where the ORM allows it, such as `"user.User"` in Django |

Most questions the five rules leave open have an answer on [Edge cases](Edge-cases): transactions, side effects, jobs and other entry points, validation, auth, caching, pagination, and migrations.

> [!CAUTION]
> Silent violations grow into the tangle FAA exists to prevent. Mark every exception and plan its fix.

## What FAA doesn’t solve

- **Distributed systems.** FAA lays out one service. How services talk, through queues or HTTP, stays outside it.
- **Visibility in most languages.** Go’s `internal` directories and Rust’s private modules and `pub(crate)` really hide a feature’s code. Kotlin `internal`, C# `internal`, Java package-private across subpackages, PHP, TypeScript `index.ts` barrels, and Python `__all__` hide nothing from a direct import. There “no feature imports a feature” is a convention: a review or a lint rule checks it, or you split features into modules.
- **Tiny services.** A service with two endpoints gains little from four layers. Start flat, and adopt FAA when the second scenario of a domain arrives.
