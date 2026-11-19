# Database Guide

All persistent state lives in a single MySQL 8+ database using the utf8mb4 character set: accounts, sessions, shiny collections, trainer profiles, raid lobbies, trust events, awards, store purchases, translation edits, and site settings. This page walks through the schema area by area, explains how the comment-block migration system works, and covers backups. Game data (Pokemon stats, raids, events) is **not** in the database; it is fetched from upstream sources and cached on disk, see [Data-Sources](Data-Sources).

## Creating the database

`schema.sql` begins with `CREATE DATABASE IF NOT EXISTS hailsdotgo` (utf8mb4, `utf8mb4_unicode_ci`) and a `USE` statement, so a fresh setup is one command:

```bash
mysql -u your_db_user -p < schema.sql
```

`schema.sql` is the **complete current schema**, it already reflects every migration, so nothing else is needed for a fresh install. Point the app at it with `DB_HOST=localhost:3306`, `DB_NAME=hailsdotgo`, and your credentials (see [Configuration](Configuration)).

## How migrations work

There are two migration files:

- **`schema.sql`**: the full current schema for fresh installs. Run this once on a blank database; do not also run `migrate.sql` on the same fresh install (the `ALTER TABLE` statements would fail against tables that already have those columns).
- **`migrate.sql`**: numbered sections for upgrading an existing install. Each section is labeled (e.g., `-- 25. Translator applications`).

**Recommended: use the migrate tool.** Rather than tracking sections by hand, let `cmd/migrate` apply the right ones for you. It reads `migrate.sql`, records applied sections in a `schema_migrations` table, and runs only what is pending, tolerating sections you already applied manually:

```bash
go run ./cmd/migrate -from v0.1.7b   # first run: baseline at v0.1.7b (the supported floor), then apply the rest
go run ./cmd/migrate                 # every upgrade after that
go run ./cmd/migrate -status         # show applied vs pending
```

It reads the same `DB_HOST`/`DB_USER`/`DB_PASS`/`DB_NAME` env vars as the app, refuses to run on a fresh database (use `schema.sql` for those), and refuses an untracked database until you pass `-from <version>` so it never blasts every section at a partway-upgraded install. Fresh installs created from `schema.sql` already have a fully-recorded `schema_migrations` table.

**v0.1.7b is the migration baseline floor.** As of this release the `-from` flag only recognizes `v0.1.7b`; older version strings (`v0.1.6a` and earlier) are no longer accepted and will report `unknown version`. Migrations move forward from v0.1.7b only. If you are on a release older than v0.1.7b, do a fresh install from `schema.sql` (which seeds the full history through section 44) rather than trying to baseline in place. An install already tracked in `schema_migrations`, including the live site, is unaffected: it just runs `go run ./cmd/migrate` with no `-from` needed.

**Manual fallback.** You can still apply sections by hand: the `ALTER TABLE` statements are not idempotent, so run only the sections added since your last update, in order. The section headers carry dates where available.

### Migration history

| Section | Date | Description |
|---|---|---|
| 1-22 | (pre-2026) | Accounts, sessions, invites, shinies, site settings, store, tags, Raid Finder v2, trust events, awards |
| 23 | 2026 | `locales` table for translator-created languages |
| 24 | 2026-06-11 | `host_unfulfilled` event type added to `trust_events.event_type` enum |
| 25 | 2026-06-11 | `translator_applications` table |
| 26 | 2026-06-18 | `shinies_hidden TINYINT(1)` column on `users` |
| 27 | 2026-06-22 | `user_friends` and `user_blocks` tables |
| 28 | 2026-06-22 | `feedback_options` table + 10 seed phrases |
| 29 | 2026-06-22 | `user_feedback` table |
| 30 | 2026-06-22 | `user_pokemon_box` and `mobile_device_tokens` tables (mobile companion app) |
| 31 | 2026-06-23 | `costume` and `event_tag` columns on `user_shinies`; unique index rebuilt to include both |
| 32 | 2026-06-23 | `trainer_level` column on `users` |
| 33 | 2026-06-23 | Dropped unique constraint on `user_shinies` (replaced by a non-unique index) |
| 34 | 2026-06-23 | Renamed `user_friends` to `user_follows` |
| 35 | 2026-06-25 | `confirm_warned_30s` flag on `raid_lobby_members` |
| 36 | 2026-06-25 | `min_grant_rank TINYINT UNSIGNED` column on `awards` |
| 37 | 2026-06-26 | `sprite_locks` table: per-sprite rank access control (slug PK, min_rank, updated_at) |
| 38 | 2026-06-26 | `evolved_at DATETIME NULL` column on `user_shinies` |
| 39 | 2026-06-28 | Bug report system: `bug_reports`, `bug_report_messages`, `bug_report_participants`, `bug_report_labels` (7 seeded built-ins), `bug_report_label_map` |
| 40 | 2026-06-28 | Bug report triage: `priority`, `assignee_id`, `rating`, `rating_comment`, `rated_at` columns on `bug_reports`; `bug_report_macros` table |
| 41 | 2026-06-28 | Player reports: `type`, `reported_user_id`, `reason` columns on `bug_reports` (shared ticket tables) |
| 42 | 2026-07-03 | Transactional email: `email_verified_at` column on `users` (existing accounts grandfathered as verified); `email_tokens` table |
| 43 | 2026-07-05 | Regional form support in shiny collection: `region VARCHAR(16) NOT NULL DEFAULT ''` column on `user_shinies`, positioned after `form`. Kept separate from `form` so combinations like a Shadow Alolan catch stay representable |
| 44 | 2026-07-25 | Shiny dex availability overrides: `shiny_dex_overrides` table, holding only admin corrections to the embedded National Dex baseline (`(dex, region)` primary key, nullable `in_go` and `shiny_released`, `note`, `updated_by`, `updated_at`) |
| 45 | 2026-07-27 | Announced shiny release dates: `release_date` column on `shiny_dex_overrides`, so a species can be shown grayed with the day its shiny arrives and turn itself on when that day comes |
| 46 | 2026-08-05 | Nullable strike issuer: `user_strikes.issued_by` becomes nullable and `ON DELETE SET NULL`, so removing a moderator no longer deletes every strike they issued along with the moderation record of the trainers they disciplined |
| 47 | 2026-08-05 | Shadow and purified status on a boxed Pokemon: nullable `is_shadow` and `is_purified` columns on `user_pokemon_box`. Nullable because "not recorded" is a different statement from "not a shadow" |
| 48 | 2026-08-27 | Room for every language a translator applicant can list: `translator_applications.languages` widened to `VARCHAR(1000)`, since a 14 language answer overflowed the old 500 and turned the applicant away |
| 49 | 2026-08-27 | Event reminder subscriptions: `event_subscriptions` table |
| 50 | 2026-08-27 | Several reminders per event subscription: `event_subscription_reminders` table |
| 51 | 2026-08-30 | Where a boxed Pokemon came from: `provenance` enum column on `user_pokemon_box` (`manual`, `scan_web`, `scan_app`, `scan_app_attested`, `unknown`). Existing rows become `unknown` rather than `manual`, because those are different claims and only the first is true of them |
| 52 | 2026-08-31 | Raid boss history, as a star schema: `raid_boss_dim` and `raid_appearance_fact` tables |
| 53 | 2026-08-31 | Marking an account for deletion instead of removing it: `deleted_at` column on `users` plus an index on it. A timestamp means the account is gone as far as the site is concerned and the row is waiting to be purged |

A `schema_migrations` table (section PK, name, applied_at) tracks which sections have run; the migrate tool maintains it, and `schema.sql` seeds it for fresh installs.

Sections 27-29 should be applied together; they have no inter-dependencies beyond the `users` table. Section 26 may produce a harmless "Duplicate column name" error if you already applied it; the rest will complete cleanly.

### `migrate_tags.sql`

A standalone convenience script that creates the `tags` and `user_tags` tables (the same definitions as the tag migration block in `migrate.sql`) and seeds a `Dev` tag. It also contains a commented insert you can edit to assign that tag to your superadmin account.

## Tables by area

### Accounts, sessions, and invites

| Table | Purpose |
|---|---|
| `users` | Accounts: bcrypt password hash, role enum (`user`, `tester`, `moderator`, `admin`), pending_role (for invite-granted staff roles awaiting confirmation), plus many migration-added columns: trainer profile fields (trainer name/code, avatar, pronouns, city/region/country and a `location_display` privacy enum, favorite Pokemon), privacy flags (`shinies_hidden`), moderation flags (`disabled` with `disabled_reason`, `directory_hidden`, `raid_banned`), the deletion mark (`deleted_at`, `NULL` for a live account), permissions (`api_access`, `translator`), raid stats (`raid_xp`, `last_raid_at`, `rater_weight`, `trust_score`, `special_rank`), language preference, `email_verified_at` (soft email verification), and activity timestamps |
| `sessions` | Server-side session tokens with expiry; rows cascade on user delete |
| `invites` | Invite codes generated by admins: expiry, optional granted role, multi-use support (`max_uses`, `use_count`) |
| `email_tokens` | Email confirmation and password reset tokens: SHA-256 hash of the raw token (never the raw value), purpose enum (`verify`, `reset`), expiry, and single-use `used_at`; rows cascade on user delete |

Note that superadmin is **not** a role value in the database; it is matched by username against the `SUPERADMIN_USER` environment variable (see [Accounts-and-Roles](Accounts-and-Roles)).

Deleting an account does **not** remove its `users` row. It sets `deleted_at`, which is what takes the account off the site, and a daily sweep destroys rows whose mark is more than 90 days old. Two consequences matter if you are writing queries against this schema yourself:

- A marked account keeps its username and email until the purge runs, so the unique keys stay occupied and nobody can register under a former trainer's name while the window is open.
- Every read path has to test `deleted_at IS NULL` alongside `disabled = 0`, and nothing in SQL enforces that. A missed clause does not error, it renders a ghost, so a source level test pins the pair together across every user lookup in the codebase.

The purge is the only thing in the app that destroys a `users` row, and it reuses the same reference cleanup the old immediate delete did: those statements null columns that have no foreign key behind them and would otherwise point at an id that no longer exists. See the [Admin Guide](Admin-Guide) for the staff actions on top of it.

### Moderation

| Table | Purpose |
|---|---|
| `user_strikes` | Staff-issued strikes with reason and issuer. `issued_by` is nullable and `ON DELETE SET NULL` (migration 46), so deleting the staff account that issued a strike no longer deletes the strike itself; `issued_by_name` holds a snapshot of the issuer's username and is what the panel displays |

### Shinies

| Table | Purpose |
|---|---|
| `user_shinies` | One row per caught shiny per user: PoGoAPI name key, form (empty string for default variant), region (regional or alternate form code, or empty for the default variant: `alolan`, `galarian`, `hisuian`, `paldean`, the three Paldean Tauros breeds, the battle, fusion and crowned formes, and every Unown letter and Vivillon pattern, the authoritative list being `validRegions` in `internal/handlers/regional.go`), costume, event_tag, method, caught_at. `region` is stored separately from `form` so combinations like a Shadow Alolan catch stay representable. `evolved_at` is set when the user evolves the entry through the app (changes pokemon_id to the evolved form). Unique per (user, pokemon, form) via non-unique index (migration 33) |
| `shiny_dex_overrides` | Admin corrections to the embedded shiny dex baseline: `(dex, region)` primary key, nullable `in_go` and `shiny_released`, a 255-char `note`, `updated_by` (FK to `users(id)`, `ON DELETE SET NULL`) and an auto-updating `updated_at`. Only rows that actually differ from the baseline are stored (migration 44) |

The availability data itself is **not** in the database. The app embeds the full National Dex as `internal/pogodata/fallback/shiny_baseline.json`, carrying `in_go` and `shiny_released` for each of the 1025 species, and `shiny_dex_overrides` holds only the admin's corrections on top of it. That baseline is species level. Form availability is not in it, it lives in `ts/shared/regionalForms.ts` and `internal/handlers/regional.go`, and `shiny_dex_overrides` is the only form aware layer, which is why it is keyed `(dex, region)`. That keeps the table sparse and means a corrected baseline shipped in a later release takes effect rather than losing to a stale override nobody remembers setting.

Three rules follow from that design:

- `region` is keyed exactly the way `user_shinies.region` is: an empty string is the species row, any other value is a regional or alternate form row.
- `in_go` and `shiny_released` are NULLable, and NULL means "no opinion, use the baseline default". A row therefore states only what the admin actually changed.
- A row that matches the baseline default in every column is `DELETE`d rather than stored, the same way `sprite_locks` treats `min_rank` 0.

Rows are written from the admin panel's Shiny Dex tab, never by hand; see [API Reference](API-Reference) for the endpoints and [Admin Guide](Admin-Guide) for the workflow.

### Site settings

`site_settings` is a simple key/value table that drives runtime toggles. Seeded keys and defaults:

| Key | Default | Meaning |
|---|---|---|
| `registration_open` | `0` | Open self-registration (invites work regardless) |
| `page_raids_enabled` | `1` | Raids page on/off |
| `page_dps_enabled` | `1` | DPS calculator on/off |
| `page_pvp_enabled` | `1` | PvP IV ranker on/off |
| `page_events_enabled` | `1` | Events page on/off |
| `page_iv_enabled` | `1` | IV Calculator page on/off |
| `page_trainers_enabled` | `1` | Trainers page on/off |
| `page_shinies_enabled` | `1` | Personal shiny tracker on/off |
| `section_trainer_directory_enabled` | `1` | Directory section within Trainers |
| `section_raid_finder_enabled` | `1` | Raid Finder section within Trainers (early alpha) |
| `store_enabled` | `0` | Supporter store (seeded by the store migration) |
| `awards_community_grants_enabled` | `0` | Let non-staff users grant awards |
| `awards_grant_min_trust` | `50` | Trust score required to grant awards |
| `raid_custom_lobby_min_trust` | `50` | Trust score required for custom raid lobbies |

All page toggles are managed from the admin panel, see [Operations](Operations).

### Raid Finder v2 (current)

Introduced by the 2026-06-10 migration block; replaces the v1 browse-and-join board with per-boss matchmaking. The Raid Finder is in early alpha. See [Raid-Finder](Raid-Finder).

| Table | Purpose |
|---|---|
| `raid_lobbies` | Host lobbies: boss, tier, custom flag, member cap, state machine (`open`, `full`, `raiding`, `reported`, `cancelled`, `expired`), server-enforced deadlines |
| `raid_lobby_members` | Per-member state (`matched`, `confirmed`, `timed_out`, `left`, `removed`, `requeued`), confirm deadlines, attendance, host votes; `confirm_warned_30s` flag tracks whether the 30-second push warning has fired |
| `raid_queue` | One queue slot per user; millisecond `enqueued_at` is preserved on requeue so returned members re-enter at the front; stale heartbeats are evicted |

### Trust and awards

| Table | Purpose |
|---|---|
| `trust_events` | Source of truth for trust: commends, dislikes, timeouts, early leaves, raid successes, staff adjustments, each with raw delta, weight, and applied delta. `users.trust_score` caches the sum. A NULL actor means a system event |
| `awards` | Award catalog (slug, name, icon, color); five community awards are seeded |
| `award_grants` | Individual grants; the same award from different granters stacks, but one granter cannot repeat it for the same recipient |

See [Trust-and-Awards](Trust-and-Awards).

### Store and tags

| Table | Purpose |
|---|---|
| `store_items` | Donation catalog (the migration seeds Supporter Pack; the old Priority Pass is never offered or sold, and `schema.sql` no longer seeds it); price in cents, type (`one_time`, `monthly`, `bimonthly`), benefit key |
| `purchases` | PayPal orders with status lifecycle (`pending`, `completed`, `refunded`, `cancelled`) and expiry |
| `custom_tag_requests` | Supporter tag submissions with staff review status (including `revision`) |
| `tag_color_changes` | Rate-limit log for tag color changes |
| `tags`, `user_tags` | Colored label pills and their assignment to users |

See [Store](Store).

### Translations

| Table | Purpose |
|---|---|
| `translator_applications` | Translator program applications: target languages with proficiency levels, motivation text, optional experience and country, review status (`pending`, `reviewing`, `accepted`, `rejected`) |
| `translation_edits` | Pending locale changes submitted by translators: language, key, old and new text, review status |
| `locales` | Runtime locale registry for translator-created languages; `enabled` controls the public language switcher. `en` is implicit and never stored; `es`, `fr`, `de` are seeded enabled |

See [Translator-Workspace](Translator-Workspace).

### Social and feedback

| Table | Purpose |
|---|---|
| `user_follows` | Directional follow relationships: `(user_id, friend_id)` primary key; CASCADE on user delete; `user_id` sees raid notifications for `friend_id`. Renamed from `user_friends` in migration 34 |
| `user_blocks` | Block relationships: `(user_id, blocked_id)` primary key; blocking is enforced in the social API handlers and removes the follow in both directions |
| `feedback_options` | Staff-curated list of feedback phrases with `sentiment` (`positive`, `neutral`, `negative`), `sort_order`, and `enabled` flag; seeded with 10 Pokemon-themed phrases in migration 28 |
| `user_feedback` | One review per author--target pair; UNIQUE on `(author_id, target_id)`; updated via `ON DUPLICATE KEY`; CASCADE on user and option delete |

### Bug and player reports

The bug report system ([Bug Reports](Bug-Reports)) and player reports ([Player Reports](Player-Reports)) share these tables; a `type` column on `bug_reports` distinguishes `bug` from `player`.

| Table | Purpose |
|---|---|
| `bug_reports` | One row per report: `type` (`bug`/`player`), `reporter_id`, `reported_user_id` (player reports), `subject`, `reason` (player reports), `status` (`open`/`pending`/`resolved`/`closed`), `priority`, `assignee_id`, CSAT `rating`/`rating_comment`/`rated_at`, and `last_activity_at`. `reporter_email`/`anon_token` are reserved for future anonymous reporting |
| `bug_report_messages` | Threaded messages: `body`, `visibility` (`public`/`internal` staff-only notes), `is_system` flag; CASCADE on report delete |
| `bug_report_participants` | Who is on a report: `role` (`reporter`/`collaborator`/`staff`), `last_seen_at` (drives unread), `added_by` |
| `bug_report_labels` | Labels: `name`, `color`, `builtin` flag; seeded with 7 built-ins (Bug, Crash, UI, Feature Request, Question, Duplicate, Wontfix) |
| `bug_report_label_map` | Many-to-many report-to-label join |
| `bug_report_macros` | Staff canned responses: `title`, `body`, `created_by` |

### Raid boss history

`cache/raids.json` is overwritten on every refresh, so the day a rotation ended it was gone, and the events feed prunes a rotation a day or so after it finishes. Nothing could answer what was in tier 5 last week, or when a boss last ran. Section 52 records it as a star schema.

| Table | Purpose |
|---|---|
| `raid_boss_dim` | The dimension: one row per distinct boss, keyed naturally on `(species, form, tier, shadow)`, since the same species at tier 5 and as a Mega are different bosses with different stats and a Shadow is different again. Holds the expensive part (typing, CP ranges, sprite, shiny availability) resolved once on first sight, plus `first_seen_at`, `last_seen_at` and `appearance_count`. The last two are denormalized deliberately: they are the two questions asked most often about a boss, and answering either from the fact table alone is a scan. A type 1 slowly changing dimension, so a rebalance overwrites in place and moves `stats_updated_at` |
| `raid_appearance_fact` | The fact table: one narrow row per boss per rotation, carrying `window_start`, `window_end`, `event_id`, `source` and `recorded_at`, and nothing that could be reached by joining the dimension. `source` separates a boss the raid feed published (`upstream`) from a card this app built from the rotation schedule because the feed had not listed it yet (`events`). Unique on `(boss_id, window_start)`, which is load bearing rather than defensive: the served list is rebuilt on a short ticker, so the same rotation is offered for recording many times over its run |

Retention is **indefinite, on purpose**. The dimension is small and permanent, and the fact table grows at roughly one row per boss per rotation, a few thousand rows a year. Do not add a cleanup job without first deciding that the history is not wanted.

See [Raids and Counters](Raids-and-Counters) for how the served list is built.

### Trainer avatar locks

| Table | Purpose |
|---|---|
| `sprite_locks` | Per-sprite access control: `slug` (PK) maps to `min_rank` (0=unlocked, 1=Trusted+, 2=Content Creator+, 4=Tester+, 5=Moderator+, 100=Admin only). Professor sprites (label starts with "Prof.") are hard-locked to rank 1 in application code regardless of this table's contents |

### Mobile companion app

| Table | Purpose |
|---|---|
| `user_pokemon_box` | Per-user Pokémon storage: Pokémon name, form, CP, level, IV values (nullable for ambiguous spreads), full `iv_candidates` JSON blob, optional caught date and 160-char note, nullable `is_shadow` / `is_purified` (section 47, nullable because "not recorded" is not the same claim as "not a shadow"), and `provenance` (section 51), which records how the row arrived and is derived server side from the route the write came in on rather than copied from the request. Capped at 9000 rows per user by the application layer |
| `mobile_device_tokens` | FCM (Android) and APNs (iOS) push token registry: `platform`, `push_token` (unique), optional `device_name`. Replaced on re-register via UPSERT so one token is always current per device. A row is deleted when a send is told the token is gone (FCM `UNREGISTERED`, APNs `Unregistered` or `BadDeviceToken`), since a reinstall cannot clean up its old token itself |
| `event_subscriptions` | One row per trainer per event they have belled: `event_id`, `lead_minutes`, IANA `timezone`, and the resolved `starts_at` / `remind_at` instants, plus `reminded_at` and `started_at_sent` flag columns so each push goes out once. Unique on `(user_id, event_id)`, so the PUT that creates one and the PUT that changes its lead time are the same call. There is deliberately **no foreign key on `event_id`**: the events feed is an in-memory blob, not a table, so a background reconcile cancels rows whose event has left the feed. `event_start` holds the feed's own start reading parsed as UTC, which is what tells a rescheduled event apart from a different occurrence reusing the same slug |
| `event_subscription_reminders` | One row per reminder on a subscription, since a trainer can ask for a day's warning **and** a thirty minute one. Carries `lead_minutes`, the resolved `remind_at`, and the `reminded_at` flag. That flag lives here rather than on the parent for a reason: on the parent, the first push of the evening marks the whole subscription sent and silently eats the rest. Unique on `(subscription_id, lead_minutes)`, which makes the upsert idempotent and stops a repeated lead time becoming two identical pushes. The parent's own `lead_minutes` / `remind_at` / `reminded_at` are now a legacy mirror of the first reminder, kept for older app builds and read by nothing on the server |

See [IV Calculator](IV-Calculator) for how the box is used and [API Reference](API-Reference) for the mobile API endpoints.

### Legacy Raid Finder v1 (kept for history)

`raid_posts`, `raid_joins`, and `raid_ratings` belong to the retired v1 post board. v2 stops writing to them but they are intentionally kept so history survives; the schema notes you can drop them manually once v2 has been stable for a release. `raid_leave_log` and `raid_join_cooldowns` are still actively used by v2.

## Backups

The database is the only thing you cannot regenerate. A simple nightly dump covers it:

```bash
mysqldump -u your_db_user -p --single-transaction hailsdotgo > hailsdotgo-$(date +%F).sql
```

Also back up the **`locales/` overlay directory** on the server (default `LOCALES_DIR`): it holds approved translation overrides that live outside both the binary and the database, plus their timestamped backups. Losing it silently reverts community translations to whatever is embedded in the binary.

Do not bother backing up:

- `cache/` (`CACHE_DIR`): fetched game data and scraped event pages; regenerated automatically, with embedded snapshots covering a cold start
- The binary, templates, and static files: rebuilt from the repo on every deploy

See [Operations](Operations) for the wider day-2 picture.
