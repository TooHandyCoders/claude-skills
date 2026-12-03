# Getting started, structure, configuration, architecture, deployment

Condenses the docs pages `installation`, `development`, `configuration`, `structure`,
`deployment`, `lifecycle`, `services`, `context`.

## Contents
- Install and create an app
- Daily development loop
- Agent files shipped with every app
- `bootstrap/app.go` and `laravel.Options`
- Configuration
- Services
- The context
- Request lifecycle
- Deployment

## Install and create an app

Requirements: Go 1.27+, Node.js LTS, Git.

```bash
curl -fsSL https://laravel.com/install.sh | sh                                   # macOS / Linux
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex" # Windows
laravel new example-app          # choose Go when prompted, or pass --go
cd example-app && laravel migrate && laravel dev      # http://127.0.0.1:8000
```

- The CLI installs to `~/.laravel/bin`. `laravel --version` must start with `Laravel CLI`;
  Herd and the Composer `laravel/installer` provide a same-named binary (`which -a laravel`,
  or `composer global remove laravel/installer`).
- Default stack: Inertia, React, TypeScript, Tailwind, Vite Plus. Go module name is `app`.
- The installer writes `.env` (from `.env.example`) with a generated `APP_KEY`. Never
  commit `.env`.
- Default database is PostgreSQL (`DATABASE_URL=postgres://user@127.0.0.1/laravel`).
  `laravel migrate` offers to create the database and builds `users`, `sessions`, cache and
  queue tables.
- Switch database: in `bootstrap/app.go` replace `postgres.Driver` in `Drivers` with
  `sqlite.Driver` or `mysql.Driver` (import `go.laravel.com/db/sqlite` or `/db/mysql`), run
  `go mod tidy`, set e.g. `DATABASE_URL=sqlite:storage/database.sqlite`.

## Daily development loop

```bash
laravel dev                 # server + queue worker + Vite together
npm run dev:server | dev:queue | dev:vite     # one process at a time
laravel reverb:start        # WebSockets, separate terminal, only if broadcasting
laravel route:list          # --middleware/-v, --json, --path=, --name=, --handler=, --method=
laravel list                # all commands;  go run . <cmd> works without the CLI
```

While `laravel dev` runs, saving `.go`, `go.mod`, `go.sum` or `.env` rebuilds and restarts
the server and worker and refreshes the browser; `resources/` hot-reloads through Vite;
`resources/views/` edits reload the page.

Before handing off a change:

```bash
go test ./...        # -count=1 after changing .env or external state (Go caches passes)
gofmt -w .
go vet ./...
npm run types:check
npm run check        # npm run check:fix applies fixes
go test ./tests/feature -run TestPosts     # focus one test
```

## Agent files shipped with every app

- `AGENTS.md`: layout, verification commands, conventions (resource-oriented handler
  packages, testing practice, where packages go). `CLAUDE.md` contains `@AGENTS.md`.
- `.agents/skills/` holds seven skills: `writing-laravel-go-apps` (includes
  `scripts/docs-path.sh`), `database-and-models`, `validation-and-input`,
  `auth-and-authorization`, `queues-and-workflows`, `testing-laravel-go-apps`,
  `inertia-frontend`.
- Keep `AGENTS.md` and the skills current as the app grows (domain terms, custom services,
  internal conventions).

## `bootstrap/app.go` and `laravel.Options`

`main.go` is just `laravel.Run(bootstrap.Options())`. With no arguments the binary serves
(`127.0.0.1:8000`); with a command name it runs that console command. Tests build the same
app from the same options through `tests.New`.

Option fields seen across the docs (check the installed version for the full struct):

| Field | Value |
|---|---|
| `Routes` | `laravel.Routes{Web, API, Bare, Channels, APIPrefix, Health}` (`Health: "/up"`) |
| `Middleware` | `func(m *laravel.Middleware, cfg *config.Config)` - edit `m.Global`, `m.Web`, `m.API`, `m.Proxies`, `m.Replace`, `m.Remove` |
| `Configure` | `func(cfg *config.Config, env *config.Env)` - structural config env vars can't express |
| `Register` | `func(app *laravel.Registrar) error` - custom stores, mailers, queue connections, OAuth providers |
| `Services` | `laravel.BuildServices(services.New)` |
| `Drivers` | `[]db.Driver{postgres.Driver}` |
| `Migrations`, `Schema` | `migrations.All`, `schema.Dumps` |
| `Seeders` | `seeders.All` |
| `Commands`, `Schedule` | `commands.All`, `commands.Schedule` |
| `Jobs`, `Workflows`, `Listeners` | `jobs.All`, `workflows.All`, `listeners.All` |
| `Features` | `features.All` |
| `Morphs`, `Searchable` | `[]any{models.Post{}, ...}` |
| `Views`, `ViewFuncs` | `resources.Views` (embedded FS); `func(ctx) template.FuncMap` |
| `Head` | `head.Config{Defaults, Errors}` |
| `Errors` | `web.Errors{Ignore, Report, Render, Respond, DontFlash}` |
| `Users` | `[]laravel.UserProvider{laravel.Users[models.User](models.Users{})}` |
| `Password` | default password rule, e.g. `rule.Password.Min(8).Letters()` |
| `Ticks` | `[]laravel.Tick{...}` in-process repeating work |
| `Packages` | `[]laravel.Package{inspire.New()}` |
| `HTTP` | `func(*httpclient.Client) *httpclient.Client` default HTTP client |
| `QueryListener` | `func(ctx, db.ExecutedQuery)` |
| `Logger`, `LogHandler` | replace or wrap the `slog` handler |
| `NotificationChannels`, `SlackActions`, `SearchEmbedder` | integrations |
| `TracerProvider` | set in `main.go`, not here, so tests don't export spans |

Laravel validates the assembled app at startup and prints every problem at once (invalid
env values, two equally specific routes, duplicate command names, a `password.reset` route
without `{token}`), then exits before serving.

## Configuration

Settings come from environment variables (`.env` plus the process environment; the real
environment wins). Laravel builds a typed, read-only `config.Config`; there are no config
files by default. `.env` values are also copied into the process env so SDKs using
`os.Getenv` see them.

`.env` syntax: double quotes for spaces, `${NAME}` to reference another variable, single
quotes to keep `$` literal.

Key variables and defaults:

| Env var | Default | Notes |
|---|---|---|
| `APP_NAME` | `Laravel` | |
| `APP_ENV` | `production` when unset | set `local` in dev; tests force `testing` |
| `APP_DEBUG` | `false` | error detail + view reload; never true in production |
| `APP_URL` | `http://localhost` | used for URLs outside requests and host trust in production |
| `APP_KEY` | none | encryption and signing key |
| `APP_BASE_PATH` | dir of `go.mod` (dev) or start dir (binary) | must contain `public/` and `storage/` |
| `SERVER_HOST` / `SERVER_PORT` | `127.0.0.1` / `8000` | `0.0.0.0` in containers |
| `SERVER_SHUTDOWN_TIMEOUT` | `20` s | |
| `SERVER_MAX_CONNECTIONS` | `8192` | `0` = unlimited |
| `DATABASE_URL` | none | scheme picks the driver |
| `DB_WRITE_URL`, `DB_READ_HOSTS`, `DB_STICKY` | - | read/write split |
| `SESSION_DRIVER` | `cookie` (new apps: `database`) | `SESSION_LIFETIME=120` minutes |
| `CACHE_STORE` | `memory` (new apps: `database`) | |
| `QUEUE_CONNECTION` | `database` if `DATABASE_URL` set, else `sync` | |
| `FILESYSTEM_DISK` | `local` | |
| `LOG_CHANNEL` / `LOG_LEVEL` | `stderr` / `info` | |
| `MAIL_MAILER` | `log` | |
| `REDIS_URL` | `redis://127.0.0.1:6379` | |
| `INERTIA_SSR` | `false` | |

Environment constants: `config.Local`, `config.Testing`, `config.Staging`, `config.Production`.

Read config at runtime with `config.From(ctx)` (`config.From(r).App.Env`). Route and
middleware registration functions get `cfg *config.Config` as an argument instead. Config
is shared by all requests - never mutate it after startup.

Change config in code with `Configure` (also runs for tests):

```go
func configure(cfg *config.Config, env *config.Env) {
    cfg.Database.Connections = map[string]config.Connection{
        "reporting": {URL: env.String("REPORTING_DATABASE_URL", "")},
    }
}
```

`*config.Env` readers: `String(name, fallback)`, `Int`, `Bool` (fallback when unset *or
empty*), `List(name)` (comma split), `Require(name)` (missing -> startup error),
`Value(name, fallback, parse)`. Invalid values stop startup with a list of every problem.

Paths: `config.From(ctx).App.StoragePath("app", "x.pdf")`, `.PublicPath("images", "logo.svg")`.
Relative paths given to `web.File`/`web.Download` resolve against the base path.

Tests: each test has its own config; override per test with
`tests.New(t, laraveltest.Env(map[string]string{"APP_NAME": "Bookings"}))`.

## Services

Your own clients, SDKs and settings live on one struct in `services/services.go`, built
once after Laravel's subsystems and shared by every request, job and command. Built-in
subsystems (db, cache, mail, storage, queue) are *not* on it - they're reached through
their own packages and the context.

```go
package services

type Services struct {
    Billing *billing.Client
    GitHub  *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
    return Services{
        Billing: billing.NewClient(env.String("STRIPE_KEY", ""), env.String("BILLING_CURRENCY", "usd")),
        GitHub: httpclient.BaseURL("https://api.github.com").
            Token(env.String("GITHUB_TOKEN", "")).AcceptJSON().EnsureSuccessful(),
    }
}

func From(ctx context.Context) *Services { return laravel.ServicesOf[*Services](ctx) }
```

Use: `services.From(r).Billing.Charge(r, 2000)` in a handler, `services.From(ctx)` elsewhere.

Rules:
- Keep `services.go` to wiring; put each integration in its own package (`billing`,
  `search`, `geo`). Those packages must not import `services` (cycle) - pass dependencies
  to their constructors.
- Dependency direction: `bootstrap -> handlers/jobs/commands -> domain packages -> services
  -> integrations`.
- Every field must be safe for concurrent use; never keep per-request values in a service.
- Secrets get an empty fallback and the client errors when called without one. `New` runs
  for every command, so failing there breaks `key:generate` on a fresh clone. `Require` is
  only for values the app truly can't start without.
- Start with concrete types; use an interface field when you need several implementations
  or an in-memory fake.
- Stateless logic doesn't belong on `Services`: write `orders.Place(ctx, ...)` functions.
- Tests: change env (`laraveltest.Env`), assign a fake
  (`services.From(client.Context()).Geocoder = &fakeGeocoder{}` before the first request),
  or fake HTTP with `httpclienttest`.

## The context

Every request, job attempt, command and scheduled run has its own context carrying the
application and request-scoped values.

- `r` is a context (same value as `r.Context()`); pass it to anything that waits.
- Write functions as `func X(ctx context.Context, ...)`; read request-only things (input,
  session, route) in the handler and pass them as arguments.
- A context without the app (`context.Background()`, `t.Context()`) makes framework
  functions panic with a message naming the function. In a custom `main`, use
  `app.Context(ctx)`.

Log values travel with the context (and into queued jobs dispatched from it):

```go
ctx = log.With(ctx, "tenant", tenant)         // go.laravel.com/log; returns a new context
v, ok := log.Value(ctx, "tenant")
ctx = log.WithHidden(ctx, "impersonator", admin.ID)   // carried, not logged
id, ok := log.Hidden[int64](ctx, "impersonator")
// in middleware: return next(r.WithContext(log.With(r, "tenant", tenant)))
```

Your own request-wide values: `context.WithValue` with an unexported key type and a typed
reader function. Prefer plain arguments when only one function needs the value.

Memoize per request / job attempt / command run:

```go
var UserCount = laravel.Once(func(ctx context.Context) (int, error) {
    return model.Query[User]().Count(ctx)
})
var FindUser = laravel.OnceFor(func(ctx context.Context, id int64) (User, error) {
    return model.Find[User](ctx, id)        // key must be ==-comparable
})
```

Errors are memoized, panics and context-ended failures are not; results are shared, so copy
before mutating.

When a request ends (client gone, route timeout, shutdown, response sent) its context is
cancelled. That doesn't stop your handler; it makes context-aware calls return errors, so
passing `r` everywhere handles it. CPU-only loops should check `r.Err()`.

After the response:
- `r.OnFinish(func())` - quick cleanup (e.g. delete a temp file); the connection stays
  busy until it returns.
- `r.Background(func(ctx context.Context) error)` - work that outlives the request. Use
  the `ctx` it gives you, not `r`. Starts after commit when called in a transaction;
  errors/panics are reported; read request data first (body and uploads are closed when
  the handler returns). In commands/jobs use `laravel.Background(ctx, fn)`.
- Background work is not a queue: no retries, lost on crash. Anything that must happen is
  a queued job.

## Request lifecycle

Startup order: read config -> packages register -> your `Register`, `Middleware` and route
files (applied after packages, so you can override them) -> subsystems prepared (database
connects lazily) -> validation of the whole app -> `services.New`.

Per request:
1. Kernel wraps `*http.Request` in `web.Request`, applies trusted-proxy headers, assigns a
   request ID, strips a trailing slash, and answers the health route before any middleware.
2. Global middleware (security headers, trusted hosts, CORS, method spoofing, trim strings,
   empty-string-to-nil). Runs before routing: no route, session or user here.
3. Router: no method match -> `405`; no route -> file from `public/` -> fallback route ->
   `404`. The most specific route wins regardless of registration order.
4. Route timeout starts (30 s default); `web` or `api` group middleware; route/group
   middleware; body is read (malformed/oversized fails here); handler runs.
5. The response unwinds through middleware in reverse. Errors and panics are already
   rendered as responses by then, so middleware always sees a response.
6. Session saved, response written, `OnFinish` callbacks run, request logged.

Shutdown on `SIGTERM`/Ctrl+C: stop accepting, close event streams, wait up to
`SERVER_SHUTDOWN_TIMEOUT` for requests, ticks and background work, then run ticks marked
`RunOnShutdown`.

## Deployment

```bash
npm run build                       # assets -> public/build
go build -o app .                   # GOOS=linux GOARCH=amd64 to cross-compile
./app migrate --force               # deploy step, before new code serves traffic
./app                               # serve
./app queue:work                    # at least one worker when jobs are queued
./app queue:restart                 # after replacing the binary
./app key:generate --show           # print a key for a new environment
```

- Views and migrations are compiled into the binary. Ship `public/`, a writable
  `storage/`, and `bootstrap/ssr/` (only with SSR) next to it; start it from that
  directory or set `APP_BASE_PATH`.
- Minimum production env: `APP_ENV=production`, `APP_DEBUG=false`, `APP_KEY`, `APP_URL`,
  `DATABASE_URL`. One `APP_KEY` per environment.
- Inertia SSR: `INERTIA_SSR=true`, `npm run build:ssr`, run `node bootstrap/ssr/app.js`
  beside the app.
- Behind a proxy/load balancer set `m.Proxies = []string{"10.0.0.0/8"}` in the
  `Middleware` option so `r.IP()` and generated `https://` URLs are right.
- Health check: `GET /up` returns `200` once started.
- Scheduler: one cron entry `* * * * * cd /path/to/app && ./app schedule:run >> /dev/null 2>&1`;
  run `./app schedule:interrupt` after deploys when using sub-minute tasks.
- Local `storage/` belongs to one server; use an S3-compatible disk for uploads.
- Migrations take a database lock, so concurrent `migrate` runs are safe, but a single
  deploy step is still preferred.
- Laravel Cloud: build `npm ci && npm run build` + `go build -o app .`; deploy command
  `./app migrate --force`; no `SERVER_HOST/PORT`; `QUEUE_CONNECTION=cloud`; managed Reverb;
  enable the Scheduler toggle instead of cron; use `OnOneRunner` and a shared
  `CACHE_STORE` for multi-instance schedules.
