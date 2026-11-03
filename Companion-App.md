# Companion App

> **In alpha, with testers.** The app is **FlexDex**, v0.1.0 alpha. Testers are on
> **build 71**. Builds 72 to 74 exist on the developer's phone only, so anything marked
> **build 74** below is written up but has not reached anybody else yet. It goes out through
> Firebase App Distribution to an invited `early-access` group rather than a store listing,
> so there is no public download link yet.
>
> **FlexDex is coming soon to an Android device near you.**
>
> **[Watch a preview of build 67](https://assets.hails.cc/flexdex/preview-build-67.mp4)**,
> the only recording there is. It was made before the app spoke five languages and before it
> could read your IVs off the appraisal bars, so both are missing from it.

The FlexDex Android app is the companion to the website. It signs in to the same account, reads
the same data, and writes to the same database as
[pogo.hails.app](https://pogo.hails.app), so a shiny logged on your phone is on your profile
before you put it down. It also scans a Pokemon straight off your screen while you play.

Almost the whole site is a real app screen rather than the website in a frame, and the
site's own starfield is drawn behind every one of them, so it looks like the website rather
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

**Five languages.** English, German, Spanish, French and Japanese, across every screen a
trainer uses. There is no language picker inside the app, on purpose: FlexDex follows the
phone. On Android 13 and newer you can give this one app its own language in Settings,
System, Languages, App languages, and FlexDex follows that rather than keeping a setting of
its own.

Pokemon names and the Pokedex genus and flavor text follow the phone too. They used to follow
the language saved on your account instead, which is how a German account on an English phone
ended up showing German Pokemon names inside an English app. One setting decides it now.
See [Localization](Localization).

The app can also set the **language saved on your account**, which decides the text the server
writes rather than the text the app draws. That was previously changeable only on the website,
so a trainer who never opened the site was stuck with English from the server no matter what
their phone was set to.

Typing a Pokemon by name works in any of the five languages everywhere the app asks for one,
including when you add a catch. Whatever you type is recorded under the English name, so a
collection stays joinable to the shiny dex however it was entered.

**Make it yours.** Twelve preset colors, any color off a wheel, or the hue Android took
from your wallpaper, in light, dark or follow the system, at three contrast levels. There is
a live preview, and a warning when a color puts small labels near the readable limit. The
theme is applied before the first frame, so there is no flash of the wrong color on launch,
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
sends the server only a few hundred bytes of text: the species, CP, HP, the rest of the
numbers it needs to work out the IVs, and the three IVs themselves when it managed to read the
bars. There is no way for the app to upload an image at all.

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
- tells a Mega or Primal apart from a spent cooldown by the color of its countdown
- lifts the caught on date off the appraisal bubble

**Reading your exact IVs off the appraisal bars (build 74).** Open the appraisal screen and
the scanner measures the three bars drawn under Attack, Defense and HP. Their length is the
IV, so where a scan used to answer with a dozen spreads that all fit the same CP and HP and
leave you to pick one, it now answers with your spread.

It is all three or nothing. Every bar has to pass a series of checks before it counts, and if
any of them fails the app says nothing rather than guessing at a number, because a confidently
wrong Defense is worse than a blank one. A zero is a real reading, not a failure. If you scan
the same Pokemon twice and the two readings disagree, both are dropped rather than one being
picked, since there is no honest way to choose.

What it reads goes up to the site as three numbers, along with everything else, and the answer
comes back pinned to that spread. If those numbers fit nothing the site can solve, it sends
back the full list and says it could not use them, so a bad reading can never hide a correct
answer from you.

It also fills in something the star badge never could. A zero star appraisal is gold on gold
and cannot be told apart by color, so the badge reader says nothing rather than claim it. With
the bars read, the app works the star band out from the IVs instead, and a zero star Pokemon
finally fills its own row.

**Your correction always wins.** Tap a star rating or a best stat that disagrees with the bars
and the app drops its own reading so your answer is the one that counts. Tap one that agrees
and the reading stays. A tie counts as agreement: on a 15/15/14 both Attack and Defense are
correct answers, and tapping either keeps the spread.

**Telling a reading from a guess.** Any field the scanner worked out rather than read is
washed in yellow with a plain sentence saying where the value came from, and the wash clears
the moment you correct or confirm it. It holds still rather than pulsing if you have system
animations turned off, and a screen reader gets the reason too, so it is never carried by
the color alone.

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
card carries its Pokedex genus and flavor text. Tapping one of yours offers evolve, edit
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
same event. Lead times that can no longer fire are grayed with the reason rather than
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
result. A trainer's favorite Pokemon peeks out from behind their avatar.
See [Trainer Directory](Trainer-Directory).

**Social, reports and profiles.** Following, followers and friends, the follow and block
controls on a profile, bug report and player report threads with replies and ratings, and
trainer profiles are all real screens. See [Social Features](Social-Features),
[Bug Reports](Bug-Reports) and [Player Reports](Player-Reports).

**Profile and settings.** Trainer name, friend code, pronouns, avatar, favorite Pokemon and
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

Bug and player report activity (a reply, an invite, a thank you when your report led to
action) is pushed too, and tapping one opens that report.

There are **four notification channels**, so you can turn one down in Android's settings
without touching the others:

| Channel | What it carries | Importance |
|---|---|---|
| Raid Notifications | The raid lifecycle, plus report replies, invites and thank yous | High |
| Event Reminders | Event reminders and starts | Default |
| Admin alerts | Staff only: new and reopened reports, assignments, staff copies of replies, costumes waiting for review | Default |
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
- **Anything the site sends stays English**, even with the app in another language: event
  names and descriptions, raid boss and host names, costume labels, report threads, and most
  error messages. The app asks for its own language on every request and the site does not
  read that yet, which is the piece actively being worked on. See [Localization](Localization).
- **The admin panel is English only**, deliberately, and so are the pronoun choices on your
  profile. The words you pick there are published to everybody else exactly as you stored
  them, so translating the buttons would commit you to a phrase in a language the person
  reading your profile may not share.
- **A CP read off the level arc reads high**, by nothing at all up to around a tenth,
  because the arc cannot know the Pokemon's IVs and assumes the best of them. When the app
  cannot confidently find the end of the arc it leaves the CP blank for you to type rather
  than inventing one, and a CP it read cleanly is never overridden by the arc.
- **The star badge alone still answers three stars or nothing.** An earned star is gold on a
  gold background and cannot be told apart by color, while an unearned one is silver and can.
  So the badge can prove a three star appraisal and otherwise says it could not read it. This
  matters much less than it did: when the bars are read the app works the band out from the
  IVs and fills the row exactly, badge or no badge. It is only when the bars cannot be read
  that you are back to tapping the stars yourself.
- **The bar reader needs Pokemon GO itself to be in English**, whatever language FlexDex is
  in. It finds the three bars by looking for the words Attack, Defense and HP on the screen,
  so a German or Japanese game client gets no bar reading and no appraisal reading at all.
  Everything else about the scan still works.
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
