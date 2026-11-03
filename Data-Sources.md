# Data Sources

hailsDotGO does not invent any game data: everything on the site is aggregated from community-maintained sources, cached aggressively, and served from memory. The one exception is shiny availability, which the app now owns as a curated, embedded data set after the upstream source stopped updating (see below). This page lists every external source, what it provides, how often it is fetched, and how the app stays up even when all of them are unreachable.

## Source overview

| Source | Provides | Fetched by | Cadence |
|---|---|---|---|
| [PoGoAPI](https://pogoapi.net) | Base stats, current movesets, fast/charged moves, CP multipliers, shiny releases (additive only, see below), shadow list, type effectiveness, Pokemon types | Server | Every 6 hours |
| [pokemon-go-api](https://github.com/pokemon-go-api/pokemon-go-api) (GitHub Pages) | Raid boss cards (`raidboss.json`), Max Battles (`maxbattles.json`) and Mega stats and typings (`pokedex/mega.json`), reconciled against the event schedule | Server | Ten scheduled refreshes per day |
| [ScrapedDuck](https://github.com/bigfoott/ScrapedDuck) | LeekDuck events feed (`events.min.json`) | Server | Every 30 minutes |
| [LeekDuck](https://leekduck.com) event pages | Per-event detail HTML (scraped and sanitized) | Server | Re-fetched when older than 12 hours, or 3 hours for an event that is running now or opens within a day |
| [PokeAPI](https://pokeapi.co) | Pokemon sprites (server, proxied); species flavor text, genus, cries, form sprites (browser); official localized Pokemon names (server) | Browser and server | Sprites fetched once and cached; names every 6 hours |
| [Open-Meteo](https://open-meteo.com) | Geocoding plus current weather for the weather boost feature; no API key needed | Server | Cached until the next half-hour boundary |
| [PokeMiners / pogo_assets](https://github.com/PokeMiners/pogo_assets) | Mined Pokemon GO assets: which costume codes and shiny art exist, and the sprite images themselves | Build tool (catalog) and server (sprite proxy) | Catalog regenerated on demand; sprites fetched once, cached |
| [WatWowMap Game Master](https://github.com/WatWowMap/Masterfile-Generator) | Costume pretty names and the `isCostume` flag, cross-checked against the mined assets | Build tool (`cmd/synccostumes`) and server (admin costume drift check), both through `internal/masterfile` | On demand: regenerating the catalog, or an admin running the costume check |
| [Pokemon Showdown](https://play.pokemonshowdown.com) | Full trainer sprite library for avatars (all generation groups) | Server (proxied) | Fetched once, cached in memory |
| [Dreamstone Mysteries](https://github.com/dsmyst/dreamstone-mysteries) | GBA-style trainer sprites | Bundled in the repo | Never fetched |
| [pokeemerald-expansion (RHH)](https://github.com/rh-hideout/pokeemerald-expansion) | FRLG-style trainer sprites | Bundled in the repo | Never fetched |
| [Pokemon GO Fandom wiki](https://pokemongo.fandom.com) | Cross-check only for shiny availability, never used by the running app | Audit script (`npm run check:fandom`) | Manually, before a release |

## PoGoAPI

The core game data set comes from ten PoGoAPI endpoints: `pokemon_stats`, `current_pokemon_moves`, `fast_moves`, `charged_moves`, `shiny_pokemon`, `shadow_pokemon`, `type_effectiveness`, `cp_multiplier`, `pokemon_types`, and `pokemon_evolutions`. They are fetched **sequentially with a 400 ms delay between requests** to stay polite, every 6 hours, plus once at startup. Each successful response is written to the disk cache. A superadmin can force an immediate refresh from the admin panel, and private API consumers can trigger one via `POST /api/refresh` (see [API Reference](API-Reference)).

Localized Pokemon names used to come from PoGoAPI's `pokemon_names` endpoint, but that endpoint stopped including language data; they now come from PokeAPI (see below). The legacy parser is kept so an old cached `pokemon_names.json` in any of the historical response shapes still loads.

### pokemon_evolutions.json

`pogoapi.net/api/v1/pokemon_evolutions.json` is a full evolution-family and candy-cost dataset (roughly 1,098 entries) fetched on the same server-side schedule as the rest of PoGoAPI, with an embedded snapshot compiled into the binary as a fallback. It powers the candy-line species identification used by the IV Calculator screenshot OCR: when a Pokemon is nicknamed, the visible candy name plus the evolution family narrows down which species the screenshot shows.

## Shiny availability (owned locally)

Which species exist in Pokemon GO, and which of them have a shiny released, is the one data set the app no longer outsources.

### Why it moved

Availability used to be answered by a single question: is this dex number a key in the PoGoAPI `shiny_pokemon` map? Absence was the signal for "not released yet", so when PoGoAPI stopped adding new releases in early 2026 nothing broke loudly. The list simply fell **141 species behind**, Shiny Solgaleo (released 22 July 2026) among them, while the site went on insisting those shinies did not exist. A source that quietly stops updating is indistinguishable, from the outside, from a source that keeps saying no.

### The embedded baseline

`internal/pogodata/fallback/shiny_baseline.json` now carries the whole National Dex, one row per species (1025 rows as shipped: 951 in Pokemon GO, 885 with a shiny released). Each row is `{id, name, in_go, shiny_released}`, where `in_go` says the species exists in Pokemon GO and `shiny_released` says its shiny is catchable. The file is `go:embed`ed and read once at startup by `internal/pogodata/shinydex.go`.

Merging happens in exactly one function, `rebuildShinyLocked`, which every path runs through (embedded fallback, disk cache, the 6 hour refresh, and the admin scraper check), so no refresh can drop a correction. The precedence is:

```
admin override  >  (baseline OR upstream presence)
```

Upstream is **additive**. A species PoGoAPI lists can turn `shiny_released` on; a species it omits can never turn it off. An audit on 2026-07-04 found zero false positives across 863 upstream entries and 21 false negatives, so what upstream affirms is trustworthy and what it leaves out proves nothing. The union also means that if PoGoAPI ever resumes, new releases heal themselves with no admin action, and a species upstream knows about that the baseline has never heard of (a new generation landing there first) is still served rather than dropped.

Two shapes reach the client. `shinies` stays released-only, because `/api/data`, `/api/app/data`, `/api/private/data` and the mobile app all read it already; the new sibling key `shinyDex` carries all 1025 rows with their flags. Both are optional, so a client that gets neither degrades to the old released-only behavior. A missing or unparseable baseline is a supported state as well: the store then serves the upstream shiny list unchanged instead of taking the page down.

### Regional and alternate forms

The baseline is species level. Form availability (Alolan, Galarian, Hisuian, the three Paldean Tauros, Vivillon patterns, and the rest) lives in `ts/shared/regionalForms.ts` for the client and `internal/handlers/regional.go` for the server, with a parity script keeping the two in step (see [Building and Development](Building-and-Development)). Admin corrections for forms reach the client as a sparse `regionalShinyOverrides` map, species name to region tag to `shiny_released`, overlaid on the compiled-in defaults.

### Admin corrections

Anything the baseline gets wrong is fixed at runtime rather than in a release. The `shiny_dex_overrides` table (migration 44) holds admin corrections only, keyed by `(dex, region)`, with `NULL` meaning "use the baseline default". A row that agrees with the effective default in every column is deleted rather than stored, so the table stays sparse and a corrected baseline shipped later takes effect instead of losing to a stale override nobody remembers setting. A shiny release is therefore a checkbox, not a data edit plus a rebuild plus a deploy. See [Admin Guide](Admin-Guide) for the editor and [Database Guide](Database-Guide) for the columns.

One asymmetry is worth knowing: an override wins in both directions for `shiny_released`, but not for `in_go`. A released shiny forces `in_go` true, because a species you can catch a shiny of is self evidently in the game.

### Regenerating the baseline

`node scripts/build-shiny-baseline.mjs` rewrites the file, and `node scripts/build-shiny-baseline.mjs --check` verifies that the committed copy still matches a rebuild. Flags and names deliberately come from different places:

- **Flags** (`in_go`, `shiny_released`) come from curated research fragments under `.claude/tmp/`, split by dex range. That directory is not committed, so a fresh clone cannot rebuild; `--check` then degrades to validating the committed file on its own terms (present, no BOM, 1025 species).
- **Names** are derived mechanically from the stats feed the app already ships, `internal/pogodata/fallback/pokemon.json`. Nobody types a name by hand: `user_shinies.pokemon_id` stores the species **name**, so one hand-typed "Farfetch'd" with the wrong apostrophe would orphan real collection rows. Basculegion is the single documented exception, since the stats feed carries no row for it.

The script refuses to write if a fragment is missing or carries a BOM, if two fragments cover the same dex, if any dex in 1 to 1025 is uncovered, if a row is `shiny_released` without `in_go`, or if the result would drop a species that `shinies.json` or `shinies_supplement.json` already lists as shiny.

Because a fresh clone cannot re-run the generator, the load-bearing guard is `TestShinyBaselineIntegrity` in `internal/pogodata/shinydex_test.go`, which runs on every `go test` and re-checks all of the above against the embedded file, including name-for-name equality with the stats feed.

### Auditing against the wiki source

`npm run check:fandom` (`scripts/check-shiny-dex-vs-fandom.mjs`) is the answer to "how do we avoid falling behind again". It compares our data against a live third source, Fandom's List of Shiny Pokemon, read through the MediaWiki API (`action=parse`), because the normal page URL returns 403 to anything that is not a browser and the rendered HTML is required: hundreds of entries resolve availability through template conditionals that the wikitext does not show. It checks two levels:

- **Species**: every row of the baseline against the page. The page is form level, roughly 1,400 entries for 1025 species, so a species counts as released if **any** of its forms is not grayed out.
- **Forms**: every entry in `ts/shared/regionalForms.ts`, matched to the page by image filename through an explicit key table (the visible name is useless, since every Vivillon row just reads "Vivillon"). A form with no entry in that table is reported as unmatched rather than skipped, and the one known gap in Fandom's own data (Vivillon Archipelago) is a documented note that turns back into a failure if Fandom ever fills it in.

It is deliberately **not** part of `npm run check`. That chain has to stay offline and deterministic, and a network fetch inside it would make an unrelated change fail whenever Fandom is slow or its markup shifts. Run this before a release, or when a trainer reports a missing shiny. Fandom is a third source and not gospel: confirm against Serebii and a dated announcement before changing anything, and use the admin tab for anything urgent.

### Shiny supplement (locally curated)

`internal/pogodata/fallback/shinies_supplement.json` is a small hand-maintained list of about 21 Pokemon (for example the Scorbunny and Sobble lines, the Honedge line, Mr. Rime, and Ursaluna) that the upstream feed missed. It is merged over the upstream shiny blob in memory before the baseline union, always wins on conflict, and survives every refresh. The disk cache keeps a pristine upstream mirror so the admin drift detection still works. It is bundled in the repository and never fetched over the network. The baseline has made it largely redundant, but it is kept because it is what the released set is checked against: neither a regeneration nor a refresh may drop a species it lists.

## pokemon-go-api (raid bosses and Max Battles)

Current raid bosses come from `https://pokemon-go-api.github.io/pokemon-go-api/api/raidboss.json` and Max Battles from `.../api/maxbattles.json`. The app regroups them under its own tier keys: raids use `1`, `3`, `5`, and `6` (Mega), with the shadow tiers folded into their numeric tier and a `Shadow ` prefix added to the name; Max Battles use tiers `1` to `3`. Each boss carries its image, types, shiny availability, and normal plus weather-boosted CP ranges.

Both endpoints refresh on a fixed schedule in Mountain Time (DST-aware), ten times a day: **12:01 AM, 2:24 AM, 4:48 AM, 7:12 AM, 9:36 AM, 12:01 PM, 2:24 PM, 4:48 PM, 7:12 PM, and 9:36 PM**. They are also fetched once at startup. The two slots that would land exactly on a rotation boundary are offset by a minute, which is why they read 12:01 rather than 12:00: rotations flip at midnight and noon Mountain, and fetching on the stroke races the publisher, which can still be serving the outgoing set.

**These endpoints carry no dates.** `raidboss.json` is a snapshot of whatever the LeekDuck raid page said when it was last built, with nothing in it to say when a rotation began or ends, so on its own it kept serving a finished rotation for days at a time. The served boss list is therefore **reconciled against the [events](Events) feed**, which does describe every 5 star, Mega and Shadow rotation with a real start and end: a boss whose window has closed is dropped, one whose window has opened is added and its card computed locally, and anything no rotation describes is passed through untouched. Max Battles are never governed by the schedule, because no feed carries timing for them; Tier 1 and Tier 3 are touched only when an event page names their bosses, and a boss that was live only on an event page's say so is held off the grid once that event ends. The boss's form id is read too, only so a costumed boss can be matched to the event page that names its costume; it is never served.

**Mega stats come from the same project**, at `.../api/pokedex/mega.json`, trimmed on arrival to a
name, a stat line, a typing and an image per Mega form (61 species, 67 forms, about 1 MB raw on
disk). They are fetched on the raid schedule rather than the six hour data refresh, because Mega base
stats change only when Niantic ships a new Mega: the point is to have them present when a rotation
flips, not to keep them fresh. Nothing else the app carries describes a Mega, and one cannot be
derived from its base species, so without this a Mega rotation the raid list had not caught up to
could not be shown at all.

The reconciled list is what powers the [Raids and Counters](Raids-and-Counters) page and what defines which bosses can be queued in the [Raid Finder](Raid-Finder), which is in early alpha. The rules, and why Megas are deliberately never computed locally, live in `internal/pogodata/raidschedule.go` and are described on the [Raids and Counters](Raids-and-Counters) page.

## ScrapedDuck and LeekDuck event details

The [Events](Events) page is driven by ScrapedDuck's `events.min.json`, a machine-readable export of LeekDuck's event calendar, fetched every 30 minutes (ScrapedDuck asks for at least 5 minutes between fetches, so this is comfortably polite).

For the event detail modal, the server scrapes each active event's LeekDuck page directly:

- Only `https` links on the `leekduck.com` host are ever fetched.
- Requests are spaced **1500 ms apart** and a fetch pass skips events that already ended.
- The page's main content block is extracted, navigation, ads, scripts, and the author box are stripped, links are absolutized and forced to `target="_blank" rel="noopener nofollow"`, and the result is sanitized with **bluemonday** (UGC policy plus `class` attributes, https-only URLs) before storage.
- A scraped page is kept for up to **12 hours** before re-fetching, cut to **3 hours** while its event is running or is due to open within a day. Those pages are the only source for a whole class of raid rotation, and a 12 hour cycle against a one day window leaves the site half a rotation stale. Failures keep the previous copy, and details for events that leave the feed are evicted.
- The whole detail cache persists to disk (`event_details.json` in the cache directory).

## PokeAPI

PokeAPI serves several roles. Species flavor text, genus lines, cries and per-form sprite lookups are still fetched by the browser on demand for [Shiny Tracking](Shiny-Tracking); official localized Pokemon names are fetched by the server every six hours.

**Pokemon sprites are proxied, not hotlinked.** Every sprite URL this server produces is served from `GET /api/pokemon-sprite/{file}`, with `shiny/` as a second route for the shiny directory. One server side function, `spriteURLSlug`, builds every one of those URLs, so this is a single decision rather than a convention each page has to remember, and it covers the whole website.

It does **not** yet cover the [companion app](Companion-App) end to end. The app derives some sprites on the device from a dex number against its own hardcoded upstream address, so its DPS, PvP, add-to-box and shiny dex detail screens still fetch from the origin directly. Everything the app is *handed* by this server is proxied; what it works out for itself is not, and closing that needs an app change.

Three reasons, in the order they matter:

- **A trainer's device no longer announces which Pokemon it is looking at.** Hotlinked art sent the dex number a trainer had just opened, from that trainer's own address, to a third party, on every card drawn. That is the same leak v0.1.7f and v0.1.8b closed for Pokedex text by moving it onto this server; the pictures were still doing it.
- **The art is cached for thirty days instead of five minutes.** Upstream serves these files with `max-age=300`, so a device revalidated art that has not changed since it was drawn, every five minutes, forever.
- **The dependency is visible.** If the upstream host rate limits or moves, that is one endpoint to look at rather than every image on the site failing at once with nothing logged.

Mechanically it is the costume proxy's shape: an allowlist, then memory, then disk, then the origin. The allowlist is load bearing, because without it the endpoint would fetch an attacker chosen path from the origin on demand. It accepts a bare id, or one of the hyphenated slugs the Unown and Vivillon tables actually produce, and nothing else: an open ended pattern would admit unlimited names, and every novel one costs a real request to the origin from this server's address plus a permanent entry in the miss cache. That cache is capped as well, so probing it cannot grow memory without bound. The disk tier lives under `CACHE_DIR/pokemon-sprites/`, which survives a deploy, so a release is not followed by a thousand refetches. A 404 from the origin is remembered for a day, since there genuinely are ids PokeAPI has no art for. Fetches are capped at eight in flight: the shiny dex is 1025 cards, and a cold cache would otherwise open a thousand sockets at once to the host every sprite depends on.

Two things are still fetched by the browser from third parties, and are not covered by this: the shiny modal's per form sprite, flavor text and cry lookups go to `pokeapi.co` directly, and raid boss artwork is served as an upstream URL from the pokemon-go-api asset repository.

The server also builds favorite-Pokemon sprite URLs through the same proxy for the [Trainer Directory](Trainer-Directory). `users.fav_sprite_url` is the one column that ever stored a sprite URL, so rows written before the proxy existed still hold a hotlink; they are rewritten onto the proxy when read and the rewrite is persisted, so they converge rather than being fixed on every page load.

Server-side, the official localized Pokemon names come from PokeAPI's `pokemon_species_names.csv` (the official species names from the main-series games). The server fetches it at startup and every 6 hours, keeps the French, German, Spanish, and Japanese rows, converts them to JSON keyed by dex number, and caches the result as `pokemon_names.json` in the cache directory. These names flow into the game data payload and localize Pokemon names across the frontend via the shared `pokeName()` helper.

## Open-Meteo (weather boost)

The weather boost feature resolves a user's saved city to coordinates with Open-Meteo's geocoding API (results cached indefinitely, since cities do not move), then reads the current WMO weather code and wind speed from the forecast API. The code is mapped to an in-game weather condition, with wind of 36 km/h or more overriding clear-sky conditions as Windy. Results are cached per city **until the next half-hour boundary**, matching when in-game weather changes. No API key is required. See [Accounts and Roles](Accounts-and-Roles) for the user-facing behavior.

## Trainer sprites

- **Pokemon Showdown**: the full trainer sprite library used for avatars (roughly 1,450 sprites across every generation group, Let's Go, Masters EX, and Pokemon GO, including Team GO Rocket and team leaders) is proxied through `GET /api/trainer-sprite/{slug}` so browsers never hit Showdown directly. Each sprite is fetched once, capped at 64 KB, cached in an in-process `sync.Map`, and served with `Cache-Control: public, max-age=2592000, immutable`. The avatar picker supports keyword search by type, role, gender, generation, region, and Pokemon GO faction.
- **Dreamstone Mysteries**: GBA-style trainer sprites from the open-source pokeemerald ROM hack Pokemon Dreamstone Mysteries are bundled in the repository under `static/sprites/dreamstone/` and served as ordinary static files.
- **pokeemerald-expansion (Rom Hacking Hideout)**: FRLG-style trainer sprites from the open-source pokeemerald-expansion ROM hack are bundled in the repository under `static/sprites/pex/` and served as ordinary static files.

## Costume assets (mined data)

Costume sprites and the list of which Pokemon can wear which costume come from mined Pokemon GO assets, not from PokeAPI. The build-time tool `cmd/synccostumes` (`make costumes`) reads the **PokeMiners/pogo_assets** tree, where the filename grammar itself is the data: the presence of a `pm{dex}.{code}.s.icon.png` file proves both that a species can wear a costume and that its shiny art exists. The **WatWowMap Game Master** supplies the pretty names and an `isCostume` flag, cross-checked against the mined assets to catch codes whose internal name is misleading. The tool writes `internal/costumes/catalog.json`, which is compiled into the binary; see [Building and Development](Building-and-Development) for the regeneration workflow and [Shiny Tracking](Shiny-Tracking) for how the catalog drives the picker.

That compiled catalog is now a floor rather than the whole truth. The server searches the same mined-asset tree hourly and writes what it finds into a runtime overlay merged over it, so a costume the game ships after a release becomes usable without one. The overlay lives beside the runtime costume labels, outside the binary, and an entry is dropped once a later `make costumes` folds its code into the compiled file. Each overlay entry pins its **own** asset commit, because art published after a release exists only at a newer commit than the compiled catalog points at; a costume that later gains another species keeps the original pin for the species it already had.

A third source joins the two above for this: **Dittobase**, which is the only place that knows what a costume is actually called. It is a suggestion and cross-check source and never an authority, our own labels always win, and nothing about codes or sprites depends on it. The one thing it does gate is **release**: its page also says whether a costume is in the game yet and when it lands, and a costume it calls unreleased is held back (shown grayed in the picker, not recordable) until that date passes, a later pass reads it as released, or an admin releases it. That signal is only ever trusted to turn a costume on, never off, and a costume Dittobase renames after we labeled it stays held until an admin confirms our label still fits. Names it supplies are cached to disk permanently and misses for a week, so the steady state costs nothing; release state is not cached, so each held costume's page is re-read every pass. A pass will not fetch more than a dozen pages to name or check costumes (the re-reads of the few held ones come on top), so a large event drop arrives over several passes rather than as a burst.

The `isCostume` flag has false negatives, and they are the expensive kind. The game does not always set it, and when it does not, the costume is invisible: Clone Pikachu has never carried the flag, and Friede's Goggles went unflagged for months with its artwork and its published name both sitting upstream the whole time. So an unflagged form is judged on two further signals rather than discarded. A costume changes the picture and nothing else, so a form that overrides typing, base stats, form changes or a Gigantamax move is a regional, Mega or battle form and is vetoed; measured across all 1506 forms in the masterfile, only two of the 98 flagged costumes trip that veto and both are flagged anyway. What survives is admitted only if a second source gives it a real name, as opposed to echoing its internal code back. A name that is only an echo means nobody has named it, which is equally true of a Vivillon wing pattern and of a costume released this morning, so that case is a question for an admin rather than an answer either way.

Reading that masterfile is its own package, `internal/masterfile`, because two callers must not disagree about it: `cmd/synccostumes` when it derives the catalog, and `internal/costumes` when the admin panel asks whether upstream has a costume that has not been synced yet. When the drift check carried its own cheaper rule (keep `.c` codes, discard every `.f` code) it could not see a single costume the game had shipped since roughly 2024, because they are all `.f`, and it reported "nothing new" every time. The package deliberately sits outside `internal/costumes`, which `go:embed`s `catalog.json`, so the tool that regenerates that file cannot be broken by the file being mid-write. The masterfile URL is unpinned, unlike the pinned asset CDN: it supplies names and flags only, so a bad fetch degrades a label instead of breaking a sprite, and an unreachable masterfile makes the admin check report how many codes it could not judge rather than turning red.

At runtime the sprite images are not hotlinked. Each is pulled from the mined-asset CDN exactly once by the proxy at `GET /api/costume-sprite/{file}`, cached, and re-served immutably (the origin URL is pinned to an asset commit), so browsing the shiny dex never sends a per-costume request to a third party.

## Caching and offline resilience

The app survives every source being down:

1. **Embedded fallback**: baseline JSON for the core PoGoAPI data sets is compiled into the binary from `internal/pogodata/fallback/`, so a fresh install boots with working data and no network at all. Shiny availability is not merely a fallback there: `shiny_baseline.json` is the primary source, and the network can only add to it.
2. **Disk cache**: every successful fetch is written to the cache directory (`CACHE_DIR`, default `./cache`); at startup anything on disk overlays the embedded fallback.
3. **Network**: background refreshers then overlay live data as it arrives. A failed refresh keeps the last good payload.

Public consumers read the same in-memory store through the endpoints in the [API Reference](API-Reference), which add a 5-minute browser cache on top.

## Attribution

hailsDotGO exists because of the people maintaining these projects: PoGoAPI, pokemon-go-api, ScrapedDuck, LeekDuck, PokeAPI, Open-Meteo, PokeMiners, WatWowMap, Pokemon Showdown, Pokemon Dreamstone Mysteries, and pokeemerald-expansion (Rom Hacking Hideout). The in-app credits page (https://pogo.hails.app/credits) carries the canonical attribution list, split by how each source is used. If you operate one of these sources and have concerns about how your data is used, please open an issue on the repository.
