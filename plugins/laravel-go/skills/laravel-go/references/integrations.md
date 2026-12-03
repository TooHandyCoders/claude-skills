# Cache, storage, HTTP client, communication, feature flags, utilities, packages

Condenses `cache`, `filesystem`, `http-client`, `mail`, `notifications`, `sms`, `slack`,
`feature-flags`, `time`, `strings`, `lottery`, `packages`.

## Contents
- Cache and atomic locks
- File storage
- HTTP client
- Mail
- Notifications
- SMS and Slack
- Feature flags
- Dates and time
- Strings, numbers, lottery
- Package development

## Cache and atomic locks

`go.laravel.com/cache`. Every function takes a context first; values are stored as JSON.

```go
users, err := cache.Remember(r, "users:count", 10*time.Minute, func(ctx context.Context) (int, error) {
    return db.Table("users").Count(ctx)
})
name, ok, err := cache.Get[string](r, "user:42:name")       // type argument required
err = cache.Put(r, "user:42:name", "Taylor", 10*time.Minute) // a lifetime is always required
stored, err := cache.Add(r, key, true, 10*time.Minute)       // only if absent, atomic
hits, err := cache.IncrementOrAdd(r, "hits:"+r.IP(), 1, time.Minute)
err = cache.Forget(r, key)
```
Also `Has`, `Pull[T]`, `Many[T]`, `PutMany`, `Touch`, `Increment`, `Flush`,
`cache.Flexible(ctx, key, fresh, total, fn)` (stale-while-revalidate),
`cache.Memo(r)` (per-request memo), `cache.Named(r, "database")` (another store).

- Stores (`CACHE_STORE`): `memory` (default when unset; per process), `database` (new
  apps; tables via `cache.CreateTables`), `redis`, `failover`
  (`CACHE_FAILOVER_STORES`), `discard`. `CACHE_PREFIX` namespaces keys.
- Many other features sit on the cache - rate limits, locks, queue restarts, scheduler
  locks, password-reset tokens, debouncing - so multi-server deployments need a shared
  store.
- `Remember` doesn't deduplicate concurrent misses; use a lock for that.
- Database store writes join an open transaction on the same connection (and roll back
  with it); locks don't.
- CLI: `laravel cache:clear [store]`, `laravel cache:prune [store]`.

Locks:
```go
lock := cache.Lock(r, "reports", 10*time.Second)
acquired, err := lock.Run(r, func(ctx context.Context) error { ... })     // false if someone else holds it
err = lock.BlockRun(r, 5*time.Second, fn)                                  // *cache.LockTimeoutError -> 423
```
Manual: `Acquire`/`Block` + `defer lock.Release(r)`, `Refresh`, `Owner()` and
`cache.RestoreLock(ctx, name, owner)` to release from a job. Take the lock before starting
a transaction.

Custom store: implement `cache.Store`, register with `app.CacheStore(name, store)` in
`Register`, select with `CACHE_STORE=name`.

## File storage

`go.laravel.com/storage`. Paths are relative to the disk root (`..` and leading `/` are
rejected).

```go
err := storage.Put(r, "reports/monthly.csv", data)                 // default disk
data, err := storage.Get(r, path)                                  // max 8 MiB; else GetWithLimit / ReadStream
url, err := storage.Use("public").URL(r, "avatars/1.png")
tmp, err := storage.TemporaryURL(r, path, 5*time.Minute)
path, err := form.Avatar.Store(r, storage.Use("public"), "avatars")  // *web.Upload, random name
return web.DiskDownload(storage.From(r), "invoices/2026-11.pdf", "invoice.pdf")
```
Also `Exists`, `Missing`, `Size`, `LastModified`, `MimeType`, `JSON[T]`, `WriteStream`,
`Copy`, `Move`, `Delete`, `Files`, `AllFiles`, `Directories`, `MakeDirectory`,
`DeleteDirectory`, `CopyToDisk`, `TemporaryUploadURL`.

- Built-in disks: `local` (`storage/app/private`, default), `public` (`storage/app/public`,
  served at `/storage`), `s3` (appears when `AWS_BUCKET` is set; `AWS_ENDPOINT`,
  `AWS_USE_PATH_STYLE_ENDPOINT`, `AWS_URL`, `AWS_DEFAULT_REGION` for R2/MinIO/Spaces).
  `FILESYSTEM_DISK` picks the default.
- More disks in `Configure`: `cfg.Filesystems.Disks["documents"] =
  config.LocalDisk{Root: "storage/app/documents"}` (also `config.S3Disk`, `CloudDisk`,
  `ReadThroughDisk`).
- A missing file matches `fs.ErrNotExist`; return `web.Abort(http.StatusNotFound)` for
  user-named files (plain `web.Fail` would be a 500).
- Never use an upload's client-supplied `Name` as a storage path.
- Tests: `tests.New(t, laraveltest.FakeDisk("public"))`, then
  `client.Disk("public").AssertExists("avatars/1.png")` (`AssertMissing`, `AssertContents`).

## HTTP client

`go.laravel.com/httpclient` - fluent, context-aware, fakeable.

```go
res, err := httpclient.Token(key).
    JSON(payload).                       // or Form(url.Values), Body(bytes, contentType)
    Timeout(5 * time.Second).
    Retry(3, 200*time.Millisecond).
    EnsureSuccessful().
    Post(ctx, "https://api.example.com/v1/things")

user, err := httpclient.GetJSON[GitHubUser](ctx, "https://api.github.com/user")
```
- Verbs: `Get/Post/Put/Patch/Delete/Head(ctx, url)`, `Send`, `Stream`; typed
  `GetJSON[T]`, `PostJSON[T]`, ...
- Builders: `BaseURL`, `Header(s)`, `Accept`, `AcceptJSON`, `Token`, `BasicAuth`,
  `Query`/`QueryParam`, `URLParameters("id", 7)` with `{id}` templates, `Attach`,
  `Timeout`, `ConnectTimeout`, `TotalTimeout`, `Retry`, `RetryWhen`, `UserAgent`,
  `BeforeSending`, `AfterResponse`.
- Response: `Status`, `Header`, `Body`, `Successful()`, `Failed()`, `Text()`, `JSON[T]()`.
- **Any status is a valid response** - `err` is non-nil only when no response arrived.
  Add `EnsureSuccessful()` to turn non-2xx into `*httpclient.StatusError`. Other errors:
  `*ConnectionError` (`.Timeout()`), `*DecodeError`.
- Defaults: 30 s timeout, 10 s connect, 10 redirects. `Timeout` is per attempt.
- JSON decoding matches field names exactly - add `json` tags.
- Build reusable clients once in `services.New` (see `getting-started.md`); configure the
  app-wide default with the `HTTP` option, starting from the client you're handed.
- Tests: `fake := httpclienttest.New(client)`;
  `fake.Respond("api.github.com/*", httpclienttest.JSON(v))` (also `Status`, `Text`,
  `FailedConnection`, `NewSequence`); `fake.PreventStrayRequests()`;
  `fake.AssertSent(func(req *httpclienttest.Request) bool { ... })`, `AssertNothingSent()`.
  It only intercepts this client, not SDKs with their own `http.Client`.

## Mail

`go.laravel.com/mail`. A mailable is any type with `Build() mail.Message`.

```go
type OrderShipped struct {
    Order models.Order
}

func (m OrderShipped) Build() mail.Message {
    return mail.Message{
        Subject: fmt.Sprintf("Order #%d shipped", m.Order.ID),
        View:    "mails.order-shipped",          // resources/views/mails/order-shipped.html
        Data:    m,
    }
}

err := mail.To(user).Queue(r, mails.OrderShipped{Order: order})    // or .Send(ctx, m)
```
- Recipients are anything with `MailAddress() mail.Address` (add it to `User`), or
  `mail.Addr("a@b.c", "Name")`. Chain `.CC`, `.BCC`, `.Delay`, `.OnQueue`.
- `Queue` renders now, sends from a worker with retries, and waits for an open transaction
  to commit. `Send` delivers immediately with no retry.
- `Build` gets no context - build URLs in the view (`{{route ...}}` uses `APP_URL`).
- Mailers (`MAIL_MAILER`): `log` (default), `resend` (`RESEND_API_KEY`), `ses`, `failover`.
  Sender defaults: `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`.
- Views: wrap in `{{template "mail::layout" .}}` + `{{define "content"}}`; components
  `mail::button`, `mail::panel`, `mail::table`, `mail::subcopy`. No request helpers
  (`old`, `csrfField`, `session`). A plain-text part is generated automatically.
- `mail.Message` fields include `From`, `ReplyTo`, `To`, `CC`, `BCC`, `Subject`, `View`,
  `Data`, `TextView`, `HTML`, `Text`, `Attachments`, `Inline`, `Headers`, `Tags`.
  Attachments: `mail.AttachFile(path)`, `AttachData`, `AttachDisk`, `AttachUpload`,
  `AttachURL`, with `.As(name)`.
- Tests: `emails := mailtest.New(client)`; `emails.AssertQueued[mails.OrderShipped]()`,
  `AssertSent`, `AssertNothingSent`, with optional match funcs
  `func(m mails.OrderShipped, e mail.QueuedEmail) bool` (`e.HasTo(...)`).

## Notifications

`go.laravel.com/notification` - describe an event once, deliver over mail, SMS, Slack and
package channels.

```go
type InvoicePaid struct {
    Invoice models.Invoice
}

func (n InvoicePaid) Messages(user *models.User) (notification.Messages, error) {
    return notification.Messages{
        Mail:     mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
        Channels: []any{sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID)}},
    }, nil
}

err := notification.Queue(r, notifications.InvoicePaid{Invoice: invoice}, &customer)
```
- The parameter type of `Messages` is the notifiable type. Notifiables implement one method
  per channel they receive: `MailAddress()`, `SMSNumber()`, `SlackRoute()`. A zero return
  skips the channel; a missing method panics naming the interface.
- `Messages` gets no context: load related data and build URLs before sending and pass
  them in as fields.
- `Queue` (one job per notifiable and channel, waits for commit) or `Send`; `QueueAll` /
  `SendAll` for slices; chain `notification.OnQueue(...).Delay(...)`.
- People who aren't models: `notification.Routes{"mail": mail.Addr(...), "slack": slack.Route{...}}`.
- Per-user channel choice: leave that message out of `Messages`.
- Tests: `sent := notificationtest.New(client)`;
  `sent.AssertSentTo(&customer, func(n notificationtest.Sent[notifications.InvoicePaid]) bool { ... })`,
  `AssertNotSentTo`, `AssertNothingSent`.

## SMS and Slack

**SMS** (`go.laravel.com/sms`): `sms.To("+15555550123").Send(ctx, "text")` or `.Queue`.
Drivers (`SMS_SENDER`): `log` (default), `telnyx` (`TELNYX_KEY`, `SMS_FROM`). Numbers must
be E.164 (`sms.Normalize`). Test with `smstest.New(client)`.

**Slack** (`go.laravel.com/slack`): `slack.Message{Text, Blocks}` with blocks
(`Section`, `Header`, `Divider`, `Actions`, ...) and elements (`Button`, `Select`); route
via a notifiable's `SlackRoute() slack.Route{Channel, Webhook, Token}`. Env:
`SLACK_BOT_TOKEN`, `SLACK_SIGNING_SECRET`. Always escape user text
(`slack.Markdownf`, `slack.Escape`). Interactive buttons run actions (types with
`Handle(ctx, *slack.Interaction) error`) listed in `Options.SlackActions`, through
`slack.Interactions{}` mounted in `routes/api.go`. Test with `slacktest.New(client)`.

## Feature flags

`go.laravel.com/feature`. Define, list in `Options.Features`, check.

```go
// features/features.go
var NewAPI = feature.Define("new_api", func(ctx context.Context, user *models.User) (bool, error) {
    return user.IsStaff || lottery.Odds(1, 100).Draw(ctx), nil
})
// add NewAPI to features.All, which bootstrap/app.go passes as Options.Features

active, err := feature.For(user).Active(r, features.NewAPI)
```
- The resolver runs once per scope and the result is stored (table from
  `feature.CreateTable`; `FEATURE_STORE` `database`/`memory`). Changing the function later
  doesn't change stored values - `Activate`, `Deactivate`, `Forget`, or
  `laravel feature:purge [names...]`.
- Scopes implement `FeatureScope() string { return feature.KeyOf("User", u.ID) }`. Use
  `feature.Global` for app-wide flags (`feature.Active(r, f)`). Guests are inactive unless
  `.ForGuests()`.
- Rich values: any JSON type; `feature.For(user).Value(r, f)`.
- Gate a route: `middleware.RequireFeature(features.NewAPI)`. Views: `{{if feature "new_api"}}`.
- Tests: `feature.Fake(client.Context(), features.NewAPI, true)`.

## Dates and time

`go.laravel.com/date` complements the standard `time` package.

- `date.Now(ctx)` instead of `time.Now()` everywhere, so tests can travel.
- `date.Date` is a calendar day (no time/zone): `date.Today()`, `date.TodayIn(ctx, loc)`,
  `date.Of(t)`, `date.Parse("2026-10-05")`, `.AddDays(n)`, `.Before`, `.DaysUntil`.
- Predicates: `date.IsPast(ctx, t)`, `IsFuture`, `IsToday`, `IsWeekend(t)`, `IsBetween`.
- Arithmetic: `date.AddMonths(t, n)` / `AddYears` (clamp at month end), `StartOfDay`,
  `EndOfDay`, `StartOfWeek`, `FirstOfMonth`, `LastOfMonth`, `DiffInDays`, `DiffInMonths`.
- Humanise: `date.ForHumans(ctx, t)`, `CompactForHumans`, `DurationForHumans(d)`.
- There is no app-wide timezone: store UTC, convert with `t.In(loc)` at the edge.
  Compare with `Before`/`After`/`Equal`, not `==`.

## Strings, numbers, lottery

- `go.laravel.com/str`: `Snake`, `Kebab`, `Studly`, `Camel`, `Title`, `Headline`, `Slug`,
  `ASCII`, `Plural(word, count...)`, `Singular`, `After`, `Before`, `Between`, `Limit(s, n)`,
  `Words`, `Excerpt`, `Mask`, `Squish`, `Start`, `Finish`, `Swap`, `PadStart`, `Random(n)`,
  `Password(n)`, `UUID()`, `UUID7()`, `ULID()`. Lengths count runes. Plain operations stay
  in the standard `strings` package.
- `go.laravel.com/number`: `Format`, `Abbreviate`, `FileSize`, `Percentage`, `Ordinal`,
  `Cents(amount, "USD")`, `Currency(amount, "USD")`.
- `go.laravel.com/numeric`: `numeric.Decimal` for exact money (`Parse`, `MustParse`,
  `Add`, `Sub`, `Mul`, `Div`, `Round`, `Cmp`).
- `go.laravel.com/lottery`: `lottery.Odds(1, 20).Draw(ctx)`; pin in tests with
  `laraveltest.Lottery(lottery.AlwaysWin)`.

## Package development

A package is any type with `Register(app *laravel.Registrar) error`; apps enable it with
`Packages: []laravel.Package{inspire.New()}`. App-level options apply after all packages,
so the app can override anything.

`*laravel.Registrar` offers `Env()`, `Config()`, `Services(v)`, `Web/API/Bare(fn)`,
`Channels`, `Middleware`, `Views(ns, fs)`, `ViewFuncs`, `Assets(ns, fs)` (served at
`/vendor/<ns>/`), `Migrations`, `Seeders`, `Commands`, `Jobs`, `Schedule`, `Workflows`,
`Listeners`, `Ticks`, `Features`, `Errors`, `LogHandler`, and custom drivers
(`CacheStore`, `SessionStore`, `FeatureStore`, `WorkflowStore`, `Mailer`,
`QueueConnection`, `NotificationChannels`, `SocialProvider`, `SearchEngine`).

Conventions: prefix route names, command names, seeder names, feature names and channel
patterns with the package name; expose services through your own
`From(ctx)` wrapping `laravel.ServicesOf[*T](ctx)`; read settings from `app.Env()` and
return an error from `Register` for invalid setup; `Register` may run more than once, so
assign rather than append. Test with `laraveltest.New(t, laravel.Options{Packages: ...})`
in an external `_test` package.
