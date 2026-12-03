# Database

Condenses `database`, `queries`, `pagination`, `schema`, `migrations`, `seeding`, `redis`.
Models and relationships are in `models.md`.

## Contents
- Connections and configuration
- Raw SQL
- Mapping rows to Go types
- Errors
- Transactions
- Query builder
- Pagination
- Schema builder
- Migrations
- Seeding
- Redis

## Connections and configuration

Built on `database/sql`; first-party PostgreSQL, MySQL, MariaDB, SQLite. Raw SQL, the query
builder and models all find the connection (and any open transaction) through the context.

- `DATABASE_URL` scheme picks the driver: `postgres://`, `mysql://`, `mariadb://` (use this
  for MariaDB so generated SQL is right), `sqlite:` (`sqlite:storage/database.sqlite`,
  relative to the base path; pure Go, foreign keys on).
- Each driver is its own package and must be listed: `Drivers: []db.Driver{postgres.Driver}`
  (`go.laravel.com/db/postgres`, `/mysql`, `/sqlite`). A missing driver stops startup.
- Driver options go in the URL query (`?sslmode=require`, `?tls=true`); percent-encode
  special characters in passwords.
- More connections: `cfg.Database.Connections["reporting"] = config.Connection{URL: ...,
  MaxConnections: 20}` in `Configure`; `DB_CONNECTION` can make one the default.
- Pool: 10 connections each (`DB_MAX_CONNECTIONS`). Connections open lazily.
- `cfg.Database.Init = []string{"set search_path to app, public"}` runs on each new
  connection.
- Time precision defaults to microseconds (`DB_TIME_PRECISION`); values are truncated, not
  rounded. `time.Time` is always written and read in UTC.
- Read replicas: `DB_READ_HOSTS=replica-1,replica-2`, `DB_WRITE_URL`, `DB_STICKY=true`.
  Selects outside transactions go to a replica unless they lock; force the primary with
  `db.Table("posts").On(db.Writer(r))` or `db.ReadFromWriter(r)`; add
  `middleware.PreventStaleDatabaseReads{}` to `web` for read-your-writes across requests.
- Named connection for a block of work: `ctx2 := db.Connection(ctx, "reporting")` then pass
  `ctx2` to any query. Dialect check: `db.From(ctx).Dialect() == db.Postgres`.
- Runtime/tenant databases: `conn, err := db.Open(db.Config{URL: ...}, postgres.Driver)`,
  then `ctx = conn.Context(ctx)`. Open once and reuse.
- `LOG_LEVEL=debug` logs every query (no bound values). `Options.QueryListener` receives
  `db.ExecutedQuery{SQL, Duration, Dialect, Connection}`.
- Using sqlc or other `database/sql` libraries: `queries.New(db.From(r))` (joins the
  current transaction; use driver-native placeholders; missing rows are `sql.ErrNoRows`).

## Raw SQL

Use `?` placeholders everywhere (converted to `$1...` on PostgreSQL).

```go
users, err := db.Select[models.User](ctx, "select * from users where active = ?", true)
user, err  := db.SelectOne[userSummary](ctx, "select id, name from users where id = ?", id)
count, err := db.SelectOne[int64](ctx, "select count(*) from users")
res, err   := db.Exec(ctx, "update users set votes = 100 where name = ?", "Taylor")
id, err    := db.SelectOne[int64](ctx, "insert into users (name) values (?) returning id", "Taylor")
```
- `Select` returns an empty slice when nothing matches; `SelectOne` returns
  `*db.NotFoundError` (-> 404).
- Lists: `where role in (?)` with `db.In(roles)` (an empty slice is an error).
- Bulk insert: `"insert into users (name, email) values ?"` with `db.Rows(users, "name", "email")`.
  Parameter limits: 65,535 (PostgreSQL/MySQL), 32,766 (SQLite) - chunk large batches.
- `db.Unprepared(ctx, sql)` sends several statements with no binding - never with user input.
- Streaming: `for row, err := range db.Cursor[T](ctx, sql) { ... }` (holds a connection).
- MySQL has no `returning`: use `res.LastInsertId()`.
- Stored procedures with several result sets: `db.SelectSets`.

## Mapping rows to Go types

- Fields map to snake_case columns (`UserID` -> `user_id`; beware `GitHubLogin` ->
  `git_hub_login`). `db:"column"` renames, `db:"-"` skips. Embedded structs flatten.
- Nullable columns need pointer fields; a NULL into a non-pointer is an error.
- `db` and `json` tags are independent - JSON output needs `json` tags too.

| Go type | Column |
|---|---|
| `int64`, ints, `float64`, `bool`, `string`, `[]byte` | the obvious |
| `time.Time` | timestamp (UTC) |
| `date.Date` (`go.laravel.com/date`) | calendar date |
| `numeric.Decimal` (`go.laravel.com/numeric`) | decimal/money - exact `Add/Sub/Mul`, compare with `Cmp`/`Equal`, JSON as a string |
| `uuid.UUID`, `netip.Addr` | UUID, IP address (stored as text) |
| `db.JSON[T]` | JSON column; value in `.V`; wrap with `db.NewJSON(v)` |
| `db.Vector` | vector embeddings |
| named string type with constants | enum |
| anything with `driver.Valuer` + `sql.Scanner`, or `MarshalText`/`UnmarshalText` | custom |

SQLite has no exact decimals - store high-precision values as text there.

## Errors

- Failed query: `*db.QueryError` (message has SQL but not bound values) -> 500 via `web.Fail`.
- `db.IsNotFound(err)`, `db.IsUniqueViolation(err)`.
- `db.FailureOf(err)` classifies across engines: `db.UniqueViolation`,
  `ForeignKeyViolation`, `CheckViolation`, `Deadlock`, `LockTimeout`, `ConnectionFailure`,
  `MissingDatabase`, `LostConnection`, `InvalidValue`.

```go
if db.IsUniqueViolation(err) {
    return web.Invalid("email", "That email address is already subscribed.")
}
```

## Transactions

```go
err := db.Transaction(ctx, func(ctx context.Context) error {
    if _, err := db.Exec(ctx, "update accounts set balance = balance - ? where id = ?", amt, from); err != nil {
        return err
    }
    _, err := db.Exec(ctx, "update accounts set balance = balance + ? where id = ?", amt, to)
    return err
})
order, err := db.TransactionValue(r, func(ctx context.Context) (models.Order, error) { ... })
```
- Commit on nil, roll back on error or panic; the error is returned unchanged.
- **Only work given the inner `ctx` joins.** Passing the outer `r` runs outside the
  transaction and won't roll back.
- Nesting creates a savepoint, so functions can wrap their own writes safely.
- `db.TransactionWithAttempts(ctx, 3, fn)` retries deadlocks/lock timeouts only. Keep
  side effects out of the function.
- `db.AfterCommit(ctx, fn)` runs after the outermost commit (immediately if no
  transaction, discarded on rollback). It is in-memory - for durable work dispatch a job.
- Queued jobs, events, mail, notifications and broadcasts dispatched with a transactional
  context wait for commit automatically.
- `db.Outside(ctx)` gives a context that escapes the transaction (e.g. to record a failed
  payment). Goroutines inside a transaction need `db.Concurrent(ctx)` (the `task` helpers
  do this for you).
- MySQL/MariaDB commit implicitly on DDL - keep schema changes out of transactions.
- Manual control: `tx, err := db.From(ctx).Begin(ctx)`; `defer tx.Rollback(ctx)`;
  `tx.Commit(ctx)`; pass `tx.Context(ctx)` to builder/model calls.

## Query builder

`db.Table("users")` returns an immutable `*db.Query`: each clause returns a new query, and
nothing runs until a terminal method takes a context. Model queries
(`model.Query[T]()`) share most of this surface.

**Terminals**
```go
users, err := db.Table("users").WhereEq("active", true).OrderBy("name").Get[User](ctx)
u, err := db.Table("users").Find[User](ctx, id)        // First[T], Sole[T], Value[V](ctx, col), Pluck[V](ctx, col)
n, err := db.Table("users").Count(ctx)                  // CountDistinct, Exists, Sum[V], Avg[V], Min[V], Max[V]
```
`First`/`Find`/`Sole`/`Value` return `*db.NotFoundError` on no row (`Sole` also
`*db.MultipleRowsError`). `Sum` is 0 on no rows; `Avg`/`Min`/`Max` are NULL - use pointer
types. Use `Sum[numeric.Decimal]` for money.

**Where** (each has an `Or...` twin)
`WhereEq/Ne/Lt/Le/Gt/Ge(col, v)`, `Where(col, op, v)` (ops: `= <> != < <= > >= like`,
`not like`), `WhereColumn(a, op, b)`, `WhereLike(col, pattern, caseSensitive)`,
`WhereNull/WhereNotNull`, `WhereIn/WhereNotIn(col, slice|subquery)` (empty slice: `In`
matches nothing), `WhereBetween(col, lo, hi)`, `WhereGroup(func(*db.Query) *db.Query)`,
`WhereExists(q)`, `WhereSub`, `WhereRaw(sql, args...)`, `WhereDistinctFrom` (NULL-safe).
Dates: `WhereDate/Time/Year/Month/Day`, `WherePast/Future`, `WhereToday/BeforeToday/AfterToday`
(UTC). JSON: paths like `"options->language"`, `WhereJSONContains`, `WhereJSONLength`.
Full-text: `WhereFullText(db.FullText{Columns, Terms, Mode})` + `OrderByRelevance`.
Vectors: `WhereVectorSimilarTo`, `OrderByVectorDistance`.

**Select / join / order / group**
`Select(cols...)` (quoted, additive, `"users.name as author"`), `SelectRaw`, `SelectSub`,
`Distinct()`; `Join/LeftJoin/RightJoin(table, a, op, b)`, `JoinOn(table, fn)`, `JoinSub`,
`CrossJoin`; `OrderBy`, `OrderByDesc`, `Latest(col)`, `Oldest(col)`, `InOrderOf(col,
vals...)`, `InRandomOrder()`, `OrderByRaw`, `OrderByDirection(col, dir)` with
`db.ParseDirection(s)`, `Reorder()`; `GroupBy`, `Having`, `HavingRaw`; `Limit`, `Offset`,
`ForPage(page, perPage)`; `Union`, `UnionAll`; `When(cond, fn)`, `Scope(fn)`.

**Iteration**: `ChunkByID`/`LazyByID` (keyset; safe while mutating), `Chunk` (offset; needs
`OrderBy`, read-only), `Cursor` (one streaming query).

**Writes** (table writes don't set timestamps or run hooks - use models for that)
```go
err := db.Table("users").Insert(ctx, db.Values{"name": "Taylor"}, db.Values{...})
id, err := db.Table("users").InsertGetID(ctx, db.Values{...})
n, err := db.Table("users").InsertOrIgnore(ctx, rows...)
// Upsert(ctx, rows []db.Values, uniqueCols []string, updateCols []string) - nil updateCols = all non-unique
n, err = db.Table("users").WhereEq("id", 1).Update(ctx, db.Values{"votes": db.Raw("votes + ?", 1)})
n, err = db.Table("users").WhereEq("id", 1).Increment(ctx, "votes", 1)
n, err = db.Table("users").WhereLt("votes", 1).Delete(ctx)
```
Also `InsertUsing`, `InsertReturning`/`UpdateReturning`/`DeleteReturning` (where the
engine supports it), `UpdateOrInsert` (not atomic - prefer `Upsert`), `Truncate`.
Table-level Update/Delete reject joins, ordering and limits; filter with a `WhereIn` subquery.

**Locks** (inside a transaction): `LockForUpdate()`, `SharedLock()`, `SkipLocked()`, `NoWait()`.

**Debug**: `sql, args, err := q.ToSQL(ctx)`.

**Safety**: column names passed to the builder are identifiers - validate anything from
user input (sort columns!) against an allow-list. Model queries panic on unknown columns.

## Pagination

```go
page, err := model.Query[models.Post]().Latest("created_at").Paginate(r, r.Page(15))
page, err := db.Table("users").OrderBy("id").Paginate[User](r, r.Page(15))   // table queries take [T]
```
- `Paginate` (runs a COUNT), `SimplePaginate` (prev/next only), `CursorPaginate` (keyset;
  order by a unique, non-null combination).
- Always order the query. `r.Page(size)` reads `?page=` or the cursor;
  `r.PageNamed("users", 15)` for a second paginator on a page.
- Methods return new paginators: `WithQueryString()`, `Appends(url.Values)`, `WithPath`,
  `Map(fn)`, `OnEachSide(n)`. Accessors: `Items()`, `Total()`, `CurrentPage()`,
  `LastPage()`, `HasMorePages()`, `NextPageURL()`, `Links()`.
- JSON shape matches Laravel PHP: `current_page`, `data`, `links[]`, `next_page_url`,
  `per_page`, `total`, ... (simple and cursor paginators omit the count fields).
- Views: `{{template "pagination::links" .}}` / `"pagination::simple"`. Inertia: pass the
  paginator as a prop; infinite scroll with `inertia.Scroll(fn)` + `<InfiniteScroll>`.
- Manual: `pagination.New(rows, total, page)`.

## Schema builder

`go.laravel.com/schema`. Functions run immediately and return `error`.

```go
schema.Create(ctx, "posts", func(table *schema.Blueprint) { ... })
schema.Alter(ctx, "users", func(table *schema.Blueprint) { ... })
schema.Rename(ctx, from, to)   schema.Drop(ctx, t)   schema.DropIfExists(ctx, t)
schema.HasTable / HasColumn / HasIndex(ctx, ...)      // for idempotent migrations
```

**Columns**: `ID()`, `Increments`..., `Integer`, `BigInteger`, `SmallInteger`,
`TinyInteger`, `Float`, `Double`, `Decimal(name, total, places)`, `Boolean`, `String`
(255; `.Length(n)`), `Char`, `Text`, `MediumText`, `LongText`, `Enum(name, vals...)`,
`JSON`, `JSONB`, `Date`, `Time`, `DateTime`, `Timestamp`, `Year`, `Timestamps()`,
`SoftDeletes()`, `RememberToken()`, `UUID`, `ULID`, `ForeignID`, `ForeignUUID`,
`ForeignULID`, `IPAddress`, `MACAddress`, `Binary`, `Vector(name, dims)`, `Morphs(name)`
(+ `UUIDMorphs`, `ULIDMorphs`, nullable forms).

**Modifiers**: `.Nullable()` (columns are NOT NULL otherwise), `.Default(v)` (or
`db.Raw(...)`), `.UseCurrent()`, `.Unsigned()`, `.Length(n)`, `.Precision(n)`,
`.Comment(s)`, `.StoredAs(expr)`, `.VirtualAs(expr)`, `.After(col)`/`.First()`
(MySQL/MariaDB), `.Primary()`, `.Unique()`, `.Index()`, `.FullText()`, and `.Change()` in
`Alter` (replaces the whole definition - restate every modifier you want to keep).

**Indexes**: `table.Primary(cols...)`, `Unique`, `Index`, `FullText`, `SpatialIndex`,
`VectorIndex`; chain `.Name(n)`, `.Algorithm("gin")`, `.Online()` (PostgreSQL concurrent -
needs `NoTransaction: true` on the migration). Default name `{table}_{columns}_{kind}`.
Drop with `DropIndex(name)`, `DropUnique(name)`, `DropPrimary()`; `RenameIndex(old, new)`.

**Foreign keys**
```go
table.ForeignID("user_id").Constrained().CascadeOnDelete()
table.ForeignID("author_id").Nullable().References("users").NullOnDelete()   // Nullable BEFORE References
table.Foreign("a", "b").References("other", "id")
```
Actions: `CascadeOn*`, `RestrictOn*`, `NullOn*`, `NoActionOn*` (Delete/Update). Drop with
`DropForeign(name)` or `DropConstrainedForeignID(col)`.

**Other**: `table.Check(name, "price >= 0")`, `DropColumn(names...)`, `RenameColumn`,
`DropTimestamps()`, `DropSoftDeletes()`, `schema.WithoutForeignKeyConstraints(ctx, fn)`,
`schema.EnsureVectorExtension(ctx)`.

## Migrations

Forward-only Go functions - there is no `down` and no rollback command.

```go
// database/migrations/2026_11_10_120000_create_posts_table.go
package migrations

func createPostsTable(ctx context.Context) error {
    return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
        table.ID()
        table.ForeignID("user_id").Constrained().CascadeOnDelete()
        table.String("title")
        table.Timestamps()
    })
}

// database/migrations/migrations.go
var All = []db.Migration{
    {Name: "2026_11_10_120000_create_posts_table", Run: createPostsTable},
}
```
- `db.Migration{Name, Run, NoTransaction}`. `Name` is the tracking key and the sort key
  (order in `All` is irrelevant). Every migration must be listed.
- `laravel make:migration create_posts_table` writes the file and appends to `All`
  (`add_slug_to_posts_table` infers an `Alter`; flags `--create=`, `--table=`).
- Each migration runs in a transaction with its bookkeeping row (clean rollback on
  PostgreSQL/SQLite; MySQL/MariaDB DDL commits implicitly, so one table change per
  migration). `NoTransaction: true` migrations must be idempotent.
- Framework tables are helpers you pass as `Run`: `cache.CreateTables`,
  `queue.CreateTables`, `session.CreateTable`, `feature.CreateTable`,
  `workflow.CreateTables`.
- Migrations may also run data changes with `db.Exec`, the builder or models (given `ctx`).
- Never edit or rename a migration that ran in a shared environment (edits don't rerun;
  renames rerun). Before launch, edit freely and `migrate:fresh`.

| Command | Notes |
|---|---|
| `laravel migrate` | pending migrations in name order; `--force` (required non-interactively in production), `--database <conn>`, `--seed` |
| `laravel migrate:status` | ran / pending / out of order / not registered; warns about unlisted files |
| `laravel migrate:fresh` | drops everything, re-runs; `--seed`, `--seeder=<name>`. Never on shared databases |
| `laravel schema:dump` | squash to `database/schema/<conn>-schema.sql`; `--prune` deletes migration files |

## Seeding

```go
// database/seeders/seeders.go
var All = []laravel.Seeder{
    {Name: "users", Run: users},
    {Name: "posts", Run: posts},        // list order = run order
}

func users(ctx context.Context) error {
    _, err := factories.User.Has("posts", 3, factories.Post).CreateMany(ctx, 10)
    return err
}
```
- `laravel db:seed [name]` (`--force`, `--database`), `laravel migrate:fresh --seed`.
- The whole run is one transaction; each seeder runs at most once per run
  (`laravel.CallSeeder(ctx, "posts")` to depend on another).
- Seeders aren't idempotent by default - use `model.FirstOrCreate`, `UpdateOrCreate`,
  `Upsert` or `InsertOrIgnore` for anything meant to run in production. Rows the app needs
  to boot belong in migrations.
- Mute model events with `event.Muted(ctx)` or `WithoutEvents: true`; bulk data with
  `factories.X.InsertMany(ctx, n)`.

## Redis

`go.laravel.com/redis`. Connections `default` (`REDIS_URL`, db `REDIS_DB`=0) and `cache`
(db `REDIS_CACHE_DB`=1); add more in `cfg.Redis.Connections[name] =
config.RedisConnection{URL, DB, Cluster}`.

```go
client := redis.Default(ctx)                 // redis.Connection(ctx, "reports")
err := client.Set(ctx, "key", "value", time.Hour).Err()
val, err := client.Get(ctx, "key").Text()    // redis.Nil when missing
```
Also `Do(ctx, args...)`, `Pipelined`, `TxPipelined`, `redis.NewScript(src)`, `Publish`,
`Subscribe`/`PSubscribe`, `BLPop`. Failed commands retry up to 3 times (a write may apply
twice). Queue keys and your own keys are unprefixed - give each app/environment its own
Redis database, and keep cache on a separate database because flushing the cache wipes it.
