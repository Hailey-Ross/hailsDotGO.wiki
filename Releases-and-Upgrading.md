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
git checkout v0.1.9a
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

`schema.sql` is the complete current schema and already seeds the full migration history (through section 56, the last one v0.1.9a adds), so a fresh install does **not** run the migrate tool. (`schema.sql` also creates the database itself if it does not exist.)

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
git checkout v0.1.9a
make setup            # only if you are coming from a tarball, or npm deps changed
make build            # rebuilds the TypeScript bundles and the Go binary
```

Take a database backup before going any further if the release has a schema change (v0.1.9a does, in one place). See [Database Guide](Database-Guide) for the `mysqldump` line.

### 2. Run database migrations

> **v0.1.9a needs this step.** It adds `migrate.sql` section 56, so upgrading from v0.1.8c means a rebuild **and** a migration run. Coming from an older release you need it for the earlier sections as well (53 to 55 from v0.1.8b, 48 to 55 from v0.1.8a).

Use the migrate tool. It reads `migrate.sql`, records applied sections in a `schema_migrations` table, and applies only what is still pending, so it is safe to run repeatedly. Fresh installs created from `schema.sql` never need it; it is only for upgrades.

The tool takes its database connection from `DB_HOST`, `DB_USER`, `DB_PASS`, and `DB_NAME` in the real environment, exactly like the server, and it does not read `.env` by itself. Export the file first (`set -a; source .env; set +a`) or the very first thing you will see is a ping failure.

**Every upgrade on an install whose history is already tracked.** Look first, then apply:

```bash
go run ./cmd/migrate -status      # lists every section as applied or pending
go run ./cmd/migrate              # applies the pending ones
```

Coming from v0.1.7e, `-status` should show three pending sections: 45, "Announced shiny release dates (2026-07-27)", 46, "Nullable strike issuer (2026-08-05)", and 47, "Shadow and purified status on a boxed Pokemon (2026-08-05)". The plain run prints the pending list and waits for a `y` before it touches anything; add `-yes` to skip that prompt in a script. When there is nothing to do it prints `Up to date: no pending migrations.` and exits.

**First run on an install with no migration history yet.** The tool refuses to guess here: with an empty `schema_migrations` it exits with an error listing the versions it knows, and that applies to `-status` too. Tell it which version you are on with `-from`, which records everything up to that version as already applied, then apply the rest:

```bash
go run ./cmd/migrate -from v0.1.7e    # or v0.1.7c, whichever you are actually running
go run ./cmd/migrate
```

The recognized `-from` targets are the versions in the table below; anything older reports `unknown version`. If your install predates v0.1.7b, do a fresh install from `schema.sql` instead of baselining in place. `-from` is ignored, with a note, on a database that already has history.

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
| v0.1.7f | 47 |
| v0.1.8a | 47 |
| v0.1.8b | 52 |
| v0.1.8c | 55 |
| v0.1.9a | 56 |

(There is no v0.1.7d; the letter was skipped deliberately.)

If your install predates v0.1.7b, the supported upgrade path is a fresh install from `schema.sql` (which seeds the full migration history through section 56), then future upgrades run `go run ./cmd/migrate` normally. Installs already tracked in `schema_migrations` are unaffected and need no `-from`.

The map lives in `BaselineVersions` in `internal/migrate/migrate.go`. Every tagged release adds an entry, and v0.1.7b stays as the floor.

#### What v0.1.9a adds

v0.1.9a has a **database change**, one: `migrate.sql` section 56. Upgrading from v0.1.8c therefore means step 1 **and** step 2 above, with section 56 showing as pending. A fresh install still runs `schema.sql` only, because that file already creates everything section 56 builds and seeds it into `schema_migrations`.

| Section | What it adds |
|---|---|
| 56 | Trade Assist: `for_trade` and `trade_reason` on `user_shinies`, the tables `trade_contacts`, `trade_threads`, `trade_messages`, `trade_cooldowns` and `trade_unverified`, and `trade_thread_id` on `bug_reports` |

What the release contains:

- **Now called FlexDex**, the same name as the Android app, across the site, account emails and the events calendar.
- **A whole new look.** The Field Kit design covers every page in light or dark: a new home page, 28 themes (or one you mix) on a new Appearance page, and a moving map with today's weather behind every page. The theme is painted before the page draws, so nothing flashes first.
- **Easier to get around.** A menu bar at the bottom on phones and down the side on wide screens, a More sheet in A to Z order, search from the top bar (or press /), sheets for raid bosses, events and trainers, and notifications that open from the bell.
- **Install it like an app** on Android, iPhone and iPad, with optional sounds and vibration.
- **Friend codes stay private on screen**: stars until hovered on a desktop or tapped on a phone; Copy still copies the real code.
- **The shiny dex keeps up with events**: new shinies unlock the day an event page debuts them, and a shiny is carried along when it evolves.
- **Costumes before their art**: a new costume can be recorded before its sprite is mined; upcoming costumes sit grayed until an admin releases them, and new costumes are found without waiting to be asked. See [Shiny Tracking](Shiny-Tracking).
- **Event raids end on time**, and costumed raid bosses are named and drawn correctly.
- **Staff pushes are typed and sent on their own Android channel**, and dead device tokens prune themselves.
- **Trade Assist and Messaging, off by default.** Trainers mark shinies Willing to Trade, arrange trades with preset messages only, and the shinies move between collections when both confirm. Switch it on under Admin, Pages. See [Trade Assist](Trade-Assist).

#### What v0.1.8c adds

v0.1.8c has a **database change**, three of them: `migrate.sql` sections 53, 54 and 55. Upgrading from v0.1.8b therefore means step 1 **and** step 2 above, with all three showing as pending. A fresh install still runs `schema.sql` only, because that file already creates everything the three sections build and seeds all of them into `schema_migrations`.

| Section | What it adds |
|---|---|
| 53 | A deletion mark on `users` (`deleted_at`), so deleting an account is reversible |
| 54 | `user_request_tokens`, so a write the app queued while offline can be retried without duplicating it |
| 55 | Japanese in the `locales` table, so the switcher offers it and the mobile bundle route answers |

What the release contains:

- **The whole raid schedule, not just the next rotation.** The site knew far more than it showed: `buildUpcoming` published the soonest rotation per tier and discarded the rest, so on 1 September it served three rotations while the scrapers held sixteen dated ones reaching to 6 October. Every future rotation is published now, and Up next is drawn as a calendar rather than a strip, a month grid from the current week through the last known rotation with each day cell holding what opens on it. A week of Mega Ascension bosses that were parsed, tested and cached had been reaching nobody. See [Raids and Counters](Raids-and-Counters).
- **A Mega raid card now quotes the CP you will catch.** A Mega is fought as the Mega and caught as the base species, and the card had been quoting the Mega's own stat line. Mega Skarmory read 2049 to 2137 where 1139 to 1204 is right.
- **A boss on two days is dated correctly.** The rule that decides which window labels a shared card was a ladder of pairwise comparisons that was not transitive, so the answer depended on the order upstream happened to list its events. It is a total order now, led by how many time zones a window is currently true for.
- **A roster headed with a range of dates keeps its whole range**, instead of collapsing to the first day, and a heading that puts a weekday before the second date is understood rather than ignored.
- **Raids confined to particular venues are no longer listed as if they ran everywhere.** An event page that says its raids happen at participating store locations, with remote passes disallowed, is read that way.
- **A boss named only in an event page's prose gets its sprite** from the Mega table, rather than being published with an empty image because a sentence carries no image tag.
- **Game data responses revalidate instead of sitting in a browser cache.** They now carry an entity tag and `no-cache` rather than a five minute freshness window, so a rotation opening or closing reaches a tab that was left open, and the steady state is a few hundred bytes of `304` rather than a refetch. See [Architecture](Architecture).
- **Deleting an account is reversible for 90 days.** Deletion was one irreversible `DELETE`. It is a mark on the row now (section 53) plus a sweep that removes the row for real once the retention window has passed. To everyone using the site the mark **is** the deletion: the account stops resolving everywhere, its sessions are dropped, and it cannot be signed into. A superadmin can lift the mark, and can also erase a row immediately for a trainer who asked for erasure rather than for their account to stop working. See [Accounts and Roles](Accounts-and-Roles) and the [Admin Guide](Admin-Guide).
- **A marked account keeps its username and email** until the purge runs, so nobody can register under a former trainer's name while the window is open.
- **Pokemon pictures are served from this site.** Every sprite URL pointed at raw.githubusercontent.com, so a trainer's browser told a third party which Pokemon it was drawing on every card: the same leak v0.1.8b closed for Pokedex text, still open for the art. There is a proxy in front of upstream now, with a memory tier, a disk tier and a 30 day cache, and a favorite stored before today is healed onto it as the directory reads it. See [Architecture](Architecture).
- **A boxed Pokemon is drawn in the form it really is.** Nothing in the game data bundle separates two forms of a species for sprite purposes, so a stored Crowned Sword Zacian drew Hero of Many Battles with the form name printed beside it. The server resolves the form to its own artwork once and sends the URL, so the box, the raid counter ranking and the app all agree. See [Pokemon Box](Pokemon-Box).
- **Species names are accepted in every language the site speaks.** A name typed in a translated interface, or read off a localized game screen, folds back to its canonical English spelling before anything is stored or looked up, and English stays the only thing on the wire and in the database. A name that resolves to nothing is refused rather than stored as an entry that shows no picture and never counts toward the shiny dex. The fold drops Latin accents and punctuation but keeps Japanese voicing marks, because dakuten is the whole difference between Cubone and Marowak. See [Localization](Localization).
- **The screenshot reader keeps digits and marks.** It had kept 7 bit letters only, so it dropped the digit off Porygon2 and solved it against Porygon's base stats in silence, and Farfetch'd, Flabebe, Mr. Mime and Type: Null never matched at all. See [IV Calculator](IV-Calculator).
- **A custom raid hosted in one language can be joined from another.** The picker sends the English key rather than the display name, which had been forming two pools that never met. See [Raid Finder](Raid-Finder).
- **Japanese is on** (section 55). The bundle has been compiled in for a while and is the second most complete, but the `locales` table never carried the row, so the switcher never offered it. The app can also set the account language itself now, where `users.lang` was writable only through the website's form. See [Localization](Localization).
- **A write the app queued while offline can be retried safely** (section 54). The client mints a token per add and resends it unchanged, and a second delivery carrying a spent token inserts nothing and answers with the id the first one produced. A timeout therefore cannot turn one catch into two. See [Shiny Tracking](Shiny-Tracking).
- **The IV calculator can solve from a spread the caller already read.** The calculate endpoint takes optional attack, defense and stamina IVs, all three or none, and constrains the solve to them instead of returning every spread that fits the CP and HP. With the fields absent the answer is byte identical to before. See [IV Calculator](IV-Calculator).
- **Every trainer the mobile API hands out says how you know them**, carrying whether they are a friend, whether you follow them and whether they follow you, so a list can badge a row from the response it already has rather than asking once per trainer. See [Social Features](Social-Features).
- **The weather boost is shown on the raids page**, which is where it decides whether a counter is strong. It had rendered in one place only, inside a raid finder section that the maintenance toggle removes, so with that section off it was unreachable and the weather was never fetched at all. See [Raids and Counters](Raids-and-Counters).
- **Silvally and Type: Null are one family again**, so searching the shiny dex for either name brings up both. In the app it mattered more: candy is per family, so a nicknamed Silvally whose name line could not be read was named a Type: Null even where CP and HP ruled that out.
- **Admin popups stay on screen.** A tab panel kept a transform after its fade finished, which made it the containing block for the overlays inside it, so a popup centered itself on that column rather than the window and could sit above the top of a scrolled page. An open section and its scroll position also survive a background redraw now. See the [Admin Guide](Admin-Guide).
- **The whole Pokemon box can be emptied in one go from the app**, rather than an entry at a time. Your shiny collection is untouched. See [Pokemon Box](Pokemon-Box).

Also in this release, from an audit of the raid scrapers against every cached event page: the raid archive had been filing every day of a multi day event under the last day's window; `ex` was the one upstream raid level the tier map never read; an upstream shape change could have emptied tiers 1 and 3 with nothing logged; a feed entry losing its link took its cached page's rotations and notes with it; a suppression note could outlive the page it was read from; and event pages are re read four times as often while their event is running, because they are now the only source for a whole class of rotation.

#### What v0.1.8b adds

v0.1.8b has a **database change**, five of them: `migrate.sql` sections 48 through 52. Upgrading from v0.1.8a therefore means step 1 **and** step 2 above, with all five showing as pending. A fresh install still runs `schema.sql` only, because that file already creates everything the five sections build and seeds all of them into `schema_migrations`.

| Section | What it adds |
|---|---|
| 48 | Room for every language a translator applicant can list |
| 49 | Event reminder subscriptions |
| 50 | Several reminders per event subscription |
| 51 | Where a boxed Pokemon came from |
| 52 | Raid boss history, as a star schema |

This release brings the companion app and the website to parity. The app's remaining embedded web pages are now native screens, which meant the site had to answer them with finished data rather than with the inputs its own TypeScript reduces in the browser.

What the release contains:

- **The shiny dex arrives as a finished checklist.** The site now hands the app one card per species and forme, with sprites resolved, release state decided and announced dates already worked out. The website derives that in the browser across three TypeScript modules; a native client would otherwise have needed a second copy of all of it. The app renders, filters and counts, and derives nothing. See [Shiny Tracking](Shiny-Tracking).
- **Pokedex entries come from this site now.** The genus, the flavor text and the legendary and mythical flags for all 1,025 species now come from here. The app previously called pokeapi.co straight from the device, which sent the dex number a trainer had just tapped, from that trainer's own IP, to a third party on every tap. It also fixes a real bug: flavor text was English only, so a trainer reading the site in German saw a German species name with an English entry under it. The text is served per language now, falling back to English field by field. See [Data Sources](Data-Sources).
- **Approved translations reach the app without an app release.** The app is handed the site's own string bundles, resolved so a locale that has not translated a key falls back to English rather than showing the raw key. See [Localization](Localization).
- **The admin panel works from the app.** The whole panel is reachable from the app, with the same role gates the website applies. See [Admin Guide](Admin-Guide).
- **Raid rotations announced only on an event's own page now appear.** Some bosses are named nowhere but the event page itself, so they were simply missed. Those pages are read and reconciled into the raid grid, and events that run a different line up each day show the right bosses for the day. Current Raids also refreshes ten times a day instead of six. See [Raids and Counters](Raids-and-Counters).
- **Past rotations are kept.** Raid boss history is recorded as a star schema (section 52), so a boss can be looked up by when it was last raidable.
- **Event reminders can fire more than once.** A subscription can carry several lead times rather than one (sections 49 and 50). See [Events](Events).
- **A boxed Pokemon records where it came from** (section 51), so an entry can say how it was caught rather than only what it is. See [Pokemon Box](Pokemon-Box).
- **The IV scanner no longer invents a star rating.** If the appraisal stars cannot be read for certain, your own appraisal is left as you set it instead of being overwritten with a guess. See [IV Calculator](IV-Calculator).
- **Tag requests sent back for changes no longer jump the queue.** The staff queue ordered by a list that did not name the `revision` status, and MySQL's `FIELD()` answers 0 for a value it was not given, which sorts first. Requests already sent back to their requester therefore sorted above the pending ones staff were meant to work through.

#### What v0.1.8a adds

v0.1.8a has **no database change**: `migrate.sql` still ends at section 47, so upgrading from v0.1.7f is step 1 only, a rebuild and a restart. Its baseline entry therefore reuses 47.

What the release contains:

- **Costumes in the companion app, picked rather than typed.** The costume catalog was compiled into the site's TypeScript bundle and embedded in the server binary, but reachable only by a page, so the app shipped a free-text costume field and a trainer had to know a label exactly. `GET /api/mobile/v1/costumes` serves the catalog precomputed per species: every label the picker offers, each with its resolved sprite and its alternate spellings. The app carries no resolver of its own, deliberately, since a third copy of the resolution rules would be a third thing to keep in step. See [API Reference](API-Reference).
- **Filing a player report from the app.** `POST /api/mobile/v1/player-reports` reuses the web handler unchanged. The web route was unreachable to a Bearer client because it sits inside the CSRF group, which rejects before authentication is consulted, so the app could not file a report at all. The tighter 6 per minute limit follows the route rather than the mobile group's much looser baseline. See [Player Reports](Player-Reports).
- **Raid counters were naming the wrong Pokemon.** Ditto's only fast move never charges an attack, so its score came out as not a number, and one such value was enough to unsettle the ordering of the whole counters table for every boss. Several of the strongest attackers were missing entirely. The DPS Compare tab and scoring your own box against a boss went wrong the same way. See [DPS Calculator](DPS-Calculator).
- **The app can see which sections are switched off.** `GET /api/mobile/v1/maintenance` reports which pages and sections are enabled, the store included, so the app grays out anything the site has turned off instead of opening a screen that will not load. It needs no login, matching the website, where a disabled section is already missing from the menu.
- **Site links can open in the Android app.** The site now serves `/.well-known/assetlinks.json`, which Android requires before it will let the app claim `pogo.hails.app` links. Only applies to app builds signed with a listed key, and Android checks it at install time, so an existing install needs a reinstall.
- **The 2026 costumes are named, and the drift check counts growth.** A costume that gains species in a later event wave keeps the same code, so the panel answered "nothing new" while the catalog was stale and trainers of the added species saw a plain shiny. Growth is reported per species now. The GO Tour, Spring, Winter, BB and Indonesia costumes are labeled, and Red's Cap and Ethan's Cap are corrected onto the male variants.
- **Delibird's duplicate costume label is retired.** It carried two labels on one costume code, so the picker offered the same sprite twice under two names. The retired spelling moved into the alias map, which keeps anything already saved under it resolving. See [Shiny Tracking](Shiny-Tracking).

Also in this release, not user facing: a generator that writes the mobile app's evolution table from `ts/shared/evolutions.ts` so that table is never transcribed by hand (see [Building and Development](Building-and-Development)), and a deploy fix for a stray GNU `tar` on `PATH` reading a Windows path as `host:path` and breaking directory uploads.

#### What v0.1.7f adds

v0.1.7f has a **database change**, three of them in fact: `migrate.sql` section 45, "Announced shiny release dates (2026-07-27)", section 46, "Nullable strike issuer (2026-08-05)", and section 47, "Shadow and purified status on a boxed Pokemon (2026-08-05)". Upgrading from v0.1.7e therefore means step 1 **and** step 2 above, with all three showing as pending. A fresh install still runs `schema.sql` only, because that file already creates everything the three sections build and seeds all of them into `schema_migrations`.

What the release contains:

- **My Pokemon, a page for the box.** The box already held whatever an IV check saved into it, and there was no way to see it except one Pokemon at a time in the calculator that happened to add it. `/box` lists the lot, with adding by hand for a Pokemon whose appraisal is already known (species, form, CP, level, IVs, and shadow or purified) and removing. The calculator still derives IVs from CP, HP and dust for anything unknown, and saving from there fills the box as before.
- **Rank your own Pokemon against a raid boss.** Opening a boss lists your own Pokemon underneath the top counters, scored against that boss, best five shown and the rest one tap behind them. The box records which Pokemon you own but not which moves they know, so each is scored twice, on its best and its worst moveset, and one whose IVs were never pinned down is marked and scored on the average of the possibilities rather than assumed perfect. This is what section 47 is for: shadow is worth about +20% attack and 20% more damage taken, which routinely decides which of your Pokemon is actually the best pick, so the box records it. The columns are nullable because `NULL` means "never asked", not "not a shadow", so existing rows are untouched and nothing is assumed about them.
- **Announced shiny release dates.** Section 45 adds `release_date` to `shiny_dex_overrides`. An admin records the day Niantic announced, the checklist shows the species grayed with that day, and the shiny turns itself on when the day arrives instead of waiting for somebody to remember to tick a box. Resolution order is explicit admin flag, then passed release date, then the baseline, so unticking `shiny_released` still holds a delayed release back. A form with no date of its own inherits its species' date.
- **Superadmin account deletion.** Any account except the caller's own can be removed from the admin panel users tab, with the target's username retyped and checked server side, in one transaction that clears the four references the schema cannot clear itself before letting the cascades do the rest. Section 46 exists because `user_strikes.issued_by` was `NOT NULL` with `ON DELETE CASCADE`, so deleting a moderator would have deleted every strike they ever issued, wiping the moderation record of the trainers they disciplined. It is nullable and `ON DELETE SET NULL` now; `issued_by_name` already carries the display name the panel reads.
- **An events audit: detail lookups, timing and feed handling.** GO Battle League ids contain underscores, which the pattern guarding the detail endpoint did not allow, so every League rotation answered 400 while its scraped page sat ready in the cache; there is one shared definition now. Event details also vanished partway through an event, because "has this finished" was answered on the server's clock, so an event still running across the Americas looked finished hours early and was evicted; floating times are read at UTC-12 now. A feed payload that is not a non empty array is refused before it reaches disk, the calendar output is filtered so a value carrying a newline cannot add properties of its own, and an event with nothing extra to show says so rather than opening a blank panel.
- **Event listings, from the feed through to the rendered modal.** Titles arrived with their punctuation already written as HTML entities and were printed as entities; decoding now happens once, in the single writer to the events blob, so the same title reads the same whether the process last fetched or last restarted. Scraped pages lost chrome that could never work here (a dead view switch that arrived as the bare text "DetailedCompact", a store finder flattened into unreadable prose, the advert spacers that opened almost every event with blank lines), every image in an event body now has a deliberate size with a cap behind it, and event bodies reflow for a phone. Cached pages carry the version of the rules that produced them, so a change to the cleanup reaches trainers on the next refresh.
- **The costume drift check counts growth, and the 2026 costumes are labeled.** A costume that gains species in a later event wave keeps the same code, so the panel answered "nothing new" while the catalog was stale and trainers of the added species saw a plain shiny. Growth is reported per species now, against the same verdict the sync tool applies. The GitHub calls behind the button are authenticated, cached for five minutes and bounded, rather than draining the anonymous hourly budget for the whole box and reporting it as an opaque 403. `catalog.json` pin churn no longer fails `make costumes-check` on its own. A costume named in the admin panel can be renamed again, unless a trainer has already recorded it. The 2026 GO Tour, Spring, Winter, BB and Indonesia costumes are named, and Red's Cap and Ethan's Cap are corrected onto the male variants.

#### What v0.1.7e adds

v0.1.7e is the first release since the baseline reset with a **database change**: `migrate.sql` section 44, "Shiny dex availability overrides (2026-07-25)", which creates the `shiny_dex_overrides` table. Upgrading from v0.1.7c therefore means step 1 **and** step 2 above. A fresh install still runs `schema.sql` only, because that file already creates the table and seeds section 44 into `schema_migrations`.

The table is deliberately sparse. It stores nothing but admin corrections: a `NULL` column means "no opinion, use the shipped default", and a row that matches the default in every column is deleted rather than kept, so a corrected baseline shipped in a later release does not end up fighting an admin's old edits.

What the release contains:

- **The site owns its shiny dex now.** The shiny list used to come from an upstream source that stopped updating this year, and absence from that source was how the site decided a shiny "was not released yet". Shiny Solgaleo had gone missing, and so had 141 other species. The full National Dex (1025 species) now ships embedded with the binary, each row carrying `in_go` and `shiny_released` flags. Form availability is tracked separately, in the form tables compiled into the app, and is corrected per form through the same admin tab. Releasing a shiny is a checkbox, not a deploy.
- **A Shiny Dex tab in the admin panel**, with its own API (get, set, reset, bulk), all behind the admin requirement. See [Admin Guide](Admin-Guide).
- **My Collection shows only catchable shinies by default**, with a "Show unreleased" tickbox that reveals the rest grayed out, badged, and inert. Anything already in your collection stays visible and editable whatever the flags say, so a wrong release status can never hide a catch you logged. Search no longer rebuilds the grid on every keystroke, which is the difference between usable and unusable on a full collection, and the Evolve picker now offers every species in the game rather than only the ones whose shiny was already listed.
- **Form corrections.** Paldean Tauros is split into Combat, Blaze and Aqua, each with its own shiny and sprite, now that the sources agree on it. Vivillon Fancy and Poke Ball are marked shiny-not-released, since both are event exclusive and neither shiny has been catchable.
- **A real costume picker.** Focusing the costume field lists every costume that species can wear, each with its shiny sprite. The old field was an HTML datalist, which does nothing at all on mobile. Free text is still accepted, costume names now carry aliases (so "Professor Willow's assistant" finds "Willow's Lab Coat"), and matching works on substrings, so "lab coat" is enough. Nothing was renamed, because renaming a costume would blank the sprite on catches already saved against the old name. See [Shiny Tracking](Shiny-Tracking).
- **The admin upstream costume check works again.** It only recognized one of the two mined filename shapes, so it had quietly missed every costume released since roughly 2024. It now applies the same test `synccostumes` does, and it says "no new codes upstream" instead of going silent.

#### What v0.1.7c adds

v0.1.7c is a hotfix release with **no database change**; the highest `migrate.sql` section stays at 43. Upgrading from v0.1.7b therefore needs no migration: step 2 above is a no-op for this release and `go run ./cmd/migrate` will report nothing pending. Rebuild and restart is the whole upgrade.

It contains three things:

- **Catch dates no longer drift.** A stored catch date is a calendar day at UTC midnight, but it was read back using the browser's local clock, so anyone west of UTC saw the day before. Because the collection editor saved whatever it was displaying, every edit to an unrelated field (renaming a costume, correcting a method) wrote that shifted day back, walking the date one day earlier each time. Reads and writes now agree on UTC, and the date is sent only when it actually changes. **Rows already affected keep their drifted value**: there is no repair step, so it is worth checking entries edited before this release and setting the day back once, after which it holds.
- **Shiny collections sort by Pokedex number correctly.** The dex now comes from the server rather than being scraped out of the sprite filename, which had no number to find for costumed art (every costumed shiny sorted as 0) and found the variant id for regional forms (an Alolan Raticate sorted past 1000).
- **My Collection reads as one page.** All four tabs render the same card grid, and clicking a caught entry opens a compact editor for it. See [Shiny Tracking](Shiny-Tracking).

#### What v0.1.7b adds

v0.1.7b is a release milestone rather than a schema change: it bundles the pogo.hails.app move, per-form shiny tracking, the subscribable events calendar, costume label sync, and related work into a tagged, buildable version, and it resets the migration baseline to this release. There is **no database change** in v0.1.7b; the highest `migrate.sql` section stays at 43 ("Regional form support in shiny collection", the `region` column on `user_shinies`).

For the full migration system, section history, and backups, see [Database Guide](Database-Guide). To redeploy the upgrade to a server, see [Deployment](Deployment).
