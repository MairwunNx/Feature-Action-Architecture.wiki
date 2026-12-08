# Structure

## The whole tree

The TypeScript example, [examples/ts-bun](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/ts-bun):

```
src/
├── app/
│   ├── container.ts            # DI wiring bottom up, then the table
│   ├── server.ts               # routes, error mapping
│   ├── main.ts
│   └── app.test.ts             # the end-to-end test
├── features/
│   ├── shorten-link/
│   │   ├── shorten-link.action.ts
│   │   ├── shorten-link.action.test.ts
│   │   ├── api/handler.ts
│   │   └── index.ts
│   ├── open-link/
│   │   └── …
│   └── top-links/
│       ├── top-links.action.ts
│       ├── top-links.action.test.ts
│       ├── db/queries.ts       # only this feature ranks links
│       ├── api/handler.ts
│       └── index.ts
├── entities/
│   └── link/
│       ├── model.ts            # Link, migrateLinks
│       ├── dal.ts              # create, findByCode, addClick
│       └── index.ts
└── shared/
    ├── infra/                  # config, db
    └── lib/                    # code generator, errors
```

## A feature

```
features/{feature-name}/
├── {verb}.action        # the business logic of one scenario
├── api/handler          # parse → call the action → respond, with the request and response types
├── db/queries           # only if this feature runs its own queries
├── lib/                 # only if the feature needs local helpers
├── types                # the action’s own input and result types, only if it needs them
└── index                # the public surface, TS/JS only
```

| File | Job | Weight |
|---|---|---|
| `{verb}.action` | Call DALs and queries, apply business rules, return a result | **The main logic** |
| `api/handler` | Parse the request, call the action, write the response | Thin |
| `db/queries` | Every query this feature defines: filters, joins, rankings, pagination | Data |
| `lib/` | Calculations and transformations of this feature | Helpers |
| `index` | Export what `app/` needs: the action and handler factories | A few lines |

**DTOs.** Request and response shapes belong to the feature’s `api/`, next to the handler. The action takes and returns plain values, or its own small input and result types. Features never share DTOs.

**The public surface.** In TypeScript and JavaScript, `index.ts` is the only file others import, and it exports only what `app/` needs. Other stacks use access modifiers. Go’s `internal` directories and Rust’s private modules and `pub(crate)` really hide code. Kotlin and C# `internal`, Java package-private across subpackages, PHP, `index.ts`, and Python `__all__` hide nothing from a direct import: there the rule is a convention, and a review or a lint rule checks it.

**Java** keeps a feature’s query next to its action, as `features/toplinks/TopLinksQuery.java`: in a `db` subpackage it would have to be public.

## An entity

```
entities/{entity-name}/
├── model                # the entity class and its schema or migration, no logic
├── dal                  # generic CRUD of its own table
├── lib/                 # only if 2+ features share code of this entity
│   ├── queries          # reads 2+ features run: getOrCreate, a join, a filter
│   ├── commands         # complex writes: deactivate, archive
│   └── helpers          # pure domain functions: normalize, calculate
├── types
└── index                # TS/JS only
```

### DAL or lib?

| DAL | `lib/` |
|---|---|
| Generic CRUD of its own table only | Domain logic and queries 2+ features share |
| `create`, `findById`, `findByCode`, `update`, `delete` | `getOrCreate`, `findWithRelations` |
| No business rules, no side effects, no joins, no `CREATE TABLE` | May hold business rules and joins |
| Every entity has one | Only when needed |

| Method | Where | Why |
|---|---|---|
| `findByCode()` | DAL | A read by a unique key: CRUD |
| `findAllActive()` | `features/{name}/db/` | A filter a scenario defines. It moves to `lib/queries` when a second feature runs it |
| `findWithStats()` | `lib/queries` | A join or an aggregate that 2+ features run |
| `deactivateExpired()` | `lib/commands` | It holds a domain rule: what “expired” means |

The entity owns its schema, the DAL doesn’t create tables: `app/` runs the schema at startup, or the stack’s migration tool does.

## Naming

| Element | Pattern | Examples |
|---|---|---|
| Action | the verb | `shorten-link.action.ts`, `ShortenLinkAction.kt`, `shorten_link_action.py` |
| Handler | `handler` in `api/`, or the stack’s name | `api/handler.ts`, `ShortenLinkHandler.java` |
| Model | `model` or the entity name | `model.ts`, `Link.cs` |
| DAL | `dal` | `dal.ts`, `LinkDal.kt`, `dal.go` |
| Feature query | `queries` or `pipelines` in `db/` | `features/top-links/db/queries.ts` |

Name an action after what it does: `shorten-link`, `get-profile`, `create-order`. Never after a noun: not `link.action`, not `auth.action`.

Next: [Where code goes](Where-code-goes).
