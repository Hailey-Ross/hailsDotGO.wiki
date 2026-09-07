# Companion App

> **In alpha, with testers.** The app is **FlexDex**, currently v0.1.0 alpha (build 67).
> It goes out through Firebase App Distribution to an invited `early-access` group rather
> than a store listing, so there is no public download link yet.
>
> **FlexDex is coming soon to an Android device near you.**
>
> **[Watch a preview of build 67](https://assets.hails.cc/flexdex/preview-build-67.mp4)**

FlexDex is the Android companion app for hailsDotGO. It signs in to the same account, reads
the same data, and writes to the same database as
[pogo.hails.app](https://pogo.hails.app), so a shiny logged on your phone is on your profile
before you put it down. It also scans a Pokemon straight off your screen while you play.

Almost the whole site is a real app screen rather than the website in a frame, and the
site's own starfield is drawn behind every one of them, so it looks like hailsDotGO rather
than a browser pointed at it.

The app is closed source. This page is the reference for what it does.

## Getting around

Five slots across the bottom, and three of them are yours. **Home** is pinned at the left
end and **More** at the right end. The three in between are picked from ten screens: Events,
Raids, Shinies, Box, Scan, Alerts, DPS, Trainers, Social and Profile. The defaults are
Events, Raids and Shinies, and everything the app can reach is also a row in **More**, so
nothing is lost by leaving it out of the bar.

You edit the bar at the bottom of the **Appearance** screen, which is also where the theming
lives.

**Make it yours.** Twelve preset colours, any colour off a wheel, or the hue Android took
from your wallpaper, in light, dark or follow the system, at three contrast levels. There is
a live preview, and a warning when a colour puts small labels near the readable limit. The
theme is applied before the first frame, so there is no flash of the wrong colour on launch,
and it repaints the floating bubble along with the app.

## What it does

**Home.** A dashboard: a button to start the scanner, your recent shinies, where you stand
in the raid finder (coming soon, in early alpha), and the current boss rotation as a
scrolling row, hardest first. A weather chip names the in game weather and the types it is
boosting, which needs a location saved on your profile.

**IV Scanner.** Tap a floating bubble while looking at any Pokemon in Pokemon GO and the app
reads the card. The result appears inside the floating window, so you can finish a scan
without leaving the game. Press and hold the bubble for its menu. It has two modes, scanning
for IVs and scanning a shiny straight into your collection, and the mode you picked stays
picked. See [IV Calculator](IV-Calculator).

**The picture never leaves your phone.** The app reads the frame itself, on the device, and
sends the server only a few hundred bytes of text: the species, CP, HP and the rest of the
numbers it needs to work out the IVs. There is no way for the app to upload an image at all.

**Reading a card the game half covers.** A Pokemon's card never shows everything at once,
because CP hides behind the model, the appraisal panel covers the numbers, and the caught
date is on another screen. So tapping the bubble again on the same Pokemon adds to the same
reading rather than starting over, and pointing it at a different Pokemon starts fresh.
Along the way it:

- recovers a nicknamed Pokemon from its candy label, including the two word families, so a
  Tapu, a Paradox Pokemon, the Mr. Mime line, Porygon2 and Type: Null all come back by name
- fixes a species when the name and the numbers cannot both be true, so a Pikachu misread as
  Raichu comes back as a Pikachu (it only ever corrects backwards down the evolution line,
  never forwards, because that would be inventing a Pokemon rather than recovering one)
- labels an Alolan, Galarian, Hisuian or Paldean form when the card settles it, and asks you
  when it does not
- reads maximum HP rather than current HP on a damaged Pokemon
- works out shadow, purified and lucky from the power up cost
- traces the level arc for the CP when the number itself is covered, gold Best Buddy arcs
  included
- tells a Mega or Primal apart from a spent cooldown by the colour of its countdown
- lifts the caught on date off the appraisal bubble

**Telling a reading from a guess.** Any field the scanner worked out rather than read is
washed in yellow with a plain sentence saying where the value came from, and the wash clears
the moment you correct or confirm it. It holds still rather than pulsing if you have system
animations turned off, and a screen reader gets the reason too, so it is never carried by
the colour alone.

**IV Calculator.** The card a scan lands on, and openable by hand: name, form, CP, HP, dust
cost, trainer level, lucky and shadow and purified, caught date, best stat and the appraisal
stars. It answers with a circular gauge, per stat ranges and the full candidate list. A
missing dust cost no longer stops it: the app works out every bracket the CP and HP allow,
solves each one, and gives you the merged answer marked as approximate. If a misread digit
makes a CP impossible, it solves again from the level arc instead of failing, and the card
says which it did.

**Pokemon Box.** Everything saved against your account, three sprites across, the way a
collection should look, paging in as you scroll. Tapping one opens the exact spread, the IV
ring, both dates and your note. Adding is scan first, with entry by hand above it for when
you would rather type, picking one entry per form so a Kantonian Marowak is actually
reachable. The whole box can be emptied in one go behind a confirmation you have to type out
rather than a checkbox you can miss. The first page is cached, so the box opens without a
signal. See [Pokemon Box](Pokemon-Box).

**Raids.** Three tabs. **Bosses** lists the current rotation by tier with sprite, typing,
shiny availability, CP range, weather boosted range and how long the rotation has left on
your own clock, filterable by tier and type, each expanding to its top twenty counters with
moves and DPS. The ranking is the website's, worked out on the phone rather than fetched, so
it matches what you see in a browser. **Max Battles** lists Max bosses by tier. **Raid
Finder** is the queue and the lobby list, and is coming soon, in early alpha. See
[Raids and Counters](Raids-and-Counters).

**The raid schedule as a calendar.** Up next is an agenda rather than a list: one row per
day with the date blocked off on the left, reaching a month out. A day with a couple of
rotations shows its bosses inline, a busy day collapses to a count and a strip of sprites,
and every rotation, both windows and a link through to the event sit behind a tap.

**Raid Finder and lobbies.** Coming soon, and in early alpha. Join the matchmaking queue or
host a lobby, and work through the whole thing on the phone: confirm attendance, mark
everyone invited, report the outcome, then rate the host out of five. Anyone in a lobby can
report anyone else from inside it, which files into the same moderator queue the website
uses. See [Raid Finder](Raid-Finder) and [Player Reports](Player-Reports).

**Shinies.** Your collection as a grid with region, form, catch method and an evolved
marker, and the whole shiny dex as a checklist with search, caught or missing filters, a
caught of released counter, and a badge for a shiny that is announced but not out yet. Every
card carries its Pokedex genus and flavour text. Tapping one of yours offers evolve, edit
and delete, where evolve only offers targets the evolution table actually allows. Adding one
uses a species picker rather than free text, on purpose, with costume, event tag, catch
method and caught date, and a quantity stepper for up to fifty identical shinies at once,
which is the Community Day pile entered once. Both tabs work offline.
See [Shiny Tracking](Shiny-Tracking).

**Adding a shiny never waits on the network.** The card closes the moment you tap Add and
the catch goes out in the background, so logging one in a dead spot costs nothing and needs
no second thought. The catch date is stamped when you tap Add rather than when it finally
sends, so a Pokemon logged at eleven at night and delivered the next morning still records
the right day. Waiting catches show dimmed and counted separately under the collection
header, and one the server refuses outright appears with the reason and a Dismiss button
rather than vanishing. Nothing can be logged twice by a retry, and the queue survives the
app being closed.

**Events.** Active Now and Upcoming with art, type and dates, re-sorted on a ticking clock
so an event that begins while you are looking moves section by itself. The detail page shows
the event's own page where there is one, and builds a native one from the data where there
is not: spotlight, bonuses, raid bosses, shinies, Community Day spawns, research steps and
the breakthrough. See [Events](Events).

**Event reminders.** A bell on each upcoming card subscribes in one tap, and a sheet chooses
the lead times: at the start, or minutes, hours, days or a week ahead, up to five on the
same event. Lead times that can no longer fire are greyed with the reason rather than
hidden, and a default for newly belled events lives in App settings without ever overwriting
an event you set up yourself. If notifications are switched off for the app, the sheet says
so and offers the button to fix it.

**DPS calculator.** Pick an attacker, its two moves, a CP and optionally a target, and get
cycle DPS, fast DPS and fast energy per second with the type effectiveness multiplier. A
second tab queues several attackers against one target, adds total damage output, and leads
its target picker with the current raid bosses. Worked out on the phone.
See [DPS Calculator](DPS-Calculator).

**PvP IV ranker.** Great, Ultra and Master league, a species, and a button that scores all
4,096 spreads and returns the top 25. It is a button rather than live typing because it is a
real piece of arithmetic, and it runs on the phone. See [PvP IV Ranker](PvP-IV-Ranker).

**Trainer directory.** A two wide grid, ordered for you rather than alphabetically: friends
first, then trainers you follow, then trainers who follow you, then trainers publishing your
country and region, then everyone else. You are pinned to the top as a full width row with a
quiet "You" label, and hidden while a search is running so you cannot be mistaken for a
result. A trainer's favourite Pokemon peeks out from behind their avatar.
See [Trainer Directory](Trainer-Directory).

**Social, reports and profiles.** Following, followers and friends, the follow and block
controls on a profile, bug report and player report threads with replies and ratings, and
trainer profiles are all real screens. See [Social Features](Social-Features),
[Bug Reports](Bug-Reports) and [Player Reports](Player-Reports).

**Profile and settings.** Trainer name, friend code, pronouns, avatar, favourite Pokemon and
form, location and how much of it to show, the public profile and hide my shinies switches,
and your supporter tag status. Trainer name and friend code are what gate the Raid Finder
(coming soon, in early alpha), so the Raids screen sends you here rather than out to the
website. See [Accounts and Roles](Accounts-and-Roles).

**App settings** carries who you are signed in as and your role, the default reminder lead
time, how old the downloaded game data is with a button to refresh it, the version, and sign
out.

**The admin panel.** Staff get the whole panel as app screens, presented as one tappable
pill that opens a grouped picker, because a tab strip does not fit a phone. See
[Admin Guide](Admin-Guide).

**Update notices.** The app checks for a newer build on launch and offers it if you are
behind, linking straight to the tester list. Dismissing one build does not silence the next.

**Maintenance aware.** A feature an admin has switched off on the site stops being offered
in the app rather than appearing broken.

## Notifications

The app sends push notifications for the raid lifecycle: a match found, a lobby filled, the
thirty second confirm warning, a cancellation, and post raid feedback. Those ride on the
Raid Finder, so they are coming soon and in early alpha.

It also sends **event reminders**. The bell on an upcoming event subscribes with a lead
time, and the server works that out against your own timezone, so a reminder stays correct
even if the event moves after you set it. Nothing is scheduled on the phone.

There are **three notification channels**, so you can turn one down in Android's settings
without touching the others:

| Channel | What it carries | Importance |
|---|---|---|
| Raid Notifications | The raid lifecycle | High |
| Event Reminders | Event reminders and starts | Default |
| IV Scanner | The scanner's own ongoing notice while a capture runs | Low |

Event reminders are deliberately not high importance. A raid match is a two minute window
that is gone if you miss it; a reminder is something you asked to be told about half an hour
ahead, and interrupting you with a banner for that is how a useful channel gets switched off
wholesale.

## What it cannot do yet

The app is in alpha, and it is worth being straight about the edges.

- **Android only.** There is no iOS build.
- **Four pages are still the website inside the app**, each by decision rather than
  omission: the **store**, because checkout is a real money redirect that has to come back
  to where it left; the **translator workspace**; and **credits** and **privacy**, which
  change on the site independently of any app release and would go stale as a second copy.
  A site link that has a better native screen is handed to it instead.
- **Tapping a `pogo.hails.app` link opens the app on its start screen** rather than the
  matching page. Push notifications are the only thing that takes you to a specific screen
  today.
- **The app is effectively English only** for now, and this is the piece actively being
  worked on. Two things are already translated, both coming from the site rather than the
  app: **species names**, so a German trainer sees German species names inside an English
  interface, and the **Pokedex genus and flavour text**. The floating bubble stays English
  by design. See [Localization](Localization).
- **A CP read off the level arc reads high**, by nothing at all up to around a tenth,
  because the arc cannot know the Pokemon's IVs and assumes the best of them. When the app
  cannot confidently find the end of the arc it leaves the CP blank for you to type rather
  than inventing one, and a CP it read cleanly is never overridden by the arc.
- **The appraisal reader answers three stars or nothing.** An earned star is gold on a gold
  background and cannot be told apart by colour, while an unearned one is silver and can. So
  it can prove a three star appraisal and otherwise says it could not read it, rather than
  guessing between one and two. Tap the stars yourself for anything else.
- **A Mega's CP cannot solve the un-Mega'd Pokemon's IVs**, and the card says so rather than
  quietly answering wrong. Mega bosses also have no counter list, because the game data
  carries no Mega forms.
- **Shadow, purified and lucky are read from the English words** in the game, so a non
  English game client falls back to reading them another way.
- **Max Battles is often empty**, which is the game's normal state rather than a fault.
- **The Raid Finder is coming soon**, and is in early alpha when it arrives, along with the
  raid notifications and the raid lifecycle pushes that go with it.
- **The scanner captures the whole screen**, not just Pokemon GO. On Android 14 and above,
  Android's own "share one app" option is the way to narrow that.
- **A busy or bright background can still beat the scan** and leave a field blank. Scanning
  again usually works.

## Privacy and permissions

The scanner captures your screen, so it is worth being plain about what happens to that
picture. A capture is a **single frame**, held in memory only. It is never uploaded and
never saved: the app reads it, sends a few hundred bytes of text, and the frame is gone.
There is no image upload path in the app at all.

| Permission | Why it is needed |
|---|---|
| `INTERNET` | Talking to the site, and push |
| `FOREGROUND_SERVICE` | Keeps the capture running while you scan |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | Required from Android 14 for screen capture |
| `SYSTEM_ALERT_WINDOW` | The floating bubble that sits over Pokemon GO |
| `POST_NOTIFICATIONS` | Raid alerts (early alpha), event reminders and the scanner's own notice, on Android 13 and above |

Your sign in is stored encrypted, using Android's own hardware backed keystore, and signing
out clears it along with anything still waiting to send.

## Requirements

| | |
|---|---|
| Platform | Android 8.0 Oreo or newer |
| Distribution | Firebase App Distribution, invited testers only, no store listing yet |
| Account | An account on [pogo.hails.app](https://pogo.hails.app), the same one you use in a browser |

A physical phone is recommended over an emulator, because the floating bubble and the screen
capture are what the app is built around.

## Related pages

- [Configuration](Configuration) for the push credentials on a self hosted instance
- [Database Guide](Database-Guide) for `mobile_device_tokens`, `user_pokemon_box` and `user_request_tokens`
- [API Reference](API-Reference) for the mobile endpoints the site publishes
- [Raid Finder](Raid-Finder) (coming soon, in early alpha), [Shiny Tracking](Shiny-Tracking), [IV Calculator](IV-Calculator) for the features it mirrors
