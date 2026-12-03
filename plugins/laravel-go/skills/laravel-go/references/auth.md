# Authentication, authorization and security

Condenses `authentication`, `authorization`, `verification`, `passwords`, `social-login`,
`hashing`, `encryption`. Import `go.laravel.com/auth`.

## Contents
- What a new app already has
- Logging in and out
- The current user
- Protecting routes
- API tokens (request guards)
- Authorization: abilities and policies
- Email verification
- Password reset
- Social login
- Hashing
- Encryption
- Testing

## What a new app already has

A `User` model, a `users` migration, and `m.Web.Append(auth.Session[models.User]{})` in
`bootstrap/app.go` (after `StartSession`, before `inertia.Middleware`). **Login,
registration and logout routes are yours to write** - Laravel supplies the building blocks.

The user model needs `ID`, `Password` (the hash) and `RememberToken`, read by name:

```go
type User struct {
    ID              int64      `json:"id"`
    Name            string     `json:"name"`
    Email           string     `json:"email"`
    EmailVerifiedAt *time.Time `json:"email_verified_at"`
    Password        string     `json:"-"`
    RememberToken   *string    `json:"-"`
    CreatedAt       time.Time  `json:"created_at"`
    UpdatedAt       time.Time  `json:"updated_at"`
}
```
Keep `json:"-"` on secrets or they leak into Inertia props and JSON.

- One `auth.Session` middleware, one user type per app. Model roles as data on `User` and
  check them in abilities.
- Log in by another column: `auth.Session[models.User]{Username: "username"}`.
- Custom lookups (e.g. exclude suspended accounts): embed `auth.ModelUsers[User]` in your
  own type, override `Find` / `FindForLogin` (return `auth.Found(&user, err)`), and register
  `Users: []laravel.UserProvider{laravel.Users[models.User](models.Users{})}`.

Laravel finds auth pages by **route name** - name the ones you have:

| Route name | Purpose | Requirement |
|---|---|---|
| `login` | where `Authenticate` sends guests | |
| `dashboard`, else `home` | where `RedirectIfAuthenticated` sends users | |
| `password.reset` | link target in reset emails | must have `{token}` |
| `verification.notice` | "please verify" page | |
| `verification.verify` | link target in verification emails | must have `{id}` and `{hash}` |

A named route missing its required parameters stops the app at startup.

## Logging in and out

```go
type Login struct {
    Email    string `json:"email" transform:"lowercase"`
    Password string `json:"password"`
    Remember bool   `json:"remember"`
}
// Rules: Email Required+Email, Password Required

func Store(r *web.Request) *web.Response {
    form, err := r.Validate[Login]()
    if err != nil {
        return web.Fail(err)
    }
    if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
        return web.Fail(err)            // wrong credentials -> validation error on "email"
    }
    return auth.RedirectIntendedRoute("dashboard")      // or auth.RedirectIntended("/dashboard")
}
```

- `auth.Attempt` = `auth.Validate[models.User](r, email, password)` (returns the user or
  nil, no login) + `auth.Login(r, user, remember)`. Call them separately to customise
  failure handling.
- Registration: validate (`model.Unique[models.User]()`, `hash.Password`,
  `rule.Confirmed`), `hash.Make(r, form.Password)`, `model.Create`, then
  `auth.Login(r, &user, false)`.
- Emails compare case-sensitively on PostgreSQL/SQLite - normalise with
  `transform:"lowercase"`.
- "Remember me" sets an encrypted `remember_web` cookie (400 days).
- Throttle logins with `rate.Check` before, `rate.Hit` on failure, `rate.Clear` on success,
  and `tooMany.On("email", "...")` to show it as a form error.
- Logout: `auth.Logout(r)` (clears the session, rotates ID and CSRF token, invalidates
  remember cookies everywhere), plus `inertia.ClearHistory(r)` when history encryption is on.
- Password change: `auth.UpdatePassword(r, form.Password)` keeps this device logged in and
  logs out all others (any change to the stored hash does). Guard the form with
  `auth.CurrentPassword`.
- After login or logout always redirect, so the next page sees the new user.

## The current user

```go
user := r.User[models.User]()            // nil for guests; never nil behind auth.Authenticate
user = auth.User[models.User](ctx)       // below the handler
user = models.CurrentUser(ctx)           // scaffolded wrapper
auth.Check(ctx)   auth.ID(ctx)           // bool; ID as string or ""
```
Jobs, commands and scheduled tasks have no user - `auth.User` panics there. Pass the user
as a job field (`queue:"model"`) and, if downstream code reads it from the context, wrap
with `ctx = auth.WithUser(ctx, &j.Author)`.

Share with Inertia through the `share` function: `"auth.user": models.CurrentUser(r)`.
In views: `{{user}}`, `{{if auth}}`, `{{if guest}}`.

## Protecting routes

```go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
    route.Get("/dashboard", dashboard.Show).Name("dashboard")
})
route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
    route.Get("/login", sessions.Create).Name("login")
    route.Post("/login", sessions.Store)
})
```
`Authenticate` redirects guests to `login` (remembering the intended URL for GETs) and
returns 401 to JSON requests or when no `login` route exists. A handler or form can do the
same by failing with `auth.ErrUnauthenticated`; returning `auth.Authenticated(r)` from a
form's `Authorize` sends guests to login before validation runs.

## API tokens (request guards)

A guard is a function from the request to a user (nil = not authenticated). No session
needed, so it works in `routes/api.go`.

```go
func User(r *web.Request) (*models.User, error) {
    token := r.BearerToken()
    if token == "" {
        return nil, nil
    }
    sum := sha256.Sum256([]byte(token))
    user, err := model.Query[models.User]().Where("api_token", "=", hex.EncodeToString(sum[:])).First(r)
    return auth.Found(&user, err)
}

route.Middleware(auth.Via(apitokens.User)).Get("/me", users.Me)
```
Store a SHA-256 of the token, never the token. `Attempt`, `Login`, `Logout` and
`UpdatePassword` error on sessionless routes.

## Authorization: abilities and policies

An ability is `auth.Ability[T]`, i.e. `func(*T) error` - nil allows, a denial refuses. A
policy is an ordinary function that takes the records and returns an ability. They live in
`policies/` (one file per model) and nothing is registered.

```go
// policies/post.go
func UpdatePost(post *models.Post) auth.Ability[models.User] {
    return func(user *models.User) error {
        return auth.Allow(user.ID == post.UserID)
    }
}

func CreatePost() auth.Ability[models.User] { ... }            // no record needed
```

- Results: `auth.Allow(bool)` (false -> 403 "This action is unauthorized."),
  `auth.Deny(msg)`, `auth.DenyAsNotFound()` (404), `auth.DenyWithStatus(code)`. Any other
  error is a 500, not a denial.
- Guests are denied before the ability runs. To let guests through, return
  `auth.GuestAbility[models.User]` and handle a nil user.
- Abilities that query take `ctx` first: `policies.DeletePost(r, &post)`.
- There is no `before` hook - write a wrapper such as `orAdmin(ability)` and apply it per
  ability.

Checking:

```go
if err := auth.Authorize(r, policies.UpdatePost(&post)); err != nil {
    return web.Fail(err)
}
ok, err := auth.Can(r, policies.UpdatePost(&post))      // err only for real failures
```
Or on the form, so it runs before validation:

```go
func (UpdatePost) Authorize(r *web.Request) error {
    post, err := model.FromRoute[models.Post](r, "post")
    if err != nil {
        return err
    }
    return auth.Authorize(r, policies.UpdatePost(&post))
}
```
Other subjects or outside a request: call the ability directly
(`policies.UpdatePost(&post)(&user)`), or `auth.AuthorizeFor(&subject, ability)` /
`auth.Allows(&subject, ability)`.

Frontend: with Inertia, compute `auth.Can` in the handler and pass booleans as props (or
shared props under `auth.permissions...`). In views, expose policy functions through
`ViewFuncs` and use `{{if can (updatePost .Post)}}`. Hiding UI is not authorization.

## Email verification

Routes (inside `auth.Authenticate{}`): a notice page named `verification.notice`, a resend
POST, and `GET /email/verify/{id}/{hash}` named `verification.verify`; throttle resend and
verify with separate buckets
(`middleware.ThrottlePerMinute(6).WithBucket("verification-resend")`).

- `auth.SendVerificationLink(r, &user)` queues `auth.VerificationEmail` with a signed link
  valid 60 minutes (no-op if already verified). Custom delivery:
  `auth.SendVerificationLinkWith(r, user, fn)`; just the URL: `auth.VerificationLink(r, user)`.
- `auth.VerifyEmail[models.User](r)` checks signature, expiry and that the link belongs to
  the logged-in user's current address, then sets `EmailVerifiedAt`.
- Gate routes with `auth.RequireVerifiedEmail{}` after `auth.Authenticate{}`.
- The user needs `func (u User) MailAddress() mail.Address`. A queue worker must be running.
- Changing the email: update `email` and set `email_verified_at` to nil, then resend.
- Customise the email: `laravel vendor:publish auth verify-email`.

## Password reset

Routes (inside `auth.RedirectIfAuthenticated{}`): `GET/POST /forgot-password`,
`GET /reset-password/{token}` **named `password.reset`**, `POST /reset-password`.

- `auth.SendResetLink[models.User](r, email)` - returns nil even when no user matches
  (don't reveal which emails exist); repeat requests within 60 s are skipped.
- `auth.ResetPassword[models.User](r, email, token, password)` - single-use token valid 60
  minutes; an invalid one is a validation error on `email`; logs out all devices.
- `auth.ValidateResetToken[T](r, email, token)` - check without consuming.
- Tokens live in the default cache store: use `database` or `redis` across servers.
- Customise the email: `laravel vendor:publish auth reset-password`, or
  `auth.SendResetLinkWith(r, email, fn)` and `mail.To(user).Queue(...)` (queued mail is
  encrypted; keep reset links out of plain jobs and logs).

## Social login

`go.laravel.com/social`; providers `social.Google`, `social.GitHub`, `social.Microsoft`
(env `<PROVIDER>_CLIENT_ID`, `_CLIENT_SECRET`, optional `_REDIRECT_URI`; `GITHUB_URL`,
`MICROSOFT_TENANT`).

```go
route.Get("/auth/{provider}/redirect", sociallogin.Redirect)
route.Get("/auth/{provider}/callback", sociallogin.Callback)

return social.Redirect(r, provider)                    // RedirectWith(r, p, social.Options{Scopes, Params})
profile, err := social.User(r, provider)               // *social.Profile
```
`Profile`: `Provider`, `ID`, `Name`, `Nickname`, `Email`, `EmailVerified`, `Avatar`,
`Token`, `Raw`; `profile.VerifiedEmail()`. Errors: `social.ErrDenied`,
`social.ErrInvalidState`, `*social.ProviderError`.

Security rules: find users by `(provider, provider_id)`; link to an existing account only
via `VerifiedEmail()`, never a bare email; store tokens in a `crypt.Encrypted[social.Token]`
column. Custom providers: `app.SocialProvider(name, social.OAuth2{...})` in `Register`.

## Hashing

`go.laravel.com/hash` (bcrypt, `BCRYPT_ROUNDS` default 12; tests use 4).

```go
hashed, err := hash.Make(ctx, plain)
ok := hash.Check(plain, hashed)
stale := hash.NeedsRehash(ctx, hashed)
```
Use the `hash.Password` rule on password fields (bcrypt reads only 72 *bytes*). For logins
use `auth.Attempt`, which is constant-time and rehashes stale hashes.

## Encryption

`go.laravel.com/crypt`, keyed by `APP_KEY` (`APP_CIPHER` default `AES-256-CBC`;
`APP_PREVIOUS_KEYS` for rotation).

```go
ct, err := crypt.EncryptString(ctx, "secret")     pt, err := crypt.DecryptString(ctx, ct)
ct, err = crypt.Encrypt(ctx, value)               v, err := crypt.Decrypt[T](ctx, ct)
```
Encrypted model columns:

```go
GitHubToken *crypt.Encrypted[string] `json:"-" db:"github_token"`     // migration: table.Text(...).Nullable()
// read: user.GitHubToken.Value      write: model.Update(r, user, db.Values{"github_token": token})
```
- Must be tagged `json:"-"` (encoding it otherwise fails on purpose).
- Ciphertext is non-deterministic: you can't `Where` on it - store a hash for lookups.
- Rotation: copy the current key into `APP_PREVIOUS_KEYS`, `laravel key:generate --force`,
  re-encrypt rows where `UsesPreviousKey()` is true, then drop the old key. Rotating the
  key logs everyone out (session cookies become unreadable).

## Testing

```go
user := client.Create(factories.User)                          // factory password is "password"
client.ActingAs(&user).Get("/dashboard").AssertOK()

client.Post("/login", url.Values{"email": {user.Email}, "password": {"password"}}).
    AssertRedirect("/dashboard").
    AssertAuthenticatedAs(&user)

client.ActingAs(&other).PutJSON(path, body).AssertForbidden()
```
- `ActingAs` takes a pointer and also satisfies request guards.
- `AssertAuthenticated`, `AssertAuthenticatedAs`, `AssertGuest` read the session left by
  the request; a request sent with `ActingAs` doesn't write one.
- Unit-test a policy by calling it: `policies.UpdatePost(&post)(&user)`.
- Email flows: `mailtest.New(client)`, then read `emails.Queued[auth.VerificationEmail]()`
  or `[auth.ResetPasswordEmail]` and follow `sent[0].Mailable.URL`.
- Social: `client.FakeSocial(social.Google, &social.Profile{...})`, `client.FakeSocialDenied(p)`.
- `factories.User` creates verified users; use the `factories.Unverified` state otherwise.
