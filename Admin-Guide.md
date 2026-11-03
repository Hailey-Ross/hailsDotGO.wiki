# Admin Guide

This is the practical handbook for hailsDotGO staff. The admin panel lives at `/admin` and is available to moderators and above; what you can see and do inside it depends on your role. The sections below follow the panel's tabs, which the nav groups as Site Config (Settings, Pages, Donations), Users and Moderation (Users, Bug Reports, Player Reports), Community (Awards, Tags, Tag Requests, Feedback Options, Trainer Avatars, Costumes, Shiny Dex), Localization (Translator Apps, Translations), Raids, and System (Site Stats). Each section notes the minimum role for every action. For what the roles themselves mean, see [Accounts and Roles](Accounts-and-Roles).

Role shorthand used below: **Mod+** means moderator, admin, or superadmin; **Admin+** means admin or superadmin; **Superadmin** means only the account named by `SUPERADMIN_USER`.

## Staff protection rules

These are enforced server-side regardless of who clicks the button:

- **Other admins cannot target the superadmin**: no password reset, rename, disable, role change, special rank change, or pending-role confirm/reject. The superadmin can reset their own password, rename their own account, and set their own special rank from the panel. Note: renaming the superadmin account requires updating the `SUPERADMIN_USER` environment variable to match, or superadmin status is lost on the next restart. The superadmin's API access and translator flags are always on and cannot be toggled.
- **Staff (moderators and admins) cannot be raid-banned or hidden from the directory.** Demote them first if it ever comes to that.
- You cannot disable your own account.
- Demoting an admin to any other role automatically revokes their `api_access` flag.

## Settings tab (Admin+)

- **Registration toggle**: opens or closes public registration. Invite links keep working while registration is closed.
- **Companion app build number** (Superadmin): the newest published build of the app. The site only publishes the number; the app compares it against its own and decides whether to prompt. It is a separate control rather than another field in the settings form, because that form rebuilds every key it knows about from what was submitted, so sharing it would let any other settings save wipe the number. The app's release step can also raise it directly with a shared secret; see [Configuration](Configuration).

## Pages tab (Admin+)

Per-page maintenance toggles for: Raids, DPS, IV Calculator, PvP, Events, Trainers, Shinies, plus two section toggles inside the trainers page (Trainer Directory and Raid Finder, which is in early alpha), and a **Translator Applications** toggle. A disabled page renders a maintenance screen with HTTP 503; the Raid Finder toggle also blocks all raid API mutations. When Translator Applications is disabled, logged-in users without an existing application see a "currently closed" message instead of the form.

## Invites (Admin+)

Generated from the Settings tab:

- Choose the **granted role** (user, tester, moderator, admin) and **max uses** (1 to 50).
- Multi-use invites can only grant `user`; moderator and admin invites must be single-use.
- Tokens expire after 7 days. Active invites are listed with their use counts and can be **cancelled** at any time.
- Staff roles granted by invite arrive as a *pending role*; see user management below.

## Users tab (Mod+)

Search and manage every account. Required role per action:

| Action | Role | Notes |
|---|---|---|
| List users (roles, flags, strikes, tags, trust, raid XP) | Mod+ | |
| Reset password | Mod+ | Minimum 8 characters |
| Change username | Mod+ | Same validation as registration |
| Disable / re-enable with reason | Mod+ | Disabling revokes all sessions; the reason is shown at login |
| Hide from / unhide in directory | Mod+ | Not usable on staff |
| Raid ban / unban | Mod+ | Not usable on staff; banning immediately removes the user from any queue or lobby |
| Strikes: list, add (reason required), delete | Mod+ | Audit trail of warnings |
| Change role | Admin+ | user, tester, moderator, admin |
| Confirm or reject a pending staff role | Admin+ | For invite-granted moderator/admin roles |
| Set raid XP | Admin+ | 0 to 9,999,999; changes the rank ladder position |
| Set rater weight | Admin+ | 0.1 to 1.5; the user's trust report reliability |
| Clear legacy ratings | Admin+ | Wipes old star-rating rows for the user |
| Refresh activity | Admin+ | Sets `last_raid_at` to now (rank decay helper) |
| Set special rank | Admin+ | `trusted`, `content_creator`, or clear; unlocks custom lobbies |
| Toggle API access | Superadmin | Grantable to any account; gates the private API |
| Toggle translator | Superadmin | Gates the `/translate` workspace |
| Assign / remove tags | Mod+ | Store-earned custom tags must be managed from Tag Requests instead |
| Delete account | Superadmin | Takes the account off the site at once and holds the record for 90 days so it can be undone. Requires typing the target username exactly; see below |
| Restore a deleted account | Superadmin | Lifts the deletion mark while the retention window is still open. Not rate limited, deliberately |
| Erase Now | Superadmin | Destroys an already deleted account's record immediately, with no window and no way back. For a trainer who asked for erasure. Requires typing the target username exactly |

### Deleting an account

Deletion is superadmin only, rate limited to 10 per 5 minutes per IP, and the request must
carry a `confirm_username` that exactly matches the target's current username. The panel shows
a warning and a confirmation box behind the **Delete Account** button; the check is repeated on
the server against the username it just loaded, so a stale panel cannot delete the wrong
account.

Any account may be deleted except the caller's own. Unlike raid ban and directory hide, staff
are not shielded: the superadmin outranks moderators and admins and can remove them directly.

**Deleting marks the row rather than removing it.** To everyone using the site the mark is the
deletion: the account stops resolving in every read path, its sessions are dropped, and it can
no longer be signed into. The row survives underneath for a **90 day retention window**, and a
daily sweep destroys anything past it. Marking an account that is already marked does not
restart its clock.

A marked account **keeps its username and email** until the purge runs, so nobody can register
under a former trainer's name while the window is open. The names free up when the row goes.

The account stays in the Users list afterwards, wearing a **Deleted** badge with the date it
was marked, and its Delete button is replaced by the two things that can still be done to it:

- **Restore Account** lifts the mark, and the account comes back exactly as it was. Nothing is
  moved or archived on the way out, so clearing that one column really is all there is to it.
  Sessions do **not** come back: a restored trainer signs in again, which is the right outcome
  for an account deleted in error. Restoring an account that was never marked reports that
  plainly rather than quietly succeeding, and the action is deliberately not rate limited,
  since putting a wrongly deleted account back should never be the slow direction.
- **Erase Now** destroys the record immediately without waiting out the window. It exists
  because `/privacy` promises a trainer who asks for erasure that they get erasure, and a row
  held for 90 days is not that. Use it for an erasure request, not to close an account. It
  takes the same rate limit and the same typed confirmation as the delete, and it refuses an
  account that carries no deletion mark: delete first, then erase.

Moderation deletions therefore take the window and keep their undo; an erasure request skips
it.

The purge, whether it runs on the sweep or through **Erase Now**, is the only thing in the app
that destroys a `users` row. It removes everything belonging to the account (sessions, shinies,
raid history, ratings, reports, messages, purchases, device tokens, follows, blocks and
feedback), and runs in one transaction that first clears the references the database cannot
clear on its own:
`custom_tag_requests.reviewed_by` and `bug_report_participants.added_by` (neither has a foreign
key), `bug_reports.reporter_email` (a plain string copy of the address), `trust_events.lobby_id`
(nulled rather than deleted, so surviving trainers' cached `trust_score` stays correct), and
`raid_ratings` rows left orphaned by the deleted account's raid posts.

Records about *other* trainers survive. Strikes the deleted account issued stay in place with
their issuer name intact, and rows where it was merely the actor (trust events, bug report
messages, award grants, translation reviews) survive with the actor field nulled.

Two things deliberately outlive the account: an approved custom tag string, because the `tags`
table has no owner column and nothing records which request produced which tag, and any
translations the account contributed, which live in the locale files as site content. One
thing goes that arguably need not: `invites.created_by` cascades, so invites the account
generated are removed with it and the provenance of those signups is lost.

There is no audit table in this app, so a deletion, a restore and a purge are each recorded only in the service log.

## Raids tab (Mod+)

Moderation tools for the [Raid Finder](Raid-Finder), which is in early alpha, and the [Trust and Awards](Trust-and-Awards) system.

### Lobby moderation

- **List live lobbies** (Mod+): host, boss, state, member count.
- **Force-cancel a lobby** (Mod+): uses the same path as a host cancel, so members are returned to the front of the queue with no penalty.

### Trust tools

- **Event log per user** (Mod+): the last 100 trust events with actor, raw delta, weight, applied delta, and note, plus the cached score, effective score, and tier.
- **Manual adjust** (Admin+): inserts an auditable `staff_adjust` event (delta between -100 and +100, with a note). It bypasses the per-event clamp so corrections of any size are possible.
- **Recompute** (Admin+): re-sums the event log into the cached `trust_score` column if it ever drifts.

### Awards management

- **List catalog and recent grants** (Mod+).
- **Create / update / delete awards** (Admin+): name, description, icon, color, sort order, active flag.
- **Revoke a grant** (Mod+).

### Grant rank permissions

Each award has a configurable minimum rank required to grant it. The inline dropdown to change the setting is directly in the Awards panel row, no separate edit modal needed. Options are:

- **Anyone** (default): any logged-in user can grant (if community grants are enabled)
- **Trusted+**: effective trust tier must be Trusted or above
- **Content Creator+**: must hold the Content Creator special rank
- **Translator+**: must have the translator flag
- **Tester+**: must have the Tester role or above
- **Moderator only**: Moderators and above only

Admins and Super Admins can always grant any award regardless of the rank setting. The grant award modal shown to users automatically filters to only awards they are eligible to grant.

## Tags tab

Colored label pills shown next to usernames.

- **List tags** and **assign or remove them on users**: Mod+.
- **Create, edit, delete tags** in the catalog: Superadmin only.
- Custom tags earned through the store cannot be removed here; handle them through Tag Requests so the request state stays consistent.

## Tag Requests tab (Mod+)

Reviews the custom tag requests submitted by Supporter Pack holders (see [Store](Store)).

- **Approve**: creates (or recolors) the tag and assigns it. Approval is refused if the user's Supporter Pack has lapsed.
- **Reject** with a reason: starts the user's 7-day cooldown before they can submit a fresh request. Rejecting an already-approved tag also strips it from the user.
- **Request revision** with notes: the user can resubmit immediately with a new name or color, without the cooldown.

## Translator Apps tab (Admin+)

Reviews applications from users who want to become translators. Applications are gated by the `section_translator_apps_enabled` toggle in the Pages tab; when disabled, logged-in users without an existing application see a "applications closed" message instead of the form.

- **Filter** by Pending, Being Reviewed, or All.
- **Mark as Reviewing**: moves the application from Pending to Being Reviewed, signaling to the applicant that their submission is under active consideration.
- **Accept**: grants the `translator` flag immediately so the user can access the workspace.
- **Reject**: requires a reason (shown to the applicant on their `/translate` status page).
- Application status (Pending / Being Reviewed / Accepted / Rejected with reason) is visible to the applicant on `/translate` so they always know where they stand.

## Translations tab (Admin+)

Reviews edits submitted from the [Translator Workspace](Translator-Workspace):

- List pending edits per locale, **approve** or **reject** (with a reason) each one.
- **Export** a locale's approved overrides as JSON.
- **Sync to GitHub**: pushes approved community translations to the repository.
- **Enable or delete locales**: translator-created locales stay hidden from the public language switcher until enabled here.

## Donations tab (Admin+)

- **Store master toggle**: shows or hides the [Store](Store) page and nav link site-wide. Turning it off does not cancel active perks.
- **Store item management**: list the catalog (name, slug, price, type, sort order) and **toggle items active or inactive**. Prices and new items are managed in the database; see [Store](Store).

## Site Stats tab (visible to all staff)

The tab is visible to moderators and above, but the live stats dashboard requires **Admin+** to load (it fetches `GET /api/admin/stats`): process uptime, goroutine count, heap usage, GC runs, database pool stats (open, in use, idle, waits, wait time), a live DB ping latency, and app counts (total users, active raids, tracked shinies, active sessions).

This tab also contains the **Force data refresh** button, which is visible to all staff but only executes for the superadmin (calls `POST /admin/refresh-data`). It triggers an immediate re-fetch of all game data from upstream sources, the same effect as `POST /api/refresh` (see [Data Sources](Data-Sources)).

Next to it is the superadmin-only **Check/Run Scrapers** button (`POST /admin/check-scrapers`). Where Force data refresh only reloads the PoGoAPI game data and localized Pokémon names in the background, Check/Run Scrapers fetches **every** scraped source synchronously (raids, max battles, events, and all PoGoAPI/PokeAPI data) and renders an inline per-source report: an OK/ERROR badge, item count, payload size, fetch time, and whether each source was already **in sync** or was **updated**. Any source whose data changed is applied immediately. Use it to confirm the scrapers are reachable, parse without errors, and that what the site serves matches the current upstream data. An empty result for a source (for example max battles when no Dynamax event is live) is reported as OK, not an error.

## Trainer Avatars tab (Admin+)

Lists the full trainer sprite inventory with three filters: name/slug text search, group (Classic / Dreamstone / pokeemerald-expansion), and lock status (All / Locked only / Unlocked only).

Each row shows the sprite thumbnail, character label, and group badge.

- **Professor sprites** display "Trusted+ (auto-locked)". This lock is enforced server-side and cannot be overridden from this panel.
- **All other sprites** have a dropdown to set the minimum rank required to pick that avatar:

| Option | min_rank | Who can use this avatar |
|---|---|---|
| Unlocked, all users | 0 | Everyone |
| Trusted+ | 1 | Trusted tier or above |
| Content Creator+ | 2 | Content Creator special rank or above |
| Tester+ | 4 | Tester role or above |
| Moderator+ | 5 | Moderator role or above |
| Admin only | 100 | Admin and superadmin only |

Hit **Save** on any row to apply. The change takes effect immediately, the /settings avatar picker filters its list by the requesting user's effective rank, so ineligible users will not see locked sprites.

## Costumes tab (Admin+)

The tab holds two queues. **Needs a look** is the newer one and sits on top: costumes found upstream that could not be confirmed automatically, waiting for a human to say whether they are costumes at all. Below it is the naming backlog: costumes the game has that nobody has named yet. A **Coming soon** card also appears whenever it has anything on it: costumes whose art exists upstream but which are not in the game yet (see [Coming soon](#coming-soon) below).

Since 2026-09-20 the site looks for new costumes by itself, hourly, instead of waiting for someone to press a button. A costume it can confirm is pulled in automatically and **no longer needs a deploy**; one it cannot confirm is put in the review queue with its artwork; and either way every admin is told it exists, by a notification on the companion app (its **Admin alerts** channel) and a count badge on the Admin link in the site nav. The notification only counts as sent once it reaches at least one admin's device; if none took it, the next hourly pass tries again, so an admin who installs the app later still gets the backlog. What it will never do on its own is name anything, because a name is user data that can never be changed once trainers start recording it.

The naming backlog is still the list of costumes nobody can record yet. A costume with no label cannot appear in the shiny picker, so this list is exactly what trainers cannot record yet. Each is shown with its **real shiny artwork**, which matters: the game's internal code names are misleading (the code "May 2019" is actually a straw hat, not the Detective Pikachu hat), and that is how four costumes historically ended up pointing at the wrong picture. Look at the art before you name it.

- **Name a costume**: type the label trainers will see and type. It is available in the shiny checklist **immediately, with no deploy** (the name lands in a server-side overlay merged over the embedded `labels.json`, the same mechanism as approved translations). Naming is **add-only**: a code that already has a label cannot be renamed, because labels are user data and renaming one would orphan every saved entry that used it. A confirmation prompt fires if the label shares no word with the art's known name.
- **Aliases** are the answer when a costume is findable only under the wrong name. A label can carry alternate spellings in `labels.json`, so the costume field finds it by the name the game uses as well as the one the site shows: searching "Professor Willow's assistant" turns up "Willow's Lab Coat". Matching is on substrings, so a fragment such as "lab coat" is enough. Aliases are a repository edit rather than a panel action, and they exist precisely so a badly named costume can be made findable **without** renaming it, which would blank the sprite on every catch already saved under the old label. They also retire a duplicate: when Delibird carried two labels on one costume code, moving "Holiday Ribbon" into the alias map left one picker row instead of two identical ones, while anything saved under the retired spelling kept its art.
- **Approve a suggested name**: when a costume was found automatically and the site already knows what it is called, its button reads **Approve "<name>"** and the box is pre-filled, so confirming it is one click. Typing in the box turns it back into an ordinary naming. Approving is still the same permanent, add-only act, so look at the artwork first: the button is there to save you typing a name, not to save you checking it.
- **It's a costume** / **Not a costume** (on the review queue): the verdict on something found upstream that nothing vouches for. Confirming moves it down into the naming backlog. Dismissing drops it for good, so it stops being offered every hour. Nothing in the review queue is visible to trainers either way, so neither button can break anything a trainer has saved.
- **Not a costume** (on the naming backlog): dismiss a code the game flags as a costume but no trainer would ever record, such as the Gimmighoul coins.
- **Zoom the art**: clicking a costume's thumbnail opens it at full size on **every species that can wear it**, since most costumes are shared across a whole family and the small preview only shows the first one, which is not much to name from.
- **Fetch new costumes**: asks the game's mined asset files whether any costume codes exist that the compiled catalog has not picked up yet, and reports the asset commit the catalog was built from so you can see how old it is. This one is still **read-only**, and it is now mostly a second opinion: the hourly search is what actually pulls costumes in, and a costume it confirmed is usable straight away without regenerating the catalog or deploying. Regenerating (`make costumes`) is still worth doing eventually, because it folds the find into the compiled catalog permanently, see [Building and Development](Building-and-Development).
- The **data-health panel** now reports how many costumes are waiting to be named, rather than reporting "in sync" while costumes sat unusable.
- **Release now** (on the Coming soon card): says a held costume is in the game, without waiting for its date or for upstream to notice. It is refused while upstream has renamed the costume since it was named here.
- **Our name still fits** (on the Coming soon card, in place of Release now on a renamed row): records that you looked at the artwork and our label still describes it after upstream's rename. It renames nothing (labels stay add-only), and it is what unblocks the release. If the artwork itself has moved, this is the wrong button: the label is wrong.

**Fetch new costumes** was broken for a long time, which is worth knowing if you ever trusted its answer. Mined costume art comes in two filename shapes, and the check recognized only one of them; every costume released since roughly 2024 uses the other, so it reported "nothing new" no matter what had shipped. It now applies exactly the test `make costumes` applies (the game's own costume flag from the masterfile, plus any code an existing label already vouches for), while still ignoring regional, Mega and Gigantamax forms, which share that filename shape but are not costumes. Two things about the answer also changed: it says **"no new codes upstream"** out loud instead of rendering nothing when there is nothing to report, and the result now stays on screen instead of being wiped a moment later by the list refresh behind it. A working check that went silent and then blank was indistinguishable from a dead button. If the masterfile itself is unreachable, the check still reports what it could confirm and says how many codes it could not judge, rather than turning red.

### How a costume is judged

Worth knowing, because it tells you how much scepticism a row deserves. The site trusts the game's own costume flag, and it trusts any costume an existing label already vouches for. Beyond that it works from two independent signals: a costume never changes what a Pokemon is in battle, so anything that alters typing, stats or form changes is a regional, Mega or battle form and is discarded; and a real costume has a published name somewhere, while an ordinary alternate form does not. A costume that passes both is pulled in with that name as its suggestion, which is where the one-click approve comes from.

Anything else lands in **Needs a look**. That includes genuinely new costumes nobody has named yet, so an entry there is not a verdict of "not a costume", only "nobody could tell from the data". This is the gap that used to swallow costumes silently: Friede's Goggles had artwork and a published name upstream for months, but the game never flagged it, so nothing pulled it in and the panel could not even show it. A row you dismiss is remembered permanently, so the queue empties rather than refilling every hour.

If the masterfile or the naming source is unreachable, nothing is pulled in on a guess. Event-shaped codes still reach the review queue and you are still told, which is the failure direction that matters.

### Coming soon

Mined art routinely lands before the event that ships it. When the naming source says a costume is not released yet, the hourly pass holds it back, whether it was found this morning or has sat in the compiled catalog for months. A held costume shows in the trainer picker **grayed, with its arrival date** (or "soon" when none is announced), and cannot be picked. It releases itself on its date, which is checked at every lookup rather than waiting for the next pass, or when a later pass reads that upstream now calls it released. The one thing that stops it releasing on its own is upstream **renaming** it after it was named here, because the label might now describe a different costume: the row says so, and the release waits for an admin to confirm the name.

Undoing a name is possible only while no saved `user_shinies` row uses that label; otherwise it is refused, because removing it would blank the costume art on those entries. Names added here also auto-sync back into `internal/costumes/labels.json` through an auto-opened PR on the `costume-labels` branch (debounced, on startup and a 12 hour backstop) when `GITHUB_TOKEN` and `GITHUB_REPO` are configured, so a name is never stranded only on the server's disk. For how costume data is structured and generated, see [Data Sources](Data-Sources) and [Shiny Tracking](Shiny-Tracking).

## Shiny Dex tab (Admin+)

Which species exist in Pokemon GO, and which of those have a shiny that is actually catchable. The full National Dex (1,025 species) ships compiled into the app as a baseline; this tab records only where staff disagree with it. Form availability is not in that baseline, it comes from the form tables compiled into the app, and this tab's second table is how you correct it. The point of the tab is that when Niantic releases a shiny, an admin ticks a box here and the site serves it **immediately**: no code change, no rebuild, no deploy. What the flags do out on the site is covered in [Shiny Tracking](Shiny-Tracking); unreleased species are hidden on My Collection unless a trainer asks to see what is coming.

The tab is two separate tables, species and forms, because they are not editable in the same way.

### Species table

One row per National Dex entry, showing its dex number, name, generation and two checkboxes:

- **in_go**: the species exists in Pokemon GO at all.
- **shiny_released**: its shiny is catchable.

Ticking the shiny on a species that is not in the game is refused, since that is not a state the game can be in. Each checkbox's tooltip states the shipped default for that flag, so you can always tell a staff decision from the baseline's. A row somebody has changed carries an **overridden** pill (hover it for who changed it, when, and the reason if one was recorded) and gains a **Reset** button. A row that upstream lists as shiny while the site does not gets an **upstream says shiny** pill.

Above the table:

- **Search** by name or by dex number.
- **Generation filter**, Gen 1 (Kanto) through Gen 9 (Paldea).
- **Status filter**: Needs attention, All species, Shiny released, In GO shiny not released, Not in Pokemon GO, Overridden only. **Needs attention is the default view**, and it means the rows worth acting on: anything upstream disagrees with, plus every existing override, so an override never quietly becomes invisible policy.
- **Accept N upstream suggestions**: appears only when upstream lists shinies the site is not serving, and turns them all on in one request. Capped at 200 species per press; press it again for the rest.

Rendering is capped at 300 rows. When a filter matches more than that, the table says so explicitly ("Showing 300 of 1025. Narrow the filters to see the rest.") rather than truncating silently, so a species is never missing just because it fell off the end. The form table caps the same way.

Edits save the moment a checkbox moves and the row reports **Saved**; there is no separate save button.

### Regional and alternate forms table

Regional variants, alternate battle formes, the Unown letters and the Vivillon patterns, each with its shiny sprite, under its own search box. Only **shiny_released** is editable here: the game either has a form or it does not, and that is the species' business, so a form inherits `in_go` from its species and the API rejects any attempt to set it on a form. Scatterbug and Spewpa are absent on purpose, since they carry Vivillon's patterns rather than owning them and follow whatever Vivillon says.

### Overrides against the shipped baseline

Worth understanding before editing anything here:

- The app embeds the entire National Dex baseline. The `shiny_dex_overrides` table stores **only the rows that differ from it**, so it stays sparse. A save whose result matches the shipped default in every column deletes the row instead of storing it.
- **Reset** deletes the override outright, returning the row to the baseline value, including whatever a later release ships for it.
- Because only genuine disagreements are stored, a corrected baseline in a future version simply takes effect. It never has to fight a stale override nobody remembers setting, and an admin's real corrections are never overwritten by one.

For the table itself see [Database Guide](Database-Guide), and for the endpoints see [API Reference](API-Reference). All four of them (read, set, reset, and the bulk write) are behind the same **Admin+** check as the rest of this tab, and moderators do not see the tab at all.

## Bug Reports tab (Mod+)

Triage user-submitted bug reports ([Bug Reports](Bug-Reports)). The list supports filters (status, label, assignee, text search) and sorting (recent, status, opener, awaiting, priority). For each report you can:

- **Reply** to the reporter publicly, or post an **internal note** that only staff see. Internal notes never reopen the report or notify the reporter; a public reply on a resolved/closed report reopens it.
- Set **status**, **priority** (low/normal/high/urgent), and **assignee** (assignment and priority changes are recorded as internal notes).
- Apply **labels** (7 built-in plus admin-created custom labels; built-ins can be recolored or renamed but not deleted).
- Insert and manage **canned responses** (saved macros).

Label and macro management (create/edit/delete) is Admin+; everything else on this tab is Mod+.

## Player Reports tab (Mod+)

Reports of bad-actor players ([Player Reports](Player-Reports)) land in a **shared moderator bucket** that every moderator can see. **Self-assign** to take ownership; "Assigned to me" is your queue. Triage uses the same thread, reply, internal-note, priority, and label tools as the Bug Reports tab.

Enforcement (strikes, raid bans, disabling an account) is done in the **Users tab**. Once a player has been dealt with, use **Resolve (action taken)** to close the report and thank the reporter (sends a push and a public thread message). The reported user never sees the report.

## Outside the panel

One staff power applies in the field:

- Staff can **cancel any lobby** and **kick any lobby member** directly from the raid finder UI (early alpha).
