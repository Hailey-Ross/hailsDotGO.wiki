# Releases and Upgrading

This page covers two jobs: standing up a fresh instance from a **tagged release** (recommended over cloning `main`), and **upgrading** an existing install to a newer version. For the first install walkthrough with full detail see [Getting Started](Getting-Started); for the schema and migration system in depth see [Database Guide](Database-Guide); for putting an instance on a server see [Deployment](Deployment).

> Prefer a tagged [release](https://github.com/Hailey-Ross/hailsDotGO/releases) over `main` for a known-good state. `main` is the active development branch and is not guaranteed to be stable.

## Build from a tagged release

A fresh install from a release tag, rather than tracking `main`.

### Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Go | 1.25+ | [go.dev/dl](https://go.dev/dl/) |
| Node.js + npm | 18+ | Compiles the TypeScript with esbuild |
| MySQL | 8+ | Stores accounts, shiny collections, and all persistent data |
| OCR microservice | optional | Powers the IV Calculator screenshot scan, a separate self-hosted service (`ocr-service/`). See [Deployment](Deployment); the rest of the site works without it |

### 1. Get the code at the tag

```bash
git clone https://github.com/Hailey-Ross/hailsDotGO.git
cd hailsDotGO
git checkout v0.1.7e
```

Alternatively, download the release tarball from the [Releases](https://github.com/Hailey-Ross/hailsDotGO/releases) page and extract it.

### 2. Install dependencies and configure

```bash
make setup            # npm install + build the TypeScript bundles
cp .env.example .env
```

Edit `.env` and fill in at least `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`, and `SUPERADMIN_USER`. Transactional email is optional: set `RESEND_API_KEY` and `MAIL_FROM` to enable signup confirmation and password reset, or leave them unset to skip those sends. The full variable reference is on the [Configuration](Configuration) page.

Nothing in the codebase parses `.env` for you: the server, and the migrate tool below, both read real environment variables. Export the file before running either (`set -a; source .env; set +a` in bash, or set `$env:DB_HOST` and friends in PowerShell). In production the systemd unit loads them with `EnvironmentFile`; see [Deployment](Deployment).

### 3. Create the schema

```bash
mysql -u your_db_user -p your_db_name < schema.sql
```

`schema.sql` is the complete current schema and already seeds the full migration history (through section 44, the `shiny_dex_overrides` table that v0.1.7e adds), so a fresh install does **not** run the migrate tool. (`schema.sql` also creates the database itself if it does not exist.)

### 4. Build and run

```bash
make build            # npm run build + go build -o hailsDotGO .
make run              # ./hailsDotGO
```

For a development loop, run `go run .` with `npm run watch` in a second terminal instead. Then visit [http://localhost:8080](http://localhost:8080).

For the first-admin bootstrap and generating a stable CSRF key, follow [Getting Started](Getting-Started). To put your instance on a server, see [Deployment](Deployment).

## Upgrade from a supported release

Moving an existing install up to a newer version.

### 1. Get the new code and rebuild

```bash
git fetch --tags
git checkout v0.1.7e
make setup            # only if you are coming from a tarball, or npm deps changed
make build            # rebuilds the TypeScript bundles and the Go binary
```

Take a database backup before going any further if the release has a schema change (v0.1.7e does). See [Database Guide](Database-Guide) for the `mysqldump` line.

### 2. Run database migrations

> **v0.1.7e needs this step.** Unlike v0.1.7c, this release adds a table, so a rebuild and restart alone is not enough.

Use the migrate tool. It reads `migrate.sql`, records applied sections in a `schema_migrations` table, and applies only what is still pending, so it is safe to run repeatedly. Fresh installs created from `schema.sql` never need it; it is only for upgrades.

The tool takes its database connection from `DB_HOST`, `DB_USER`, `DB_PASS`, and `DB_NAME` in the real environment, exactly like the server, and it does not read `.env` by itself. Export the file first (`set -a; source .env; set +a`) or the very first thing you will see is a ping failure.

**Every upgrade on an install whose history is already tracked.** Look first, then apply:

```bash
go run ./cmd/migrate -status      # lists every section as applied or pending
go run ./cmd/migrate              # applies the pending ones
```

Coming from v0.1.7c, `-status` should show section 44, "Shiny dex availability overrides (2026-07-25)", as the single pending item. The plain run prints the pending list and waits for a `y` before it touches anything; add `-yes` to skip that prompt in a script. When there is nothing to do it prints `Up to date: no pending migrations.` and exits.

**First run on an install with no migration history yet.** The tool refuses to guess here: with an empty `schema_migrations` it exits with an error listing the versions it knows, and that applies to `-status` too. Tell it which version you are on with `-from`, which records everything up to that version as already applied, then apply the rest:

```bash
go run ./cmd/migrate -from v0.1.7c    # or v0.1.7b, whichever you are actually running
go run ./cmd/migrate
```

The recognised `-from` targets are the versions in the table below; anything older reports `unknown version`. If your install predates v0.1.7b, do a fresh install from `schema.sql` instead of baselining in place. `-from` is ignored, with a note, on a database that already has history.

Useful flags:

| Flag | Effect |
|---|---|
| `-status` | Show applied vs pending sections and exit (needs existing history, or `-from` in the same run) |
| `-dry-run` | Preview what would run without changing anything |
| `-yes` | Skip the confirmation prompt |
| `-to N` | Stop at section N |
| `-from vX.Y.Za` | Baseline an untracked install at that version, then apply the rest |
| `-baseline current` | Record all current sections as applied without running them (for a hand-migrated database) |
| `-file PATH` | Read a `migrate.sql` somewhere other than the working directory |

`make migrate` and `make migrate-status` wrap the two common runs, and `make migrate ARGS="-from v0.1.7b"` passes flags through. `make migrate-build` produces a standalone `migrate` binary, which is the easier thing to copy to a server that has no Go toolchain.

### 3. Restart

Restart the service so the new binary and the new bundles are the ones being served. On the live host that is the systemd unit; see [Deployment](Deployment).

#### Supported versions and their migration baseline

v0.1.7b is the migration baseline floor. The migrate tool accepts only the versions below as a `-from` target; older version strings report `unknown version`, and migrations run forward from v0.1.7b only.

| Version | Highest applied section |
|---|---|
| v0.1.7b | 43 |
| v0.1.7c | 43 |
| v0.1.7e | 44 |

(There is no v0.1.7d; the letter was skipped deliberately.)

If your install predates v0.1.7b, the supported upgrade path is a fresh install from `schema.sql` (which seeds the full migration history through section 44), then future upgrades run `go run ./cmd/migrate` normally. Installs already tracked in `schema_migrations` are unaffected and need no `-from`.

The map lives in `BaselineVersions` in `internal/migrate/migrate.go`. Every tagged release adds an entry, and v0.1.7b stays as the floor.

#### What v0.1.7e adds

v0.1.7e is the first release since the baseline reset with a **database change**: `migrate.sql` section 44, "Shiny dex availability overrides (2026-07-25)", which creates the `shiny_dex_overrides` table. Upgrading from v0.1.7c therefore means step 1 **and** step 2 above. A fresh install still runs `schema.sql` only, because that file already creates the table and seeds section 44 into `schema_migrations`.

The table is deliberately sparse. It stores nothing but admin corrections: a `NULL` column means "no opinion, use the shipped default", and a row that matches the default in every column is deleted rather than kept, so a corrected baseline shipped in a later release does not end up fighting an admin's old edits.

What the release contains:

- **The site owns its shiny dex now.** The shiny list used to come from an upstream source that stopped updating this year, and absence from that source was how the site decided a shiny "was not released yet". Shiny Solgaleo had gone missing, and so had 141 other species. The full National Dex (1025 species) now ships embedded with the binary, each row carrying `in_go` and `shiny_released` flags. Form availability is tracked separately, in the form tables compiled into the app, and is corrected per form through the same admin tab. Releasing a shiny is a checkbox, not a deploy.
- **A Shiny Dex tab in the admin panel**, with its own API (get, set, reset, bulk), all behind the admin requirement. See [Admin Guide](Admin-Guide).
- **My Collection shows only catchable shinies by default**, with a "Show unreleased" tickbox that reveals the rest greyed out, badged, and inert. Anything already in your collection stays visible and editable whatever the flags say, so a wrong release status can never hide a catch you logged. Search no longer rebuilds the grid on every keystroke, which is the difference between usable and unusable on a full collection, and the Evolve picker now offers every species in the game rather than only the ones whose shiny was already listed.
- **Form corrections.** Paldean Tauros is split into Combat, Blaze and Aqua, each with its own shiny and sprite, now that the sources agree on it. Vivillon Fancy and Poke Ball are marked shiny-not-released, since both are event exclusive and neither shiny has been catchable.
- **A real costume picker.** Focusing the costume field lists every costume that species can wear, each with its shiny sprite. The old field was an HTML datalist, which does nothing at all on mobile. Free text is still accepted, costume names now carry aliases (so "Professor Willow's assistant" finds "Willow's Lab Coat"), and matching works on substrings, so "lab coat" is enough. Nothing was renamed, because renaming a costume would blank the sprite on catches already saved against the old name. See [Shiny Tracking](Shiny-Tracking).
- **The admin upstream costume check works again.** It only recognised one of the two mined filename shapes, so it had quietly missed every costume released since roughly 2024. It now applies the same test `synccostumes` does, and it says "no new codes upstream" instead of going silent.

#### What v0.1.7c adds

v0.1.7c is a hotfix release with **no database change**; the highest `migrate.sql` section stays at 43. Upgrading from v0.1.7b therefore needs no migration: step 2 above is a no-op for this release and `go run ./cmd/migrate` will report nothing pending. Rebuild and restart is the whole upgrade.

It contains three things:

- **Catch dates no longer drift.** A stored catch date is a calendar day at UTC midnight, but it was read back using the browser's local clock, so anyone west of UTC saw the day before. Because the collection editor saved whatever it was displaying, every edit to an unrelated field (renaming a costume, correcting a method) wrote that shifted day back, walking the date one day earlier each time. Reads and writes now agree on UTC, and the date is sent only when it actually changes. **Rows already affected keep their drifted value**: there is no repair step, so it is worth checking entries edited before this release and setting the day back once, after which it holds.
- **Shiny collections sort by Pokedex number correctly.** The dex now comes from the server rather than being scraped out of the sprite filename, which had no number to find for costumed art (every costumed shiny sorted as 0) and found the variant id for regional forms (an Alolan Raticate sorted past 1000).
- **My Collection reads as one page.** All four tabs render the same card grid, and clicking a caught entry opens a compact editor for it. See [Shiny Tracking](Shiny-Tracking).

#### What v0.1.7b adds

v0.1.7b is a release milestone rather than a schema change: it bundles the pogo.hails.app move, per-form shiny tracking, the subscribable events calendar, costume label sync, and related work into a tagged, buildable version, and it resets the migration baseline to this release. There is **no database change** in v0.1.7b; the highest `migrate.sql` section stays at 43 ("Regional form support in shiny collection", the `region` column on `user_shinies`).

For the full migration system, section history, and backups, see [Database Guide](Database-Guide). To redeploy the upgrade to a server, see [Deployment](Deployment).
