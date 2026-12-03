# Concurrency, background and async work

Condenses `tasks`, `queues`, `workflows`, `events`, `scheduling`, `console`, `processes`,
`broadcasting`, `websockets`.

## Contents
- Choosing the right tool
- `task`: concurrency inside a request
- Background work and ticks
- Queues
- Workflows
- Events and listeners
- Scheduling
- Console commands
- Processes
- Broadcasting and Reverb

## Choosing the right tool

| Need | Use |
|---|---|
| Run several things at once and wait | `task.Run`, `task.Both`, `task.Map` |
| Finish something after the response; losing it on a crash is acceptable | `r.Background` / `laravel.Background` |
| Work that must happen, with retries | queued job (`queue.Dispatch`) |
| Multi-step process over hours/days, with sleeps and waits for outside input | workflow |
| Decouple "something happened" from its reactions | event + listeners |
| Run on a clock, once across the fleet | scheduler |
| Repeat every few seconds inside each server/worker process | tick |
| Push updates to browsers | broadcasting |

## `task`: concurrency inside a request

`go.laravel.com/task`. Every request already runs in its own goroutine; use `task` instead
of bare `go` so panics become errors and each function gets a `ctx` carrying the app, user,
trace and (if any) transaction. Pass that `ctx` to the work, not `r`.

```go
users, orders, err := task.Both(r,
    func(ctx context.Context) (int, error) { return db.Table("users").Count(ctx) },
    func(ctx context.Context) (int, error) { return db.Table("orders").Count(ctx) },
)
err := task.Run(r, fnA, fnB, fnC)                       // first error cancels the others
out, err := task.Map(r, items, 5, func(ctx context.Context, it Item) (Result, error) { ... })   // results in input order
err = task.Each(r, items, 5, fn)
v, err := task.First(r, fns...)                         // first to finish wins, even an error
v, err = task.Timeout(r, 2*time.Second, fn)             // *task.TimeoutError -> 504
t := task.Go(r, fn); v, err := t.Wait()
g := task.NewGroup(r); g.Go(fn); err = g.Wait()
err = task.Sleep(ctx, d)                                // returns early if ctx ends
```
Inside a transaction (including tests using `RefreshDatabase`) task queries share the one
connection and take turns; non-database work still runs in parallel.

## Background work and ticks

```go
r.Background(func(ctx context.Context) error {          // handlers
    return webhooks.OrderShipped(ctx, order.ID)
})
laravel.Background(ctx, fn)                             // commands, jobs, scheduled tasks
```
Starts after the response (and after commit when called in a transaction); errors and
panics are reported; not retried; shutdown waits up to `SERVER_SHUTDOWN_TIMEOUT`. Read
anything you need from the request first. In tests the request returns only after its
background work finishes.

Ticks repeat inside long-lived processes (`serve`, every `queue:work`, commands with
`WithTicks()`), measured from the end of the previous run:

```go
Ticks: []laravel.Tick{{
    Name:  "flush-view-counts",
    Every: 10 * time.Second,
    When:  func(host laravel.Host) bool { return host.IsServer() },
    Run:   flushViewCounts,                 // func(ctx context.Context) error
    RunOnShutdown: true,
}},
```
Each process runs its own copy, so use the scheduler for once-per-fleet work. Ticks don't
fire in tests; call `client.Tick("flush-view-counts")`.

## Queues

`go.laravel.com/queue`. A job is a struct with `Handle(ctx context.Context) error`, listed
in `jobs.All` (`laravel make:job ProcessPodcast` does both; `make:job store.FulfillOrder`
puts it beside its domain code).

```go
type ProcessPodcast struct {
    Podcast models.Podcast `queue:"model"`      // stores the ID, reloads before Handle
    Notify  bool
}

func (j ProcessPodcast) Handle(ctx context.Context) error { ... }

func (ProcessPodcast) JobOptions() queue.Options {       // optional
    return queue.Options{Queue: "podcasts", Tries: 3,
        Backoff: []time.Duration{10 * time.Second, time.Minute}, Timeout: 2 * time.Minute}
}
```
- Exported fields are the JSON payload - plain data and models only. `queue:"model"` on a
  model, `*Model` or `[]Model` field stores IDs; relationships aren't stored. If the row is
  gone the job is deleted (or fails with `FailWhenMissingModels`).
- Optional methods: `JobOptions()`, `JobName()` (set before renaming/moving the type),
  `Failed(ctx, err) error`, `Middleware() []queue.Middleware`, `DebounceID()`.
- Options: `Queue`, `Tries` (default 1), `Backoff`, `Timeout` (60 s), `RetryFor`,
  `MaxErrors`, `DebounceFor`, `MaxWait`, `FailWhenMissingModels`.
- From `Handle` you can return `queue.Release(delay)`, `queue.Delete()`, `queue.Fail(err)`;
  `queue.AttemptOf(ctx)` gives `Number()`, `ID()`, chain/batch helpers.

Dispatching:
```go
id, err := queue.Dispatch(r, jobs.ProcessPodcast{Podcast: podcast})
_, err = queue.OnQueue("high").Delay(10 * time.Minute).Dispatch(ctx, job)    // OnConnection, DelayUntil
err = queue.DispatchSync(ctx, job)
_, err = queue.NewChain(jobA, jobB, jobC).Catch(onFail).Dispatch(r)
batchID, err := queue.NewBatch(j1, j2, j3).Then(done).Catch(failed).Finally(always).Dispatch(r)
```
Dispatching with a transactional `ctx` holds the job until commit and drops it on rollback.
Chained jobs must be idempotent.

Connections (`QUEUE_CONNECTION`): `database` (default with a database), `redis`, `sqs`,
`cloud`, `sync` (tests; ignores delays), `discard`. Tables come from
`queue.CreateTables(ctx)` in a migration. Debounce, restart and pause state need a shared
cache store.

Workers:
```bash
laravel queue:work [connection] --queue=high,default --concurrency=4 --max-jobs=N --max-time=N --stop-when-empty
laravel queue:restart            # after every deploy - workers run the code they started with
laravel queue:failed | queue:retry <id>|all | queue:forget <id> | queue:flush | queue:clear <conn>
laravel queue:pause <queue> | queue:continue <queue> | queue:retry-batch <id> | queue:prune-batches
```
`laravel dev` already runs a worker. Events: `queue.JobProcessed`, `queue.JobFailed`.

## Workflows

`go.laravel.com/workflow` - durable, multi-step, multi-day processes that survive deploys
and restarts. Needs a queue worker on a delay-capable connection (not `sync`) and the
tables from `workflow.CreateTables(ctx)`. List types in `workflows.All`.

```go
type OnboardUser struct {
    UserID int64 `json:"user_id"`
}

func (o OnboardUser) Handle(run *workflow.Run) error {
    if err := run.Do("send welcome", o.sendWelcome); err != nil {
        return err
    }
    if err := run.Sleep(72 * time.Hour); err != nil {
        return err
    }
    tips, err := run.Step("pick tips", o.pickTips)          // func(ctx) (T, error); result is persisted
    if err != nil {
        return err
    }
    return run.Do("send tips", o.sendTips(tips))
}

id, err := workflow.Start(r, workflows.OnboardUser{UserID: user.ID})
```

**How it executes**: `Handle` is replayed from the top on every advance; completed steps
return their recorded results instead of running again. That imposes rules:
- All I/O (queries, HTTP, mail, time, randomness) goes inside `run.Step` / `run.Do`.
- Branch only on the workflow's fields and on step/sleep/wait results. `run.ID()` and
  `run.StartedAt()` are stable.
- Step names are unique per run - include the index in loops
  (`fmt.Sprintf("send reminder %d", day)`).
- Goroutines only through `run.Go(name, fn)`, and wait for them before the next operation.
- Step results round-trip through JSON; struct fields are the input, so keep them to IDs
  and plain data and read services via `services.From(ctx)` inside steps.
- Don't `defer` one-time work - deferred functions run on every advance.

API:
- Steps: `run.Step(name, fn, opts...)`, `run.Do(name, fn, opts...)` with `workflow.Tries(n)`
  (default 3), `workflow.Backoff(...)` (10 s then 1 m), `workflow.Timeout(d)`. Return
  `workflow.Fatal(err)` to stop retrying, `workflow.RetryAfter(d, err)` for a custom wait.
  `workflow.CurrentStep(ctx).Key` is a stable idempotency key. Exhausted steps return
  `*workflow.StepFailedError`, so compensation is ordinary Go.
- Time: `run.Sleep(d)`, `run.SleepUntil(t)`.
- Waiting for the outside world: `token := workflow.Token[Decision]("expense:42")`;
  `v, err := run.WaitFor(token)` or `v, ok, err := run.WaitWithin(token, 48*time.Hour)`;
  resume with `workflow.Resume(ctx, token, value)`, or hand out
  `workflow.ResumeURL(ctx, token, value)` / `workflow.WebhookURL(ctx, token)`. Repeated
  messages: `run.Inbox(token)`.
- Starting: `workflow.Start`, `workflow.StartOnce(r, key, wf)`, builders
  `OnConnection/OnQueue/Delay/DelayUntil/Attribute/PurgeWhenFinished`.
- Inspecting: `workflow.Find(ctx, id)` -> `RunInfo`; `workflow.Cancel(ctx, id, reason)`.
- Optional methods on the type: `WorkflowName()` (set before renaming), `WorkflowOptions()`,
  `Failed(ctx, err) error`.
- Events: `workflow.RunCompleted`, `RunFailed`, `RunCancelled`.
- CLI: `workflow:list`, `workflow:show <id>`, `workflow:retry <id>`, `workflow:cancel`,
  `workflow:recover` (schedule every five minutes), `workflow:prune` (schedule daily).
- Changing a workflow with runs in flight: added steps run, removed steps are ignored,
  renamed steps re-run. For incompatible changes create a new type.

## Events and listeners

Events are plain structs in `events/`; listeners are functions
`func(ctx context.Context, e T) error` listed in `listeners.All`.

```go
// listeners/listeners.go
var All = []laravel.Listener{
    laravel.Listen(ReserveStock),                    // synchronous, in list order
    laravel.ListenQueued(QueueReceipt),              // builder func returning a job struct
    laravel.ListenAtDispatch(RecordAudit),           // runs inside the caller's transaction
}

err := event.Dispatch(r, events.OrderPlaced{OrderID: order.ID})
```
- The event type is taken from the listener's second parameter; an interface type receives
  every event implementing it.
- A listener error stops the remaining listeners and is returned from `Dispatch`. Use
  `laravel.Report(ctx, err)` to carry on.
- Inside `db.Transaction`, dispatching with the inner `ctx` holds events until commit
  (`Dispatch` returns nil immediately); rollback discards them.
- Queued listeners: a function mapping the event to a job struct with `Handle`; no need to
  add it to `jobs.All`. Same optional methods as jobs, plus `ShouldQueue() bool`.
- Model events: `model.Created[M]`, `model.Updated[M]`, `model.Deleted[M]`.
- An unlisted listener is never called and nothing warns you.

## Scheduling

Defined in `commands/schedule.go`, wired as `Options.Schedule`; all times are UTC.

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
    s.Command("emails:send --force").DailyAt("13:00")
    s.Call("prune-recent-users", PruneRecentUsers).Hourly().WithoutOverlapping()
    s.Job(jobs.SendWeeklyDigest{}).WeeklyOn(time.Monday, "08:00").OnOneRunner()
}
```
- Task kinds: `Call(name, fn)`, `Command(line, args...)`, `Job(job)`, `Exec(prog, args...)`,
  `Shell(line)`.
- Frequencies: `Cron("...")`, `EverySecond()`...`EveryThirtySeconds()`, `EveryMinute()`,
  `EveryFiveMinutes()`, `Hourly()`, `HourlyAt(17)`, `Daily()`, `DailyAt("13:00")`,
  `TwiceDaily(1, 13)`, `Weekly()`, `WeeklyOn(day, time)`, `Monthly()`, `MonthlyOn(4,
  "15:00")`, `LastDayOfMonth("15:00")`, `Quarterly()`, `Yearly()`; narrow with `Weekdays()`,
  `Mondays()`, `Between("08:00", "17:00")`, `Environments("production")`,
  `When(fn)`, `Skip(fn)`.
- Safety: `WithoutOverlapping()`, `OnOneRunner()` (multi-server; needs a shared cache
  store), `Name("...")`.
- Hooks/output: `Before`, `After`, `OnSuccess`, `OnFailure`, `SendOutputTo(path)`,
  `AppendOutputTo(path)`.
- Run it: cron entry calling `./app schedule:run` every minute; locally
  `laravel schedule:work`; inspect with `laravel schedule:list`. Use `date.Now(ctx)` in
  task code.
- Test by calling the function with `client.Context()` or via `client.Command(...)`.

## Console commands

```go
type PrunePosts struct{ days int }

func (*PrunePosts) Name() string        { return "posts:prune" }
func (*PrunePosts) Description() string { return "Delete stale drafts" }
func (p *PrunePosts) Flags(flags *flag.FlagSet) { flags.IntVar(&p.days, "days", 30, "age in days") }

func (p *PrunePosts) Run(ctx context.Context, c *console.Console) error {
    n, err := posts.PruneDrafts(ctx, p.days)
    if err != nil {
        return err
    }
    c.Successf("Deleted %d drafts.", n)
    return nil
}
// commands/commands.go: var All = []laravel.Command{&PrunePosts{}}
```
- `laravel make:command posts:prune` writes the file and registers it.
- Optional: `Arguments() []laravel.Argument` (values in `c.Args`), `Aliases()`,
  `Signals()`, `LongRunning()`, `WithTicks()`.
- Output: messages to stderr (`Info`, `Step`, `Success`, `Warn`, `Error`, each with an `f`
  variant), results to stdout (`Line`, `Table(headers, rows)`, `Note`).
- Prompts: `c.Ask`, `c.Secret`, `c.Confirm`, `c.Choice`, `c.MultiChoice`, `c.Select`;
  progress: `c.Progress`, `c.Spinner`, `c.ProgressEach`, `c.Spin`.
- Exit codes: nil 0, error 1 (printed and reported for you), usage 2, `console.Exit(n)`
  silent, cancelled 130.
- Unattended runs: `-n`/`--no-interaction`. Built-in flags `-q`, `-v`, `-vv`, `-vvv`.
- Run with `laravel <name>` in dev, `./app <name>` in production.

## Processes

`go.laravel.com/process` runs subprocesses with timeouts, and is fakeable in tests.

```go
res, err := process.Run(ctx, "git", "rev-parse", "HEAD")          // no shell; res.Output, res.ExitCode
_, err = process.Timeout(10*time.Minute).EnsureSuccessful().Run(ctx, "bash", "import.sh")
running, err := process.Start(ctx, "worker")                      // Wait(), Stop(grace), Chunks(ctx)
```
Default timeout 60 s; a non-zero exit is not an error unless `EnsureSuccessful()`;
`process.Shell(ctx, line)` goes through a shell - never interpolate user input.

## Broadcasting and Reverb

Events that implement `BroadcastOn()` are pushed to browsers over WebSockets.

```go
type OrderUpdated struct {
    OrderID int64 `json:"order_id"`
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
    return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

err := event.Dispatch(r, events.OrderUpdated{OrderID: order.ID})
```
- Channels: `broadcast.Public`, `Private`, `Presence`. The payload is the event's JSON -
  every subscriber sees all of it.
- Optional methods: `BroadcastWith()`, `BroadcastAs()`, `BroadcastWhen()`, `BroadcastNow()`,
  `BroadcastQueue()`, `BroadcastProps()` (Inertia live props).
- Broadcasts are queued jobs, so a worker must be running; inside a transaction they wait
  for commit. `broadcast.ToOthers(r)` skips the sender's socket. One-off:
  `broadcast.Send(ctx, channel, name, payload)`.
- Authorise private/presence channels in `routes/channels.go`:
  ```go
  func Channels(channel *routing.Channels) {
      channel.Private("orders.{order}", canSeeOrder)        // func(r *web.Request) (bool, error)
      channel.Presence("teams.{team}", teamMember)          // func(r *web.Request) (*broadcast.Member, error)
  }
  ```
  Replace the scaffolded `example-channel` (it allows everyone).
- `BROADCAST_CONNECTION`: `reverb`, `log` (new apps locally) or `discard` (default when
  unset). With `log`/`discard`, private subscriptions are refused.
- Reverb env: `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`, `REVERB_HOST`,
  `REVERB_PORT`, `REVERB_SCHEME`, mirrored to the browser as `VITE_REVERB_*` (never the
  secret). Local server: `laravel reverb:start` (`--host`, `--port`, `--debug`) beside
  `laravel dev`. The bundled server is single-process - use managed Reverb in production.
- Frontend: `npm install @laravel/echo-react laravel-echo pusher-js`;
  `configureEcho({ broadcaster: 'reverb', namespace: false })`; hooks `useEcho(channel,
  event, cb)`, `useEchoPublic`, `useEchoPresence`. Dotted custom event names need a leading
  dot (`'.order.updated'`).
