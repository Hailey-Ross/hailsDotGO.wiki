# API Reference

FlexDex exposes a read-only JSON API for the game data it aggregates, a set of session-authenticated endpoints used by the site frontend, and a private API tier for trusted consumers. This page documents the endpoints, rate limits, and authentication rules. A live, always-current version of the public and private API tables is on the site itself: open https://pogo.hails.app/credits and switch to the **API** tab.

All endpoints are relative to the site root (for the production instance, `https://pogo.hails.app`). Errors are returned as JSON objects of the form `{"error": "message"}` with an appropriate HTTP status.

## Public data endpoints

No authentication required. Responses carry an `ETag` and `Cache-Control: no-cache`, which means revalidate rather than do not store: send the tag back as `If-None-Match` and an unchanged blob answers `304` with no body. The tag is a hash of the response bytes, so it changes exactly when the data does.

This replaced a five minute `max-age`, which put a five minute floor under how fresh a raid list could be for a client that had already fetched one. A polling consumer should send the tag back rather than sleeping between requests: a `304` is a few hundred bytes and does not count meaningfully against the bandwidth cap below.

| Endpoint | Method | Returns | Rate limit (per IP) |
|---|---|---|---|
| `/api/data` | GET | Combined bundle: Pokemon stats, moves, raids, Max Battles, shinies, shadow list, type chart, CP multipliers, types, localized names | 30 per 2 minutes |
| `/api/raids` | GET | Current raid bosses grouped by tier (`"1"`, `"3"`, `"5"`, `"6"` for Mega; Shadow bosses fold into their tier with a `Shadow ` name prefix; a costumed boss carries its event page name, such as `Charizard wearing Friede's goggles`, so find the species inside the name rather than expecting a bare species) | 30 per 2 minutes |
| `/api/maxbattles` | GET | Current Max Battle bosses grouped by tier (`"1"`, `"2"`, `"3"`) | 30 per 2 minutes |
| `/api/events` | GET | Current and upcoming events (ScrapedDuck feed) | 60 per 2 minutes |
| `/api/events/{id}` | GET | Sanitized HTML detail for one event; `id` must match `^[a-z0-9-]{1,128}$` | 60 per 2 minutes |
| `/api/pokemon` | GET | Pokemon base stats | 30 per 2 minutes |
| `/api/moves` | GET | `{"fast": [...], "charged": [...]}` move data | 30 per 2 minutes |

The combined bundle carries two optional keys alongside the long-standing `shinies` map (`/api/data`, `/api/app/data`, `/api/private/data`, and `/api/mobile/v1/data` all serve the same blob):

- `shinyDex`: the full National Dex keyed by Pokedex number as a string, exactly the way `shinies` is keyed, each entry `{id, name, in_go, shiny_released}`. `shinies` stays the released-only view, so this is the superset that also carries species whose shiny is not catchable yet.
- `regionalShinyOverrides`: admin corrections for regional and alternate forms, a species name to region tag to `shiny_released` map.

Both keys are omitted entirely when no baseline is embedded and `regionalShinyOverrides` is omitted when no form override exists, so a client must degrade to `shinies` alone rather than render an empty page.

### Bandwidth cap

On top of the request limits, the public data endpoints share a per-IP bandwidth budget: **25 MB per rolling 5-minute window**, counted across all of the endpoints above. It counts the bytes that actually travel: a client that sends `Accept-Encoding: gzip` is charged the compressed size (the combined bundle is about 125 KB compressed against about 860 KB uncompressed), so asking for compression stretches the budget about sevenfold. Exceeding it blocks the IP from these endpoints for **10 minutes** and returns `429` with `{"error":"bandwidth limit exceeded, try again later"}`. Logged-in site users are unaffected because the frontend uses the session endpoint below.

Where the data comes from and how often it refreshes is documented in [Data Sources](Data-Sources).

## Authenticated endpoints (session cookie)

These are the endpoints the site frontend uses. Authentication is the `hgo_session` cookie; there are no API keys. Mutating requests from a browser must also send the CSRF token in the `X-CSRF-Token` header (the token is rendered into every page; gorilla/csrf pairs it with the `_pogo_csrf` cookie). The PayPal webhook is the only CSRF-exempt route.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/app/data` | GET | Same payload as `/api/data`, but session-authenticated and not subject to the public rate limits |
| `/api/weather` | GET | Current in-game weather and boosted types for the user's saved location (see [Accounts and Roles](Accounts-and-Roles)) |
| `/api/shinies` | GET | The user's shiny collection |
| `/api/shinies` | POST | Add a shiny |
| `/api/shinies/{id}` | PUT | Update a shiny entry |
| `/api/shinies/{id}` | DELETE | Remove a shiny entry |
| `/api/shinies/{id}/evolve` | POST | Evolve a caught shiny: changes its pokemon_id to the target form and stamps evolved_at; body `{"into": "PokemonName"}`, plus an optional target `region` so regional evolution lines stay consistent |

The shiny write endpoints (POST, PUT, and the public `GET /api/shinies/of/{username}` reader) carry a `region` field alongside the entry. The POST body fields are `pokemon_id`, `form`, `region`, `method`, `costume`, `event_tag`, and an optional `caught_at` date (`YYYY-MM-DD`). `region` is one of the four geographic forms (`alolan`, `galarian`, `hisuian`, `paldean`), one of the battle formes that reuse the same field (`therian`, `origin`, `attack`, `defense`, `speed`, `sky`), a Vivillon pattern code or Unown letter code for those species, or empty for the original form; any unrecognized value is rejected. It is kept separate from `form` so a regional or battle forme variant and a status such as Shadow can coexist on one entry. `caught_at` is accepted on both POST and PUT, validated to fall between Pokemon GO's launch (2016-07-06) and tomorrow; omitting it on an update leaves the stored date unchanged.

**`pokemon_id` is a species NAME, and it may be sent in any language the site carries names for.** German, Spanish, French and Japanese are all accepted and folded back to the canonical English spelling before the row is written, so a catch added as `Glurak` or `リザードン` is stored as `Charizard`. Matching ignores case, accents and punctuation, so `Flabebe` and `Flabébé` are the same species. The column always holds English, because `pokemon_id` is the key the shiny dex joins a catch to its card on.

A species that resolves to nothing is **refused rather than stored**, and the status is deliberate: it answers **422**, not 400. A stored name that matches no species renders no sprite and never counts toward the dex, with no way to repair it, which is why the write refuses. The app's offline queue reads a 400 as a malformed request that no later attempt will fix and drops the catch on the first try, while it retries any other answered status with backoff. The realistic cause of this refusal is drift between the species table the app ships and the one the server last refreshed, and a retry does fix that, so the catch has to survive it. A genuinely malformed body still answers 400: an empty species, an unrecognized `region`, a `client_token` that fails its grammar, or a `form`, `costume`, `event_tag` or `method` longer than its column.

The POST also accepts an optional `client_token`, which makes an add safe to RETRY: a client that never received an answer can resend the same request without risking a duplicate row. It is a token the client mints per request (a UUID, matching `^[A-Za-z0-9._:-]{8,64}$`) and is unique per user forever. A second add carrying a token that user already spent inserts nothing and answers 200 with the id the first one produced, so a first delivery and a retry are indistinguishable and a queue only has to ask whether the call succeeded. The dedupe is on the token and never on the entry's own fields, because two of the same shiny caught on one day are a genuine pair of rows. The site itself does not send one; it exists for the companion app's offline queue. Evolve is not covered and is not safe to retry.

### Social and feedback endpoints

See [Social Features](Social-Features) for the full behavioral description.

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/social/{username}` | GET | session | Relationship state: `{is_self, is_friend, is_blocked, they_blocked_you}` |
| `/api/social/{username}/friend` | POST | session + CSRF | Add `{username}` as a friend |
| `/api/social/{username}/friend` | DELETE | session + CSRF | Remove friend |
| `/api/social/{username}/block` | POST | session + CSRF | Block `{username}`; removes friendship in both directions |
| `/api/social/{username}/block` | DELETE | session + CSRF | Unblock |
| `/api/notifications` | GET | session | Active raids (`open`, `full`, `raiding`) hosted by the caller's friends; used by the 🔔 badge poller and the `/notifications` page |
| `/api/feedback/{username}` | GET | none | All feedback entries for `{username}` (public) |
| `/api/feedback/{username}` | POST | session + CSRF | Submit or update your feedback; body `{"option_id": N}` |
| `/api/feedback/entry/{id}` | DELETE | session + CSRF | Delete your own feedback entry |
| `/api/users/search?q=` | GET | session | Search trainers by username or trainer name; returns `[{username, trainer_name}]` |

Admin-only feedback option management (Admin role required):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/admin/feedback-options` | GET | List all feedback options |
| `/api/admin/feedback-options` | POST | Create a new option |
| `/api/admin/feedback-options/{id}` | PUT | Update label, sentiment, sort order, or enabled state |
| `/api/admin/feedback-options/{id}` | DELETE | Delete an option |

Admin-only sprite lock management (Admin role required):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/admin/sprite-locks` | GET | List all trainer sprites with slug, label, group, and current min_rank |
| `/api/admin/sprite-lock/{slug}` | POST | Set min_rank for a sprite; body `{"min_rank": N}` where N is one of {0, 1, 2, 4, 5, 100}. Returns 400 if the sprite is a professor (auto-locked server-side) |
| `/api/admin/sprite-lock/{slug}` | DELETE | Remove the lock row, returning the sprite to rank 0 (unlocked) |

Admin-only costume management (Admin role required). See the [Admin Guide](Admin-Guide) Costumes tab for the workflow:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/admin/costumes/name` | POST | Give an unlabeled costume code a display label; lands in a server-side overlay so it is live in the picker immediately (add-only, cannot rename) |
| `/api/admin/costumes/name` | DELETE | Remove a label (un-name), refused when any saved `user_shinies` row uses that label |
| `/api/admin/costumes/hide` | POST | Dismiss a code the game flags as a costume but no trainer would record (e.g. the Gimmighoul coins) |
| `/admin/check-costumes` | POST | Read-only drift check: reports mined-asset costume codes not yet in the compiled catalog and the asset commit it was built from. Rate limited 5 per minute |

The admin costume endpoints also cover the review queue verdicts and the Coming soon actions (release a held costume, confirm a name after an upstream rename); those are described in prose only, in the [Admin Guide](Admin-Guide). Every list field in their JSON answers is always an array, never `null`, including when it is empty.

The costumed sprites those labels resolve to are served by a public proxy:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/costume-sprite/{file}` | GET | Serves a shiny costume sprite from the app's own origin (pulled from the mined-asset CDN once, cached, served immutably). Only filenames the catalog can produce are allowed |

Admin-only shiny dex availability (Admin role required): which species are in Pokemon GO and which have a shiny released. These write corrections on top of the embedded National Dex baseline, so a shiny release is a checkbox rather than a deploy. See the [Admin Guide](Admin-Guide) Shiny Dex tab and [Database Guide](Database-Guide) for the storage model:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/admin/shiny-dex` | GET | Every species and every regional form with its effective flags, the baseline defaults behind them, and who overrode what. Returns `{"species": [...], "regional": [...]}`. Species rows carry `dex`, `name`, `gen`, the effective `in_go` and `shiny_released`, their `default_*` values, `upstream_shiny` and `overridden`; regional rows carry `dex`, `name`, `region`, `sprite_url`, `shiny_released`, `default_shiny_released` and `overridden`. Both add `note`, `updated_by` and `updated_at` where an override exists, so the panel can answer "why is this on?" without a second request. Answers 500 if migration 44 has not run |
| `/api/admin/shiny-dex/{dex}` | PUT | Set the flags for one species or one regional form; body `{"region": "", "in_go": true, "shiny_released": true, "note": "..."}`. Returns `{"ok": true, "overridden": bool}` |
| `/api/admin/shiny-dex/{dex}` | DELETE | Reset the row back to the baseline default by dropping the override; the row is selected with `?region=` (omit it for the species row) |
| `/api/admin/shiny-dex/bulk` | POST | Set many rows at once, for multi-select and "accept all suggestions"; body `{"items": [{"dex": N, "region": "", "in_go": bool, "shiny_released": bool, "note": "..."}]}`, capped at 200 items. Returns `{"ok": true, "applied": N, "errors": [...]}`, so a partially valid batch still applies the rows it can |

Semantics shared by all three write endpoints:

- `region` is empty for the species row, or one of the regional and alternate form codes `/api/shinies` accepts (`alolan`, `galarian`, `therian`, and friends).

Semantics of PUT and bulk specifically (DELETE takes no body and validates only that the path parameter is a number, so resetting a row that has no override, or naming a form the species does not have, is a no op that still answers 200):

- `in_go` and `shiny_released` are nullable. Omitting one, or sending `null`, leaves that column's default in place. A `null` `note` leaves the stored note alone, which is what the row editor sends when only a checkbox moved; a string replaces it (255 chars max).
- `in_go` cannot be set on a regional form (400): the game either has the form or it does not, and that is the species' business. `shiny_released: true` together with `in_go: false` is also rejected (400).
- An unknown Pokedex number, or a regional form the species does not have, returns 404.
- Writes store only what differs. A request whose result matches the effective default in every column deletes the row instead of storing it, so a corrected baseline shipped later takes over.
- Every write reloads the in-memory override set and recomputes the served data blobs, so `shinyDex` and `regionalShinyOverrides` are current on the next data fetch without a restart.

### Bug and player report endpoints

Reporter and participant facing (writes also require CSRF). See [Bug Reports](Bug-Reports) and [Player Reports](Player-Reports).

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/bug-reports` | POST | session | File a bug report; body `{subject, body}`. Rate limited 6 per minute |
| `/api/bug-reports` | GET | session | List the reports the caller participates in |
| `/api/bug-reports/{id}` | GET | session | Full thread (internal notes only for staff) |
| `/api/bug-reports/{id}/messages` | POST | session | Reply; staff may set `visibility:"internal"` |
| `/api/bug-reports/{id}/invite` | POST | session | Invite a collaborator (reporter and collaborators up to 4; staff unlimited) |
| `/api/bug-reports/{id}/status` | POST | session | Reporter resolve/reopen (staff get the full set) |
| `/api/bug-reports/{id}/rating` | POST | session | Reporter CSAT `{rating:"good"|"bad", comment}`, editable for 7 days |
| `/api/player-reports` | POST | session | File a player report; body `{username, reason, details}`. Rate limited 6 per minute |

Staff and admin management (Moderator role unless noted):

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/admin/bug-reports` | GET | mod | List all reports; filters `status`, `label`, `assignee=me|<id>`, `q`, `type`; sort `recent|status|opener|awaiting|priority` |
| `/api/admin/staff` | GET | mod | Active staff list (assignee dropdown and filter) |
| `/api/admin/bug-reports/{id}/status` | POST | mod | Set status |
| `/api/admin/bug-reports/{id}/priority` | POST | mod | Set priority (`low|normal|high|urgent`) |
| `/api/admin/bug-reports/{id}/assign` | POST | mod | Assign to a staff member (empty username unassigns) |
| `/api/admin/bug-reports/{id}/labels` | POST | mod | Attach a label `{label_id}` |
| `/api/admin/bug-reports/{id}/labels/{labelId}` | DELETE | mod | Detach a label |
| `/api/admin/bug-reports/{id}/actioned` | POST | mod | Close a player report as actioned and thank the reporter |
| `/api/admin/bug-report-labels` | GET | mod | List labels |
| `/api/admin/bug-report-labels` | POST | admin | Create a custom label |
| `/api/admin/bug-report-labels/{id}` | PUT / DELETE | admin | Update or delete a label (built-ins cannot be deleted) |
| `/api/admin/bug-report-macros` | GET | mod | List canned responses |
| `/api/admin/bug-report-macros` | POST | admin | Create a canned response |
| `/api/admin/bug-report-macros/{id}` | PUT / DELETE | admin | Update or delete a canned response |

### Raid Finder endpoints

The Raid Finder is in early alpha. The full lobby lifecycle behind these is described in [Raid Finder](Raid-Finder).

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/raid/overview` | GET | none | Public overview: per-boss open lobby and queue counts plus open custom lobbies (slow poll) |
| `/api/raid/state` | GET | session | The caller's full raid state: queue position, lobby, deadlines, feedback owed (fast poll; doubles as the queue heartbeat) |
| `/api/raid/queue` | POST | session | Join the matchmaking queue for a boss |
| `/api/raid/queue` | DELETE | session | Leave the queue |
| `/api/raid/lobbies` | POST | session | Create a lobby (host) |
| `/api/raid/lobbies/{id}` | DELETE | session | Cancel a lobby (host or staff) |
| `/api/raid/lobbies/{id}/confirm` | POST | session | Member confirms within the confirm window |
| `/api/raid/lobbies/{id}/leave` | POST | session | Member leaves the lobby |
| `/api/raid/lobbies/{id}/kick` | POST | session | Host or staff removes a member |
| `/api/raid/lobbies/{id}/invited` | POST | session | Host confirms in-game invites were sent |
| `/api/raid/lobbies/{id}/report` | POST | session | Host's post-raid attendance report |
| `/api/raid/lobbies/{id}/feedback` | POST | session | Member's post-raid feedback (raid success, commend or dislike) |

### Awards endpoints

See [Trust and Awards](Trust-and-Awards) for granting rules.

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/awards` | GET | none | Active award catalog |
| `/api/awards/of/{username}` | GET | none | Awards a user has received |
| `/api/awards/{id}/grant` | POST | session | Grant an award by username (staff always; community granting behind a feature flag plus a minimum trust score) |
| `/api/shinies/of/{username}` | GET | none | A user's public shiny collection; includes `sprite_url` (shiny variant, pre-resolved). Returns `[]` when the user does not exist, has a private profile, or has enabled **Hide shiny collection** in Settings |

### IV Calculator endpoints

See [IV Calculator](IV-Calculator) for the user-facing description.

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/iv/calculate` | POST | none | Enumerate all matching IV spreads. Body: `{pokemon_name, cp, hp, dust_cost, trainer_level, top_stat, appraisal_bars}`. Returns `{candidates, count, definitive, pokemon}` |
| `/api/iv/ocr` | POST | session | Upload a screenshot (multipart `image` field, JPEG/PNG) and receive the same response shape as `/api/iv/calculate` after OCR extraction. Rate-limited to 10 per minute per IP |
| `/api/iv/pokemon` | GET | session | Paginated Pokémon box: `?limit=N&offset=N`. Returns `{pokemon: [...], total}` |

The OCR response carries several extra fields on top of the shared calculate shape:

- `arc_level`: the level read from the level arc (when the arc scan succeeds, `cp_source` is reported as `arc-level`).
- `best_buddy_assumed`: set when the CP was interpreted as a best-buddy boosted value.
- `arc_rescue`: set when the arc reading rescued a spread the CP alone could not pin down.
- `iv_summary`: the min and max IV percent across the returned candidates.
- `truncated_from`: present when the candidate list was capped, giving the pre-cap count.
- `species_candidates`: present when the species is ambiguous, listing the plausible matches.
- `name_source`: how the species was identified, now including `candy` (read from the candy line, for nicknamed Pokemon) and `fulltext`.
| `/api/iv/pokemon` | POST | session + CSRF | Save a Pokémon to the box. Returns HTTP 409 when the 3000-entry limit is reached |
| `/api/iv/pokemon/{id}` | DELETE | session + CSRF | Remove a box entry by ID |

## Private API

There is a private tier that mirrors every public data endpoint above **without** the public rate limits and bandwidth cap, and adds a trigger that forces an immediate background re-fetch of the upstream data (globally limited, across all callers, so it cannot be used as a poll).

Access is the `api_access` account flag, which only the superadmin can grant. Requests authenticate with the same session cookie as the rest of the site; there are no API keys.

The routes themselves are not published here. If you are building against an instance and want the private tier, ask the operator: access is granted per person, and the paths come with it.

## Mobile API (`/api/mobile/v1`)

The mobile companion app uses a versioned prefix so the routes remain stable as the main web API evolves. All `/api/mobile/v1/*` routes are CSRF-exempt (mobile clients cannot set `_pogo_csrf` cookies). Authentication uses Bearer tokens:

```
Authorization: Bearer <session_token>
```

The session token is the same value used by the web cookie (`hgo_session`); it is returned by `/api/mobile/v1/auth/login` and remains valid until the user logs out or the token expires (30-day rolling TTL). There is **no refresh flow**: a client that gets a `401` has to sign in again.

The authenticated mobile tree carries a baseline of **120 requests per minute per IP**, shared across every endpoint in it. Individual routes tighten that where it matters, such as the 6 per minute on reports and the per-account limit on `/iv/scan`; none loosen it. A client that queues work in the background should pace itself well inside that figure rather than draining a queue as fast as it can.

Two `429` shapes exist and a client should tell them apart. The public bandwidth cap answers a JSON envelope and blocks the IP for 30 minutes; a per-route request limit answers `text/plain`. Sniffing whether the body starts with `{` is enough. Errors carry a machine-readable `code` alongside `error` where a rejection belongs to a specific field, so a client can attach it to the right input instead of showing a sentence.

Every request from the app carries an **`X-HDG-Client`** header naming the platform and build, which is what distinguishes an app request from a browser one in a log. It is read from the installed package at runtime rather than from a compile-time constant, so it cannot go stale against the manifest.

### Authentication

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/auth/login` | POST | none | Exchange `{username, password}` for a session token. Rate-limited to 5 per minute per IP. Returns `{token, user}` |
| `/api/mobile/v1/auth/session` | DELETE | Bearer | Log out and invalidate the token |
| `/api/mobile/v1/account/delete` | POST | Bearer | Delete your own account. Body `{"password"}`. 200 `{"ok":true,"purge_after":"<RFC 3339>"}`; 403 `code` `wrong_password` or `not_allowed`; 429 `code` `slow_down` (5 a minute per IP). Signing in again within 90 days cancels it, and the login answer then carries `"deletion_cancelled": true` |
| `/api/mobile/v1/auth/me` | GET | Bearer | Current user profile including trainer_level |
| `/api/mobile/v1/profile` | PUT | Bearer | Update trainer name, code, level, avatar, pronouns, location fields |

### Push notifications

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/push/token` | POST | Bearer | Register a device push token. Body: `{token, platform, device_name}` where `platform` is `"android"` or `"ios"` |
| `/api/mobile/v1/push/token` | DELETE | Bearer | Unregister the device push token |

Push notifications are sent by the server for raid events (match found, host kicked you, lobby cancelled, 30-second confirm warning), for event reminders, for bug and player report activity, and for staff alerts. Android uses FCM; iOS uses APNs. Both are silently disabled when the required environment variables are absent. See [Configuration](Configuration) for the env var names.

Every Android push carries a `data.type` the app switches on. Raid types are unchanged; event reminders add `event_reminder` and `event_starting`, both with `data.event_id`, and both are sent with an explicit `android.notification.channel_id` of `events`. That block is set only for these two and the staff alerts below: the app's manifest pins FCM's default channel to raids, so naming a channel on every push would move raid alerts onto the wrong one.

Bug and player report pushes carry `data.report_id` and one of these types: `report_new_bug`, `report_new_player`, `report_reopened`, `report_assigned` and `report_reply_staff` go to staff only and are sent with `channel_id` `admin`, as is the admin `costume_review` alert (with `data.code` and `data.count`); `report_reply`, `report_invited` and `report_actioned` go to report participants, an invitee, or the thanked reporter, and name no channel. The two reply types are deliberate: participants and the staff radar copy get the same text but land on different channels.

A token FCM answers with `UNREGISTERED` (a 404 whose body carries that error code), or one APNs calls `Unregistered` or `BadDeviceToken`, is deleted once that send finishes, so a reinstalled app just registers its new token; any other failure, including a bare 404, leaves the row alone.

### Event reminders

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/events/subscriptions` | GET | Bearer | The caller's reminders, as an array (`[]` when there are none, never `null`) |
| `/api/mobile/v1/events/subscriptions/{eventId}` | PUT | Bearer | Upsert one and **replace** its set of reminders. Body `{lead_minutes, timezone}`; returns the stored subscription |
| `/api/mobile/v1/events/subscriptions/{eventId}` | DELETE | Bearer | Remove one, reminders and all. Always 204, whether or not a row existed |

A subscription carries a **set** of reminders, not one: a day ahead to plan around and thirty minutes ahead to stop what you are doing are different requests about the same event.

```json
{
  "event_id": "raidhour20260902",
  "reminders": [
    {"lead_minutes": 1440, "remind_at": "2026-09-01T17:00:00Z"},
    {"lead_minutes": 30,   "remind_at": "2026-09-02T16:30:00Z"}
  ],
  "timezone": "Europe/London",
  "starts_at": "2026-09-02T17:00:00Z",

  "lead_minutes": 1440,
  "remind_at": "2026-09-01T17:00:00Z"
}
```

`reminders` is ordered **longest lead first**, which is also chronological, so the head is the one that arrives next. The top-level `lead_minutes` and `remind_at` repeat that first entry and exist only for app builds that predate the array; nothing newer reads them and they come out once those installs are gone.

`remind_at` and `starts_at` are the absolute instants the **server** resolved, returned for display only; the app schedules nothing itself. A reminder's `remind_at` is `null` when its `lead_minutes` is 0, which means "no advance warning, just tell me when it starts".

On the way in, `lead_minutes` accepts **either a bare int or an array of them**, and the two are the same request: `30` and `[30]` store identically. The set is de-duplicated and range checked per entry, capped at **5** (400 past it), and an empty array is a **400** rather than an unsubscribe, since clearing every reminder is what `DELETE` is for. The write replaces the whole set in one transaction, so a reminder the trainer removed does not survive as a merge artifact.

`timezone` is an IANA id and is required on every write, because nothing in the schema records a trainer's zone and most of the events feed carries a floating wall clock: a Spotlight Hour is 6pm wherever the trainer is standing. An unknown or unusable zone is a **400** rather than a fall back to the server's own, and the app re-sends every subscription when the device moves. GO Battle League rotations carry a real instant instead and ignore the zone.

Each entry is range checked from 0 to 10080 rather than enumerated, so the app can add a step to its picker without a server release. `{eventId}` is validated against the same pattern the ICS exporter uses, underscores included, so GO Battle League ids are accepted.

The list is never served with a shared cache header, and PUT answers **404** for an event that is not in the current feed.

Subscriptions are re-resolved after every events feed refresh (every 30 minutes, plus at boot): a start that upstream moves takes every reminder on it with it, and an event that leaves the feed loses its subscriptions. Each reminder fires independently, so one arriving never suppresses another; the at-start notification is per subscription and fires once however many reminders hang off it. An upstream time change can therefore be up to half an hour stale, which matters only for the shortest lead times.

### Game data aliases

Stable versioned mirrors of the public data endpoints, same responses, same cache headers, no rate limits for authenticated clients.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/mobile/v1/pokemon` | GET | Pokémon base stats |
| `/api/mobile/v1/raids` | GET | Current raid bosses |
| `/api/mobile/v1/events` | GET | Current and upcoming events |
| `/api/mobile/v1/events/{id}` | GET | One event's scraped detail page, the versioned alias of `/api/events/{id}` |
| `/api/mobile/v1/data` | GET | Full data bundle |
| `/api/mobile/v1/raid/overview` | GET | Per-boss lobby and queue counts (public) |
| `/api/mobile/v1/notifications` | GET | Friends' open lobbies, the versioned alias of `/api/notifications` |
| `/api/mobile/v1/weather` | GET | In-game weather for the caller's saved location, the versioned alias of `/api/weather` |
| `/api/mobile/v1/maintenance` | GET | Which pages and sections are enabled, plus `store`, as a flat map of booleans (public, 20 per minute per IP, never cached) |
| `/api/mobile/v1/build` | GET | The newest published app build number, as bare digits with no JSON wrapper, so the update check is one request and one integer parse. `0` means no number has been published. Public |


**Three of these aliases exist and the companion app has not adopted them yet.** As of app build 67 it still calls the web `/api/events/{id}`, `/api/notifications` and `/api/weather`, so those three web routes must stay reachable to Bearer clients until an app release moves across. `/api/weather` in particular answers an unauthenticated request with a redirect to `/login`, which only works for the app because it turns such a redirect into a `401` itself.

The app also fetches the game data bundle from the session-authenticated `/api/app/data` rather than `/api/mobile/v1/data`, deliberately. Both run the same handler and return the same blob, but the mobile alias is capped at 10 requests per 2 minutes and counts against the 15 MB bandwidth budget, metered on the roughly 1 MB **uncompressed** payload, so about fourteen calls earn a 30 minute block. `/api/app/data` has neither limiter and takes the same Bearer token.

The build number is published, not enforced: the site says what the newest build is and the app decides whether to prompt. It is raised either by a superadmin from the admin Settings tab or by the app's own release step, which authenticates with a shared secret rather than an account (see [Configuration](Configuration)). On an instance with no secret configured the write route does not exist at all, rather than existing and refusing.

### Shiny Collection (mobile)

The same collection as the web `/api/shinies` endpoints, under the versioned path. Every entry the app receives carries a server-resolved `sprite_url` (costume, regional, or base variant) so the app never duplicates the sprite tables.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/mobile/v1/shinies` | GET | List the caller's collection, each entry with `sprite_url` |
| `/api/mobile/v1/shinies` | POST | Add a catch; returns `{id, sprite_url, ok}` for immediate render. Accepts an optional `client_token` so a queued add is safe to retry (see the web endpoint above) |
| `/api/mobile/v1/shinies/{id}` | PUT | Update an entry (shared with the web handler) |
| `/api/mobile/v1/shinies/{id}` | DELETE | Remove an entry |
| `/api/mobile/v1/shinies/{id}/evolve` | POST | Evolve a caught shiny (accepts the target `region`) |
| `/api/mobile/v1/shinies/reference` | GET | The region and catch-method choices with translated labels, so the app's pickers track the site without an app update |
| `/api/mobile/v1/costumes` | GET | The costume catalog precomputed per species, so the app offers the same picker rows the site does without carrying a resolver |

`/api/mobile/v1/costumes` answers `{sprite_base, species}`, where `species` maps a species name to its costume rows, each `{label, sprite, aliases}`. It is keyed by species **name** rather than dex because curated overrides are keyed that way, and `sprite` is fully resolved because the mined asset filename form (`pm25.cANNIVERSARY.s.icon.png`) is a private detail of the asset tree that has changed before. `aliases` carries the other spellings that match a label, so the app can match on the name the game uses while showing ours. Only species with at least one costume are emitted, currently 108 of them across 271 rows. A costume that is not in the game yet (shown grayed on the site) is left out until it releases. The response carries an `ETag` and answers `304` to a matching `If-None-Match`, so the app can revalidate it every few minutes and pick up a newly named costume cheaply. A **404 means the server predates the endpoint**, and the app degrades to a plain free-text costume field; the response is never an empty species map, because an empty catalog could not be told apart from a broken deploy. See [Shiny Tracking](Shiny-Tracking) for how the catalog itself is built.

### Reference data (mobile)

Read-only catalogs the app renders rather than carrying its own copy of, so the site stays the single source for all of them.

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/shiny-dex` | GET | Bearer | The shiny checklist the dex tab draws, expanded server-side |
| `/api/mobile/v1/pokedex` | GET | Bearer | Every species' Pokedex genus and flavor text, in the caller's account language |
| `/api/mobile/v1/pokedex/{dex}` | GET | Bearer | One species' entry |
| `/api/mobile/v1/shinies/of/{username}` | GET | Bearer | Another trainer's public shiny collection |
| `/api/mobile/v1/users/search` | GET | Bearer | Search trainers by username or trainer name |
| `/api/mobile/v1/feedback/options` | GET | Bearer | The feedback options catalog, so the picker tracks the site |
| `/api/mobile/v1/awards` | GET | Bearer | Active award catalog |
| `/api/mobile/v1/awards/of/{username}` | GET | Bearer | Awards a trainer has received |

The dex is **expanded by the server**, not derived from a dex number on the phone, which is what makes a sprite that exists a sprite that renders. The app never displays a card total of its own; the only counter it draws is caught of released, computed from whatever cards arrived. The Pokedex text is served per account language, which together with the localized species names in the data bundle is the whole of what a non-English trainer actually sees translated. The app fetches the Pokedex manifest whole and caches it, so `/pokedex/{dex}` exists but is not used.

`/api/mobile/v1/shinies/of/{username}` answers `[]` for a private collection rather than a 403, exactly as the web route does, so a client cannot tell a hidden collection from an empty one. That is intentional.

The site also publishes translated interface strings for the app under the mobile tree. The app does not fetch them as of build 67, so a translation approved on the site does not reach a phone without an app release. See [Localization](Localization).

### Admin (mobile)

The companion app carries the whole admin panel as native screens, over a mobile admin tree inside `/api/mobile/v1`. Those routes are session-flow staff tooling rather than a stable API surface and are not enumerated here, in line with the web admin routes above. For what each tab does and the role it needs, see the [Admin Guide](Admin-Guide).

One behavior is worth stating because a client can get it wrong: the app decides what a viewer may see from **what the server reports about that viewer**, not from a role cached on the device. The superadmin is matched server-side by username against an environment variable and is not in the role column at all, so a client that gated on the role alone would lock the superadmin out of their own panel.

### IV Calculator (mobile)

Same logic as the web IV endpoints under a versioned path:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/mobile/v1/iv/calculate` | POST | Find IV candidates |
| `/api/mobile/v1/iv/scan` | POST | Solve a reading the client made itself, with no image. 30 per minute per **account** |
| `/api/mobile/v1/iv/ocr` | POST | Screenshot OCR; 10 per minute per IP |
| `/api/mobile/v1/iv/pokemon` | GET | Paginated Pokémon box |
| `/api/mobile/v1/iv/pokemon` | POST | Save a Pokémon to box |
| `/api/mobile/v1/iv/pokemon/{id}` | DELETE | Remove a box entry |

`/iv/scan` is the path the companion app actually uses. The app reads the frame on the device and posts a few hundred bytes of JSON, so no image is uploaded. It answers in the same shape as the image path, with two differences that both follow from the client being the source of truth: the submitted values are echoed back exactly as sent rather than normalized, and `species_candidates` is never present, because resolving a nickname through its candy label needs the recognized screen text and that no longer leaves the device. `arc_rescue` is still reported, so the client knows the arc disagreed with the CP and decides for itself.

It is limited **per account rather than per IP**, which is the difference that matters. The image path is self limiting, since an 8 MB upload costs the sender real bandwidth to make the server work; a few hundred bytes that trigger a full IV enumeration cost the sender nothing, so the bound has to sit on the thing a VPN cannot change. Body caps differ for the same reason: 8 MB for the image path, 16 KB for this one.

`/iv/ocr` remains registered and is still what the **website** uses, but the app no longer calls it. The app's server assisted scan was removed in the 2026-08-31 native conversion along with every image path on the client, so an app request to it should be treated as a very old build rather than as normal traffic.

### Raid Finder (mobile)

The Raid Finder is in early alpha. Same logic as the web raid endpoints; see [Raid Finder](Raid-Finder) for the state machine.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/mobile/v1/raid/state` | GET | Caller's full raid state (queue + lobby) |
| `/api/mobile/v1/raid/queue` | POST | Join the matchmaking queue |
| `/api/mobile/v1/raid/queue` | DELETE | Leave the queue |
| `/api/mobile/v1/raid/lobbies` | POST | Create a lobby |
| `/api/mobile/v1/raid/lobbies/{id}` | DELETE | Cancel a lobby |
| `/api/mobile/v1/raid/lobbies/{id}/confirm` | POST | Confirm within the confirm window |
| `/api/mobile/v1/raid/lobbies/{id}/leave` | POST | Leave the lobby |
| `/api/mobile/v1/raid/lobbies/{id}/kick` | POST | Host removes a member |
| `/api/mobile/v1/raid/lobbies/{id}/invited` | POST | Host confirms in-game invites were sent |
| `/api/mobile/v1/raid/lobbies/{id}/report` | POST | Host's post-raid attendance report |
| `/api/mobile/v1/raid/lobbies/{id}/feedback` | POST | Member's post-raid feedback |

### Player reports (mobile)

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/mobile/v1/player-reports` | POST | File a player report; body `{username, reason, details}`. Rate limited 6 per minute per IP |

This mirrors the web `/api/player-reports` route and reuses the same handler unchanged. It exists because a Bearer client cannot reach the web one: that route sits inside the CSRF group, and CSRF is checked **before** authentication, so the request is rejected as `text/plain` "Forbidden" before the token is ever read. The mobile tree is deliberately outside that group. The tighter 6 per minute limit is carried on the route itself rather than inheriting the mobile group's 120 baseline, which is far too loose for a moderation endpoint.

Two parts of the contract are easy to get wrong from a client. `details` is **required**, so a reason-only submission always answers 400. A duplicate of an open or pending report from the same reporter answers **200** with `{"ok":true,"id":N,"duplicate":true}` and silently reuses the existing report: that is a success, not an error, so check `ok` rather than the status alone. See [Player Reports](Player-Reports).

### Account creation and recovery (mobile)

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/auth/register` | POST | none | Create an account and receive a Bearer token straight away. Invite codes work here too. 10 per minute per IP |
| `/api/mobile/v1/auth/forgot-password` | POST | none | Request a password reset link. 8 per minute per IP |

The reset answer is deliberately identical whether or not the address has an account, so
the endpoint cannot be used to test which addresses are registered. Registration honors
the same closed-registration and invite rules as the website; see
[Accounts and Roles](Accounts-and-Roles).

### Settings and avatars (mobile)

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/settings` | GET | Bearer | Read the caller's own trainer settings |
| `/api/mobile/v1/settings` | PUT | Bearer | Update them. **Every field is optional**, so the app can change one without sending the rest |
| `/api/mobile/v1/settings/avatars` | GET | Bearer | The avatar picker's catalog, filtered to the sprites the caller's rank unlocks, cached with an ETag |

The optional-field rule matters: a full-object PUT from a client holding stale values would
quietly revert whatever changed elsewhere in the meantime. This is the same settable set as
the web settings page, and `/api/mobile/v1/profile` above remains the narrower older route.

The PUT also accepts **`lang`**, the account language, which is not part of the web settings
form. The website changes it through the CSRF protected `/lang` switcher, which a Bearer client
cannot reach, so without this field an app only trainer had no way to set a language and stayed
on the `'en'` default permanently. The value is validated against the enabled locales, and a
code that is not enabled is refused. It is written only after the rest of the update has been
accepted, so a PUT that answers 400 has not quietly changed the language on its way to refusing.

### Trainer directory and profiles (mobile)

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/trainers` | GET | Bearer | The opted-in trainer directory |
| `/api/mobile/v1/trainer/{username}` | GET | Bearer | One trainer's profile |
| `/api/mobile/v1/social/{username}/lists` | GET | Bearer | That trainer's friends, followers and following |

A **private profile returns only its username**, rather than 404ing, so the app can render
"this profile is private" instead of an error. See [Trainer Directory](Trainer-Directory).

The directory answers in the website's own order by default. `?sort=relationship` regroups it
for the **calling** trainer, in tiers: friends, then trainers they follow, then trainers who
follow them, then trainers publishing the same region and country, then everyone else. The
order inside a tier is untouched, and the tiers are applied to the whole directory before
paging, so a friend is never stranded on a later page. Tiering reads the location a trainer
**publishes**, never the stored column, so a trainer who hides their location simply sits with
everyone else. The website's own `/trainers` order is not affected.

Every trainer in both responses carries `is_friend`, `is_following` and `follows_me`,
describing the **caller's** relationship to that trainer, so a list can badge a row without
asking once per trainer.

### Social (mobile)

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/social/{username}/friend` | POST | Bearer | Follow a trainer |
| `/api/mobile/v1/social/{username}/friend` | DELETE | Bearer | Unfollow |
| `/api/mobile/v1/social/{username}/block` | POST | Bearer | Block a trainer |
| `/api/mobile/v1/social/{username}/block` | DELETE | Bearer | Unblock |

Both handlers switch on the method internally rather than being separate functions, so each
path is registered for **both** verbs. A DELETE reaching a POST-only registration falls out
of the handler's switch as a plain-text 405. See [Social Features](Social-Features).

### Feedback and awards (mobile)

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/feedback/{username}` | POST | Bearer | Leave feedback on a trainer |
| `/api/mobile/v1/feedback/entry/{id}` | DELETE | Bearer | Remove your own feedback |
| `/api/mobile/v1/awards/{id}/grant` | POST | Bearer | Grant a community award |

Registered bare here rather than wrapped in the web's `RequireAuth`, which answers a 303
redirect to `/login` instead of JSON. The mobile group already gates the tree. See
[Trust and Awards](Trust-and-Awards).

### Bug reports (mobile)

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/bug-reports` | POST | Bearer | Open a bug or support thread. 6 per minute per IP |
| `/api/mobile/v1/bug-reports` | GET | Bearer | List the caller's threads |
| `/api/mobile/v1/bug-reports/{id}` | GET | Bearer | Read one thread back |
| `/api/mobile/v1/bug-reports/{id}/messages` | POST | Bearer | Reply in the thread |
| `/api/mobile/v1/bug-reports/{id}/invite` | POST | Bearer | Invite another trainer into it |
| `/api/mobile/v1/bug-reports/{id}/status` | POST | Bearer | Change its status |
| `/api/mobile/v1/bug-reports/{id}/rating` | POST | Bearer | Rate how it was handled |

See [Bug Reports](Bug-Reports) for the thread model and who may see what.

### Store (mobile)

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/mobile/v1/store/tag-request` | POST | Bearer | Request a supporter tag |
| `/api/mobile/v1/store/tag-color` | POST | Bearer | Change its color |
| `/api/mobile/v1/store/purchases/cancel` | POST | Bearer | Cancel a subscription |

**Checkout itself stays on the website.** Only the account-side actions are exposed here.
See [Store](Store).

## Webhook

| Endpoint | Method | Notes |
|---|---|---|
| `/api/store/webhook` | POST | PayPal server-to-server webhook (`CHECKOUT.ORDER.APPROVED`). CSRF-exempt; authenticity is checked by verifying the transmission signature against `PAYPAL_WEBHOOK_ID` through PayPal's verification API. Always answers 200 so PayPal does not retry. See [Store](Store). |

## Auth and admin routes

Login, registration, settings, translation, and the admin toolset are session-flow routes rather than a stable API surface and are intentionally not exhaustively documented here. The login endpoint is limited to 10 attempts per minute per IP and registration to 5 per minute per IP. For the full admin route set and the role each action requires, see the [Admin Guide](Admin-Guide); for the translation endpoints see [Translator Workspace](Translator-Workspace).
