# Comparison

FAA borrows from several architectures. Here is what it keeps and what it changes.

| | Layered (controller, service, repository) | Clean / Hexagonal | Vertical Slice Architecture | **FAA** |
|---|---|---|---|---|
| Top-level split | By technical role | By ring: domain, use cases, adapters | By request or feature | **By feature, in four layers** |
| Unit of business logic | A service with many methods | A use case or interactor | A handler per request | **An action per scenario** |
| Shared domain code | In the services | In the domain ring | Often duplicated, or a shared kernel | **In entities: DAL and `lib/`** |
| Data access | Repositories for everything | Ports and adapters | Inside each slice | **CRUD in the entity, one-feature queries in the feature** |
| Rules on imports | Loose | Inward only | Slices stay apart | **Down only, never sideways** |
| Ceremony | Low | High: interfaces at every boundary | Low | **Low: no interface unless a test needs one** |

## Feature-Sliced Design

[Feature-Sliced Design](https://feature-sliced.design/) is a methodology for frontends, and FAA borrows its folder names: `app`, `features`, `entities`, `shared`. The two don’t overlap. FSD lays out a UI, FAA lays out a backend. FAA slices by scenario: one feature per user scenario, with one action. It keeps the layers with imports going down and slices that never import each other. It drops the frontend layers (`pages`, `widgets`, `processes`) and replaces the UI segments with backend ones: the action, the handler, the queries.

## Capability Slice Architecture

[Capability Slice Architecture](https://github.com/MairwunNx/Capability-Slice-Architecture) grows from FAA and brings the same instinct to client apps with declarative UI. A screen splits into capabilities, each with its own slice of state, the way FAA splits a backend into features. [Capsa](https://github.com/MairwunNx/Capsa) implements it on Kotlin Multiplatform.

Next: [Edge cases](Edge-cases).
