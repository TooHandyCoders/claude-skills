---
name: laravel-go
description: Build, debug, review and explain Laravel Go ("Laravel for Go") applications - the official full-stack Go framework from Laravel (module go.laravel.com, laravel.com/go), released in beta in late 2026 and therefore missing or wrong in model training data. Use this skill whenever a project's go.mod requires go.laravel.com, imports look like go.laravel.com/web, /model, /db, /routing, /inertia, /queue, /workflow, the repo has bootstrap/app.go next to routes/web.go and handlers/, or the user mentions Laravel Go, Laravel for Go, `laravel new --go`, `laravel dev`, or asks to port a Laravel PHP feature (Eloquent, FormRequest, policies, queues, Inertia) to Go. Also use it for questions comparing Laravel Go with Laravel PHP or Laravel Rust. Do not guess this framework's API from Laravel PHP, Goravel, Gin, Echo or GORM knowledge - read this skill first.
---

# Laravel Go

Laravel Go is Laravel's first-party full-stack web framework for Go: routing, validation,
an ORM on plain structs, migrations, queues, durable workflows, auth, Inertia, mail,
broadcasting and a test client, all built on `net/http`. It is in **beta (0.x)**, needs
**Go 1.27+**, and its module path is `go.laravel.com`. Every app's own module is named
`app`, so app packages import as `app/models`, `app/handlers/posts`, and so on.

It is new enough that you almost certainly have no reliable memory of it. Anything you
"remember" is likely Laravel PHP, Goravel (an unrelated community project), or GORM. Treat
this skill and the project's bundled docs as the only sources of truth.

## Where the truth lives (check in this order)

1. **Version-matched docs bundled in the module.** The `go.laravel.com` module ships the
   complete Markdown guides for the exact version in `go.mod`. Inside a project:
   ```bash
   .agents/skills/writing-laravel-go-apps/scripts/docs-path.sh   # official helper, prints the docs dir
   go list -m -f '{{.Dir}}/docs' go.laravel.com                  # equivalent one-liner
   ```
   Read `<docs>/documentation.md` (the index), then open the guide for the feature before
   writing code. File names match the URL slugs in `references/docs-map.md`.
2. **The project's own agent files**: `AGENTS.md` (`CLAUDE.md` just imports it) and the
   seven skills under `.agents/skills/`. They carry project conventions and win over this
   skill when they disagree.
3. **This skill's `references/`** - condensed cheat sheets mapped from the online docs
   (0.x, December 2026). Good for orientation and for work outside a project checkout.
4. **Online docs**: `https://laravel.com/go/docs/<slug>` (slugs in `references/docs-map.md`).

Because the framework is pre-1.0, a compile error against something written here most
likely means the API moved. Trust the compiler and the bundled docs, then fix the code -
don't argue with them.

## Reference files

Read only what the task needs.

| File | Covers |
|---|---|
| `references/docs-map.md` | Every docs page with slug, URL and which reference file condenses it |
| `references/getting-started.md` | Install, CLI, dev loop, directory layout, `bootstrap/app.go` options, configuration, services, context, lifecycle, deployment |
| `references/http.md` | Routing, handlers, middleware, requests, responses, URLs, sessions, cookies, CSRF, errors, logging, tracing, rate limiting |
| `references/validation.md` | Form structs, `Rules()`, the full rule list, `Sometimes`, error bags, custom rules |
| `references/database.md` | Connections, raw SQL, transactions, query builder, pagination, schema builder, migrations, seeding, Redis |
| `references/models.md` | Model structs and tags, CRUD, scopes, hooks/events, relationships, factories, search |
| `references/auth.md` | Login/session auth, request guards, policies/abilities, email verification, password reset, social login, hashing, encryption |
| `references/frontend.md` | Inertia (props, forms, deferred/live props, SSR), `html/template` views, template helpers, head metadata, Vite |
| `references/async.md` | `task` concurrency, background work, queues, workflows, events, scheduling, console commands, processes, broadcasting, Reverb |
| `references/integrations.md` | Cache and locks, file storage, HTTP client, mail, notifications, SMS, Slack, feature flags, date/str/number/lottery helpers, package development |
| `references/testing.md` | `tests.New`, requests and assertions, database, fakes, time travel, commands, jobs |

## The mental model

Six ideas explain most of the framework. Get these right and the rest follows.

1. **Everything is explicit; nothing is scanned.** `bootstrap/app.go` returns a
   `laravel.Options` value listing routes, middleware, drivers, migrations, commands,
   listeners, jobs, workflows, seeders, features and services. Go cannot discover types at
   runtime, so anything not listed does not exist. An unlisted job errors on dispatch; an
   unlisted listener is silently never called; an unlisted migration is silently skipped.
2. **The context is the container.** There is no service container and no facades. Every
   framework function takes a `context.Context` first and finds the app (database,
   cache, config, transaction, logged-in user, trace) through it. `*web.Request` *is* a
   context, so handlers pass `r`. Jobs, commands, listeners and scheduled tasks pass the
   `ctx` they were given; tests pass `client.Context()`. `context.Background()` and
   `t.Context()` make framework calls panic because they don't carry the app.
3. **Handlers are `func(r *web.Request) *web.Response`.** `*web.Request` embeds
   `*http.Request`. Code below the handler returns `error`; the handler turns it into a
   response with `web.Fail(err)`, which picks the right status (validation -> redirect
   back or 422, not-found -> 404, denial -> 403, anything else -> reported 500).
4. **Models are plain structs.** No base type, no code generation, no lazy loading.
   Columns map by snake_case field name, behaviour comes from `db:"..."` and
   `model:"..."` tags, and all operations are generic functions:
   `model.Query[models.Post]().WhereEq(...).Get(r)`.
5. **Input goes through a form struct.** `r.Validate[T]()` binds the body into `T` using
   `json` tags, calls the optional `Authorize(r)`, then `Rules()`. Never bind into a
   model - copy the allowed fields over.
6. **Transactions flow through the context.** Inside
   `db.Transaction(ctx, func(ctx context.Context) error { ... })`, everything given the
   inner `ctx` joins the transaction - queries, model writes, validation `Unique` checks,
   and even queued jobs, events, mail and broadcasts, which are held until commit. Passing
   the outer `r` instead silently runs outside it.

## Go 1.27 syntax that will look wrong to you

Laravel Go leans on recent Go. These are valid; do not "fix" them:

- **Generic methods**: `r.Validate[StorePost]()`, `q.Pluck[string](r, "title")`,
  `res.JSON[T]()`, `r.User[models.User]()`.
- `errors.AsType[*db.NotFoundError](err)` instead of `errors.As` with a target variable.
- `new(expr)` to take the address of a value: `new(fake.Now())`.
- `wg.Go(func() { ... })` on `sync.WaitGroup`; range-over-func iterators
  (`for post, err := range q.LazyByID(ctx, 100)`).
- The docs import `uuid` as a standard-library package and use `encoding/json/v2`
  semantics (JSON field names match exactly - always add `json` tags).
- `omitzero` in json tags, `slog.NewMultiHandler`, `os.OpenInRoot`.

If the toolchain rejects one of these, check `go version` (must be 1.27+) before
rewriting the code.

## Project layout

```
main.go                 laravel.Run(bootstrap.Options())
bootstrap/app.go        Options(): routes, middleware, drivers, migrations, commands, ...
routes/web.go           browser routes: session, encrypted cookies, CSRF, Inertia
routes/api.go           stateless routes, auto-prefixed /api, errors always JSON
routes/channels.go      broadcast channel authorization
handlers/<resource>/    one package per resource (posts.Index, posts.Store, ...)
models/                 one file per model
policies/               auth.Ability functions (nothing to register)
services/services.go    Services struct, New(env, app), From(ctx) - your own clients
jobs/jobs.go            var All = []any{...}
listeners/listeners.go  var All = []laravel.Listener{...}
commands/commands.go    var All = []laravel.Command{...};  commands/schedule.go
workflows/ events/ mails/ notifications/ features/   conventional packages
database/migrations/    one Go func per change + migrations.go (var All)
database/factories/     database/seeders/     database/schema/
resources/js/pages/     Inertia pages (React + TS by default)
resources/views/        html/template views, app.html is the Inertia root
tests/tests.go          tests.New(t);   tests/feature/ (package feature_test)
AGENTS.md  CLAUDE.md  .agents/skills/   project instructions for coding agents
```

Conventions worth following: name packages for what they provide (`billing`, not
`utils`); put middleware in its feature package (never create an app package called
`middleware` - it collides with `go.laravel.com/middleware`); keep packages at the root,
not under `internal/`; write domain logic as plain functions taking `ctx` first.

## Canonical shapes

Imports are shown once; app packages are `app/...`, framework packages are
`go.laravel.com/...` (the root package is imported as `laravel "go.laravel.com"`).

**Routes** (`routes/web.go`)
```go
func Web(route *routing.Router, cfg *config.Config) {
    route.Get("/posts", posts.Index).Name("posts.index")
    route.Get("/posts/{post}", posts.Show).Name("posts.show")

    route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
        route.Post("/posts", posts.Store).Name("posts.store")
    })

    route.Fallback(func(*web.Request) *web.Response { return web.Abort(http.StatusNotFound) })
}
```

**Model** (`models/post.go`)
```go
type Post struct {
    ID          int64      `json:"id"`
    UserID      int64      `json:"user_id"`
    Title       string     `json:"title"`
    Body        *string    `json:"body"`                  // nullable column -> pointer
    Votes       int64      `json:"votes" db:",default"`   // column has a DB default
    PublishedAt *time.Time `json:"published_at"`
    CreatedAt   time.Time  `json:"created_at"`
    UpdatedAt   time.Time  `json:"updated_at"`

    User     *User     `json:"user,omitzero" model:"belongs_to"`
    Comments []Comment `json:"comments,omitzero" model:"has_many"`
}
```

**Form + handler** (`handlers/posts/posts.go`)
```go
type StorePost struct {
    Title string `json:"title"`
    Body  string `json:"body"`
}

func (StorePost) Authorize(r *web.Request) error { return auth.Authenticated(r) }

func (f *StorePost) Rules() validation.Rules {
    return validation.For(f,
        rule.Field(&f.Title, rule.Required, rule.Max(255)),
        rule.Field(&f.Body, rule.Required),
    )
}

func Store(r *web.Request) *web.Response {
    form, err := r.Validate[StorePost]()
    if err != nil {
        return web.Fail(err)
    }

    post := models.Post{UserID: models.CurrentUser(r).ID, Title: form.Title, Body: &form.Body}
    if err := model.Create(r, &post); err != nil {
        return web.Fail(err)
    }

    return web.RedirectRoute("posts.show", "post", &post)
}

func Show(r *web.Request) *web.Response {
    post, err := model.FromRoute[models.Post](r, "post")
    if err != nil {
        return web.Fail(err)
    }

    return inertia.Render("Posts/Show", inertia.Props{"post": post})
}
```

**Migration** (`database/migrations/2026_11_10_120000_create_posts_table.go`, then list it
in `migrations.All` as `{Name: "2026_11_10_120000_create_posts_table", Run: createPostsTable}`)
```go
func createPostsTable(ctx context.Context) error {
    return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
        table.ID()
        table.ForeignID("user_id").Constrained().CascadeOnDelete()
        table.String("title")
        table.Text("body").Nullable()
        table.Integer("votes").Default(0)
        table.Timestamp("published_at").Nullable()
        table.Timestamps()
    })
}
```

**Job** (`jobs/process_podcast.go`, listed in `jobs.All`)
```go
type ProcessPodcast struct {
    Podcast models.Podcast `queue:"model"` // stores only the ID, reloads before Handle
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
    return services.From(ctx).Transcoder.Run(ctx, j.Podcast.ID)
}

// dispatch: _, err := queue.Dispatch(r, jobs.ProcessPodcast{Podcast: podcast})
```

**Feature test** (`tests/feature/posts_test.go`, `package feature_test`)
```go
func TestUsersCanPublishPosts(t *testing.T) {
    client := tests.New(t)
    user := client.Create(factories.User)

    client.ActingAs(&user).
        Post("/posts", url.Values{"title": {"Hello"}, "body": {"World"}}).
        AssertRedirectContains("/posts/")

    client.AssertDatabaseHas("posts", db.Values{"title": "Hello", "user_id": user.ID})
}
```

## Registration checklist

When you add one of these, also add the registration - forgetting it is the most common
bug, and several of them fail silently.

| You added | Register it in | If you forget |
|---|---|---|
| Migration func | `migrations.All` in `database/migrations/migrations.go` | silently skipped (`migrate:status` warns) |
| Queued job type | `jobs.All` in `jobs/jobs.go` | `queue.Dispatch` returns an error |
| Event listener | `listeners.All` via `laravel.Listen(fn)` | never called, no warning |
| Console command | `commands.All` | command not found |
| Workflow type | `workflows.All` (`Options.Workflows`) | the run can't be started or advanced |
| Seeder | `seeders.All` | not run |
| Feature flag | `features.All` (`Options.Features`) | checking it panics |
| Morphable model | `Options.Morphs` | unknown type error on read |
| Searchable model | `Options.Searchable` | not indexed |
| DB driver | `Options.Drivers` (`postgres.Driver`, `mysql.Driver`, `sqlite.Driver`) | app stops at startup naming the driver |
| Broadcast channel | `routes/channels.go` | subscription refused |
| Your own client/SDK | field on `services.Services`, built in `services.New` | - |

Not registered anywhere: handlers (the route names them), models, policies, mailables,
notifications, factories, middleware (attached where used).

The generators keep the lists in sync, so prefer them: `laravel make:migration <name>`,
`laravel make:job <Name>`, `laravel make:command <name>`. Run `laravel list` to see what
the installed version offers before assuming a generator exists.

## Commands

```bash
laravel new example-app --go     # scaffold (Inertia + React + TS + Tailwind + Vite Plus)
laravel dev                      # server + queue worker + Vite, rebuilds on .go/.env change
laravel migrate                  # run pending migrations (offers to create the DB)
laravel migrate:fresh --seed     # local reset
laravel route:list --middleware  # routes with their middleware in run order
laravel list / laravel help <c>  # every command the installed version has
laravel reverb:start             # local WebSocket server (separate terminal)
go run . <command>               # same as `laravel <command>` without the CLI
```

Check `laravel --version` prints `Laravel CLI ...`. Laravel Herd and the old Composer
installer also ship a `laravel` binary and can shadow it (`which -a laravel`).

## Verify before calling work done

Go's compiler plus the feature tests give objective feedback - use it rather than
reasoning about whether the code is right.

```bash
gofmt -w .
go vet ./...
go test ./...                 # needs the DB from DATABASE_URL; add -count=1 after env changes
npm run types:check && npm run check    # frontend (npm run check:fix to autofix)
```

Column and relationship names are strings, so a typo compiles fine and then panics the
first time the query is built, listing the valid names. A feature test that exercises the
route is what catches it.

## Coming from Laravel PHP

| Laravel PHP | Laravel Go |
|---|---|
| `artisan` | `laravel <cmd>` in dev, `./app <cmd>` for the built binary |
| Service container, facades, `app()` | `services.From(ctx)` + package functions taking `ctx` |
| `config/*.php`, `config('app.name')` | env vars -> typed `config.From(ctx).App.Name`; `Configure` hook for structure |
| Service providers | `laravel.Options` in `bootstrap/app.go`; packages implement `Register(*laravel.Registrar)` |
| Controller classes | handler functions in `handlers/<resource>/` |
| `FormRequest` (`rules`, `authorize`) | form struct with `Rules()` and `Authorize(r)`, read via `r.Validate[T]()` |
| Eloquent model, `$fillable`, casts | struct + tags; no mass assignment - copy fields from the form |
| `Post::where(...)->get()` | `model.Query[models.Post]().WhereEq(...).Get(ctx)` |
| Lazy `$post->user` | none - `With("user")`, `model.Load`, or `model.Related` |
| Route model binding | `model.FromRoute[models.Post](r, "post")` |
| Migrations with `up`/`down` | forward-only Go functions; fix forward with a new migration |
| Gates / Policy classes | functions returning `auth.Ability[models.User]`, checked with `auth.Authorize` |
| Blade | `html/template` views, or Inertia pages |
| Livewire, Filament, Nova, Cashier | no equivalent - PHP-only ecosystem |
| `dispatch(new Job)` | `queue.Dispatch(ctx, jobs.Job{...})` |
| `Carbon::now()` | `date.Now(ctx)` (so tests can time-travel) |
| `Http::` client, `Storage::`, `Cache::` | `httpclient`, `storage`, `cache` packages |
| PHPUnit/Pest `$this->get()` | `tests.New(t).Get(...)` with chained `Assert*` |
| `php artisan tinker` | no REPL - write a test or a command |

## Mistakes to avoid

- **Inventing API from PHP names.** There is no `Route::`, no `->validate([...])` with
  string rules like `"required|max:255"`, no `$request->input()`. Rules are Go values in
  `go.laravel.com/validation/rule`.
- **`time.Now()` in app code.** Use `date.Now(ctx)`; otherwise `client.Travel` can't move
  the clock and time-dependent tests become flaky.
- **Bare `go` statements in handlers.** A panic in your own goroutine kills the process,
  and queries given `r` fail once the response is sent. Use `task.Run`/`task.Go` for
  concurrent work and `r.Background(func(ctx) error)` for after-response work, and pass the
  `ctx` they hand you.
- **Passing `r` deep into domain code.** Take `ctx context.Context` so the same function
  works from jobs, commands and tests.
- **Reading a relationship that wasn't loaded.** `post.User.Name` on an unloaded
  `belongs_to` is a nil-pointer panic; ranging an unloaded `has_many` is silently empty.
- **Storing per-request state on a service.** One `Services` value is shared by every
  goroutine; pass users/tenants as arguments.
- **Failing in `services.New` when a secret is missing.** It runs for every command,
  including `key:generate` on a fresh clone. Give secrets an empty fallback and return an
  error from the client when it's actually used.
- **Calling `inertia.Render` from `routes/api.go`.** Inertia needs the `web` group's
  middleware.
- **Asserting hard-coded IDs in tests.** Sequences keep counting across rolled-back
  tests; assert against `post.ID` from the factory.
- **Editing a migration that already ran somewhere shared.** It won't rerun. Add a new
  one.
- **Hiding a button and calling it authorization.** The action's handler must still call
  `auth.Authorize` (or the form's `Authorize`).

## Answering questions about the framework

For "what is it / should I use it" questions, the short version: Laravel conventions with
Go's deployment story (one binary with views and migrations compiled in, fast builds,
a goroutine per request). It
ships React/Vue/Svelte via Inertia with no separate API layer, and can also render
`html/template` views (pairs well with htmx). It deploys to any Linux box or Laravel
Cloud. It is MIT-licensed and in beta, so pre-1.0 releases may break. Laravel also
publishes a Rust edition (`laravel.com/rust`) and the PHP original; the PHP-only package
ecosystem (Livewire, Filament, Nova, Cashier, Spatie) has no Go counterpart. Search for
current status before quoting versions or benchmarks - this moves fast.
