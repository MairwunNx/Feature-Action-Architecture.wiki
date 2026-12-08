# Anti-patterns

## God action

```ts
// ❌ one action does everything
export const createEverythingAction = (userDal: UserDal, mailer: Mailer, analytics: Analytics) => async (userId: number) => {
  // 50 lines of login
  // 50 lines of profile
  // 50 lines of notifications
};
```

**Fix:** one action per scenario, each in its own feature: `login`, `get-profile`, `notify`.

## Feature imports a feature

```ts
// ❌ a horizontal import
import { createTopLinksAction } from "#features/top-links/index.ts";
```

**Fix:** move the shared part down. When `login` and `notifications` both send email, the mailer goes to `shared/lib/mailer`, and neither feature imports the other. Types and errors count too.

## Business logic in the DAL

```ts
// ❌ the DAL computes a level
export const createUserDal = (db: Db) => ({
  levelUp: (userId: number) => {
    const user = db.query<User, [number]>("SELECT * FROM users WHERE id = ?").get(userId)!;
    const level = Math.floor(user.exp / 100); // a business rule
    db.query("UPDATE users SET level = ? WHERE id = ?").run(level, userId);
  },
});
```

**Fix:** the DAL does CRUD. The level rule goes to the action, or to `entities/user/lib/` when 2+ features need it.

## Fat handler

A handler that queries the database, checks business rules, and formats the output.

**Fix:** the handler parses, calls the action, and responds. Everything else goes to the action.

## Queries in the wrong place

```
❌ shared/queries/top-links.ts      a global query only one feature uses
✅ features/top-links/db/queries.ts
```

## Hidden dependency

```ts
// ❌ the action imports the database itself
import { db } from "#shared/infra/db.ts";
```

**Fix:** take it as a parameter and wire it in `app/`. See [Dependency injection](Dependency-injection).

## typed-inject with a deps object

```ts
// ❌ typed-inject passes "linkDal" as the first argument: TS2345, and deps.linkDal is undefined at runtime
export const createOpenLinkAction = (deps: { linkDal: LinkDal }) => async (code: string) => { … };
createOpenLinkAction.inject = ["linkDal"] as const;

// ✅ positional parameters in the order of inject
export const createOpenLinkAction = (linkDal: LinkDal) => async (code: string) => { … };
createOpenLinkAction.inject = ["linkDal"] as const;
```

## Global barrel

A single `features/index.ts` or `entities/index.ts` that re-exports everything. Every feature then sees every other one.

**Fix:** import from each feature’s own `index.ts`, and only in `app/`.

## A background job as a feature

`features/cleanup-cron/` holds a scheduler. A cron is a mechanism, not a user scenario.

**Fix:** the scheduler goes to `shared/infra/`, `app/` starts it, and the business step it runs is an action.

Next: [Migrating](Migrating).
