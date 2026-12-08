# Structure

## The whole tree

The TypeScript example, [examples/ts-bun](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/ts-bun):

```
src/
├── app/
│   ├── container.ts            # DI wiring, bottom up
│   ├── server.ts               # routes, error mapping
│   └── main.ts
├── features/
│   ├── shorten-link/
│   │   ├── shorten-link.action.ts
│   │   ├── api/handler.ts
│   │   └── index.ts
│   ├── open-link/
│   │   └── …
│   └── top-links/
│       ├── top-links.action.ts
│       ├── db/queries.ts       # only this feature ranks links
│       ├── api/handler.ts
│       └── index.ts
├── entities/
│   └── link/
│       ├── model.ts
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
├── api/handler          # parse → call the action → respond
├── db/queries           # only if this feature runs its own queries
├── lib/                 # only if the feature needs local helpers
├── types                # request and response types
└── index                # the public surface, TS/JS only
```

| File | Job | Weight |
|---|---|---|
| `{verb}.action` | Call DALs and queries, apply business rules, return a result | **The main logic** |
| `api/handler` | Parse the request, call the action, write the response | Thin |
| `db/queries` | Aggregations, joins, rankings only this feature runs | Data |
| `lib/` | Calculations and transformations of this feature | Helpers |
| `index` | Export what `app/` needs: the action and handler factories | A few lines |

**The public surface.** In TypeScript and JavaScript, `index.ts` is the only file others import, and it exports only what `app/` needs. Other stacks use access modifiers: unexported names in Go, package-private in Java, private submodules in Rust. Where the language can’t hide a folder, as with `internal` in Kotlin and C#, the rule is a convention, and a review checks it.

## An entity

```
entities/{entity-name}/
├── model                # the DB schema or the entity class, no logic
├── dal                  # generic CRUD
├── lib/                 # only if 2+ features share logic of this entity
│   ├── queries          # complex reads: getOrCreate, findWithRelations
│   ├── commands         # complex writes: deactivate, archive
│   └── helpers          # pure domain functions: normalize, calculate
├── types
└── index                # TS/JS only
```

### DAL or lib?

| DAL | `lib/` |
|---|---|
| Generic CRUD only | Domain logic |
| `findById`, `create`, `update`, `delete` | `getOrCreate`, `findWithRelations` |
| No business rules, no side effects | May hold business rules |
| Every entity has one | Only when needed |

| Method | Where | Why |
|---|---|---|
| `findAllActive()` | DAL | A simple filter, still CRUD |
| `findWithStats()` | `lib/queries` | An aggregation or a join goes beyond CRUD |
| `deactivateExpired()` | `lib/commands` | It holds a domain rule: what “expired” means |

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
