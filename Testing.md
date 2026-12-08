# Testing

Explicit dependencies make an action easy to test: create it with fakes and call it. No container, no server, no database. Every action has a unit test.

## An action

Pass a hand-written fake DAL with only the methods the action calls, and fixed values for randomness and time:

```ts
test("saves the URL under a new code", async () => {
  const saved: Link[] = [];
  const linkDal = {
    create: (code: string, url: string) => {
      saved.push({ code, url, clicks: 0 });
      return { code, url, clicks: 0 };
    },
  } as LinkDal;
  const shortenLink = createShortenLinkAction(linkDal, () => "abc123", config);

  expect(await shortenLink("https://example.com/a/long/path")).toEqual({ code: "abc123", shortUrl: "https://s.example/abc123" });
  expect(saved).toEqual([{ code: "abc123", url: "https://example.com/a/long/path", clicks: 0 }]);
});

test("refuses anything but http and https", async () => {
  const shortenLink = createShortenLinkAction({} as LinkDal, () => "abc123", config);

  await expect(shortenLink("javascript:alert(1)")).rejects.toBeInstanceOf(InvalidInput);
});
```

The same test in Kotlin needs no mock library either, an object is enough:

```kotlin
private val fakeDal = object : LinkDal {
    override fun create(code: String, url: String) = Link(code, url, 0).also { saved[code] = url }
    override fun findByCode(code: String) = null
    override fun addClick(code: String) = Unit
}

private val shortenLink = ShortenLinkAction(fakeDal, NewCode { "abc123" }, Config(baseUrl = "https://s.example"))
```

Write one test per rule of the scenario: the happy path and each refusal.

## The wiring

One end-to-end test per app proves that the container resolves and the routes work. Build the real container with an in-memory database, start the server, and walk one scenario through the HTTP API. The test runs the real handlers, the DAL, and the queries, so it covers them too:

```ts
const server = startServer(createContainer({ port: 0, baseUrl: "https://s.example", dbPath: ":memory:" }));
afterAll(() => server.stop());

test("a short link redirects and shows up in the top", async () => {
  const created = await fetch(new URL("/links", server.url), { method: "POST", body: JSON.stringify({ url: "https://example.com/" }) });
  expect(created.status).toBe(201);
  const { code } = (await created.json()) as { code: string };

  const opened = await fetch(new URL(`/${code}`, server.url), { redirect: "manual" });
  expect(opened.status).toBe(302);
  // …
});
```

## Queries and the DAL

The end-to-end test already runs the DAL and the queries against the in-memory database. A query with real logic, such as a ranking, a filter, or a join, may get its own integration test against an in-memory database: create the schema, write a few rows, and check what comes back. Plain CRUD needs none.

## What not to test on its own

**A handler** and **plain CRUD.** They hold no logic, and the end-to-end test covers them.

> [!TIP]
> If a test needs many fakes, the action does too much. Split it.

Next: [Anti-patterns](Anti-patterns).
