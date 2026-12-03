# HandyCoders Claude Skills

A [Claude Code](https://code.claude.com) plugin marketplace with skills maintained by
[HandyCoders](https://github.com/HandyCodersCom).

## Install

```bash
claude plugin marketplace add HandyCodersCom/claude-skills
claude plugin install laravel-go@HandyCoders
```

Inside a Claude Code session the same commands are `/plugin marketplace add HandyCodersCom/claude-skills`
and `/plugin install laravel-go@HandyCoders`. The marketplace name is case-sensitive.

## Plugins

| Plugin | Skills | What it is for |
|---|---|---|
| `laravel-go` | `laravel-go` | Building, debugging and reviewing [Laravel Go](https://laravel.com/go) applications |

### laravel-go

Laravel Go ("Laravel for Go", module `go.laravel.com`) is new enough that models have no
reliable knowledge of it. The skill gives Claude:

- the mental model (explicit registration, context as the container, plain-struct models,
  form structs for input, transactions through the context),
- canonical code shapes for routes, handlers, models, migrations, jobs and tests,
- a checklist of what must be registered where,
- a Laravel PHP to Laravel Go translation table,
- eleven condensed reference files covering all 67 pages of the official documentation.

Claude loads it automatically when a project's `go.mod` requires `go.laravel.com` or when
you mention Laravel Go. To call it by hand: `/laravel-go:laravel-go`.

Inside a Laravel Go project the skill sends Claude to the version-matched docs bundled
with the framework module first; the reference files here are orientation, not the source
of truth.

**Status.** Mapped from the official 0.x documentation in December 2026. Laravel Go is in
beta, so APIs will move - a compile error against something in this skill most likely
means the framework changed. This is an unofficial, community-maintained summary and is
not affiliated with or endorsed by Laravel. Official docs: <https://laravel.com/go/docs>.

## Updating

Each plugin carries a `version` in its `plugin.json`. Installed copies stay on the version
they have until that number changes, so a release is: edit the skill, bump `version`,
push. Users pick the new version up when they update the marketplace and the plugin
(auto-update is off by default for third-party marketplaces; see
[Install and manage plugins](https://code.claude.com/docs/en/plugins/install)).

## Using a skill without the plugin system

A skill is just a folder. Copy or symlink it into your personal or project skills
directory:

```bash
git clone https://github.com/HandyCodersCom/claude-skills.git
ln -s "$PWD/claude-skills/plugins/laravel-go/skills/laravel-go" ~/.claude/skills/laravel-go
```

## Repository layout

```
.claude-plugin/marketplace.json        catalog: one entry per plugin
plugins/
  <plugin>/
    .claude-plugin/plugin.json         plugin manifest (name, version, description)
    skills/
      <skill>/
        SKILL.md                       instructions + trigger description
        references/                    loaded on demand
```

## Adding a skill

1. New topic: create `plugins/<plugin>/` with a `.claude-plugin/plugin.json` and add an
   entry to `.claude-plugin/marketplace.json` (the entry `name` must equal the manifest
   `name`). Related skill: add a folder under an existing plugin's `skills/`.
2. Write `skills/<skill>/SKILL.md` with `name` and `description` frontmatter.
3. Validate before pushing:

   ```bash
   claude plugin validate .
   ```
