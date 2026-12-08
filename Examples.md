# Examples

Every example is the same link shortener. CI builds and tests each of them on every push, so the code the docs show keeps working.

- `POST /links` with `{"url": "…"}` saves a link under a new code and answers 201 with the code and the short URL. A URL that isn’t http or https gets 400.
- `GET /{code}` redirects with 302 and counts the click. An unknown code gets 404.
- `GET /links/top?limit=N` lists the most opened links, at most ten.

Three features (`shorten-link`, `open-link`, `top-links`), one entity (`link`), a unit test of the shorten action with fakes, and an end-to-end test through the real wiring with an in-memory database.

| Stack | DI | How a feature hides its internals | Example |
|---|---|---|---|
| TypeScript + Bun | typed-inject | `index.ts` per feature | [ts-bun](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/ts-bun) |
| Go + Gin | uber-go/fx | unexported names, `fx.Private` | [go-gin](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/go-gin) |
| Kotlin + Spring Boot | Spring, constructor injection | `internal`, by convention within a module | [kotlin-spring](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/kotlin-spring) |
| Java + Spring Boot | Spring, constructor injection | package-private | [java-spring](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/java-spring) |
| Python + Django | factory functions in `app/container.py` | `__all__` | [python-django](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/python-django) |
| C# + ASP.NET Core | `IServiceCollection` | `internal`, an `Add…()` per feature | [csharp-aspnet](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/csharp-aspnet) |
| F# + Giraffe | partial application | the compile order, `private` | [fsharp-giraffe](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/fsharp-giraffe) |
| PHP + Laravel | the Laravel container | by convention | [php-laravel](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/php-laravel) |
| Rust + Axum | `Arc` and axum `State` | private submodules, `pub use` | [rust-axum](https://github.com/MairwunNx/Feature-Action-Architecture/tree/master/examples/rust-axum) |

Each example has a README with the commands to test and run it, and a table that points at each layer.

## Run one

```sh
git clone https://github.com/MairwunNx/Feature-Action-Architecture
cd Feature-Action-Architecture/examples/ts-bun
bun install && bun run check && bun start
```

```sh
curl -X POST localhost:3000/links -d '{"url": "https://example.com/"}'
curl -i localhost:3000/<code>
curl localhost:3000/links/top
```

## Another stack

Your stack isn’t here? Take the closest one: the ideas carry over. The TypeScript example runs on Node with Hono or Fastify after a change to `app/server.ts`, the Python one on FastAPI after a change to `app/`, the PHP one on Symfony. A pull request with a new stack is welcome: [CONTRIBUTING.md](https://github.com/MairwunNx/Feature-Action-Architecture/blob/master/CONTRIBUTING.md) says how.

Next: [AI agents](AI-agents).
