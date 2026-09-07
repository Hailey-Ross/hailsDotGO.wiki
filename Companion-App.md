# Companion App

> **In alpha, with testers.** The app is **FlexDex**, currently v0.1.0 alpha (build 67).
> It goes out through Firebase App Distribution to an invited `early-access` group rather
> than a store listing, so there is no public download link yet. This page describes what
> it does and how it talks to the site.
>
> **FlexDex is coming soon to an Android device near you.**
>
> **[Watch a preview of build 67](https://assets.hails.cc/flexdex/preview-build-67.mp4)**

hailsDotGO has an Android companion app: a native client for
[pogo.hails.app](https://pogo.hails.app) that also scans Pokemon straight off your screen
while you play. It signs in to the same account, reads the same data, and writes to the
same database as the website, so a shiny logged on your phone is on your profile before
you put it down.

It is a separate repository from the site itself, with its own wiki for the app internals.
This page and the [API Reference](API-Reference) cover the half that lives in the website.

**The name and the identifiers do not match, on purpose.** The app is called FlexDex, but
the repository, the Kotlin package and the Android application id are all still
`hailsdotgo`. The application id is the app's identity to Android and the key the site's
`assetlinks.json` is written against, so renaming it would break app links and every
existing install. Only the label changed.

## Getting around

**Five slots across the bottom, but only three of them are yours.** **Home** is pinned at
the left end and **More** at the right end. The three in between are picked from ten
screens: Events, Raids, Shinies, Box, Scan, Alerts, DPS, Trainers, Social and Profile. The
defaults are Events, Raids and Shinies. Everything the app can reach is also a row in
**More**, so nothing is lost by leaving it out of the bar.

The bar is edited on the **Appearance** screen rather than App settings, which is the
screen about how the app looks. Appearance and App settings are themselves the two screens
that cannot be put in a slot, because the editor lives on one of them and a trainer who
put it in a slot and then took it out again would be editing the bar from a page the edit
removes underneath them.

The site's own starfield is drawn natively behind every screen, so the app looks like the
site rather than like a browser pointed at it.

## What it does

**Home.** A dashboard: a button to start the scanner, your recent shinies, where you stand
in the raid finder (coming soon, in early alpha), and the current boss rotation as a
scrolling row, hardest first. A weather chip names the in game weather and the types it is
boosting, which needs a location saved on your profile.

**IV Scanner.** Tap a floating bubble while looking at any Pokemon in Pokemon GO. The app
captures a single frame and reads it **on the device**, with Google ML Kit for the text and
its own pixel readers for the parts text recognition cannot do. The result card is drawn
inside the floating window, so a scan can be finished without leaving the game. Long press
the bubble for its menu, and note that it has two modes, scanning for IVs and scanning a
shiny into your collection, with the mode you picked staying picked. See
[IV Calculator](IV-Calculator).

**The image never leaves the phone.** The app reads the frame itself and sends the server a
few hundred bytes of JSON: species, form, CP, HP, dust, trainer level, the flags and the
level it read off the arc. The server solves that and answers. There is no upload path in
the app at all any more.

**Reading a card the game half covers.** A card does not show everything at once, so
repeated taps on the same Pokemon merge into one reading rather than each starting over,
and a frame naming a different Pokemon starts again. Beyond plain text recognition the app
recovers a nicknamed Pokemon from its candy label, revises the species when the name and
the numbers disagree, labels an Alolan, Galarian, Hisuian or Paldean form when the card
settles it and asks you when it does not, reads max HP rather than current HP, infers
shadow, purified and lucky from the power up cost, and lifts the caught on date off the
appraisal bubble.

The candy label is the trick that survives a nickname, because the game prints it whatever
the Pokemon is called. Candy is per family rather than per species, so a Hydreigon's card
says DEINO CANDY and the app works out which member of the family can actually produce the
CP and HP on screen. Two word families read correctly now, which covers the Paradox
Pokemon, the Tapu, the Mr. Mime line and Type: Null. Porygon2 keeps its digit, and a
species whose second word is a type name, such as Gouging Fire, is no longer thrown away.

**Correcting a misread species only ever walks back down the evolution line.** When the
name that was read is a real Pokemon but the numbers cannot possibly belong to it, the app
looks for an ancestor that fits, which is the observed failure: a Pikachu card read as
Raichu, a Dratini read as Dragonite. It never renames a Pokemon into something later in the
line, because that would be inventing a species rather than recovering one, and a read name
with no fitting ancestor is left exactly as it was.

**Telling a reading from a guess.** Any field the scanner worked out rather than read is
washed in yellow with a plain sentence saying where the value came from, and the wash clears
the moment you correct or confirm it. The reason is in the accessibility tree too, so it is
not carried by colour alone, and the wash holds still rather than pulsing when system
animations are turned off.

**IV Calculator.** The card a scan lands on, and openable by hand: name, form, CP, HP, dust
cost, trainer level, lucky and shadow and purified, caught date, best stat and the appraisal
stars. It answers with a circular gauge, per stat ranges and the full candidate list. A
missing dust cost no longer stops it: the app works out every bracket the CP and HP allow,
solves each, and gives you the merged answer marked as approximate.

**Pokemon Box.** A grid of everything saved against your account that pages in as you
scroll, with the capacity counter and delete. A plus button adds a Pokemon by hand when you
already know its appraisal, picking one entry per form so a Kantonian Marowak is actually
reachable. The whole box can be emptied in one go behind a typed confirmation rather than a
checkbox. The first page is cached, so the box opens without a signal.
See [Pokemon Box](Pokemon-Box).

**Raids.** Three tabs. **Bosses** lists the current rotation by tier with sprite, typing,
shiny availability, CP range, weather boosted range and how long the rotation has left on
your own clock, filterable by tier and type, each expanding to its top twenty counters with
moves and DPS. The counter maths is ported from the website and unit tested for parity, so
the ranking on the phone matches the ranking in the browser, and it runs on the phone rather
than being fetched. An **Up next** section shows rotations that are scheduled but have no
boss card yet, one row per day, with a busy day collapsing to a count. **Max Battles** lists
Max bosses by tier. **Raid Finder** is the queue and the lobby list, and is coming soon, in
early alpha. See [Raids and Counters](Raids-and-Counters).

**Raid Finder and lobbies.** Coming soon, and in early alpha. Join the matchmaking queue or
host a lobby, and work through the whole state machine on the phone: confirm attendance,
mark everyone invited, report the outcome, then rate the host out of five. Anyone in a
lobby can report anyone else from inside it, which files into the same moderator queue the
website uses. See
[Raid Finder](Raid-Finder) and [Player Reports](Player-Reports).

**Notifications.** A polled list of raids your friends are hosting, which is separate from
push: push covers your own raid, this covers somebody else opening a lobby. This arrives
with the Raid Finder, so it is coming soon and in early alpha too.

**Shinies.** Your collection as a grid with region, form, catch method and an evolved
marker, and the whole shiny dex as a checklist with search and caught or missing filters, a
caught of released counter, and a badge for a shiny that is announced but not out yet.
Tapping one of yours offers evolve, edit and delete, where evolve only offers targets the
evolution table actually allows. Adding one uses a species picker rather than free text, on
purpose, with costume, event tag, catch method and caught date, and a quantity stepper that
adds up to fifty identical shinies at once. Both tabs work offline.
See [Shiny Tracking](Shiny-Tracking).

**Adding a shiny never waits on the network.** The card writes the catch to a queue on the
phone and closes at once, and a background worker sends it when there is a connection. The
catch date is stamped when you tap Add rather than when the queue drains, so a Pokemon
logged at eleven at night and delivered the next morning still records the right day.
Queued catches are counted separately underneath the collection header rather than folded
into it, and are dimmed until the server has them. If the server refuses one outright it
becomes a card carrying the server's own reason with a Dismiss button, because a catch you
entered is real to you and dropping it quietly would look exactly like the app losing it.

That queue is why the site's shiny add accepts a retry token. Each queued catch carries one,
so a send that never got an answer can be repeated without risking a second row on your
profile. See the `client_token` note in the [API Reference](API-Reference).

**Events.** Active Now and Upcoming with art, type and dates, re-sorted on a ticking clock
so an event that begins while you are looking moves section by itself. A bell on each
upcoming card subscribes in one tap. The detail page renders the event's own body in a
sandboxed viewer with no scripts and no session, and falls back to native sections built
from the structured data when there is no body: spotlight, bonuses, raid bosses, shinies,
Community Day spawns, research steps and the breakthrough. See [Events](Events).

**Event reminders.** A switch per event plus a sheet for choosing lead times, at the start
or minutes, hours, days or a week ahead, up to five on the same event. Lead times that can
no longer fire are shown greyed with the reason rather than hidden, and a default for newly
belled events lives in App settings without ever overwriting an event you configured
yourself. If notifications are switched off for the app, the sheet says so and offers the
button to fix it.

**DPS calculator.** Pick an attacker, its two moves, a CP and optionally a target, and get
cycle DPS, fast DPS and fast energy per second with the type effectiveness multiplier. A
second tab queues several attackers against one target, adds total damage output, and leads
its target picker with the current raid bosses. Computed on the phone.
See [DPS Calculator](DPS-Calculator).

**PvP IV ranker.** Great, Ultra and Master league, a species, and a button that scores all
4,096 spreads and returns the top 25. It is a button rather than live typing because it is a
real computation, and it runs on the phone. See [PvP IV Ranker](PvP-IV-Ranker).

**Trainer directory.** A two wide grid of trainers, ordered for you by the server rather
than alphabetically: friends first, then trainers you follow, then trainers who follow you,
then trainers publishing your country and region, then everyone else. Inside each group the
website's own order survives. **You are pinned to the top** as a full width row with a quiet
"You" label, fetched on its own rather than hunted for in the list, and hidden while a
search is running so it cannot be mistaken for a result. A trainer's favourite Pokemon peeks
out from behind their avatar. A trainer who has hidden themselves from the directory is not
pinned to the top of it either. See [Trainer Directory](Trainer-Directory).

**Social, reports and profiles are native.** Following, followers and friends, the follow
and block controls on a profile, bug report and player report threads with replies and
ratings, and trainer profiles are all real screens now rather than the website in a frame.
See [Social Features](Social-Features), [Bug Reports](Bug-Reports) and
[Player Reports](Player-Reports).

**Profile and settings.** A native screen for trainer name, friend code, pronouns, avatar,
favourite Pokemon and form, location and how much of it to show, the public profile and hide
my shinies switches, and your supporter tag status. It sends only the fields you changed and
re-reads the response, because the server corrects several of them. This screen exists
because trainer name and friend code are what gate the Raid Finder (coming soon, in early
alpha), so the Raids screen sends you here rather than out to the website. See
[Accounts and Roles](Accounts-and-Roles).

**App settings.** Who you are signed in as and your role, the default reminder lead time,
how old the downloaded game data is with a button to refresh it, the version and backend it
is pointed at, and sign out.

**The admin panel is native.** Staff get the whole panel as app screens rather than the
website in a frame, presented as one tappable pill that opens a grouped picker, because the
tab strip does not fit a phone. Access is decided by what the server says the viewer may
do rather than by the role cached on the device, which is what keeps the superadmin, who is
matched by username rather than by a role column, from being locked out of their own panel.
See [Admin Guide](Admin-Guide).

**Maintenance aware.** The app reads the site's own maintenance switches, so a feature an
admin has turned off stops being offered instead of appearing broken. Everything defaults to
enabled, and a server that does not answer the question at all changes nothing, so an older
instance never hides working features. See [Admin Guide](Admin-Guide).

## What it cannot do yet

The app is in alpha, and it is worth being straight about the edges.

- **Android only.** There is no iOS build and no shared code with one.
- **Four pages are still the website inside the app**, each by decision rather than
  omission: the **store**, because checkout is a real money redirect that has to come back
  to where it left; the **translator workspace**; and **credits** and **privacy**, which are
  documents that change on the site independently of any app release and would go stale as a
  second native copy. Privacy also has to be readable while signed out. A site link that has
  a better native screen is intercepted and handed to it instead.
- **App links are declared but nothing consumes them yet.** Tapping a `pogo.hails.app` link
  opens the app on its start screen rather than the matching page. Push notifications are
  the only thing that routes you to a specific screen today.
- **The app is effectively English only.** There are German, Spanish, French and Japanese
  string files, but they carry a token set of about fifteen strings each against roughly
  twelve hundred in English, so nearly everything falls back. Two things genuinely are
  translated and both come from the server rather than the app: **species names**, so a
  German trainer sees German species names inside an English interface, and the **Pokedex
  genus and flavour text**. The site also publishes translated interface strings for the
  app, and the app does not fetch them yet, so a translation shipped on the site does not
  reach a phone without an app release. The floating bubble is English only by design, and
  the typed confirmation for emptying the box is deliberately left untranslated so the words
  you type and the words the code checks cannot drift apart. See
  [Localization](Localization).
- **A CP read off the level arc reads high**, by nothing at all up to around a tenth,
  because the arc cannot know the Pokemon's IVs and assumes the best of them. When the app
  cannot confidently find the end of the arc it leaves the CP blank for you to type rather
  than inventing one, and a cleanly read CP is never overridden by the arc.
- **The appraisal reader answers three stars or nothing.** An earned star is gold on a gold
  background and cannot be told apart by colour; an unearned one is silver and can. So the
  reader can prove a three star appraisal and otherwise says it could not read it, rather
  than guessing between one and two. Tap the stars yourself for anything else.
- **A Mega's CP cannot solve the un-Mega'd Pokemon's IVs**, and the card says so rather than
  quietly answering wrong. Mega bosses also have no counter list, because the game data
  bundle carries no Mega forms.
- **Shadow, purified and lucky are read from English words** in the game interface, so a non
  English game client falls back to the on device reading for those three.
- **Max Battles is often empty**, which is the live server's normal state rather than a
  fault.
- **Everything live is polled, not pushed over a socket**: the lobby every ten seconds, the
  raid finder, dashboard and friend notifications every thirty.
- **The Raid Finder is coming soon**, and is in early alpha when it arrives, along with the
  raid notifications and the raid lifecycle pushes that go with it.
- **The scanner captures the whole screen**, not just Pokemon GO. On Android 14 and above
  the system's own "share one app" option is the way to narrow that.

## Notifications

The app receives push notifications for the raid lifecycle: a match found, a lobby filled,
the thirty second confirm warning, a cancellation, and post raid feedback. Those ride on the
Raid Finder, which is coming soon and in early alpha. Android uses
Firebase Cloud Messaging.

It also receives **event reminders**. Tapping the bell on an upcoming event subscribes to
it with a lead time; the server resolves that against the trainer's own timezone, sends one
push when the lead time arrives and another when the event starts, and re-resolves the lot
whenever the feed moves an event or drops it.

There are **three Android notification channels**, so the importance of one can be turned
down without touching the others:

| Channel | What it carries | Importance |
|---|---|---|
| Raid Notifications | The raid lifecycle | High |
| Event Reminders | Event reminders and starts | Default |
| IV Scanner | The scanner's own ongoing notice while a capture runs | Low |

Event reminders are deliberately not high importance. A raid match is a two minute window
that is gone if it is missed; a reminder is something you asked to be told about half an
hour ahead, and interrupting someone with a banner for it is how a useful channel gets
switched off wholesale. The server names the events channel explicitly on those two push
types, which it has to do because the app's default channel is the raid one.

Nothing is scheduled on the phone. There is no alarm and no background worker for reminders:
the app registers a subscription and the server decides when the push goes out, which is what
keeps a reminder correct after the events feed moves the event. The one background worker in
the app is the shiny queue.

The server speaks both FCM and Apple's APNs, and each is silently disabled when its
credentials are absent, so a self hosted instance without push configured simply never
sends one. The environment variables are listed in [Configuration](Configuration), and the
token registry is the `mobile_device_tokens` table in the [Database Guide](Database-Guide).

## How it talks to the site

Almost everything goes through `/api/mobile/v1`, a versioned prefix that exists so the app's
routes stay stable while the web API changes underneath. Authentication is a **Bearer
token**, which is the same session token the website keeps in a cookie, so a login is a
login either way and revoking one revokes the other. There is no refresh flow: an expired
session sends you back to the sign in screen.

That tree sits deliberately **outside** the CSRF group. CSRF is checked before
authentication is consulted, so a Bearer client hitting a web route is rejected as plain
text before its token is ever read. Every route the app needs is registered inside the
mobile group for that reason.

The few pages that are still web pages get the same token a second way: the app writes it
into the WebView's cookie jar as `hgo_session` before navigating, so a page opened in the
app is a signed in page and its forms post as an ordinary same origin write. The sandboxed
viewer used for event bodies is a separate component that never receives that cookie,
because it renders scraped third party markup.

Two smaller details matter when reading a request log. Every call carries an
`X-HDG-Client` header naming the platform and build, which is what tells an app request
apart from a browser one. And the app turns a redirect to `/login` into a `401`, because a
few site routes answer an unauthenticated request with a redirect to an HTML page, which a
JSON client would otherwise read as a perfectly successful response full of empty fields.

The base URL is `pogo.hails.app` and only that host. The app deliberately does not point at
the old domain and follow the redirect: an HTTP client drops the `Authorization` header
when a redirect crosses hosts and turns a POST into a GET on a permanent redirect, so every
call would arrive signed out and every write would arrive empty.

The app also asks the site what the newest build of itself is. The site publishes that as
a bare number and nothing more: the comparison and the prompt both live on the app side. It
is a settings row rather than a file under `/static`, because everything there carries a one
year cache and would only move on a deploy, where a settings row moves on one call.

The full endpoint list, with methods, auth and rate limits, is in the
[API Reference](API-Reference).

## Privacy and permissions

The scanner captures the screen, so it is worth being plain about what happens to that
image. A capture is a **single frame**, held in memory only. It is never uploaded and never
written to disk in a release build: the app reads it, sends a few hundred bytes of JSON, and
the frame is gone. There is no image upload path in the app at all.

| Permission | Why it is needed |
|---|---|
| `INTERNET` | Backend API calls and push |
| `FOREGROUND_SERVICE` | Keeps the capture service alive while scanning |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | Required from Android 14 for MediaProjection in a foreground service |
| `SYSTEM_ALERT_WINDOW` | The floating bubble that sits over Pokemon GO |
| `POST_NOTIFICATIONS` | Raid alerts (early alpha), event reminders and the scanner's own notice, on Android 13 and above |

The session token is kept in `EncryptedSharedPreferences`, AES-256-GCM through the Android
Keystore, alongside the numeric account id the shiny queue uses to tell whose catches are
whose. The id is used rather than the username because an admin can rename an account.

## Requirements and stack

| | |
|---|---|
| Platform | Android only, minSdk 26 (Android 8.0 Oreo), compiled and targeted at SDK 35 |
| Language | Kotlin, no Java sources |
| UI | Jetpack Compose with Material 3, no XML layouts |
| Navigation | Navigation Compose. The bottom tabs are pages of one pager rather than separate destinations |
| On device OCR | Google ML Kit Text Recognition, the only reader |
| Pixel detectors | Custom bitmap analysis for the CP level arc, the appraisal badge and the Mega countdown |
| Screen capture | MediaProjection, one frame, memory only, never uploaded |
| Networking | Retrofit 2 and OkHttp 4, with a 20 MB HTTP cache |
| Images | Coil, with a disk cache sized for the shiny dex so it renders offline |
| Offline storage | A hand rolled JSON disk cache and the shiny queue. No database |
| Background work | WorkManager, used only for the shiny queue |
| Push and crash reporting | Firebase Cloud Messaging and Crashlytics |
| Dependency injection | None, on purpose: the shared pieces are Kotlin objects |
| Tests | Plain JUnit, 1,383 tests across 109 classes at build 67, with the decision logic kept free of Android types so it runs on the JVM |

A physical device is recommended over an emulator, because the overlay bubble and
MediaProjection are what the app is built around.

## Building it

The app lives in its own repository and is built in Android Studio rather than through
this project's `deploy.ps1`. It needs an Android SDK path in `local.properties` and a
Firebase project for Cloud Messaging, both of which are copied from committed `.example`
files. Point it at a different backend by changing `BASE_URL` in `api/ApiClient.kt`.

The version lives in `android/version.properties` rather than the Gradle file, and the
build fails outright if it is missing rather than quietly defaulting. The build number has
to go up for every build that leaves the machine, not just for every release, because two
uploads sharing a number cannot be told apart afterwards. Release builds are signed from a
keystore named in `local.properties` and fall back to the debug key when it is absent, so
the minified build stays testable on a machine without the real key.

Shipping is manual, with no CI: bump the build number, run the unit tests and assemble the
release APK, **install and launch that minified APK** before it goes anywhere, rewrite the
tester notes, then upload to the `early-access` group. Launching the shrunk build is not
optional caution: one earlier build shipped and crashed on launch for every tester, and
only running the minified artefact catches that class of fault.

App Links are what would let a `pogo.hails.app` link open in the app instead of a browser.
The site serves the association file at `static/.well-known/assetlinks.json`, which lists
both the debug and the release signing fingerprints, and Android verifies it at install
time, so it has to be live on the server **before** a tester installs. The app declares the
links and does not act on them yet, so today this only affects which app Android offers to
open a link with.

## Related pages

- [API Reference](API-Reference) for every mobile endpoint
- [Configuration](Configuration) for the push credentials
- [Database Guide](Database-Guide) for `mobile_device_tokens`, `user_pokemon_box` and `user_request_tokens`
- [Raid Finder](Raid-Finder) (coming soon, in early alpha), [Shiny Tracking](Shiny-Tracking), [IV Calculator](IV-Calculator) for the features it mirrors
