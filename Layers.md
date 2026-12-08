# Layers

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/layers-dark.svg">
  <img alt="The four layers: App assembles everything, Features hold one user scenario each, Entities own domain data and CRUD, Shared holds infrastructure and helpers. Imports go down only, never sideways between features or between entities" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/layers-light.svg">
</picture>

| Layer | Imports from | Holds | Never holds |
|---|---|---|---|
| 🏗️ **App** | Features, Entities, Shared | The DI wiring, the routes, the server, middleware wiring, the error mapping, the schema run at startup | Business logic, queries, domain types |
| ⚡ **Features** | Entities, Shared | Actions, HTTP handlers and other triggers, queries only this feature runs, local helpers, request and response types | Imports of another feature or of App |
| 📦 **Entities** | Shared | The model and its schema, generic CRUD (the DAL), domain logic and queries 2+ features share | Imports of another entity, of a feature, or of App |
| 🔧 **Shared** | external packages only | `infra/`: DB driver, config, logger, ports such as a mailer. `lib/`: technical helpers such as a generic cache, shared errors. `api/`: HTTP primitives, reusable middleware | Business logic, domain types |

## A feature is a scenario

A feature implements a scenario: shorten a link, open it, see the top. A user or a client triggers most scenarios, but a schedule, a queue, or a command can trigger one too:

- **A scheduled or queued scenario** is a feature named after its verb, such as `features/expire-links/`. Its action holds the business step. Its trigger, a schedule, a queue consumer, or a CLI command, is an adapter in the feature, as thin as the HTTP handler. The scheduler and the queue client live in `shared/infra/`, and `app/` registers the trigger. [Edge cases](Edge-cases) shows the folder.
- **A middleware** such as an auth guard is no feature: it lives in `shared/api/`, and `app/` attaches it to routes.

## Groups of features

A folder can group features for order: `features/leaderboard/race/` and `features/leaderboard/ladder/`. Each subfolder is an independent feature, and neither imports the other. The group folder holds no code.

## The order of wiring

The app layer creates dependencies in the order of the layers: shared, entities, features, handlers. The order of the container mirrors the imports. Before the server starts, `app/` runs the schema of each entity, unless the stack’s migration tool does. The TypeScript example, `app/container.ts`:

```ts
/** Wires the layers bottom up: shared, entities, features. Then creates the table. */
export const createContainer = (config: Config = loadConfig()) => {
  const container = createInjector()
    .provideValue("config", config)
    .provideFactory("db", openDb)
    .provideValue("newCode", () => newCode())
    .provideFactory("linkDal", createLinkDal)
    .provideFactory("shortenLink", createShortenLinkAction)
    .provideFactory("shortenLinkHandler", createShortenLinkHandler)
    .provideFactory("openLink", createOpenLinkAction)
    .provideFactory("openLinkHandler", createOpenLinkHandler)
    .provideFactory("topLinksQuery", createTopLinksQuery)
    .provideFactory("topLinks", createTopLinksAction)
    .provideFactory("topLinksHandler", createTopLinksHandler);
  migrateLinks(container.resolve("db"));
  return container;
};
```

## One request

A request enters through the handler, the action does the work through the DAL, and the result flows back:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/flow-dark.svg">
  <img alt="One request: the client sends POST /links to the handler, the handler calls shortenLink, the action calls create on the DAL, the DAL runs an INSERT, the row comes back as a Link, the action returns the code and the short URL, and the handler answers 201 Created" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/flow-light.svg">
</picture>

Next: [Structure](Structure).
