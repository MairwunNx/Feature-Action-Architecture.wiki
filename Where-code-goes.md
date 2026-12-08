# Where code goes

Ask these questions from the top, and stop at the first yes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/where-dark.svg">
  <img alt="Eight questions, asked from the top: a pure helper goes to shared/lib, a driver or the config to shared/infra, an HTTP primitive or middleware to shared/api, the schema or generic CRUD to entities/{name}/model and dal, shared domain logic to entities/{name}/lib, a query one feature needs to features/{name}/db, parsing and responding to features/{name}/api/handler, and the scenario itself to features/{name}/{verb}.action" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/where-light.svg">
</picture>

## Feature or entity?

- **2+ features use it, or will soon?** The entity: `entities/{name}/lib/`.
- **Only one feature needs it?** Keep it in that feature: `features/{name}/db/` or `features/{name}/lib/`.

Start in the feature. Move the code down the day a second feature needs it, not before.

## A cheat sheet

| I need to… | Put it in… |
|---|---|
| Find a link by its code | `entities/link/dal` |
| Find or create a user | `entities/user/lib/queries` |
| Normalize a user name | `entities/user/lib/helpers` |
| Rank the most opened links | `features/top-links/db/queries` |
| Shorten a link: check it, make a code, save it | `features/shorten-link/shorten-link.action` |
| Format a date in the user’s time zone | `shared/lib/datetime` |
| Connect to the database | `shared/infra/db` |
| Check the auth token on every request | `shared/api/auth-guard`, attached in `app/` |
| Send an email from two features | `shared/lib/mailer` or `shared/infra/mailer` |
| Handle `POST /links` | `features/shorten-link/api/handler` |

Next: [Dependency injection](Dependency-injection).
