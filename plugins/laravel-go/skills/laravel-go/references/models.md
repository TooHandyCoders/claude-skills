# Models

Condenses `models`, `model-relationships`, `factories`, `search`. Import
`go.laravel.com/model`; writes use `db.Values` from `go.laravel.com/db`.

## Contents
- Declaring a model
- Reading
- Route model lookup
- Creating, updating, deleting
- Hooks and events
- Serialising
- Relationships
- Factories
- Search

## Declaring a model

A plain struct in `models/`, one file each. No base type, no registration.

```go
type Post struct {
    ID          int64      `json:"id"`
    UserID      int64      `json:"user_id"`
    Title       string     `json:"title"`
    Body        *string    `json:"body"`
    Status      Status     `json:"status" db:",default"`
    PublishedAt *time.Time `json:"published_at"`
    CreatedAt   time.Time  `json:"created_at"`
    UpdatedAt   time.Time  `json:"updated_at"`

    User *User `json:"user,omitzero" model:"belongs_to"`
}
```

| Convention | Default | Override |
|---|---|---|
| Table | snake_case plural (`BlogPost` -> `blog_posts`) | `func (Post) TableName() string` |
| Column | snake_case field (`UserID` -> `user_id`) | `db:"is_admin"` |
| Not a column | - | `db:"-"`, or a `model:"..."` relationship tag |
| Route key | `ID` | `func (Post) RouteKeyName() string { return "slug" }` |

`db` tag options (after the comma, combinable: `db:"state,default"`):
- `default` - the column has a database default; a zero value is omitted from the INSERT
  and the stored value is read back. Without it `Create` writes zero values over the
  default. To write an explicit zero to such a column, use a pointer field.
- `uuid` / `ulid` - on a `string` key: generate a UUIDv7 / ULID when empty.
- `embed` - a struct spread over prefixed columns (`Total Money \`db:",embed"\`` ->
  `total_amount`, `total_currency`).

Primary keys: integers are assigned by the database; `uuid.UUID` gets a UUIDv7 when zero;
plain string keys must be set by you.

Timestamps: `CreatedAt`/`UpdatedAt` fields are maintained by model writes (explicit values
are kept). Raw `db.Table` writes don't touch them.

Field types follow `database.md` (pointers for nullable, `numeric.Decimal`, `date.Date`,
`db.JSON[T]`, `crypt.Encrypted[T]`, named string types as enums). JSON columns can be
updated by path: `db.Values{"preferences->theme": "dark"}`.

Column names in queries are checked against the struct when the query is built; a typo
panics with the list of valid columns. That's a runtime check, so cover queries with tests.

## Reading

```go
posts, err := model.Query[models.Post]().
    WhereNotNull("published_at").
    Latest("published_at").
    Limit(10).
    Get(r)                                              // empty slice, never nil

post, err := model.Find[models.Post](r, id)             // *db.NotFoundError -> 404
post, err = model.Query[models.Post]().WhereEq("slug", slug).First(r)     // also Sole(r)
posts, err = model.Query[models.Post]().FindMany(r, ids)
titles, err := model.Query[models.Post]().Pluck[string](r, "title")
n, err := model.Query[models.Post]().WhereNull("published_at").Count(r)   // Exists, Sum[T], Avg[T], Min, Max
ids := model.Keys(users)
```

- The builder is `*model.Builder[T]`, immutable, with the same filters, ordering,
  aggregates, chunking (`ChunkByID`, `LazyByID`, `Chunk`, `Cursor`) and pagination as the
  table query builder (`database.md`).
- Scopes are plain functions: `func Published(q *model.Builder[Post]) *model.Builder[Post]`
  applied with `.Scope(models.Published)`; `.When(cond, fn)` for conditional clauses.
- `model.Is(&a, &b)` compares identity; `model.Refresh(r, &m)` reloads in place;
  `model.Fresh(r, &m)` returns a new copy.
- To select a subset of columns into another shape, use `db.Table`.

## Route model lookup

```go
post, err := model.FromRoute[models.Post](r, "post")              // unknown/unparsable ID -> 404
post, err = model.FromRouteBy[models.Post](r, "post", "slug")
post, err = model.Query[models.Post]().Scope(models.Published).FromRoute(r, "post")
post, err = model.Related[models.Post](&user, "posts").FromRoute(r, "post")   // nested: scoped to parent
```
Routes can bind by column with `{post:slug}`. URL helpers accept the model:
`web.RedirectRoute("posts.show", "post", &post)`.

## Creating, updating, deleting

```go
post := models.Post{Title: form.Title, UserID: user.ID}
err := model.Create(r, &post)                        // fills ID, timestamps, DB defaults

err = model.Update(r, &post, db.Values{"title": form.Title})   // only these columns + updated_at
err = model.Save(r, &post)                           // every column; existing rows only
err = model.Increment(r, &post, "votes", 1)          // atomic in SQL; Decrement too
err = model.Delete(r, &post)
n, err := model.Destroy[models.Post](r, ids...)

tag, created, err := model.FirstOrCreate[models.Tag](r, db.Values{"slug": s}, db.Values{"name": n})
tag, created, err = model.UpdateOrCreate[models.Tag](r, db.Values{"slug": s}, db.Values{"name": n})
_, err = model.Upsert(ctx, products, []string{"sku"}, "name", "price")
err = model.CreateMany(r, posts)                     // one transaction, hooks run
err = model.InsertMany(ctx, posts)                   // bulk, no hooks/events/IDs
dup := model.Replicate(post)                         // zeroed ID, timestamps, relationships

n, err = model.Query[models.Post]().WhereNull("published_at").Update(r, db.Values{"published_at": date.Now(r)})
n, err = model.Query[models.Post]().WhereEq("votes", 0).Delete(r)
```

- `Update` skips the query (and hook/event) when nothing changed and returns
  `*db.NotFoundError` if the row is gone. Values may be `db.Raw("rating * ?", 1.1)` or
  `validation.Sometimes` (absent fields are skipped).
- Query-level `Update`/`Delete`, `Upsert` and `InsertMany` run no hooks or events.
- `FirstOrCreate`/`UpdateOrCreate` need a unique index on the lookup columns to be race-safe.
- Turn duplicate-key errors into form errors with `db.IsUniqueViolation(err)`.
- In a transaction, pass the callback's `ctx` to every model call.

## Hooks and events

Hooks are optional pointer-receiver methods that run before single-model writes, inside
the same transaction; returning an error aborts the write.

```go
func (a *Article) Creating(ctx context.Context) error { a.Slug = slug(a.Title); return nil }
func (a *Article) Updating(ctx context.Context, values db.Values) error { ... }   // model holds OLD values; edit `values`
func (a *Article) Deleting(ctx context.Context) error { ... }
```

After each single-model write Laravel dispatches `model.Created[M]`, `model.Updated[M]`
(with `e.Changes`, `e.Changed("email")` -> `Old`/`New`) or `model.Deleted[M]`; `e.Model` is
the record. Listen like any event:

```go
func SendWelcomeEmail(ctx context.Context, e model.Created[models.User]) error { ... }
// listeners.All: laravel.Listen(SendWelcomeEmail)
```
Inside a transaction, listeners run after commit. `event.Muted(ctx)` suppresses events
(hooks still run).

## Serialising

Models encode with their `json` tags through `web.JSON` and Inertia props. Hide secrets
with `json:"-"` (the scaffolded `User` does this for `Password` and `RememberToken`). Use
`omitzero` on relationship fields so unloaded ones disappear. For a different shape return
a dedicated struct.

## Relationships

Relationship fields are not columns and are **never lazy-loaded**.

| Tag | Field type |
|---|---|
| `model:"belongs_to"` | `*User` |
| `model:"has_one"` | `*Profile` |
| `model:"has_many"` | `[]Comment` |
| `model:"belongs_to_many"` | `[]Tag` |
| `model:"has_one_through,through=car.owner"` / `has_many_through,through=a.b` | `*Owner` / `[]Deployment` |
| `model:"morph_to"` | an interface |
| `model:"morph_one,name=imageable"` / `morph_many,name=commentable` | `*Image` / `[]Comment` |
| `model:"morph_to_many,name=taggable"` / `morphed_by_many,name=taggable` | `[]Tag` / `[]Post` |

Options: `foreign_key=`, `local_key=`, `owner_key=`; `table=`, `parent_column=`,
`related_column=` (many-to-many); `of_many=latest|oldest|max:col|min:col`; `scope=Method`.
Defaults: `has_*` FK is `<owner>_id`; `belongs_to` FK is `<field>_id`; pivot table is the
two snake names in alphabetical order (`post_tag`). The relationship *name* used in code is
the snake_case field name (`"comments"`, `"blog_posts"`); misspelling it panics with the
valid names.

**Loading**
```go
posts, err := model.Query[models.Post]().With("user", "comments.user").Get(r)
users, err := model.Query[models.User]().WithQuery("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
    return q.WhereNotNull("published_at").Latest("published_at").Limit(3)     // Limit applies per parent
}).Get(r)
err = model.Load(r, &post, "comments")            // LoadMany(r, slice, ...), LoadMissing, LoadQuery
```
Aggregates: `WithCount("comments")`, `WithSum/Avg/Min/Max(name, col)`, `WithExists(name)`
fill dedicated pointer fields (e.g. `*int`) declared with aggregate tags (`count`,
`sum=rel.col`, `avg=`, `min=`, `max=`, `exists=rel` - check the relationships guide for
the exact tag syntax); `model.LoadCount` etc. do the same after the fact.

Load state: a loaded to-many is a non-nil (possibly empty) slice; a loaded to-one with no
match stays nil. Unloaded `post.User.Name` panics; ranging unloaded `post.Comments` is
silently empty.

**Querying through a relationship**
```go
drafts, err := model.Related[models.Post](&user, "posts").WhereNull("published_at").Get(r)
```
Inside a `Related` query, wrap OR conditions in `WhereGroup` or they escape the parent scope.

**Filtering by relationship**: `Has(name)`, `DoesntHave`, `WhereHas(name, fn)`,
`WhereDoesntHave`, `WhereRelation(name, col, op, val)`, `WhereRelationEq`, `HasCount(name,
op, n)`, `WhereBelongsTo(name, &parent)`, `OrderByCount(name)`; dotted names traverse.

**Writing**
```go
err := model.CreateRelated(r, &post, "comments", &comment)        // sets the foreign key
model.Associate(&comment, "user", &user)                          // belongs_to, then Create/Save
err = model.Attach(r, &post, "tags", tagIDs...)
n, err := model.Detach(r, &post, "tags", tagIDs...)
changes, err := model.Sync(r, &post, "tags", form.TagIDs)         // Changes{Attached, Detached, Updated}
err = model.AttachWith(r, &user, "roles", map[int64]db.Values{roleID: {"level": "admin"}})
```
Also `CreateManyRelated`, `Toggle`, `SyncWith`, `UpdateJoinRow`. Through relationships are
read-only.

**Pivot columns**: declare a struct embedding the related model plus a `model:"join"`
field, and use it as the relationship's element type:
```go
type UserRole struct {
    Role
    Join Membership `json:"join" model:"join"`    // Membership has Level, CreatedAt, UpdatedAt
}
```

**Polymorphic**: migration `table.Morphs("commentable")`; the `morph_to` field is an
interface each parent type implements; list every morphable model in `Options.Morphs`.
`With` can't use dotted paths across a `morph_to` (use `WithQuery` per type).

## Factories

`database/factories/`, package `factories`, one file per model, no registration.

```go
var User = factory.New(func(fake *factory.Faker) models.User {
    return models.User{
        Name:            fake.Name(),
        Email:           fake.Unique().Email(),
        EmailVerifiedAt: new(fake.Now()),
        Password:        fake.Password(),        // bcrypt of "password"
    }
})

func Published(fake *factory.Faker, post *models.Post) { post.PublishedAt = new(fake.Now()) }
```
Leave out the ID, timestamps and `db:",default"` columns.

In tests (helpers on the test client fail the test on error):
```go
user  := client.Create(factories.User)
taylor := client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })
posts := client.CreateMany(3, factories.Post.For("user", user).State(factories.Published))
draft := client.Make(factories.Post)             // not inserted, no parents
```
In seeders/commands use the context forms: `factories.User.Create(ctx)`,
`.CreateMany(ctx, 10)`, `.InsertMany(ctx, 10_000)`.

Factory methods return new factories: `State(fns...)`, `For(rel, parentOrFactory)`,
`Has(rel, n, childFactory)`, `HasOne`, `HasWith` (pivot columns), `Attach`, `AttachWith`,
`Recycle(models...)` (reuse parents), `Sequence(func(fake, *T, i int))`,
`AfterCreating(func(ctx, *T) error)`.

Faker: `Name`, `FirstName`, `LastName`, `UserName`, `Email`, `Word`, `Words(n)`, `Slug`,
`Sentence`, `Paragraph`, `Number(min, max)`, `Decimal`, `Float`, `Boolean(pct)`,
`Pick(vals...)`, `Now`, `Past(d)`, `Future(d)`, `Between`, `PastDate`, `Company`, `City`,
`Country`, `PhoneNumber`, `URL`, `IPv4`, `UUID`, `ULID`, `Alphanumeric(n)`, `Password`;
prefix with `Unique()` for unique columns. Values are seeded from the test name, so they
repeat across runs - still, assert on values you set, not on fake ones. Use `fake.Now()`
rather than `time.Now()` so time travel works.

Factories insert through `model.Create`, so hooks, events and defaults all run. `For`
panics on a parent with a zero ID.

## Search

Tag fields and list the model in `Options.Searchable`:

```go
Title     string    `json:"title" search:"text,weight=3"`
Body      string    `json:"body" search:"fulltext"`
UserID    int64     `json:"user_id" search:"filterable"`
CreatedAt time.Time `json:"created_at" search:"filterable,sortable"`
```

```go
posts, err := search.Query[models.Post](terms).WhereEq("user_id", user.ID).Latest("created_at").Paginate(r, r.Page(15))
```
- Engines (`SEARCH_ENGINE`): `database` (default), `meilisearch`, `typesense`,
  `turbopuffer`, `discard`. `SEARCH_QUEUE=true` syncs through queued jobs.
- Model writes sync after commit; bulk table writes skip events, so call
  `search.Sync(ctx, modelsOrQuery)`. `search.Muted(ctx)` skips syncing.
- Optional model methods: `SearchIndex()`, `SearchIndexed(q)`, `SearchNeedsReindex(e)`,
  `SearchEmbeddingInput()`, `SearchEmbeddingDimensions()`.
- Semantic/hybrid: `.Semantic()`, `.Hybrid()`, `.MinSimilarity(f)`, `.Weights(text, semantic)`
  with an embedder registered as `Options.SearchEmbedder`.
- CLI: `laravel search:index [Model]`, `search:import Model [--fresh]`, `search:flush Model`,
  `search:delete-index`.
- Filters and sorts only work on the primary key or tagged fields. `fulltext` on the
  database engine needs `table.FullText("body")`.
