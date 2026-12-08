# Dependency injection

Every action, handler, and DAL declares its dependencies in its factory or constructor parameters. The app layer creates them, in the order of the layers: shared, entities, features, handlers. Nothing reads a global singleton.

A container is optional. Wiring by hand in `app/` is explicit DI too:

```ts
const db = openDb(config);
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

```ts
export const createContainer = (config: Config = loadConfig()) =>
  createInjector()
    .provideValue("config", config)
    .provideFactory("db", openDb)
    .provideValue("newCode", () => newCode())
    .provideFactory("linkDal", createLinkDal)
    .provideFactory("shortenLink", createShortenLinkAction)
    .provideFactory("shortenLinkHandler", createShortenLinkHandler);
```

> [!WARNING]
> Never write `(deps: Deps) => …` with an `inject` list. typed-inject passes the value of the first token as `deps`, so the build fails with TS2345, and `deps.linkDal` is `undefined` at runtime. Earlier versions of this guide showed that shape: it was wrong.

- `as const` is required: without it the tokens widen to `string[]`, and typed-inject can’t check them.
- A factory without dependencies needs no `inject`.
- A very long chain of tokens can hit TypeScript’s limit, “Type instantiation is excessively deep”. Split it: build shared and entities in one injector, then start the features in a fresh one from the values they use.
- State that lives for one request or one run sits in a closure inside a child injector (`createChildInjector()`), never in a module-level variable.

## Go: uber-go/fx

A constructor takes its dependencies as parameters. Each feature has an `fx.Module`, and `fx.Private` keeps the action inside the feature:

```go
var Module = fx.Module("shorten-link",
	fx.Provide(fx.Private, newShortenLink),
	fx.Provide(newHandler),
)
```

```go
var Module = fx.Options(
	fx.Supply(lib.NewCode(lib.RandomCode)),
	fx.Provide(infra.OpenDB, link.NewDal, newRouter),
	shortenlink.Module,
	openlink.Module,
	toplinks.Module,
)
```

## Kotlin and Java: Spring

Constructor injection. An action is a `@Component` with one public method:

```kotlin
@Component
class ShortenLinkAction(private val linkDal: LinkDal, private val newCode: NewCode, private val config: Config) {
    operator fun invoke(url: String): ShortLink { … }
}
```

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

## C#: IServiceCollection

An action is an `internal sealed class` with a primary constructor. Each feature registers itself through an extension method:

```csharp
public static IServiceCollection AddLinkShortener(this IServiceCollection services, Config config) => services
    .AddSingleton(config)
    .AddSingleton<Db>()
    .AddScoped(provider => provider.GetRequiredService<Db>().Open())
    .AddSingleton<NewCode>(_ => Code.New)
    .AddScoped<ILinkDal, LinkDal>()
    .AddShortenLink()
    .AddOpenLink()
    .AddTopLinks();
```

## F#: partial application

An action is a function whose first parameters are its dependencies. The composition root passes them once:

```fsharp
let compose (config: Config.Config) : Handlers =
    let db = Db.openDb config
    let linkDal = Dal.create db
    let shortenLink = ShortenLink.ShortenLinkAction.run linkDal Code.newCode config
    let openLink = OpenLink.OpenLinkAction.run linkDal
    let topLinks = TopLinks.TopLinksAction.run (TopLinks.Db.Queries.topLinks db)
    { ShortenLink = ShortenLink.Api.Handler.handle shortenLink
      OpenLink = OpenLink.Api.Handler.handle openLink
      TopLinks = TopLinks.Api.Handler.handle topLinks }
```

## PHP: the Laravel container

An action is a `final readonly class` with `__invoke`. The container builds concrete classes from their constructors, so only the shared layer needs bindings:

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

An action is a struct holding `Arc` dependencies. The composition root builds them, and each handler gets only its action through `State`:

```rust
impl Container {
    pub fn new(config: &Config) -> Self {
        let db = db::open(&config.db_path);
        let link_dal = Arc::new(SqliteLinkDal::new(db.clone()));
        Self {
            shorten_link: Arc::new(ShortenLink::new(link_dal.clone(), Arc::new(code::new_code), config.base_url.clone())),
            open_link: Arc::new(OpenLink::new(link_dal)),
            top_links: Arc::new(TopLinks::new(db)),
        }
    }
}
```

Next: [Testing](Testing).
