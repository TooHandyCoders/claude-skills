# Testing

Condenses the `testing` docs page plus the testing sections of the other guides. Tests are
ordinary `go test` tests; no server is started.

## Contents
- The test client
- Configuration
- Making requests
- Response assertions
- JSON APIs
- Inertia and views
- Database
- Fakes
- Time travel
- Calling code directly, commands, jobs
- Habits that keep tests reliable

## The test client

```go
// tests/feature/welcome_test.go
package feature_test

func TestTheWelcomePageRenders(t *testing.T) {
    client := tests.New(t)

    client.Get("/").AssertOK()
}
```
- Feature tests live in `tests/feature` (`package feature_test`) - including tests for
  jobs, listeners and commands. Pure logic gets a plain Go test beside the code.
- `tests.New(t, opts...)` is defined in `tests/tests.go`. It builds a complete, separate
  application from `bootstrap.Options()` (own services, clock, sessions, cache, config), so
  tests can use `t.Parallel()`.
- Assertions report failures without stopping the test and return the response, so they
  chain. Requests run through real routes, middleware, policies and error handling.
- Run: `go test ./...`, `go test ./tests/feature -run Invitations`, `-v` to see app logs
  for passing tests, `-race` on CI, `-count=1` to defeat the pass cache.

## Configuration

`tests/tests.go` applies defaults through `laraveltest.Env` and adds
`laraveltest.RefreshDatabase`:

| Variable | Test value |
|---|---|
| `APP_ENV` / `APP_DEBUG` | `testing` / `true` |
| `BCRYPT_ROUNDS` | `4` |
| `CACHE_STORE`, `SESSION_DRIVER`, `FEATURE_STORE`, `WORKFLOW_STORE` | `memory` |
| `QUEUE_CONNECTION` | `sync` (jobs run immediately) |
| `MAIL_MAILER`, `SMS_SENDER` | `log` |
| `BROADCAST_CONNECTION` | `discard` |
| `INERTIA_SSR` | `false` |
| `OTEL_SDK_DISABLED` | `true` |

Everything else comes from `.env` (or `.env.testing` if present; shell variables win).
Change a value for all tests by editing `tests/tests.go`; for one test pass options:

```go
client := tests.New(t, laraveltest.Env(map[string]string{"APP_DEBUG": "false"}))
```
Other options: `laraveltest.FakeDisk("public")`, `laraveltest.Queue("database")`,
`laraveltest.SeedOnce("roles")`, `laraveltest.Lottery(lottery.AlwaysWin)`.

## Making requests

```go
client.Get(path)  client.Post(path, url.Values{...})  client.Put  client.Patch  client.Delete(path)
client.GetJSON(path)  client.PostJSON(path, v)  client.PutJSON  client.PatchJSON  client.DeleteJSON
client.PostBody(path, contentType, bytes)  client.Upload(path, values, files...)  client.Do(req)
```
- Every request sends `Sec-Fetch-Site: same-origin`, so CSRF passes without a token.
- Named routes: `client.Route("posts.show", "post", &post)`, `client.SignedRoute`,
  `client.TemporarySignedRoute`.
- Client variants (each returns a client): `ActingAs(&user)`, `WithHeader(k, v)`,
  `WithToken(t)`, `WithIP(ip)` (default `192.0.2.1`), `WithSession(map[string]any{...})`,
  `WithCookie(name, value)`, `From("/sign-up")` (sets the referer), `WithoutRedirects()`,
  `NewBrowser()` (a second visitor of the same app).
- The client keeps cookies between requests (one browser) and **follows redirects**:
  `AssertRedirect` checks the original response, later assertions check the landing page.
- Uploads: `webtest.File{Field, Name, Content}`, `webtest.FakeFile(field, name, kb)`,
  `webtest.FakeImage(field, name, w, h)`.
- `ActingAs` takes a pointer. Requests sent with it don't write the login to the session.

## Response assertions

| Area | Assertions |
|---|---|
| Status | `AssertOK`, `AssertCreated`, `AssertNoContent`, `AssertStatus(n)`, `AssertNotFound`, `AssertForbidden`, `AssertUnauthorized`, `AssertUnprocessable`, `AssertTooManyRequests`, `AssertSuccessful`, `AssertServerError`, ... |
| Redirects | `AssertRedirect(location)`, `AssertRedirectContains(text)`, `AssertRedirectToRoute(name, params...)`, `AssertRedirectToSignedRoute`, `AssertRedirectBack()`, `AssertRedirectBackWithErrors(fields...)`, `AssertRedirectBackWithoutErrors()` |
| Content | `AssertSee(text)`, `AssertDontSee`, `AssertSeeInOrder(...)`, `AssertSeeHTML(markup)` |
| Headers | `AssertHeader(k, v)`, `AssertHeaderContains`, `AssertHeaderPresent`, `AssertHeaderMissing`, `AssertDownload(name)` |
| Validation | `AssertInvalid(fields...)`, `AssertValid(fields...)`, `AssertInvalidMessage(field, text)`, `...In(bag, ...)` variants |
| Session | `AssertSessionHas(key, v)`, `AssertSessionMissing`, `AssertSessionPresent`, `AssertSessionHasInput(field, v)`, `AssertSessionMissingInput` |
| Cookies | `AssertCookie(name, v)`, `AssertCookiePresent`, `AssertCookieMissing`, `AssertCookieExpired` |
| Auth | `AssertAuthenticated()`, `AssertAuthenticatedAs(&user)`, `AssertGuest()` |
| Errors | `AssertError(err)`, `AssertErrorWhere(func(*T) bool)`, `AssertReported(err)`, `AssertNotReported`, `AssertNothingReported()` |
| Head | `AssertTitle`, `AssertMeta(name, content)`, `AssertMetaMissing` |

Inspect directly: `res.Status`, `res.Header`, `res.Body`, `res.Request.Route().Name`,
`res.Cookie(name)`, `res.JSON[T]()`.

## JSON APIs

```go
client.GetJSON("/api/users").AssertOK().AssertJSON(map[string]any{
    "data": []any{map[string]any{"name": "Taylor"}},          // subset match, lists in order
})
client.GetJSON("/api/users").
    AssertJSONPath("data.0.name", "Taylor").
    AssertJSONCount("data", 2).
    AssertJSONMissingPath("data.0.password")

body := client.GetJSON("/api/users").AssertOK().JSON[usersResponse]()
```
Also `AssertExactJSON`, `AssertSimilarJSON`, `AssertJSONFragment`, `AssertJSONMissing`,
`AssertJSONStructure`, `AssertJSONPathWhere(path, func(T) bool)`.

Fluent form - every key must be checked unless you call `Etc()`:

```go
client.GetJSON("/api/users/1").AssertJSONMatches(func(j *webtest.JSON) {
    j.Equals("id", 1).Equals("name", "Taylor").Missing("password").
        Scope("team", func(team *webtest.JSON) { team.Has("id").Etc() })
})
```
Methods: `Has`, `HasAny`, `Missing`, `Equals`, `Where`, `Contains`, `Count`,
`CountBetween`, `Scope`, `First`, `Each`, `Etc`.

## Inertia and views

```go
client.Get(fmt.Sprintf("/users/%d", user.ID)).
    AssertOK().
    AssertInertia("Users/Show").              // also checks the page file exists
    AssertProp("user.name", "Taylor").
    AssertPropMissing("user.password")
```
Also `AssertDeferred(props...)`, `AssertFlash(path, want)`, `AssertInertiaMatches(func(props
*webtest.JSON))`, `res.Prop[T]("key")`, and partial reloads: `page.ReloadOnly("reviews")`,
`page.ReloadExcept(...)`, `page.Reload()`, `page.LoadDeferredProps()`.

Views: `AssertViewIs("users.index")`, `AssertViewHas("Users.0.Name", "Taylor")`,
`AssertViewWhere`, `AssertRenders(view, data)`.

## Database

`laraveltest.RefreshDatabase` gives each test a migrated database inside a transaction
that is never committed.

- Tests never touch the `DATABASE_URL` database itself; each test *package* gets a numbered
  copy beside it (`laravel_test_1`, ...), rebuilt when code or migrations change. The
  database user needs permission to create databases (PostgreSQL/MySQL). SQLite uses
  in-memory databases.
- Requests, factories and anything given `client.Context()` share the test's transaction.
- Auto-increment IDs keep counting - never assert a literal `1`.
- Rows aren't visible to other connections (e.g. an external worker).

```go
user := client.Create(factories.User)
posts := client.CreateMany(3, factories.Post.For("user", user))

client.AssertDatabaseHas("posts", db.Values{"title": "Hello"})
client.AssertDatabaseMissing("imports", db.Values{"id": 7, "failed_at": nil})    // nil = NULL
client.AssertDatabaseCount("posts", 3)
client.AssertDatabaseEmpty("import_chunks")
client.AssertModelExists(&post)
client.AssertModelMissing(&post)
client.OnConnection("reporting").AssertDatabaseCount("audits", 1)
```
Seeding: prefer factories; `client.Seed("posts")` runs a seeder in the test's transaction;
`laraveltest.SeedOnce("roles")` commits seed data once per database copy.

## Fakes

Build the client, hand it to the fake's `New`, act, then assert. One fake of each kind per
client.

```go
client := tests.New(t)
emails := mailtest.New(client)
dispatched := eventtest.New(client)

client.Post("/orders", url.Values{"total": {"2500"}}).AssertRedirect("/orders")

emails.AssertQueued[mails.OrderConfirmed]()
dispatched.AssertDispatched[events.OrderPlaced]()
```

| Fake | Key assertions |
|---|---|
| `queuetest.New(client)` | `AssertPushed[T](match...)`, `AssertPushedTimes[T](n)`, `AssertNotPushed[T]()`, `AssertNothingPushed()`, `AssertChained`, `AssertBatched` |
| `eventtest.New(client)` | `AssertDispatched[T]()`, `AssertDispatchedTimes`, `AssertNotDispatched`, `AssertNothingDispatched()` |
| `mailtest.New(client)` | `AssertSent[T]`, `AssertQueued[T]`, `AssertNothingSent()`, `Queued[T]()` |
| `notificationtest.New(client)` | `AssertSentTo(&notifiable, match)`, `AssertNotSentTo`, `AssertNothingSent()` |
| `smstest.New(client)`, `slacktest.New(client)` | `AssertSent(match)`, `AssertNothingSent()` |
| `broadcasttest.New(client)` | `AssertBroadcasted[T]()`, `AssertNothingBroadcasted()` |
| `httpclienttest.New(client)` | `Respond(pattern, answer)`, `PreventStrayRequests()`, `AssertSent(match)` |
| `processtest.New(client)` | `Respond(pattern, result)`, `AssertRan(cmd)` |
| `workflowtest.New(client)` | `AssertStarted[T]()`, `AssertNothingStarted()` |

Scope the queue/event/workflow fakes with `Only(...)` / `Except(...)`. Faking events
stops listeners from running (so queued listeners push nothing); the event fake also
records model events, so create fixtures before installing it.

Other test doubles: `laraveltest.FakeDisk("public")` + `client.Disk("public").AssertExists(path)`;
`feature.Fake(client.Context(), features.NewAPI, true)`; replace your own services with
`services.From(client.Context()).Billing = fake` before the first request.

## Time travel

```go
client.Travel(25 * time.Hour)      // then time stands still
client.TravelTo(t)   client.Freeze()   client.FreezeSecond()   client.TravelBack()   client.Now()
```
Affects sessions, cache expiry, signed URLs, rate limits, delayed jobs and timestamps -
provided application code uses `date.Now(ctx)` rather than `time.Now()`.

## Calling code directly, commands, jobs

```go
posts, err := digest.PopularPosts(client.Context(), user)             // any ctx-taking function
ctx := client.ActingAs(&user).Context()                               // with a logged-in user

client.Command("posts:prune --days=30").AssertSuccessful().AssertErrorOutputContains("Deleted 2 drafts.")
client.Command("user:create", laraveltest.Answer("What is the user's name?", "Taylor")).AssertSuccessful()

client.Attempt(jobs.ProcessPodcast{Podcast: podcast}).AssertSucceeded()   // one attempt, through middleware
```
- Never pass `t.Context()` or `context.Background()` to framework functions - they panic.
- Command output: `Line`/`Table` go to stdout (`AssertOutputContains`); `Info`, `Success`,
  `Warn`, `Error` go to stderr (`AssertErrorOutputContains`). `AssertExitCode(n)`.
  `client.CommandArgs([]string{...})` when arguments contain spaces.
- `client.Attempt` results: `AssertSucceeded`, `AssertReleased`, `AssertDeleted`,
  `AssertFailed`, `AssertFailedWith(err)`.
- Workflows: `run := workflowtest.Start(client, wf)`, `client.Travel(d)`, `run.Advance()`,
  `run.AssertSleeping()`, `run.AssertWaitingFor(token)`, `run.Resume(token, v)`,
  `run.AssertStepRan(name)`, `run.AssertCompleted()`.
- Ticks: `client.Tick("name")`.

## Habits that keep tests reliable

- Send requests rather than calling handlers; it exercises routing, middleware,
  validation and policies together.
- Assert on values the test set or read back from factories, not on fake data or IDs.
- Keep shared defaults in `tests.New`; pass per-test options at the call site.
- Fake external systems (HTTP, mail, queues) instead of sleeping or hitting the network.
- A string column/relationship typo only shows up when the query is built - one feature
  test per route is cheap insurance.
