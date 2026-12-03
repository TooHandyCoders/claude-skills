# Frontend

Condenses `inertia`, `views`, `templates`, `head`, `vite`. New apps ship Inertia v3 with
React, TypeScript, Tailwind CSS v4 and Vite Plus; Vue and Svelte are supported, and
server-rendered `html/template` views work with or without Inertia.

## Contents
- Inertia: rendering and props
- Inertia: shared data, forms, flash, redirects
- Inertia: live props, errors, history, SSR
- Views (`html/template`)
- Template helpers
- Head metadata
- Vite

## Inertia: rendering and props

Handlers return page components and props - no REST layer, no client-side state sync.

```go
return inertia.Render("Posts/Show", inertia.Props{"post": post})   // resources/js/pages/Posts/Show.tsx
return inertia.Render("Dashboard")                                 // no props beyond shared ones
route.Inertia("/about", "About")                                   // static page, in routes/web.go
```

```tsx
type Post = { id: number; title: string; body: string };

export default function Show({ post }: { post: Post }) {
    return <article><h1>{post.title}</h1><p>{post.body}</p></article>;
}
```

The middleware is configured in `bootstrap/app.go`, appended to `web` after session auth:

```go
m.Web.Append(inertia.Middleware{Share: share, ErrorPage: "Error"})
```
Fields: `Share`, `ErrorPage`, `RootView`, `Version`, `EncryptHistory`,
`PreserveBigIntegers`, `AllErrors`, `RootID`. Inertia only works on routes that run this
middleware - `inertia.Render` from `routes/api.go` is a server error.

Props:
- `inertia.Props` is a map of JSON-encodable values. Dotted keys nest
  (`"auth.permissions"`). Keys keep their casing; model fields follow their `json` tags.
- Everything in props is visible to the browser. Send only what the page needs; `json:"-"`
  hides fields.
- An omitted key is absent; a nil pointer is `null`.
- Typed alternative: a struct with `json` tags and `Component() string`, returned with
  `inertia.RenderPage(page)`.
- Integers above 2^53-1: `PreserveBigIntegers` (middleware) or
  `inertia.PreserveBigIntegers(r)`; type them `bigint` on the client.

Prop wrappers (functions take a `context.Context` and return `(value, error)`):

| Wrapper | Behaviour |
|---|---|
| `inertia.Defer(fn, group...)` | left out of the first response, fetched right after mount (`<Deferred data="posts" fallback={...}>`) |
| `inertia.Lazy(fn)` | evaluated only when the response includes it (a bare function in `Props` is lazy too) |
| `inertia.Optional(fn)` | only when a partial reload asks (`<WhenVisible data="comments">`) |
| `inertia.Always(v)` | included even in partial reloads |
| `inertia.Merge(v)` / `DeepMerge` | appended client-side ("load more"); `.Prepend()`, `.MatchOn("id")`, `.AppendAt("data")` |
| `inertia.Once(v)` | resolved once and cached client-side; `.For(d)`, `.Until(t)`, `.Fresh(cond)` |
| `inertia.Scroll(fn)` | paginator for `<InfiniteScroll>` |

A query method value fits directly: `inertia.Defer(posts.Get)`. A failing prop fails the
page unless you chain `.Rescue()`.

## Inertia: shared data, forms, flash, redirects

```go
func share(r *web.Request) (inertia.Props, error) {
    return inertia.Props{
        "name":      config.From(r).App.Name,
        "auth.user": models.CurrentUser(r),          // null for guests
        "status":    r.Session().Get("status"),
    }, nil
}
```
`Share` runs before the handler on every page: keep it small and wrap expensive values in
`inertia.Lazy`. A page prop overrides a shared prop of the same name. Per-group sharing:
`inertia.Share(r, key, value)` from middleware.

Forms post to ordinary handlers that validate and redirect:

```tsx
<Form action="/posts" method="post">
    {({ errors, processing }) => (/* inputs, errors.title, disabled={processing} */)}
</Form>
```
(or the `useForm` hook). Validation failures redirect back and populate `errors`.

- Flash: `inertia.Flash(r, "toast", "Saved!")` then `web.Back()`; read with
  `usePage().flash` (typed `unknown`). It doesn't reappear on back-navigation.
- Redirects: `web.Redirect`/`web.RedirectRoute` as usual (302 becomes 303 after
  PUT/PATCH/DELETE). `inertia.Location(url)` for external URLs or a forced full reload.
- Links: `<Link href="/posts">`; non-GET with `method="post" as="button"`; `prefetch`,
  `prefetch="mount"`, `cacheFor="1m"`. Skip side effects when `r.IsPrefetch()`.
- Polling: `usePoll(5000, { only: ["notifications"] })`.
- Root-view-only data: `inertia.ViewData(r, key, value)`.

## Inertia: live props, errors, history, SSR

- **Live props** refresh when a broadcast event fires: `inertia.Live(value, event)` or
  `prop.Live(event)` on a `Defer`/`Optional`/`Once`/`Always` prop (`LiveOn(channel, event)`
  for one channel; `.Throttle(d)`, default once per second). Needs Inertia client 3.11+,
  Echo configured, and `live: echo()` passed to `createInertiaApp`. Give the event
  `BroadcastProps() any` to push values in the payload.
- **Error pages**: `ErrorPage: "Error"` renders `resources/js/pages/Error.tsx` with an
  `error` prop `{status, message}`. End `routes/web.go` with a fallback returning
  `web.Abort(http.StatusNotFound)` so 404s go through Inertia.
- **419 (expired page)**: handle in `web.Errors{Respond: ...}` by redirecting back with a
  303 and a status message when the `X-Inertia` header is present.
- **History encryption**: `EncryptHistory: true` plus `inertia.ClearHistory(r)` on logout
  (per page: `inertia.EncryptHistory(r)`). Requires HTTPS or localhost.
- **Asset versioning**: the Vite manifest hash by default; override with `Version`.
- **SSR**: `INERTIA_SSR=true`; dev renders through Vite; production runs
  `npm run build:ssr` and `node bootstrap/ssr/app.js` (`INERTIA_SSR_URL`, default
  `http://127.0.0.1:13714`). Failure falls back to client rendering.

The root view is `resources/views/app.html`:

```html
<head>
    <meta charset="utf-8">
    {{viteReactRefresh}}
    {{vite "resources/js/app.tsx" (print "resources/js/pages/" .Component ".tsx")}}
    {{.Head}}
</head>
<body>{{.Body}}</body>
```

Testing Inertia pages is covered in `testing.md` (`AssertInertia`, `AssertProp`, ...).

## Views (`html/template`)

Files live at `resources/views/<name>.html`; dots map to directories (`users.index` ->
`users/index.html`). Output is contextually auto-escaped.

```go
return web.View("users.index", IndexPage{Title: "Users", Users: users})
route.View("/about", "about", nil)
```
- A view receives one value as `.`. Prefer a struct (only exported fields are readable) -
  a missing struct field fails loudly, while a misspelt map key just renders nothing.
- Syntax errors in any view stop the app at startup. Unknown fields or view names fail at
  render time with a 500.
- In debug mode views reload from disk; otherwise they're embedded in the binary
  (`resources/resources.go` -> `Views` option).
- Share per request from middleware: `next(view.Share(r, "team", team))`, read with
  `{{shared "team"}}`.
- Render to bytes anywhere: `view.Render(ctx, name, data)`; check with `view.Exists`.
- Fragments for htmx: define `{{define "form"}}...{{end}}` and return
  `web.View(...).Fragment("form")` when `r.Header.Get("HX-Request") != ""`.
- Raw HTML must be a `template.HTML` built in Go - never wrap untrusted input.
- Package views are namespaced (`inspire::quote`); override at
  `resources/views/vendor/<ns>/...` or `laravel vendor:publish <ns> [view]`.
- Custom functions: `ViewFuncs func(ctx context.Context) template.FuncMap` in
  `bootstrap/app.go`.

Layouts use Go's block mechanism:

```html
{{/* layout.html */}}
<html><head>{{block "head" .}}{{head}}{{end}}</head><body>{{block "content" .}}{{end}}</body></html>

{{/* page */}}
{{template "layout" .}}
{{define "content"}}<h1>{{.Title}}</h1>{{end}}
```
Partials: `{{template "posts.card" .}}`; pass several values with
`(dict "Post" . "Compact" true)`; slots with `(render "block" .)`.

Go template reminders: no operators (use `eq ne lt le gt ge and or not`), `$` is the root
data inside `range`/`with`, a struct is never "empty" in `if`, comments are `{{/* */}}`,
`{{-`/`-}}` trim whitespace.

## Template helpers

Helpers marked * need a request (they fail in mail views, jobs and commands).

| Group | Helpers |
|---|---|
| Assets | `vite "a.css" "b.tsx"`, `viteReactRefresh`, `viteAsset "resources/images/logo.png"`, `vendorAsset "pkg" "file"`, `cspNonce`* |
| URLs | `route "name" "param" value ...`, `url "/path"` |
| Head | `head`*, `head "Title"`* |
| Forms | `csrfField`*, `csrfToken`*, `methodField "PUT"` |
| Validation | `error "field" ["bag"]`*, `errors ["bag"]`*, `old "field" [default]`*, `selected`, `checked` |
| Auth | `auth`*, `guest`*, `user`*, `can (ability)`*, `cannot`* |
| State | `session "key"`*, `shared "key"`*, `feature "name" [scope]`, `config.App.Name`, `now` |
| Formatting | `upper`, `lower`, `title`, `date [layout] [zone] t`, `forHumans`, `compactForHumans`, `round n x`, `json` (attributes only), `default`, `dump` (debug only) |
| Collections | `list`, `dict`, `merge`, `join sep`, `first`, `last`, `sort`, `reverse`, `unique`, `pluck "F"`, `groupBy "F"`, `batch n`, `sum`, `min`, `max`, `seq` |

## Head metadata

`go.laravel.com/head` renders `<title>`, meta, Open Graph, canonical, icons, JSON-LD on
the server for both views and Inertia.

```go
head.Merge(r, head.Head{Title: post.Title, Description: post.Summary})
route.Prefix("/admin").WithHead(head.Head{Robots: "noindex, nofollow"})
```
- App defaults: `Head: head.Config{Defaults: head.Head{...}, Errors: fn}` in `bootstrap/app.go`.
- Precedence, low to high: app name -> defaults -> route group -> route -> `head.Merge`
  calls -> the view's `{{head "Title"}}`.
- Default title template is `%s · AppName`; set `TitleTemplate: "%s"` for a raw title.
- Fields include `Canonical` (`head.CurrentURL()`), `Robots`, `Meta`, `Images`, `Links`,
  `Icons`, `Preloads`, `Feeds`, `Schemas` (`head/jsonld`), plus `head.Paginated(p)`.
- Inertia: render `{{.Head}}` in the root view and set `serverHead: true` in
  `createInertiaApp`.

## Vite

- `laravel dev` runs Vite with the app; `npm run build` writes `public/build` and a
  manifest. Outside debug mode the manifest is read once - restart after rebuilding.
- `vite.config.ts`: `laravel({ input: ['resources/css/app.css', 'resources/js/app.tsx'],
  assets: ['resources/images/**'] })`. Files referenced by `viteAsset` must be covered by
  `assets`.
- `{{viteReactRefresh}}` must come before `{{vite ...}}`.
- Only `VITE_`-prefixed env vars reach the browser (`import.meta.env.VITE_NAME`) - never
  secrets.
- Without a build, `vite` emits an HTML comment and logs a warning (unstyled page = you
  haven't built). Tests don't need a build.
- CSP: generate a nonce per request, `vite.WithCSPNonce(ctx, nonce)`, read with
  `vite.CSPNonce(r)` / `{{cspNonce}}`; generated tags carry it.
- `npm run check` (format, lint, types), `npm run check:fix`, `npm run types:check`.
