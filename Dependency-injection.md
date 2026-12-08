# Dependency injection

Every action, handler, and DAL declares its dependencies in its factory or constructor parameters. The app layer creates them, in the order of the layers: shared, entities, features, handlers. Nothing reads a global singleton.

A container is optional. Wiring by hand in `app/` is explicit DI too:

```ts
const db = openDb(config);
migrateLinks(db);
const linkDal = createLinkDal(db);
const shortenLink = createShortenLinkAction(linkDal, newCode, config);
```

## TypeScript: typed-inject

[typed-inject](https://github.com/nicojs/typed-inject) checks the whole graph at compile time. **It passes the dependencies by position, in the order of `inject`.** So a factory takes positional parameters:

```ts
export const createShortenLinkAction = (linkDal: LinkDal, newCode: NewCode, config: Config) => async (url: string) => {
  // …
};
createShortenLinkAction.inject = ["linkDal", "newCode", "config"] as const;
```

`app/container.ts` registers each factory in layer order, then runs the schema of the entity:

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

> [!WARNING]
> Never write `(deps: Deps) => …` with an `inject` list. typed-inject passes the value of the first token as `deps`, so the build fails with TS2345, and `deps.linkDal` is `undefined` at runtime. Earlier versions of this guide showed that shape: it was wrong.

- `as const` is required: without it the tokens widen to `string[]`, and typed-inject can’t check them.
- A factory without dependencies needs no `inject`.
- A very long chain of tokens can hit TypeScript’s limit, “Type instantiation is excessively deep”. Split it: build shared and entities in one injector, then start the features in a fresh one from the values they use.
- State that lives for one request or one run sits in a closure inside a child injector (`createChildInjector()`), never in a module-level variable.

## Go: uber-go/fx

A constructor takes its dependencies as parameters. Each feature has an `fx.Module`, and `fx.Private` keeps the action, and the query of `toplinks`, inside the feature:

```go
var Module = fx.Module("shorten-link",
	fx.Provide(fx.Private, newShortenLink),
	fx.Provide(newHandler),
)
```

`internal/app/app.go` supplies the shared values, provides the DAL, creates the table with `fx.Invoke`, and adds each feature’s module:

```go
var Module = fx.Options(
	fx.Supply(lib.NewCode(lib.RandomCode)),
	fx.Provide(infra.OpenDB, link.NewDal, newRouter),
	fx.Invoke(func(db *sql.DB) error { return link.Migrate(context.Background(), db) }),
	shortenlink.Module,
	openlink.Module,
	toplinks.Module,
)
```

## Kotlin and Java: Spring

Constructor injection. An action is a `@Component` with one method: a Kotlin class with `operator fun invoke`, a package-private Java record with `run`.

```kotlin
@Component
class ShortenLinkAction(private val linkDal: LinkDal, private val newCode: NewCode, private val config: Config) {
    operator fun invoke(url: String): ShortLink { … }
}
```

```java
@Component
record ShortenLinkAction(LinkDal linkDal, NewCode newCode, Config config) {
    ShortLink run(String url) { … }
}
```

The application class adds the beans Spring can’t find by scanning. In Kotlin a bean also creates the table before the server takes requests:

```kotlin
@Bean
fun newCode(): NewCode = NewCode { randomCode() }

@Bean
fun migrate(jdbc: JdbcClient) = InitializingBean { migrateLinks(jdbc) }
```

The Java example leaves the table to Spring: `spring.sql.init.mode=always` runs `src/main/resources/schema.sql` at startup.

## Python: factory functions

No library needed. `app/container.py` calls the factories in layer order:

```python
def create_container(config: Config | None = None) -> Container:
    config = config or load_config()
    link_dal = LinkDal()
    return Container(
        shorten_link=make_shorten_link_view(make_shorten_link(link_dal, new_code, config)),
        open_link=make_open_link_view(make_open_link(link_dal)),
        top_links=make_top_links_view(make_top_links(make_top_links_query())),
    )
```

Django’s migrations create the table: `app/main.py` runs `call_command("migrate")` before the server starts.

## C#: IServiceCollection

An action is an `internal sealed class` with a primary constructor and one `Run` method. Each feature registers itself through an extension method, such as `AddTopLinks()`, which adds `ITopLinksQuery` and the action:

```csharp
public static IServiceCollection AddLinkShortener(this IServiceCollection services, Config config) => services
    .AddSingleton(config)
    .Configure<RouteHandlerOptions>(options => options.ThrowOnBadRequest = true)
    .AddSingleton<Db>()
    .AddScoped(provider => provider.GetRequiredService<Db>().Open())
    .AddSingleton<NewCode>(_ => Code.New)
    .AddScoped<ILinkDal, LinkDal>()
    .AddShortenLink()
    .AddOpenLink()
    .AddTopLinks();
```

`App/Program.cs` creates the table once, before it maps the routes: `Link.Migrate(app.Services.GetRequiredService<Db>())`.

## F#: partial application

An action is a function whose first parameters are its dependencies. The composition root creates the table and passes the dependencies once:

```fsharp
let compose (config: Config.Config) : Handlers =
    let db = Db.openDb config
    Model.migrate db
    let linkDal = Dal.create db
    let shortenLink = ShortenLink.ShortenLinkAction.run linkDal Code.newCode config
    let openLink = OpenLink.OpenLinkAction.run linkDal
    let topLinks = TopLinks.TopLinksAction.run (TopLinks.Db.Queries.topLinks db)
    { ShortenLink = ShortenLink.Api.Handler.handle shortenLink
      OpenLink = OpenLink.Api.Handler.handle openLink
      TopLinks = TopLinks.Api.Handler.handle topLinks }
```

## PHP: the Laravel container

An action is a `final readonly class` with `__invoke`. The container builds concrete classes from their constructors, so only the shared layer needs bindings. `app/App/Container.php` binds the config and the connection, and creates the table when it opens the connection:

```php
public function register(): void
{
    $this->app->singleton(Config::class, Config::fromEnv(...));
    $this->app->singleton(ConnectionInterface::class, fn ($app) => tap(Db::open($app->make(Config::class)), Link::migrate(...)));
}
```

The action asks for its dependencies in the constructor:

```php
final readonly class ShortenLinkAction
{
    public function __construct(
        private LinkDal $linkDal,
        private NewCode $newCode,
        private Config $config,
    ) {}

    public function __invoke(string $url): array { … }
}
```

## Rust: Arc and axum State

An action is a struct holding `Arc` dependencies. The composition root creates the table and builds the actions, and each handler gets only its action through `State`:

```rust
impl Container {
    pub fn new(config: &Config) -> Self {
        let db = db::open(&config.db_path);
        migrate_links(&db);
        let link_dal = Arc::new(SqliteLinkDal::new(db.clone()));
        Self {
            shorten_link: Arc::new(ShortenLink::new(link_dal.clone(), Arc::new(code::new_code), config.base_url.clone())),
            open_link: Arc::new(OpenLink::new(link_dal)),
            top_links: Arc::new(TopLinks::new(top_links::top_links_query(db))),
        }
    }
}
```

Next: [Testing](Testing).
