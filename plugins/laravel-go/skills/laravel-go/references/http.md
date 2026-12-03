# HTTP layer

Condenses `routing`, `handlers`, `middleware`, `requests`, `responses`, `urls`, `session`,
`cookies`, `csrf`, `errors`, `logging`, `tracing`, `rate-limiting`. Validation has its own
file (`validation.md`).

## Contents
- Routing
- Handlers
- Middleware
- Requests and input
- Responses
- URL generation and signed URLs
- Sessions
- Cookies
- CSRF
- Errors
- Rate limiting
- Logging and tracing

## Routing

Route files are functions `func Web(route *routing.Router, cfg *config.Config)` in the
`routes` package, wired in `bootstrap/app.go` through `laravel.Routes{Web, API, Bare,
Channels, APIPrefix, Health}`.

- `routes/web.go`: `web` middleware group (encrypted cookies, session, CSRF; new apps add
  session auth and Inertia).
- `routes/api.go`: stateless, `api` group (empty by default), paths prefixed `/api`
  (change with `APIPrefix`), errors always JSON. Omit `API` if there is no API.
- `Bare`: no prefix, no group middleware (webhooks) - you pick the middleware.
- `cfg` lets you register routes conditionally (`if cfg.App.Env == config.Local { ... }`).

```go
route.Get(uri, h)  route.Post  route.Put  route.Patch  route.Delete  route.Options
route.Match([]string{http.MethodGet, http.MethodPost}, "/search", search.Show)
route.Any("/hook", h)
route.Handle("POST /webhooks/stripe", stdHandler)      // net/http handler, body left unread
route.Redirect("/here", "/there")                      // 302; PermanentRedirect -> 301
route.View("/about", "about", nil)
route.Inertia("/pricing", "Pricing")
route.Fallback(pages.NotFound)
```

`Get` also answers `HEAD`.

**Parameters**
- `{user}` fills one whole segment; `{path...}` is a trailing wildcard (may contain `..` -
  open files with `os.OpenInRoot`); `{year?}` is optional and must come last.
- Read with `r.PathValue("user")` (string, `""` if absent) or `r.PathInt("user")`
  (`int64`, error -> 404 via `web.Fail`).
- Constraints: `.Where("user", routing.Number)` - also `Alpha`, `AlphaNumeric`, `UUID`,
  `ULID`, `In(values...)`, `Matches(pattern)`, or any `func(string) bool`. A mismatch is a
  404 before middleware runs. `Where` on a router applies to its group.
- Precedence: fixed segment > parameter > wildcard, independent of registration order. Two
  equally specific routes for the same path stop startup with file:line of each.
- Models: `model.FromRoute[models.Post](r, "post")`; bind by another column with
  `{post:slug}`.

**Names and groups**
```go
route.Get("/users/{user}", users.Show).Name("users.show")

admin := route.Prefix("/admin").Name("admin.").Middleware(auth.Authenticate{})
admin.Get("/users", adminusers.Index).Name("users.index")        // admin.users.index

route.Prefix("/admin").Middleware(auth.Authenticate{}).Group(func(route *routing.Router) { ... })
route.Domain("{account}.example.com").Group(func(route *routing.Router) { ... })
```
`Prefix`, `Name`, `Middleware`, `Domain`, `Where`, `Without`, `Limits`, `Timeout`,
`WithHead` return a new router; the original is unchanged. Groups nest. A name prefix is
used verbatim, so end it with `.`. Domain parameters are read with `r.PathValue`; in
production other hosts must be added to trusted hosts.

**Resources**
```go
route.Resource("photos", routing.Resource{
    Index: photos.Index, Create: photos.Create, Store: photos.Store, Show: photos.Show,
    Edit: photos.Edit, Update: photos.Update, Destroy: photos.Destroy,
})
```
| Field | Verb + URI | Name |
|---|---|---|
| `Index` | `GET /photos` | `photos.index` |
| `Create` | `GET /photos/create` | `photos.create` |
| `Store` | `POST /photos` | `photos.store` |
| `Show` | `GET /photos/{photo}` | `photos.show` |
| `Edit` | `GET /photos/{photo}/edit` | `photos.edit` |
| `Update` | `PUT|PATCH /photos/{photo}` | `photos.update` |
| `Destroy` | `DELETE /photos/{photo}` | `photos.destroy` |

Unset fields get no route. The parameter is the singular name with dashes as underscores
(`blog-posts` -> `{blog_post}`); override with `Parameter: "slug"`. Nest by registering on
`route.Prefix("/photos/{photo}").Name("photos.")`. `route.Singleton("profile",
routing.Singleton{Show, Edit, Update})` has no ID and no `Index`. Put middleware on some
actions by registering those actions through a different router.

**Limits and timeouts**
- Body limits (413 when exceeded): `Body` 2 MiB, `Uploads` 16 MiB, `Fields` 1000, `Files`
  20. Per route/group: `.Limits(web.Limits{Uploads: 512 << 20})`, `web.NoLimit` to remove.
  App-wide: `SERVER_MAX_INPUT_VARS`, `SERVER_MAX_FILE_UPLOADS`.
- Each route has 30 s; `.Timeout(2 * time.Minute)` (0 = none). On timeout the visitor gets
  503 and the request context is cancelled - the handler keeps running unless its calls
  take `r`. Streams may continue past the timeout.

**CORS**: by default any origin may call `/api/*` only. Replace the middleware:
```go
m.Replace(middleware.HandleCORS{
    Paths: []string{"api/*"}, AllowedOrigins: []string{"https://app.example.com"},
    AllowCredentials: true, MaxAge: time.Hour,
})
```
Other fields: `AllowedOriginPatterns []*regexp.Regexp` (anchor them), `AllowedMethods`,
`AllowedHeaders`, `ExposedHeaders`. With `AllowCredentials`, always restrict origins.

**Other**: HTML forms spoof verbs with `{{methodField "DELETE"}}` (hidden `_method`, before
file inputs in multipart forms). `r.Route()` gives `Name`, `URI`, `Handler`;
`r.RouteIs("admin.*")`. The health route (`Health: "/up"`) answers before all middleware.

## Handlers

`func(r *web.Request) *web.Response`, one package per resource under `handlers/`.

- `*web.Request` embeds `*http.Request` and is a context. Use `r.Request` where a library
  wants the standard type.
- The body is parsed before the handler runs; read input, user and route model in any
  order, any number of times.
- Prefer `r.Validate`, `r.Bind`, `r.Query` over `r.FormValue` or decoding `r.Body`.
- Return `web.Fail(err)` for any error; `web.Abort(status)` when you choose the status.
- `laravel.New(options)` returns an `http.Handler` if you need to mount the app in your own
  server.
- Standard handlers mounted with `route.Handle` still run route middleware and get an
  unread body (needed for webhook signature checks).

## Middleware

Any type with `Handle(r *web.Request, next web.Next) *web.Response`. Call `next(r)` to
continue; return a response to short-circuit. `next` always returns a response (errors are
already rendered), so headers added afterwards reach error pages too.

```go
type Subscribed struct{}

func (Subscribed) Handle(r *web.Request, next web.Next) *web.Response {
    ok, err := store.HasSubscription(r, r.User[models.User]().ID)
    if err != nil {
        return web.Fail(err)
    }
    if !ok {
        return web.Redirect("/pricing")
    }
    return next(r)
}
```

- Function form: `web.MiddlewareFunc(func(r *web.Request, next web.Next) *web.Response)`.
- `net/http` middleware: `web.WrapMiddleware(func(http.Handler) http.Handler)`.
- Settings are struct fields: `billing.Plan{Name: "enterprise"}`.
- Reusable groups are just functions returning `[]web.Middleware`, spread with `...`.

Registration (`Middleware` option in `bootstrap/app.go`):
```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
    m.Global.Append(metrics.Timing{})            // also Prepend; m.Web, m.API the same
    m.Web.Append(auth.Session[models.User]{})
    m.Replace(middleware.TrimStrings{Except: []string{"profile.bio"}})
    m.Remove(middleware.ConvertEmptyStrings{})
    m.Proxies = []string{"10.0.0.0/8"}           // or []string{"*"} only if the LB overwrites X-Forwarded-For
},
```
Per route: `.Middleware(a, b)` (runs in argument order, after group middleware);
`.Without(mw)` removes by *type* from a route or group, including `web`/`api` members - but
not global middleware (use `m.Replace`/`m.Remove`).

Order: global (before routing; no route/session/user) -> `web`/`api` group -> route
groups outer to inner -> route middleware. Verify with `laravel route:list --middleware`.

Built-in (`go.laravel.com/middleware`):

| Middleware | Where | Does |
|---|---|---|
| `SecurityHeaders{}` | global | `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff` |
| `TrustHosts{Hosts}` | global | production: only `APP_URL` host + subdomains, else 400 |
| `HandleCORS{...}` | global | CORS |
| `SpoofMethods` | global | `_method` |
| `TrimStrings{Except}` | global | trims input (not passwords) |
| `ConvertEmptyStrings{Except}` | global | `""` -> nil |
| `EncryptCookies{Except}` | web | encrypt/sign cookies |
| `StartSession` | web | load/save session |
| `ValidateCSRFToken{Except, AllowSameSite}` | web | CSRF |
| `ThrottlePerMinute(n)` etc. | opt-in | rate limit |
| `CacheHeaders{Public, Private, MaxAge, SharedMaxAge, ETag, NoStore}` | opt-in | cache headers on successful GET/HEAD |
| `ValidateSignature{Ignore}` | opt-in | signed URLs |
| `PreventStaleDatabaseReads{Window}` | opt-in (web) | read-your-writes with replicas |
| `RequireFeature(f)` | opt-in | feature flag gate |

Auth middleware lives in `auth`: `Session[T]`, `Authenticate`, `RedirectIfAuthenticated`,
`RequireVerifiedEmail`, `Via(guard)`.

## Requests and input

```go
r.URL.Path  r.FullURL()  r.Root()  r.Host  r.Hostname()  r.IsSecure()  r.IP()  r.ID()
r.Is("admin/*")  r.RouteIs("admin.*")  r.FullURLWithQuery(url.Values{...})  r.FullURLWithoutQuery("page")
r.Header.Get(k)  r.BearerToken()  r.CookieValue(name)  r.Cookie(name)
r.Accepts("text/csv")  r.Prefers("text/html", "text/markdown")  r.ExpectsJSON()  r.IsPrefetch()
```
`r.ExpectsJSON()` is true for every `routes/api.go` route. Behind a proxy, `IP`, `Host` and
`IsSecure` describe the proxy until it's trusted.

Input:

| Call | Reads | Notes |
|---|---|---|
| `r.Validate[T]()` / `r.ValidateInto(&f)` | body | bind + `Authorize` + `Rules`; see `validation.md` |
| `r.Bind[T]()` / `r.BindInto(&f)` | body (JSON object, form, multipart) | no rules; type mismatch -> invalid-input error |
| `r.Query[T]()` / `r.QueryInto(&f)` | query string only | lenient: bad optional values fall back to zero; `rule.Required` makes them a 400 |
| `r.JSON[T]()` / `r.JSONInto(&v)` | raw JSON | for top-level arrays/scalars; 400 on empty/malformed |
| `r.Body` | exact bytes | webhook signatures (multipart bodies are empty - files go to disk) |
| `r.Page(15)` / `r.PageNamed("users", 15)` | `?page=` or cursor | for paginators |

Binding uses `json` tags; forms coerce (`age=42` -> int, `on` -> true, `address[city]` ->
nested struct, `items[0][sku]` -> slice element). Default middleware trims strings and
turns `""` into nil for both query and body.

Uploads: declare `*web.Upload` (nil when absent) or `[]*web.Upload`; the form needs
`enctype="multipart/form-data"`. Fields/methods: `Name` (user-supplied - never use as a
path), `Size`, `ContentType()`, `Extension()` (both sniffed from bytes), `Open()`, `Path()`,
`Store(r, storage.Use("public"), "avatars")`, `StoreAs(r, disk, dir, name)`. Temp files are
deleted after the response, so store them in the handler.

Middleware may call `Bind`/`Validate` on routes, but global middleware must not (it runs
before the route's limits apply). To rewrite input without forcing a body read, use
`r.Transform(func(key string, value any) any)`.

## Responses

Constructors (all return `*web.Response`):

```go
web.Text(s)  web.HTML(s)  web.JSON(v)  web.Created(v)  web.NoContent()
web.View(name, data)       inertia.Render(component, inertia.Props{...})
web.Redirect(pathOrURL)  web.Back()  web.RedirectRoute(name, "param", value, ...)
web.Abort(status)  web.Abortf(status, format, args...)  web.Fail(err)  web.Invalid(field, msg)
web.File(path)  web.Download(path, name)  web.DiskFile(disk, path)  web.DiskDownload(disk, path, name)
web.Attachment(name, reader)
web.Stream(func(w io.Writer) error)  web.StreamDownload(name, fn)  web.StreamJSON(iter)
web.StreamEvents(func(send func(web.Event) error) error)       // server-sent events
```

Modifiers: `.WithStatus(code)`, `.WithHeader(k, v)` (replaces), `res.Header.Add(...)`,
`.WithCookie(c)`, `.WithoutCookie(name)`, and on redirects `.With(key, value)` (flash),
`.WithInput()`, `.WithError(field, msg)`, `.WithErrors(*web.InputError)`,
`.WithQuery(url.Values)`, `.WithFragment(s)`. Views also have `.Fragment("block")`.

Notes:
- Flash/old-input helpers need the session, so only on `web` routes. With Inertia prefer
  `inertia.Flash`; Inertia turns a 302 into 303 after PUT/PATCH/DELETE.
- `web.HTML` is unescaped - never pass user input.
- File helpers resolve relative paths against the base path, handle range/conditional
  requests, and 404 on a missing file. Never build a path from `r.PathValue`.
- Streams: status and headers are sent before your function runs, so authorize and touch
  the session first; a returned error just ends the response.
- SSE: `web.Event{Name, Data}` (empty name -> `update`); the final event is `update` with
  `</stream>` unless customised via `web.EventStream{Events, End, WithoutEndEvent}`; stop on
  `<-r.Done()`. Frontend hooks: `@laravel/stream-react` (`useStream`, `useJsonStream`,
  `useEventStream`).
- Wrap repeated shapes in your own helper that returns `*web.Response`.

## URL generation and signed URLs

```go
link, err := urls.Route(ctx, "users.show", "user", 7)           // or a model / &model
link, err = urls.Route(ctx, "comments.show", "post", &post, "comment", &comment)
abs := urls.To(ctx, "/path")
signed, err := urls.SignedRoute(ctx, "unsubscribe", "user", user.ID)
temp, err := urls.TemporarySignedRoute(ctx, "invite.accept", time.Hour, "invitation", id)
```
- In a request, URLs use the request's scheme and host; elsewhere they use `APP_URL` (set
  it in production or job-generated links point at localhost).
- Extra parameters that match no placeholder become the query string. `urls.Params` is a
  map alternative. Domain parameters must always be passed explicitly.
- A model's route key is its ID, its `RouteKeyName()` column, or the column in `{post:slug}`.
- Protect with `middleware.ValidateSignature{Ignore: []string{"utm_source"}}` (403 on
  missing/invalid/expired) or check `r.HasValidSignature()`. Errors wrap `urls.ErrExpired`
  / `urls.ErrInvalidSignature`. App-wide ignores: `APP_SIGNED_URL_IGNORE`.
- Only values read from the URL (`PathValue`, `Query`) are covered by the signature.
- Templates: `{{route "users.show" "user" .ID}}`, `{{url "/path"}}`.

## Sessions

Only on `web` routes (`r.Session()` panics elsewhere; guard shared middleware with
`r.HasSession()`).

```go
s := r.Session()
theme, ok := s.Value[string]("settings.theme")   // typed, dot notation; ok=false if missing/wrong type
s.Get(key)  s.Has(key)  s.Exists(key)  s.All()  s.Pull[T](key)
s.Put(key, v)  s.Forget(key)  s.Flush()
s.Flash(key, v)  s.Now(key, v)  s.Reflash()  s.Keep(keys...)
s.Regenerate()  s.Invalidate()  s.PreviousURL()  s.OldInput(field)  s.Errors(bag)
```
- Drivers (`SESSION_DRIVER`): `cookie` (default when unset), `database` (new apps), `redis`,
  `file`, `memory` (tests). Other env: `SESSION_LIFETIME=120`, `SESSION_ENCRYPT`,
  `SESSION_CONNECTION`, `SESSION_TABLE=sessions`, `SESSION_COOKIE`, `SESSION_DOMAIN`,
  `SESSION_SECURE_COOKIE`, `SESSION_SAME_SITE=lax`, `SESSION_EXPIRE_ON_CLOSE`.
- Database driver table: `session.CreateTable(ctx)` in a migration.
- Values are JSON: `Get` returns `float64` for numbers; use `Value[T]`.
- Cookie driver: 4 KB limit (flashed input counts) and old cookies stay valid after logout.
- Saved after the handler returns, before the body is sent - so write before returning a
  stream.
- Custom store: implement `session.Store` (`Read`, `Write`, `Destroy`) and register with
  `app.SessionStore(name, store)` in `Register`.

## Cookies

```go
cookie.New(name, value, 30*24*time.Hour)  cookie.Session(name, value)
cookie.Forever(name, value)               cookie.Forget(name)          // all return *http.Cookie
return web.Text("Saved").WithCookie(cookie.New("theme", "dark", 30*24*time.Hour))
```
`HttpOnly` defaults to true; `Path`/`Domain`/`Secure`/`SameSite` inherit from session
config. `web` routes encrypt and sign cookies (a tampered cookie reads as missing); other
routes don't. Exempt one with `m.Replace(middleware.EncryptCookies{Except: []string{"theme"}})`.

## CSRF

`ValidateCSRFToken` (web group) checks every method except GET/HEAD/OPTIONS. A request
whose `Sec-Fetch-Site` shows same-origin passes; otherwise the token must match or the
response is 419.

- Views: `{{csrfField}}` in forms, `<meta name="csrf-token" content="{{csrfToken}}">` for
  `fetch` (send `X-CSRF-TOKEN`, read it at request time - the token rotates on login/logout).
- Inertia and Axios echo the `XSRF-TOKEN` cookie automatically.
- Webhooks: put them in `routes/api.go` or `Bare` routes, or exclude with
  `m.Replace(middleware.ValidateCSRFToken{Except: []string{"webhooks/*"}})` /
  `.Without(middleware.ValidateCSRFToken{})`, and verify the provider's signature.
- `AllowSameSite: true` accepts same-site subdomains without a token.

## Errors

Handlers/middleware return responses; everything below returns `error`.

- `web.Fail(err)`: status comes from the error (default 500). A 5xx is a *failure*: logged
  at ERROR, passed to the report hook, message hidden unless `APP_DEBUG`. Anything else is
  an expected outcome and is not reported.
- `web.Abort(status)`, `web.Abortf(status, format, ...)`, `web.Errorf(...)` (same, for
  non-handler code), `&web.Error{Status, Message, Err, Header}`.
- Give your own error types a status with `StatusCode() int`, or a whole response with
  `Respond(r *web.Request) *web.Response` (`web.Responder`). A sentinel needing a status
  must be a value of a small struct type, not `errors.New`.
- Wrap with `fmt.Errorf("...: %w", err)` freely - status and `errors.Is/As` survive, and
  responses only show the public message.
- Inspect: `web.StatusOf(err)`, `web.PublicMessage(r, err)`, `errors.AsType[T](err)`.
- Report without failing: `r.Report(err)` in handlers, `laravel.Report(ctx, err)` elsewhere.
- Panics in handlers/middleware are recovered into a 500 (`web.PanicError`). Panics in
  goroutines you start are not - the process dies.
- Rendering: JSON for requests expecting JSON and all API routes; otherwise HTML. Custom
  views at `resources/views/errors/404.html`, `4xx.html`, `5xx.html` (data
  `web.ErrorPage{Status, Title, Message}`); with Inertia set `ErrorPage: "Error"` on the
  middleware.
- Customise in `bootstrap/app.go` with `Errors: web.Errors{...}`:
  - `Ignore func(error) bool` - skip reporting.
  - `Report func(ctx context.Context, err error)` - send to a tracker.
  - `Render func(r, err) *web.Response` - return nil for the default; set the status with
    `WithStatus` or it's 200.
  - `Respond func(r, res, err) *web.Response` - last touch on every error response.
  - `DontFlash []string` - extra fields never flashed as old input.

Framework error types worth recognising: `*db.NotFoundError` (404), `*web.InputError`
(validation; `.Fields`, `.Bag`), `*rate.TooManyAttemptsError` (429),
`*cache.LockTimeoutError` (423), `*task.TimeoutError` (504), auth denials (403).

## Rate limiting

```go
route.Post("/messages", messages.Store).Middleware(middleware.ThrottlePerMinute(60))
```
- Constructors: `ThrottlePerSecond|PerMinute|PerHour|PerDay(n)`, `ThrottlePer(n, span)`.
  Chain `.WithBucket(name)` (own counter - otherwise routes with the same limit share one),
  `.WithLimits(rate.PerDay(1000))`, `.Globally()`, `.WithKey(key)`.
- Token bucket keyed by user ID, else client IP. Place it after `auth.Via(...)` so API
  users aren't keyed by IP. Over the limit: 429 with `Retry-After`; all throttled responses
  carry `X-RateLimit-Limit`/`-Remaining`.
- Counters live in the default cache store - use `database` or `redis` in production
  (`memory` is per process).
- Manual: `rate.Attempt(ctx, key, rate.PerMinute(5), rate.PerDay(100))` records and checks;
  `rate.Check` (no count), `rate.Hit`, `rate.Clear`. The error is
  `*rate.TooManyAttemptsError` (`RetryAfter`; `.On(field, msg)` turns it into a form
  error).
- A queued job returning `*rate.TooManyAttemptsError` is released until the limit allows.

## Logging and tracing

Logging uses `log/slog`; Laravel installs the default logger.

- Always use the context variants so lines carry the request/job/command tags:
  `slog.InfoContext(r, "Order placed.", "order", order.ID)`.
- Env: `LOG_CHANNEL` (`stderr`, `stdout`, `daily`, or a comma list), `LOG_LEVEL`
  (`debug|info|warning|error`, with per-package overrides like
  `info,app/orders=debug,sms=warning`), `LOG_FORMAT` (`text|json`), `LOG_DAILY_DAYS=14`,
  per-channel `LOG_<CHANNEL>_LEVEL` / `_FORMAT`. `daily` writes
  `storage/logs/laravel-YYYY-MM-DD.log`.
- `LOG_LEVEL=debug` also logs every SQL query, cache operation and outgoing HTTP call.
- Every line has `request_id` (also the `X-Request-Id` response header; `r.ID()` or
  `web.RequestID(ctx)`).
- 5xx responses are logged for you - don't log errors you also return.
- Wrap or replace the handler with `Options.LogHandler` / `Options.Logger` (e.g. Sentry via
  `slog.NewMultiHandler`).

Tracing is OpenTelemetry, configured with the standard `OTEL_*` variables
(`OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME`, `OTEL_TRACES_SAMPLER`, ...). With no
endpoint nothing is recorded. Requests, queries, cache, Redis, mail, outgoing HTTP, jobs,
commands and workflow steps get spans automatically; add your own with:

```go
ctx, span := tracing.Start(ctx, "PopularPosts", "user.id", user.ID)
defer span.End()
```
Spans attach only through the `ctx` you pass down. Bound SQL values, cache values and
message bodies are never exported; URL paths, cache keys and your own messages are.
