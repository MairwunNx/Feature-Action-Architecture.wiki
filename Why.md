# Why

A typical backend splits by technical role: `controllers/`, `services/`, `repositories/`, `models/`. It looks tidy on day one. Then the project grows.

```
src/
├── controllers/   LinkController: thin wrappers that call the service
├── services/      LinkService: shorten, open, top, validation, codes, digests… 400 lines
├── repositories/  LinkRepository: half the methods just call findOne
└── models/        Link: far from the code that uses it
```

## What goes wrong

- **The service becomes the junk drawer.** Every scenario of a domain lands in one class: shortening, opening, ranking, the weekly digest. Each new scenario makes it longer, and every change risks the others.
- **The boundaries blur.** One developer puts a rule into the service, another into the repository, a third writes a helper because nobody knows. The same question gets a different answer each week.
- **A feature spreads across four folders.** To change how the top of links works, you touch the controller, the service, the repository, and the model.
- **Dependencies hide.** A service imports the database client at the top of the file. A test then needs to mock a module, or spin up a database.

## What FAA changes

FAA groups code by the scenario it serves. Each scenario gets a feature folder with one action, the HTTP handler, and the queries only it runs. Generic CRUD stays in the entity, and the app layer wires everything with explicit dependencies.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/split-dark.svg">
  <img alt="Before: one LinkService class holds shorten, open, top, validation, code generation, a ranking query, and a weekly digest. After: three features, shorten-link, open-link, and top-links, each with one action, and the link entity with only create, findByCode, and addClick" src="https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/docs/images/split-light.svg">
</picture>

| Before | With FAA |
|---|---|
| Code grouped by technical role: controllers, services | Code grouped by feature: `shorten-link`, `top-links` |
| `LinkService` with twenty methods | `shortenLink`, `openLink`, `topLinks`: one function, one job |
| Repositories with blurry limits | CRUD in the entity DAL, one-feature queries in the feature |
| Hidden imports of the database | Dependencies as parameters, wired in `app/` |

FAA doesn’t ask for a framework or a paradigm. Functions, classes, FP, OOP: the rules stay the same. **The rules are strict on purpose**: every developer and every AI agent puts the same code in the same place.

Next: [Five rules](Five-rules).
