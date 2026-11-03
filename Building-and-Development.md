# Building and Development

The build has two halves: esbuild bundles the TypeScript in `ts/` into browser bundles under `static/js/`, and the Go toolchain compiles a single static binary that embeds locale files and game data snapshots. This page covers the Makefile targets, the npm scripts, cross-compiling for Linux, the development loop, and what is gitignored and why. For the runtime layout of the code, see [Architecture](Architecture); for the TypeScript side in depth, see [Frontend-Guide](Frontend-Guide).

## Makefile targets

| Target | What it runs | When to use |
|---|---|---|
| `make setup` | `npm install` | Once after cloning |
| `make build` | `npm run build` then `go build -o hailsDotGO .` | Produce a full local build |
| `make dev` | `npm run watch &` plus `go run .` | Development loop in one command |
| `make run` | `./hailsDotGO` | Run a previously built binary |
| `make clean` | `rm -f hailsDotGO static/js/*.js` | Remove build output |

There is no test or lint target; the Makefile is a thin convenience wrapper, and running the underlying commands directly (for example on Windows without make) is equivalent. The test and parity suites are run by hand, `go test ./...` and `npm run check`; see [Tests and checks](#tests-and-checks) below.

## The TypeScript build

`npm run build` invokes esbuild with thirteen entrypoints, defined in `package.json`:

```
ts/raids.ts  ts/dps.ts  ts/pvp.ts  ts/events.ts  ts/iv.ts  ts/shinies.ts  ts/raidfinder.ts
ts/trainer.ts  ts/social.ts  ts/notifications.ts  ts/bugreport.ts  ts/reports.ts  ts/playerreport.ts
```

Each entrypoint is bundled (shared code under `ts/shared/` gets inlined into every bundle that imports it), targeted at ES2020, minified, and written to `static/js/`. `npm run watch` is the same command with `--watch` instead of `--minify`, recompiling on save.

Two consequences worth knowing:

- **`static/js/` is generated output and is gitignored.** A fresh clone has no JS until you run a build, and the deploy scripts pick up whatever is in `static/js/` at deploy time, so always build before deploying. The main `deploy.ps1` runs `npm run build` itself and uploads every `*.js` file it finds there, so a newly added entrypoint is never silently skipped.
- **Adding a page with its own script means adding an entrypoint** to both the `build` and `watch` scripts in `package.json`.

## The Go build

A plain `go build` produces the server binary for your current platform:

```bash
go build -o hailsDotGO .
```

The binary embeds (via `go:embed`) the locale JSON under `internal/i18n/locales/` and the game data fallback snapshots, so those travel inside the executable. Templates under `templates/` and assets under `static/` are read from disk at runtime and must be shipped alongside the binary.

### Generated data: `internal/costumes/catalog.json`

Costume data lives in two files under `internal/costumes/`. `catalog.json` is **generated** (its own note says do not hand-edit) by `go run ./cmd/synccostumes` (or `make costumes`), which reads the mined PokeMiners asset tree and records every costume code that has shiny art and exactly which species can wear it. `labels.json` is its **curated** companion: the human labels trainers see and type, mapped onto those codes. Both are `go:embed`ed by the server and imported directly by `ts/shared/costumes.ts`, so browser and server share one source and there is no Go mirror to regenerate (the old `costumes_data.go` and `scripts/gen-costumes.mjs` are gone).

Regenerate the catalog after an event drops new costumes, then give any new codes a label. `make costumes-check` (`go run ./cmd/synccostumes -check`) writes nothing and exits non-zero when upstream has costumes the catalog does not know about, which is handy for CI or release prep. Generating the catalog is **deliberately not a dependency of `make build`**, so the build never needs the network.

The rule for deciding whether an upstream `.f` code is a costume or just another alternate form lives in its own package, `internal/masterfile/`, shared by `cmd/synccostumes` and the admin drift check in `internal/costumes`. It is separate from `internal/costumes` on purpose: that package `go:embed`s `catalog.json`, so keeping the reader out of it means the tool that regenerates the catalog still builds while the catalog is mid-write.

### Generated data: `internal/pogodata/fallback/shiny_baseline.json`

Shiny availability is embedded data too. `shiny_baseline.json` is the full National Dex, 1025 species with an `in_go` and a `shiny_released` flag each, `go:embed`ed and merged at startup by `internal/pogodata/shinydex.go`; `internal/handlers/shiny_dex.go` serves the admin editor that corrects it at runtime. See [Data Sources](Data-Sources) for the precedence rules and why the data moved in house.

Regenerate it with `node scripts/build-shiny-baseline.mjs`, or verify the committed copy with `node scripts/build-shiny-baseline.mjs --check`. The flags come from curated research fragments under `.claude/tmp/`, which are **not committed**, so a fresh clone cannot rebuild the file and `--check` degrades to validating what is committed. The species names are never typed by hand: they are derived from `internal/pogodata/fallback/pokemon.json`, because `user_shinies.pokemon_id` stores the name and a drifted apostrophe would orphan real collection rows. Like the costume catalog, this is not a build dependency, and the real safety net is a Go test rather than the generator (see below).

### Generated data: the app's `EvolutionTable.kt`

`node scripts/gen-evolution-table-kt.mjs <path-to-EvolutionTable.kt>` writes the mobile app's evolution table from this repo's TypeScript, and is the reason there is no third hand-written copy of that table. `ts/shared/evolutions.ts` holds 444 entries and 472 distinct evolution targets. The shiny endpoints used to index species case-sensitively and validate nothing, so a name one character off was stored verbatim and came back as a dex 0 row with no sprite, permanently, and unfixable from the app. They now resolve the name first and refuse one that matches no species, and the match ignores case, accents and punctuation, so `Sirfetch’d` with its curly apostrophe, and `Mr. Mime`, `Mr. Rime`, `Hakamo-o` and `Kommo-o` in plain ASCII, all survive a spelling that is close rather than exact. Generating rather than checking is still the stronger guarantee: a generated mirror cannot drift at all.

It bundles the real modules with esbuild instead of parsing the TypeScript, because two things defeat a regex: `REGIONAL_EVOLUTION_NEXT`'s inner region keys are unquoted identifiers, which a quoted-string scanner misses entirely, and `REGIONAL_FORMS` is not a literal at all, since the Unown, Vivillon, Scatterbug and Spewpa rows are generated by `map()`. `check-scatterbug-carry.mjs` already uses the same trick. The output is three packed strings parsed lazily rather than a map initialiser, which at 444 pairs would sit close to the JVM's 64KB method cap with no headroom once the regional rows join it. Every non-ASCII character is emitted as a `\uXXXX` escape and the file is written UTF-8 with no BOM, because PowerShell's `Set-Content` and `Out-File` default to ANSI or UTF-8 with a BOM on the machine this targets and would corrupt exactly the names the exercise protects. It refuses to emit a short table, and it resolves every target against the real species list before writing, so a bad name fails the generator rather than reaching a trainer's collection.

It is **not** part of `npm run check`: it is a generator rather than a check, and it writes into the app repository rather than this one. It reads `cache/pokemon.json`, which is gitignored, so it needs a machine that has started the app at least once.

### Cross-compiling for Linux

Production servers run linux/amd64, and the app needs no cgo, so cross-compiling from Windows or macOS is trivial:

```powershell
# PowerShell
$env:GOOS = "linux"; $env:GOARCH = "amd64"; $env:CGO_ENABLED = "0"
go build -ldflags="-s -w" -o hailsDotGO-linux .
$env:GOOS = ""; $env:GOARCH = ""; $env:CGO_ENABLED = ""
```

```bash
# bash
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -ldflags="-s -w" -o hailsDotGO-linux .
```

`-ldflags "-s -w"` strips the symbol table and DWARF debug info to shrink the binary. This is exactly what both deploy scripts do; see [Deployment](Deployment).

## Tests and checks

Two suites, both offline, both fast enough to run before every commit:

```bash
go test ./...
npm run check
```

### Go tests

The Go tests live beside the code they cover, across `internal/pogodata`, `internal/handlers`, `internal/costumes`, `internal/i18n`, `internal/mail` and `internal/migrate`. Three are worth calling out because they guard data and templates rather than logic:

- `internal/pogodata/shinydex_test.go` exercises the shiny merge rules against a tiny stand-in baseline (the baseline decides what is released, upstream presence can only add, an admin override survives a refresh, the `shinies` payload stays released only, and a missing baseline falls back to pass-through). `TestShinyBaselineIntegrity` then validates the shipped `shiny_baseline.json` itself: 1025 entries, no BOM, nothing flagged `shiny_released` without `in_go`, every name matching `pokemon.json` exactly, and nothing dropped that `shinies.json` or `shinies_supplement.json` already lists. Since a fresh clone cannot re-run the generator, this test is the guard that actually ships.
- `internal/costumes/drift_test.go` pins the admin costume drift check to the same rule `cmd/synccostumes` applies: it must see full-form (`.f`) costume codes, let a curated label outvote a missing `isCostume` flag, and degrade cleanly when the masterfile is unreachable instead of reporting "nothing new".
- `internal/handlers/templates_test.go` parses every page template the way `loadTemplates` does. `loadTemplates` calls `log.Fatalf` on a parse error, so a stray `{{end}}` fails no build and no test: it kills the service at boot, in production, after a deploy. This turns that into an ordinary test failure.

### `npm run check`

`npm run check` runs twelve Node scripts from `scripts/` in sequence. They cover what neither a Go test nor a curl probe can see, because it only happens when a page renders: most of them bundle the real TypeScript with esbuild and drive it against a stub DOM, the rest parse a template or compare two hand-parallel source files. The chain is deliberately offline and deterministic. In order:

| Script | Guards |
|---|---|
| `check-dps-zero-energy.mjs` | A fast move that gains no energy scores a finite 0 rather than `NaN`, and the counters ranking stays finite and in descending order with such a Pokemon in it |
| `check-costume-parity.mjs` | The TypeScript and Go costume resolvers agree, sprite URL for sprite URL |
| `check-costume-picker.mjs` | The costume field opens its list on focus with no typing, every row carries its shiny sprite, searching the game's name finds our label, a costume not in the game yet is shown grayed, dated and disabled but never resolves, and it never regresses to a `<datalist>` (which showed nothing at all on mobile) |
| `check-admin-costumes-tab.mjs` | The admin Costumes tab actually renders, rather than dying on a helper declared in a different IIFE, and its Coming soon card shows each held costume's date or rename warning with the right button (release, or confirm name on a renamed row) |
| `check-admin-shiny-dex-tab.mjs` | The admin Shiny Dex tab renders, filters and saves, attaches a constant number of listeners rather than one per row, and caps how much of the 1025 species table it renders at once |
| `check-trainer-shiny-modal.mjs` | The shiny detail modal on trainer pages opens with its sprite and a row per field |
| `check-shiny-collection-cards.mjs` | The Caught and Evolved tabs render as cards and edit through one reused modal without walking the catch date |
| `check-shiny-dex-filter.mjs` | Unreleased species stay out of the default checklist view, are grayed and inert when revealed, are never hidden if the trainer already owns one, and that a payload with no `shinyDex` behaves exactly as before the flags existed |
| `check-regional-form-parity.mjs` | `ts/shared/regionalForms.ts` and `internal/handlers/regional.go` describe the same forms, and no region tag exceeds the `VARCHAR(16)` bound on `user_shinies.region` |
| `check-unown-letters.mjs` | All 28 Unown letter cards render with the right sprite slugs |
| `check-vivillon-patterns.mjs` | All 20 Vivillon pattern cards render with the right sprite slugs |
| `check-scatterbug-carry.mjs` | Scatterbug and Spewpa carry a Vivillon pattern without showing it, and it rides through evolution |

### `npm run check:fandom`

`npm run check:fandom` (`scripts/check-shiny-dex-vs-fandom.mjs`) audits the embedded shiny baseline and the regional form tables against Fandom's List of Shiny Pokemon. It is **not** part of `npm run check` and must not be added to it: it needs the network, so folding it in would make an unrelated change fail whenever Fandom is slow or its markup shifts. Run it before a release, or when a trainer reports a missing shiny. [Data Sources](Data-Sources) covers what it compares and how to act on a disagreement.

## Development loop

Run two processes side by side:

```bash
# Terminal 1
npm run watch

# Terminal 2
go run .
```

Then iterate:

- **TypeScript changes** are recompiled by the watcher; reload the browser.
- **Template (`templates/*.html`) and Go changes** require restarting `go run .` (templates are parsed at startup).
- **CSS** lives in `static/css/main.css` and is served from disk; reload the browser. Asset URLs carry a content-hash `?v=` query computed at startup, so a restart also refreshes cache-busted URLs.
- **Raid Finder timer testing** (the Raid Finder is in early alpha): set `RAID_FAST_TIMERS=1` to shrink the confirm/invite windows to seconds (see [Configuration](Configuration)).

The server needs a reachable MySQL database and the required env vars exported even in development; see [Getting-Started](Getting-Started).

## What is gitignored and why

The repository deliberately ships no `.gitignore` (so the template itself stays visible); copy it once after cloning:

```bash
cp .gitignore.example .gitignore
```

| Ignored path | Why |
|---|---|
| `hailsDotGO`, `hailsDotGO-linux`, `hailsDotGO.exe` | Build output, rebuilt every time |
| `static/js/` | esbuild output, regenerated from `ts/` on every build |
| `node_modules/` | npm dependencies |
| `.env`, `*.env`, `app.env` | Secrets: database credentials, CSRF key, PayPal keys, GitHub token |
| `deploy-manifest.json` | Local deploy state (SHA256 hashes of last-uploaded files) |
| `cache/` | Runtime cache of fetched game data and scraped event pages |
| `locales/` | Runtime translation overrides and their backups, server-local state |
| `.DS_Store` | macOS noise |

Committing any of the secret files is the only truly dangerous mistake here; everything else is just clutter. If you accidentally commit `.env`, rotate every credential in it.
