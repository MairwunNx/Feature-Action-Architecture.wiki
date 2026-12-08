# Edge cases

The five rules place most code. This page answers the questions they leave open: one short rule per case, why, and a few lines of code where they help.

## An action calls another action

Never. An action is the whole scenario, and calling one from another hides a second scenario inside the first. When two actions share a step, move the step down into `entities/{name}/lib/` and call it from both. When a scenario needs what two actions do, it is a feature of its own that calls the same building blocks: the DALs, the queries, the entity lib.

```ts
// ❌ features/checkout/checkout.action.ts takes two actions
export const createCheckoutAction = (createOrder: CreateOrder, payOrder: PayOrder) => async (cart: Cart) => { … };

// ✅ it takes their building blocks
export const createCheckoutAction = (orderDal: OrderDal, payments: Payments) => async (cart: Cart) => { … };
```

## Joins and ORM relations

An import in the layer rules means an import of code. SQL that joins two tables imports nothing, so a query may join them. A join one feature needs lives in that feature’s `db/`. A join two or more features need lives in `entities/{name}/lib/queries` of the entity whose rows it returns: orders with their buyers’ names go to `entities/order/lib/queries`. That query reads the `users` table in SQL, but it never imports `entities/user`.

```ts
// entities/order/lib/queries.ts: list-orders and export-orders both need it
export const createOrdersWithBuyerQuery = (db: Db) => (limit: number) =>
  db.query<OrderWithBuyer, [number]>(
    "SELECT orders.*, users.name AS buyer_name FROM orders JOIN users ON users.id = orders.buyer_id ORDER BY orders.id DESC LIMIT ?",
  ).all(limit);
createOrdersWithBuyerQuery.inject = ["db"] as const;
```

The DAL itself has no joins: it is CRUD of its own table. For one row or a few, the action may assemble the result from two DAL calls. For a list, write one join query, never one DAL call per row.

By default an entity keeps only the id of another. When the ORM needs the relation for its joins (a Django `ForeignKey`, a JPA `@ManyToOne`, an EF navigation property), the model of one entity may reference the model of another. This is the only import between entities: model to model, no DAL, no lib, no logic. Use a string reference where the ORM allows it:

```python
# entities/order/models.py
buyer = models.ForeignKey("user.User", on_delete=models.PROTECT)
```

[Where code goes](Where-code-goes) places every other query.

## Aggregates

An aggregate is one entity. An order with its lines is `entities/order`: the model holds `Order` and `OrderLine`, and the DAL loads and saves the whole order with its lines. The lines get no entity and no DAL of their own, since nobody changes a line without its order. Their table belongs to the order, so loading it is not a join of two entities.

## Transactions

The action owns the transaction, since only the scenario knows which writes belong together. It gets a transaction runner, a port from `shared/infra`, and passes the handle to every DAL it calls inside:

```ts
// features/create-order/create-order.action.ts
export const createCreateOrderAction = (tx: Tx, orderDal: OrderDal, stockDal: StockDal) => async (cart: Cart) =>
  tx.run(async (t) => {
    stockDal.reserve(cart.lines, t);
    return orderDal.create(cart, t);
  });
createCreateOrderAction.inject = ["tx", "orderDal", "stockDal"] as const;
```

Other stacks have their own idiom: Spring’s `@Transactional` on the action class, one EF `DbContext` per request, a `Querier` interface over `*sql.Tx` in Go. Never open a transaction in a handler or a DAL.

## Side effects and the outbox

A side effect of a scenario is a step of the same action: send an email, publish an event, call a webhook. The action calls it through a port from `shared/infra`, such as a `Mailer` or an `EventBus`. “`POST /orders` creates an order and emails the buyer” is one feature, `create-order`, with one action:

```ts
export const createCreateOrderAction = (orderDal: OrderDal, mailer: Mailer) => async (buyer: User, cart: Cart) => {
  const order = orderDal.create(buyer.id, cart);
  await mailer.send(buyer.email, "Your order", `Order ${order.id} is on its way.`);
  return order;
};
createCreateOrderAction.inject = ["orderDal", "mailer"] as const;
```

When the email must survive a crash, or must not slow the request, the action writes an outbox row or enqueues a job in the same transaction as the order. A worker that `app/` starts sends it later.

## Cron, queues, CLI, and webhooks

A scheduled or queued scenario is an action in a feature named after its verb: `features/expire-links/expire-links.action.ts`. Its trigger is an adapter, like the HTTP handler: a schedule, a queue consumer, or a CLI command. It lives in the feature next to `api/`, in `jobs/` or `consumer/`. The scheduler and the queue client live in `shared/infra`, and `app/` registers the trigger.

```
features/expire-links/
├── expire-links.action.ts
├── db/queries.ts
├── jobs/expire-links.job.ts    # calls the action, nothing more
└── index.ts
```

A webhook is plain HTTP: a handler in `api/`.

## Validation

The handler checks the shape: types, required fields, parsing. The action checks the business rules. Both throw `InvalidInput`, and `app/` answers 400 for both. In the example, the handler of `shorten-link` refuses a body without `url`, and the action refuses a `javascript:` link.

## Errors

The base errors live in `shared/lib/errors`. The example has `InvalidInput` and `NotFound`, and an app with logins adds `Forbidden`. A feature may define its own error that extends one of them, and `app/` maps the base types to status codes once:

```ts
// features/shorten-link/errors.ts
export class BlockedDomain extends InvalidInput {}
```

No other feature imports `BlockedDomain`, and `app/` still answers 400 for it.

## Authentication and authorization

Authentication is a middleware in `shared/api`, and `app/` attaches it to routes. The handler passes the current user to the action as a parameter. Business authorization is a rule of the action: only the owner edits a link.

```ts
export const createEditLinkAction = (linkDal: LinkDal) => async (user: User, code: string, url: string) => {
  const link = linkDal.findByCode(code);
  if (!link) throw new NotFound(`No link ${code}`);
  if (link.ownerId !== user.id) throw new Forbidden("Only the owner edits a link");
  return linkDal.updateUrl(code, url);
};
createEditLinkAction.inject = ["linkDal"] as const;
```

## Trivial CRUD

Still a feature with an action, even when the action only calls the DAL. The action is three lines, and the scenario keeps its shape when the first rule arrives:

```ts
export const createDeleteLinkAction = (linkDal: LinkDal) => async (code: string) => {
  linkDal.delete(code);
};
createDeleteLinkAction.inject = ["linkDal"] as const;
```

## One feature reads what another writes

It reads the entity, never the other feature. `open-link` counts clicks, and `top-links` ranks by them: both work on the `links` table, through the DAL or their own query, and neither knows the other exists.

## Schema and migrations

The entity owns its schema. A migration tool or the app’s startup runs it, never a DAL constructor. In the example, `entities/link/model.ts` exports `migrateLinks`, and `app/container.ts` calls it once.

## Config

The config loads in `shared/infra/config`. An action gets the config it needs through its parameters, never from the environment. The whole `Config` object is fine: `shorten-link` takes it in the example and reads `baseUrl`.

## Caching

A cache is a decorator around a query or a DAL, and `app/` wires it in place of the original. The action doesn’t know about the cache, and its tests stay the same:

```ts
// app/container.ts: withTtl lives in shared/lib/cache.ts and knows no domain
const createCachedTopLinksQuery = (db: Db) => withTtl(createTopLinksQuery(db), 30_000);
createCachedTopLinksQuery.inject = ["db"] as const;
```

## Pagination and DTOs

The request and response shapes live in the feature’s `api/`. The handler parses the page parameters, the query applies them, and the action returns plain values that the handler shapes into the response. Features never share DTOs: two features with the same shape today drift apart tomorrow.

## API versions

When v2 changes the behaviour, it is a new feature. When it only changes the shape, it is a new handler over the same action. `app/` registers the prefix:

```ts
"/v1/links": { POST: container.resolve("shortenLinkHandler") },
"/v2/links": { POST: container.resolve("shortenLinkV2Handler") },
```

## Several services and monorepos

Each service has its own four layers. Code that services share is a package, and each service’s `shared/` wraps it like any external dependency:

```
services/
├── links/src/{app,features,entities,shared}
└── billing/src/{app,features,entities,shared}
packages/
└── auth-client/        # links/src/shared/api/auth.ts wraps it
```

## Tests per layer

- **Actions:** unit tests with hand-written fakes.
- **Handlers, the DAL, the queries, and the wiring:** one end-to-end test that runs the real wiring against an in-memory database.
- **A query with real logic** (a ranking, a filter, a join) may get its own integration test against an in-memory database. Plain CRUD needs none.

[Testing](Testing) shows each kind.

## Breaking a rule on purpose

No feature imports another feature. FAA still puts pragmatism above formality: when nothing else works, you may break the rule. That happens when moving the code down would take a refactor out of proportion to the change, or when the shared part doesn’t exist yet. Three conditions apply:

- Mark it at the import with a comment that says why.
- Keep it narrow: one function or one type, never the whole feature.
- Remove it the next time you touch that code.

```ts
// features/customize-link/customize-link.action.ts
// FAA exception: checkUrl still reads shorten-link config, move to entities/link/lib/helpers
import { checkUrl } from "#features/shorten-link/lib/check-url.ts";
```

`faa-review` reports a marked exception as a note and an unmarked one as a violation. The same escape hatch works for every rule.

Next: [Tradeoffs](Tradeoffs).
