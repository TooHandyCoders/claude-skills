# Validation

Condenses the `validation` docs page (the longest in the docs - open the bundled
`validation.md` for anything not covered here).

Imports: `go.laravel.com/validation`, `go.laravel.com/validation/rule`.

## Contents
- The form struct
- Calling it from a handler
- What the client gets back
- Behaviour that surprises people
- Partial updates with `Sometimes[T]`
- Rule catalogue
- Conditional rules, nested structs, lists
- Custom rules and messages
- Error bags, views, Inertia
- Testing

## The form struct

```go
type StorePost struct {
    Title string `json:"title"`
    Body  string `json:"body"`
    Email string `json:"email" transform:"lowercase"`
}

func (StorePost) Authorize(r *web.Request) error {          // optional, runs BEFORE binding
    return auth.Authenticated(r)
}

func (f *StorePost) Rules() validation.Rules {              // optional
    return validation.For(f,
        rule.Field(&f.Title, rule.Required, rule.Max(255), model.Unique[models.Post]()),
        rule.Field(&f.Body, rule.Required),
        rule.Field(&f.Email, rule.Required, rule.Email),
    )
}
```

- `json` tags name the input fields and the error keys. Fields are referenced by pointer in
  `rule.Field`, so a misspelt field doesn't compile.
- `Rules` may also be `Rules(r *web.Request) (validation.Rules, error)` when it needs the
  request. It runs once, after binding, so it can read other fields.
- `transform:"lowercase"` / `"uppercase"` runs at bind time (before rules) on strings,
  `*string`, `Sometimes`, and slices/maps of strings.
- Unexported fields are skipped by binding - use them to hand handler-loaded values to the
  rules (with `r.ValidateInto(&form)`).
- Types are checked for free: `age=abc` into an `int` yields "must be an integer" and the
  field's other rules don't run.
- Never validate straight into a model: clients could set any column. Copy allowed fields.

## Calling it from a handler

```go
form, err := r.Validate[StorePost]()        // also r.ValidateInto(&form)
if err != nil {
    return web.Fail(err)
}
```

Add errors the rules can't know about:

```go
return web.Invalid("email", "That email address is already subscribed.")   // one field

var invalid validation.Errors
invalid.Add("items.0.quantity", "Only 3 left in stock.")
return web.InvalidErrors(invalid)
```

Validate outside a request: `failed, err := validation.Validate(ctx, &v, rules...)` -
a non-nil `err` means a rule couldn't run, not that the data is invalid.

Query strings: `r.Query[T]()` applies `Rules` too; a failed `rule.Required` there is a 400,
not a redirect.

## What the client gets back

| Request | Response to a failed validation |
|---|---|
| Browser form on a `web` route | redirect back; errors + old input flashed to the session |
| Inertia | redirect; errors arrive in the page's `errors` prop |
| JSON request or any `api` route | `422` `{"message": "...", "errors": {"field": ["..."]}}` |
| Browser request without a session | 422 error page |

`password`, `password_confirmation` and `current_password` are never flashed; add more with
`web.Errors{DontFlash: ...}`.

## Behaviour that surprises people

- **Rules skip empty values.** A missing, blank or null field passes every ordinary rule;
  add `rule.Required` when empty must fail.
- Default middleware turns `""` into null. Use `*string` if you must distinguish "left
  empty" from absent.
- A failing presence rule (`Required`, `Filled`, `Present`, `Missing`, `Accepted`,
  `Declined`) stops that field's remaining rules. `rule.Bail` first in the list stops the
  field at its first failure of any kind.
- Unchecked checkboxes send nothing: a `bool` is simply false. Use `rule.Accepted` for a
  required one.
- Comparison rules against another field fail when that field is missing - give it
  `Required`.
- Size rules measure by type: characters for strings, value for numbers, items for
  slices/maps, kilobytes for uploads.
- Money: declare `numeric.Decimal`, not `float64`.

## Partial updates with `Sometimes[T]`

```go
type EditProfile struct {
    Name validation.Sometimes[string]  `json:"name"`
    Bio  validation.Sometimes[*string] `json:"bio"`     // pointer: null clears the column
}
// rules as usual; absent fields skip every rule, Required included
err := model.Update(r, user, db.Values{"name": form.Name, "bio": form.Bio})
```
`Sometimes` has `Present`, `Value` and `Get()`. `db.Values` accepts it directly and writes
only the fields that were sent - ideal for PATCH.

## Rule catalogue

All in package `rule` unless noted.

**Presence**: `Required`, `Filled`, `Present`, `Missing`, `Prohibited`, `Accepted`,
`Declined`, `Bail`.

**Text**: `Min(n)`, `Max(n)`, `Between(a, b)`, `Size(n)`, `In(...)`, `NotIn(...)`,
`Alpha`, `AlphaNum`, `AlphaDash`, `ASCII`, `Lowercase`, `Uppercase`, `StartsWith(...)`,
`EndsWith(...)`, `DoesntStartWith(...)`, `DoesntEndWith(...)`, `Regex(p)`, `NotRegex(p)`
(Go `regexp`, unanchored - add `^...$`), `String`.

**Numbers**: `Integer`, `Numeric`, `Boolean`, `Digits(n)`, `DigitsBetween(a, b)`,
`MinDigits`, `MaxDigits`, `Decimal(places)`, `DecimalBetween(a, b)`, `MultipleOf(n)`.

**Comparing fields** (take `&f.Other`): `Same`, `Different`, `Confirmed`
(`<name>_confirmation`), `GT`, `GTE`, `LT`, `LTE`. Use `Min`/`Max` for literals.

**Dates**: `Date`, `DateTime` (RFC 3339), `DateFormat(layout)` (on a `string` field),
`Timezone`, `After`, `AfterOrEqual`, `Before`, `BeforeOrEqual`, `DateEquals` (field pointer
or fixed value), `AfterToday`, `TodayOrAfter`, `BeforeToday`, `TodayOrBefore` ("today" is
UTC on the app clock).

**Formats**: `Email`, `URL`, `URLSchemes(...)`, `UUID`, `UUIDVersion(n)`, `ULID`, `IP`,
`IPv4`, `IPv6`, `MACAddress`, `HexColor`, `JSON`, `Base64`.

**Database**: `model.Unique[M]("col")`, `model.Exists[M]("col")` (column defaults to the
field name / `id`); `rule.Unique("table", "col")`, `rule.Exists(...)` without a model.
Modifiers: `.Ignore(modelOrID)` (pass the current model on updates), `.Where(col, val)`,
`.WhereGroup(fn)`, `.IgnoreCase()`. They run inside the request's transaction.

**Passwords**: `rule.Password` (min 8; chain `.Min(n).Max(n).Letters().MixedCase()
.Numbers().Symbols()`; app default via `Options.Password`), `hash.Password` (bcrypt's
72-byte limit - put it on every new password), `auth.CurrentPassword`.

```go
rule.Field(&f.CurrentPassword, rule.Required, auth.CurrentPassword),
rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
```

**Files** (`*web.Upload`): `Image` (JPEG/PNG/GIF/BMP/WebP by content), `Mimes("pdf",
"video/*")`, `Extensions("csv")` (filename only - pair with `Mimes`), `Min`/`Max` in KB.

**Lists and maps**: `Each(rules...)`, `Distinct`, `Contains(v)`, `DoesntContain(v)`,
`List`, `AllowedKeys(...)`, `RequiredKeys(...)`.

## Conditional rules, nested structs, lists

```go
rule.Field(&f.Address, rule.When(f.Delivery == "ship", rule.Required)),
rule.Field(&f.PickupNotes, rule.When(f.Delivery == "ship", rule.Prohibited)),
```
`rule.When(cond, rules...)` is plain Go because binding already happened. There is no
`required_if`-style family.

Nested structs carry their own `Rules()` and are validated automatically (a nil pointer
means "omitted"); errors use dot paths such as `shipping.city`.

```go
rule.Field(&f.Tags, rule.Max(10), rule.Each(rule.Required, rule.Max(50), rule.Distinct)),
rule.Field(&f.Photos, rule.Max(5), rule.Each(rule.Image, rule.Max(5120))),
```
Rules outside `Each` apply to the list (count); rules inside apply to each item. A slice of
structs with `Rules()` validates each element without `Each`.

## Custom rules and messages

```go
type Slug struct{}

func (Slug) Validate(ctx context.Context, field validation.Field) error {
    if !slugPattern.MatchString(field.String()) {
        return field.Fail("The :attribute field must be a slug.")
    }
    return nil
}
```
- One-off: `rule.Func(func(ctx context.Context, field validation.Field) error { ... })`.
- `field` exposes `Value`, `String()`, `File()`, `Path`, `Other("country")`, `Input()`.
- Add `Implicit() bool { return true }` to run on missing/null values.
- The `ctx` is the request context, so database checks work.
- Messages: `rule.Max(10).Message("Choose at most :max tags.")`,
  `rule.Message(rules.Slug{}, "...")`, `.Label("tag")` on the field, `.Invalid("...")` for
  the type-mismatch message. Placeholders include `:attribute`, `:min`, `:max`, `:size`,
  `:value`, `:other`, `:index`, `:position`.

## Error bags, views, Inertia

- Two forms on one page that share a field name need bags:
  `r.ValidateIn[Login]("login")`. A hidden `_form` input also selects the bag.
- Views: `{{error "title"}}`, `{{errors}}`, `{{old "title" .Post.Title}}`,
  `{{error "email" "login"}}` for a bag.
- Inertia: `<Form action="/login" method="post" errorBag="login">`; by default each field
  gets its first message (`AllErrors: true` on the middleware sends all).
- htmx-style fragments: render the form block with the errors yourself -
  `web.View(...).Fragment("form").WithErrors(invalid).WithStatus(422)`.

## Testing

```go
client.PostJSON("/posts", map[string]any{"title": ""}).
    AssertStatus(422).
    AssertInvalid("title").
    AssertInvalidMessage("title", "is required").
    AssertValid("body")

client.From("/posts/create").Post("/posts", url.Values{"body": {"Hi"}}).
    AssertRedirectBackWithErrors("title").
    AssertSessionHasInput("body", "Hi")
```
Bags: `AssertInvalidIn(bag, fields...)`, `AssertInvalidMessageIn`, `AssertValidIn`.
`AssertValid()` with no fields asserts that validation passed.
