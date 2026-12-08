# Layers

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/layers-dark.svg">
  <img alt="The four layers: App assembles everything, Features hold one user scenario each, Entities own domain data and CRUD, Shared holds infrastructure and helpers. Imports go down only, never sideways between features or between entities" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/layers-light.svg">
</picture>

| Layer | Imports from | Holds | Never holds |
|---|---|---|---|
| 🏗️ **App** | Features, Entities, Shared | The DI wiring, the routes, the server, middleware wiring, the error mapping | Business logic, queries, domain types |
| ⚡ **Features** | Entities, Shared | Actions, HTTP handlers, queries only this feature runs, local helpers, request and response types | Imports of another feature or of App |
| 📦 **Entities** | Shared | The model, generic CRUD (the DAL), domain logic 2+ features share, the cache of the entity | Imports of another entity, of a feature, or of App |
| 🔧 **Shared** | external packages only | `infra/`: DB driver, config, logger. `lib/`: pure helpers, shared errors. `api/`: HTTP primitives, reusable middleware | Business logic, domain types |

## A feature is a user scenario

A feature implements something a user or a client triggers: shorten a link, open it, see the top. Internal mechanisms are not features:

- **A cron job or a queue worker** is a mechanism. The scheduler lives in `shared/infra/`, `app/` starts it, and the business step it runs is an action, often of an existing feature.
- **A middleware** such as an auth guard lives in `shared/api/`, and `app/` attaches it to routes.

## Groups of features

A folder can group features for order: `features/leaderboard/race/` and `features/leaderboard/ladder/`. Each subfolder is an independent feature, and neither imports the other. The group folder holds no code.

## The order of wiring

The app layer creates dependencies in the order of the layers: shared, then entities, then features, then handlers. The order of the container mirrors the imports:

```ts
createInjector()
  .provideValue("config", config)                       // shared
  .provideFactory("db", openDb)
  .provideFactory("linkDal", createLinkDal)              // entities
  .provideFactory("shortenLink", createShortenLinkAction) // features
  .provideFactory("shortenLinkHandler", createShortenLinkHandler);
```

## One request

A request enters through the handler, the action does the work through the DAL, and the result flows back:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/flow-dark.svg">
  <img alt="One request: the client sends POST /links to the handler, the handler calls shortenLink, the action calls create on the DAL, the DAL runs an INSERT, the row comes back as a Link, the action returns the code and the short URL, and the handler answers 201 Created" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/flow-light.svg">
</picture>

Next: [Structure](Structure).
