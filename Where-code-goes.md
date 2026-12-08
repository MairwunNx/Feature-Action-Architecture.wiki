# Where code goes

Ask these questions from the top, and stop at the first yes.

1. A pure helper that knows no domain term: dates, math, encoding? → `shared/lib/`
2. A driver, the config, the logger, a port such as a mailer? → `shared/infra/`
3. An HTTP primitive or a reusable middleware? → `shared/api/`, attached in `app/`
4. The DB schema or generic CRUD of one entity? → `entities/{name}/model`, `dal`
5. Domain logic or a query of one entity that 2+ features use? → `entities/{name}/lib/`
6. A query only one feature needs, even a simple filter? → `features/{name}/db/`
7. Parse a request, call the action, respond? → `features/{name}/api/handler`
8. The business scenario itself? → `features/{name}/{verb}.action`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/where-dark.svg">
  <img alt="Eight questions, asked from the top: a pure helper that knows no domain term goes to shared/lib, a driver, the config, or a port such as a mailer to shared/infra, an HTTP primitive or middleware to shared/api, the schema or generic CRUD to entities/{name}/model and dal, domain logic or a query 2+ features use to entities/{name}/lib, a query one feature needs, even a simple filter, to features/{name}/db, parsing and responding to features/{name}/api/handler, and the scenario itself to features/{name}/{verb}.action" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/where-light.svg">
</picture>

## Feature or entity?

- **Only one feature needs it?** Keep it in that feature: `features/{name}/db/` or `features/{name}/lib/`.
- **A second feature needs it?** Move it down that day, not before. Code that speaks the domain, that names an entity or a business term such as a price or a discount, goes to `entities/{name}/lib/` of the entity it is about. Technical code that knows no domain term (dates, retries, slugify, money arithmetic, a mailer port, HTTP middleware) goes to `shared/`.
- **A rule spans several entities and belongs to none?** It goes to the entity that owns the result, or stays in the action when one feature uses it.

`shared/` holds no business rules.

## A cheat sheet

| I need to… | Put it in… |
|---|---|
| Find a link by its code | `entities/link/dal` |
| Find or create a user | `entities/user/lib/queries` |
| Normalize a user name | `entities/user/lib/helpers` |
| Rank the most opened links | `features/top-links/db/queries` |
| List orders with buyer names, in two features | `entities/order/lib/queries`, one join query |
| Shorten a link: check it, make a code, save it | `features/shorten-link/shorten-link.action` |
| Format a date in the user’s time zone | `shared/lib/datetime` |
| Connect to the database | `shared/infra/db` |
| Check the auth token on every request | `shared/api/auth-guard`, attached in `app/` |
| Send an email from two features | The mailer, port and driver, in `shared/infra/mailer`. What the email says stays in each feature |
| Create an order and email the buyer | One feature, `create-order`: its action saves the order and calls `mailer.send` |
| Handle `POST /links` | `features/shorten-link/api/handler` |

Next: [Dependency injection](Dependency-injection).
