# Laravel Go documentation map

Online: `https://laravel.com/go/docs/<slug>` (version selector: 0.x / Main).
Bundled with the module: `<docs>/<slug>.md`, index at `<docs>/documentation.md`, where
`<docs>` is printed by `.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh` or
`go list -m -f '{{.Dir}}/docs' go.laravel.com`. (The bundled file names are assumed to
match the URL slugs; list the directory if one is missing.)

The landing page is `https://laravel.com/go`. The same docs exist for the sibling
frameworks at `/php/docs/...` and `/rust/docs/...`.

Mapped December 2026 from the 0.x docs: 67 pages in 11 sections.

| Section | Page | Slug | Condensed in |
|---|---|---|---|
| Getting Started | Installation | `installation` | getting-started.md |
| | Development | `development` | getting-started.md |
| | Configuration | `configuration` | getting-started.md |
| | Directory Structure | `structure` | getting-started.md |
| | Deployment | `deployment` | getting-started.md |
| Architecture Concepts | Request Lifecycle | `lifecycle` | getting-started.md |
| | Services | `services` | getting-started.md |
| | The Context | `context` | getting-started.md |
| The Basics | Routing | `routing` | http.md |
| | Handlers | `handlers` | http.md |
| | Middleware | `middleware` | http.md |
| | Requests | `requests` | http.md |
| | Validation | `validation` | validation.md |
| | Responses | `responses` | http.md |
| | URL Generation | `urls` | http.md |
| | Session | `session` | http.md |
| | Cookies | `cookies` | http.md |
| | CSRF Protection | `csrf` | http.md |
| | Error Handling | `errors` | http.md |
| | Logging | `logging` | http.md |
| | Tracing | `tracing` | http.md |
| Frontend | Inertia (React / Vue / Svelte) | `inertia` | frontend.md |
| | Views | `views` | frontend.md |
| | Templates | `templates` | frontend.md |
| | Head Metadata | `head` | frontend.md |
| | Asset Bundling (Vite) | `vite` | frontend.md |
| Digging Deeper | Broadcasting | `broadcasting` | async.md |
| | Cache | `cache` | integrations.md |
| | Concurrency and Tasks | `tasks` | async.md |
| | Console | `console` | async.md |
| | Events | `events` | async.md |
| | Feature Flags | `feature-flags` | integrations.md |
| | File Storage | `filesystem` | integrations.md |
| | HTTP Client | `http-client` | integrations.md |
| | Package Development | `packages` | integrations.md |
| | Processes | `processes` | async.md |
| | Queues | `queues` | async.md |
| | Rate Limiting | `rate-limiting` | http.md |
| | Task Scheduling | `scheduling` | async.md |
| | WebSockets (Reverb) | `websockets` | async.md |
| | Workflows | `workflows` | async.md |
| Database | Getting Started | `database` | database.md |
| | Query Builder | `queries` | database.md |
| | Pagination | `pagination` | database.md |
| | Schema Builder | `schema` | database.md |
| | Migrations | `migrations` | database.md |
| | Seeding | `seeding` | database.md |
| | Redis | `redis` | database.md |
| Models | Getting Started | `models` | models.md |
| | Relationships | `model-relationships` | models.md |
| | Factories | `factories` | models.md |
| | Search | `search` | models.md |
| Security | Authentication | `authentication` | auth.md |
| | Authorization | `authorization` | auth.md |
| | Email Verification | `verification` | auth.md |
| | Encryption | `encryption` | auth.md |
| | Hashing | `hashing` | auth.md |
| | Resetting Passwords | `passwords` | auth.md |
| | Social Login | `social-login` | auth.md |
| Communication | Mail | `mail` | integrations.md |
| | Notifications | `notifications` | integrations.md |
| | Slack | `slack` | integrations.md |
| | SMS | `sms` | integrations.md |
| Utilities | Dates and Time | `time` | integrations.md |
| | Lottery | `lottery` | integrations.md |
| | Strings and Numbers | `strings` | integrations.md |
| Testing | Testing | `testing` | testing.md |

## Framework packages at a glance

All under `go.laravel.com/` (root package imported as `laravel "go.laravel.com"`).

| Package | Purpose |
|---|---|
| `web` | `Request`, `Response`, `Fail`, `Abort`, `JSON`, `Redirect`, `View`, streaming, `Errors`, `Limits` |
| `routing` | `Router`, `Resource`, `Singleton`, constraints, `Channels` |
| `middleware` | built-in middleware (CSRF, CORS, throttle, cache headers, signatures, ...) |
| `config` | `Config`, `Env`, `From(ctx)`, environment constants |
| `validation`, `validation/rule` | `For`, `Rules`, `Sometimes[T]`, `Errors`; every rule |
| `db`, `db/postgres`, `db/mysql`, `db/sqlite` | raw SQL, query builder, transactions, drivers |
| `schema` | `Create`, `Alter`, `Blueprint` |
| `model` | ORM functions (`Query`, `Find`, `Create`, `FromRoute`, relationships) |
| `factory` | model factories and `Faker` |
| `pagination` | paginator types |
| `search` | full-text / semantic search |
| `redis` | Redis client |
| `auth` | sessions, guards, abilities, verification, password reset |
| `social` | OAuth sign-in |
| `hash`, `crypt` | bcrypt hashing; encryption and `Encrypted[T]` |
| `inertia`, `view`, `head`, `head/jsonld`, `vite` | frontend |
| `urls`, `cookie`, `session` | URL generation, cookie builders, session stores |
| `cache`, `storage`, `httpclient`, `process`, `rate` | cache/locks, disks, HTTP client, subprocesses, rate limits |
| `queue`, `workflow`, `task`, `event`, `schedule`, `console` | background and async work |
| `broadcast` | WebSocket broadcasting |
| `mail`, `notification`, `sms`, `slack` | communication |
| `feature`, `lottery` | feature flags, odds |
| `date`, `numeric`, `str`, `number` | dates, exact decimals, string and number helpers |
| `log`, `tracing` | context log values, OpenTelemetry spans |
| `laraveltest`, `webtest` | test client, options, response/JSON assertions |
| `*test` fakes | `queuetest`, `eventtest`, `mailtest`, `notificationtest`, `smstest`, `slacktest`, `broadcasttest`, `httpclienttest`, `processtest`, `workflowtest` |

## Other sources

- Flavio Copes, "The complete guide to Laravel Go" - `https://flaviocopes.com/laravel-go/`.
  A hands-on walkthrough (two sample apps built on Laravel Go 0.1.0 / CLI 0.4.0) with the
  author's own build-time and load-test numbers versus Laravel Rust. Useful colour:
  PostgreSQL is the default driver and he switched to SQLite for zero-config local work;
  his first build hit two API mismatches that the bundled docs resolved, which is the
  recommended workflow anyway. Treat the numbers as one author's measurements.
- Agent Skills format used by the scaffolded `.agents/skills/`: `https://agentskills.io`.
