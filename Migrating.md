# Migrating

You don’t rewrite a backend to adopt FAA. You move one service at a time, and the behaviour stays the same: routes, request and response formats, status codes, and database writes.

The old and the new code live side by side until the last service moves. The first migration creates `app/`, `features/`, `entities/`, and `shared/` next to the old folders.

## Split a service into actions

1. **List every method** of the service with its callers.
2. **Sort each one:**

| Kind | Goes to |
|---|---|
| A scenario a client triggers | `features/{name}/{verb}.action`, one feature each |
| Generic CRUD of one entity | `entities/{name}/dal` |
| Domain logic 2+ features share | `entities/{name}/lib/` |
| A query only one scenario runs | `features/{name}/db/` |
| A pure helper, a driver, the config | `shared/lib/`, `shared/infra/` |
| A cron, a queue consumer | the mechanics to `shared/infra/` and `app/`, the business step to an action |

3. **Entities first.** Create the DAL with the generic CRUD, and point the old service to it.
4. **One scenario at a time.** Create the action with explicit dependencies and move the logic. Let the old method call the action, then move the handler and the route, then delete the old method.
5. **Wire** each action and handler in `app/`, in layer order.
6. **Delete** the empty service once nothing calls it.

Run the tests after every step. Add a unit test for each new action that had none.

## Move a repository into an entity

1. Generic CRUD goes to `entities/{name}/dal`.
2. Reusable domain logic goes to `entities/{name}/lib/`.
3. Queries one feature runs go to `features/{name}/db/`.
4. Delete the repository.

## Let an agent do it

`faa-migrate` does these steps for you: it lists the methods, shows a plan, moves one scenario at a time with the tests green, and lists the bugs it found in the old code without fixing them. See [AI agents](AI-agents).

```text
/faa:faa-migrate LinkService, keep every route as it is
```

Next: [Examples](Examples).
