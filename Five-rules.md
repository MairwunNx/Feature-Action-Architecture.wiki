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
- **No entity imports another entity.** A feature reads both and joins them.
- Nothing imports from `app/` except the entry point.

```ts
// ❌ features/dashboard/get-dashboard.action.ts
import { createTopLinksAction } from "#features/top-links/index.ts";
```

The fix: when two features need the same logic, move it down, into `entities/{name}/lib/` or `shared/lib/`.

## 4. Data access lives where it’s used

Don’t pile every query into a global `repositories/` folder. Put each one where it runs.

| Query | Where it lives | Example |
|---|---|---|
| Generic CRUD | `entities/{name}/dal` | `create`, `findByCode`, `addClick` |
| Domain logic 2+ features share | `entities/{name}/lib/` | `getOrCreate`, `deactivateExpired` |
| A query one feature runs | `features/{name}/db/` | the ranking of `top-links` |

```ts
// features/top-links/db/queries.ts: only this feature ranks links
export const createTopLinksQuery = (db: Db) => (limit: number) =>
  db.query<Link, [number]>("SELECT * FROM links WHERE clicks > 0 ORDER BY clicks DESC, code LIMIT ?").all(limit);
createTopLinksQuery.inject = ["db"] as const;
```

## 5. Dependencies are explicit

No hidden globals, no `import { db }` deep inside an action. An action gets what it needs as parameters, and the app layer wires it.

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
