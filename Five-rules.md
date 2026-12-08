# Five rules

Each rule comes with a broken and a fixed example.

## 1. Slice by feature

No global `services/`, `controllers/`, or `repositories/`. Code groups by the scenario it serves.

```
❌ by technical role            ✅ by feature
controllers/                    features/
  linkController.ts               shorten-link/
services/                           shorten-link.action.ts
  linkService.ts                    api/handler.ts
repositories/                     top-links/
  linkRepository.ts                 top-links.action.ts
                                    db/queries.ts
                                    api/handler.ts
```

Want to know how the top of links works? Open `features/top-links/`: everything is there.

## 2. One action per scenario

A service is a bag of loosely related methods. An action is one function that does one job.

```
❌ LinkService.shorten()   ✅ features/shorten-link/shorten-link.action.ts
❌ LinkService.open()      ✅ features/open-link/open-link.action.ts
❌ LinkService.top()       ✅ features/top-links/top-links.action.ts
```

An action is an orchestrator: it calls DALs and queries, applies the business rules, and returns a result. In stacks where DI works with classes, an action is a class with one public method.

```ts
export const createOpenLinkAction = (linkDal: LinkDal) => async (code: string) => {
  const link = linkDal.findByCode(code);
  if (!link) throw new NotFound(`No link ${code}`);
  linkDal.addClick(code);
  return link.url;
};
createOpenLinkAction.inject = ["linkDal"] as const;
```

## 3. Imports go down only

```
App → Features → Entities → Shared
```

- A feature imports from entities and shared.
- An entity imports from shared.
- **No feature imports another feature**: not its code, not its types, not its errors.
- **No entity imports another entity.** A join of two tables is SQL, not an import: it lives in the feature’s `db/`, or in `entities/{name}/lib/queries` of the entity whose rows it returns when 2+ features run it. An ORM model may reference another entity’s model, model to model only.
- Nothing imports from `app/` except the entry point.

```ts
// ❌ features/dashboard/get-dashboard.action.ts
import { createTopLinksAction } from "#features/top-links/index.ts";
```

The fix: when a second feature needs the same logic, move it down that day. Domain code goes to `entities/{name}/lib/` of the entity it is about, technical code that knows no domain term to `shared/`.

When no other way works, you may break the rule, marked and narrow: [Tradeoffs](Tradeoffs) shows how.

## 4. Data access lives where it’s used

Don’t pile every query into a global `repositories/` folder. Put each one where it runs.

| Query | Where it lives | Example |
|---|---|---|
| Create, read by id or by a unique key, update, delete | `entities/{name}/dal` | `create`, `findByCode`, `addClick` |
| A query one feature runs, even a simple filter | `features/{name}/db/` | the ranking of `top-links` |
| A query or domain logic 2+ features share | `entities/{name}/lib/` | `getOrCreate`, `deactivateExpired` |

A query goes by its owner, not by its shape. It starts in the feature that runs it, and moves to `entities/{name}/lib/queries` the day a second feature needs it. A list that needs two entities gets one join query, never one DAL call per row.

```ts
// features/top-links/db/queries.ts: only this feature ranks links
export const createTopLinksQuery = (db: Db) => (limit: number) =>
  db.query<Link, [number]>("SELECT * FROM links WHERE clicks > 0 ORDER BY clicks DESC, code LIMIT ?").all(limit);
createTopLinksQuery.inject = ["db"] as const;
```

## 5. Dependencies are explicit

No hidden globals, no `import { db }` deep inside an action. An action gets DALs, queries, the config, and ports from `shared/infra/` (a mailer, an event bus) as parameters, and the app layer wires them. An action never calls another action.

The ORM counts as infrastructure. Django model managers and Laravel facades or `DB` are framework globals: an entity’s DAL may use them, an action never does.

```ts
// ❌ a hidden dependency on a module-level singleton
import { db } from "#shared/infra/db.ts";
export const shortenLink = async (url: string) => db.query("INSERT …").get(…);

// ✅ the dependencies are parameters
export const createShortenLinkAction = (linkDal: LinkDal, newCode: NewCode, config: Config) => async (url: string) => { … };
createShortenLinkAction.inject = ["linkDal", "newCode", "config"] as const;
```

Explicit dependencies make an action easy to test (pass fakes), easy to read (the signature lists everything it touches), and easy to refactor. [Dependency injection](Dependency-injection) shows the wiring in each stack.

Next: [Layers](Layers).
