# Raids and Counters

The Raids page at `/raids` shows every Pokemon GO raid boss currently in rotation, plus the separate Max Battles rotation, and tells you which attackers beat them. The list is driven by the event schedule rather than by a static snapshot, so a boss appears when its rotation actually starts and disappears when it actually ends. Click any boss card to see its top counters ranked by damage per second, or use the lookup picker to check how one of your own Pokemon performs against every current boss at once.

## Browsing the boss list

Bosses are grouped by tier with single select tabs along the top: **Mega** (the highest tier) followed by the numbered tiers such as Tier 5, Tier 3, and Tier 1, ordered highest to lowest. Only one tier is shown at a time, and the highest tier opens by default. Whatever is currently in rotation determines which tabs appear.

Below the tier tabs is a row of **type filter chips**, one per type present in the current rotation, colored to match the type. All chips start active; click a chip to hide bosses of that type, click it again to bring them back.

Each **boss card** shows:

- The boss artwork and its type badges
- The catch CP range (for example "2,217-2,303 CP")
- The weather boosted catch CP range, marked with a cloud icon
- A **SHINY** badge if the shiny form can be obtained from the raid
- A **rotation pill** saying how much longer the boss has, read on your own clock (see below)
- A Pokedex flavor text blurb, genus line, and a Legendary or Mythical badge once you click the card

## When bosses appear and disappear

A raid rotation runs from 06:00 to 22:00 **in each trainer's own time zone**, not at one moment
worldwide. The game's clock is your local clock, so a rotation ending at 22:00 has already finished
in Tokyo while it is still running in Los Angeles, and the next one has already begun in Auckland
before it starts anywhere in Europe.

The page follows that literally. A boss stays listed for as long as it is live for **anybody on
Earth**: from the moment its start time arrives in the earliest zone (UTC+14) until its end time
finally reaches the last one (UTC-12). Around a changeover the outgoing and incoming rotations
therefore both appear, for roughly 26 hours.

That overlap is real rather than a glitch, and the pill on each card tells you which side of it you
are standing on:

| Pill | What it means |
|---|---|
| Green, "Ends in 3d 4h" | Live for you right now, counting down on your own clock |
| Green, "Until Tue, Sep 8, 10:00 PM" | Live for you, but far enough out that a date reads better than a countdown |
| Blue, "Starts in 5h 20m" | Already live in the earliest time zones, not yet in yours |
| Amber, "Ended in your time zone" | Finished where you are, still running in the latest zones |

Hovering a blue or amber pill spells out the same thing in words. Nothing is ever hidden from you
early: if a boss is raidable anywhere, it is on the page.

Shadow Raids are covered by this too, and are listed under Tier 5 with the `Shadow ` prefix.

## Up next

Below the boss grid, **Up next** shows every dated rotation the site knows about, drawn as a
**calendar**: a month grid running from the current week through the week holding the last known
rotation, with each day cell listing what opens on it. Each entry shows its tier and its bosses'
sprites; up to three bosses are named outright and past that the cell gives a count instead, because
seventeen names would make one week row taller than the whole grid. A rotation that runs past the day
it opens says which date it runs to, since the cell it sits in only marks its first day.

That reach is the point. The server publishes every future rotation rather than only the soonest one
per tier, which on a typical day is something like sixteen rotations running a month out instead of
three. An event that names a different boss for every day of its week now shows every one of those
days, where previously only the next one reached the page and the rest were parsed, cached, and then
dropped.

A calendar rather than a list of cards because these rotations are wildly uneven: one habitat day of
a GO Fest can name seventeen Megas and the rotation after it names one. In a grid of equal cards the
seventeen stretch their neighbors into empty boxes; in a calendar an uneven day is simply a fuller
cell.

Anything already **live** but with no card on the grid sits in a strip above the calendar rather than
in it, because its start day is behind us and filing it there would bury it. That is the fallback
role this section has always had: if a Mega rotation has started and the server has no Mega data to
build its card from, the incoming Mega is named there and marked live, reading "Full details arriving
shortly", rather than appearing on the grid as a card with no typing. That only happens on a fresh
install, or if the Mega data fetch has failed; normally a Mega is built like anything else. See
**Under the hood**.

## Counters panel

Click a boss card and a counters table appears below the grid: the **top 20 attackers ranked by DPS**, each with its best fast move and charged move (type badges included), the resulting cycle DPS, and a TDO (Total Damage Output) estimate. Click the same card again to close the panel.

## Max Battles

If Max Battle (Dynamax) bosses are in rotation, a separate **Max Battles** section appears below the raids with its own tier tabs, again ordered highest tier first. The boss cards and click to see counters behavior work exactly like the raid section.

## Your Pokemon vs this boss

Directly above the counters table, the Pokemon saved in your [box](Pokemon-Box) are scored against
the boss you have open and ranked best first. The top five show immediately, with the rest behind a
**Show all** button. It comes first deliberately: this is the "what should I actually bring" answer,
and the top counters underneath it are the reference for what is possible at all.

Each row shows **two** DPS figures. The box records which Pokemon you own but not which moves they
know, so the first is what it does on its best moveset and the second on its worst. A single number
would present the best case as if it were certain.

A Pokemon whose IVs were never pinned down still appears, scored on the average of its candidate
spreads and tagged **approx**, rather than being dropped or quietly treated as perfect. Shadow
entries are scored with the shadow modifiers, which is usually what decides whether one of yours
beats another.

Logged out, or with an empty box, the section says so and links to where to fix it. The same
section appears under Max Battles bosses.

**How a large box is handled.** Scoring every fast and charged move pairing for 9000 Pokemon on
every boss you open is far too much work for a phone, so the box is cheaply pre-ranked first (attack
stat times the effectiveness of the species' own types against the boss) and only the best 44 are
scored properly. The pre-rank also keeps just the strongest of each species, which is what stops a
box holding six Machamps from returning the same Pokemon five times instead of five useful options.
Measured against a full 9000 entry box, this takes well under a tenth of a second and still surfaces
a strong attacker sitting at the very bottom of the box.

## Check your own Pokemon

The **Check your Pokemon** picker sits between the filters and the boss grid. Type a name, pick from the dropdown, and you get a table of that Pokemon's best moveset, DPS, and TDO against every current raid and Max Battle boss, sorted best matchup first.

A config panel lets you tune the simulation:

- **Form chips**: Normal, Shadow, and Purified for every Pokemon, plus Primal for Groudon and Kyogre. Selecting Shadow applies the Shadow combat modifiers; Primal swaps in the Primal base stats when available.
- **CP and IVs**: enter your Pokemon's actual CP and its attack, defense, and stamina IVs. The default is the level 40 perfect IV CP, but as soon as you type your real CP the tool reverse calculates the right combat power multiplier for it (see [DPS-Calculator](DPS-Calculator) for how that works).

## Under the hood

Boss data comes from **three** sources that the server reconciles against each other.

The card itself (artwork, types, shiny availability, CP ranges) comes from the pokemon-go-api project
(github.com/pokemon-go-api/pokemon-go-api), which aggregates the LeekDuck raid boss list and the Max
Battles rotation into JSON. The **timing** comes from the [events](Events) feed, which describes
every 5 star, Mega and Shadow rotation with a real start and end.

The split exists because pokemon-go-api carries no dates whatsoever. On its own it can only mirror
whatever LeekDuck last published, which meant a finished rotation stayed on the page for days: on
2026-08-27 it still listed Lunala and Mega Swampert, both of which had ended on the 25th, while the
events feed already had the Regi trio and Mega Gyarados live.

`internal/pogodata/raidschedule.go` joins the two on every rebuild:

- a boss whose rotation has closed is **dropped**
- a boss whose rotation has opened but pokemon-go-api has not listed is **added**, with its typing
  and CP ranges computed locally
- a boss that no rotation describes is **left exactly as upstream sent it**, so an Elite Raid, or
  anything the events feed has no vocabulary for yet, stays visible
- Max Battles pass through untouched, and so do Tier 1 and Tier 3 unless an event page names their
  bosses (see below), since no feed anywhere carries timing for them
- if the events feed is missing or unreadable, the raw list is served unchanged, so the page is
  never worse off than before the schedule existed

Reconciliation reruns on every events refresh, so every 30 minutes, instead of waiting on the raid
feed's own ten refreshes a day. It also reruns **at the instant a rotation opens or shuts**: the store
already knows when its own answer changes, so it sleeps until exactly that moment rather than
polling. A five minute backstop wakeup covers a cold start and an empty feed. The
[Raid Finder](Raid-Finder), which is in early alpha, reads the same reconciled list, so a lobby cannot be opened for a boss
whose rotation has already ended.

That freshness used to stop at the browser. The game data responses carried a five minute
`max-age`, which put a five minute floor under how current the grid could possibly be, so a tab left
open through a changeover kept showing the old rotation. They carry an entity tag and `no-cache` now,
which means revalidate rather than do not store: a rotation opening or closing reaches an open tab,
and the steady state is a few hundred bytes of `304` rather than a refetch. See
[Architecture](Architecture).

**Rotations announced only on an event page.** The events feed models a rotation as a "raid battles"
entry with a boss list attached, and a whole class of rotation is invisible to it. Mega Ascension
(31 August to 4 September 2026) arrived as an ordinary event with no raid data at all, yet its page
named a different Mega line up for each of five days, and pokemon-go-api had not listed any of them
either. Nothing in the app knew that Mega Victreebel, Mega Dragonite, Mega Malamar, Mega Latias and
Mega Latios were live.

The roster was already on disk. The site scrapes and caches each event's LeekDuck page to show in the
event modal, so `internal/pogodata/eventraids.go` reads the Raids section of that same cached page and
turns it into rotations. Headings scope them: a dated heading such as "Monday, August 31" gives that
boss one day, a heading such as "Throughout Mega Ascension" gives it the whole event, and a habitat
heading inherits the day from the one above it. A bare date has no year on the page, so the year comes
from the event's own span and the weekday has to agree with it or the heading is ignored.

Three rules keep it safe:

- these rotations are **additive**. They add bosses and can never remove one (the one exception is
  after the event ends, below), because an event page
  says what is running and not what is not. Mega Ascension's page says seasonal bosses keep appearing
  alongside its own, so reading it as the authority on the Mega tier would have deleted the Mega
  Gyarados rotation that was still live
- a boss is only accepted when its tier is certain, from a "Mega" name or from a heading that names a
  tier. That is the only filter. There is no cap on how many bosses a page may contribute and no limit
  on how long an event may run, because the page should always show every raid that is available; the
  tier tabs and type filter chips are there to narrow a long list
- a rotation confined to **particular venues** is not published as if it ran everywhere. An event page
  saying its raids happen at participating store locations, with remote passes disallowed, describes
  something almost nobody reading the page can actually do, and a boss like that had been sitting in
  tier 1 with a two month window. A ticketed in person event (a Wild Area) is skipped outright for
  the same reason, because its Raids section does not always say its bosses are for ticket holders
  only. GO Fest is deliberately not skipped: its global weekend puts those Megas in raids for everyone

Three further rules keep the dates honest once a rotation is read:

- **A heading that gives a range of dates keeps the whole range**, and its end is checked against the
  event's own span so a roster cannot outlive the event that announced it. A heading that puts a
  weekday before the second date is understood rather than discarded
- **A boss appearing on two different days is labeled with the right one.** Which window labels a
  shared card is decided by a total order led by how many time zones a window is currently true for.
  It was previously a ladder of pairwise rules that was not transitive, so the answer depended on the
  order upstream happened to list its events, and two bosses off the same roster could end up dated a
  day apart
- **A boss named only in a page's prose still gets its sprite.** Some Raids sections are a heading and
  one sentence, and a sentence carries no image tag, so the boss was published with an empty image.
  The Mega table supplies the artwork in that case

**Event bosses leave when the event does.** Tier 1 and Tier 3 are reached only by these additive
rotations, so nothing used to remove an event's one and three star bosses once it ended: pokemon-go-api
goes stale at every rotation boundary, and the Horizons bosses sat on the grid after the event until
upstream happened to rebuild. So an upstream card whose only evidence of being live was an event page
rotation is remembered, and once that rotation ends the card is held off the grid. The hold hands
authority straight back to upstream: it lifts the moment pokemon-go-api publishes a changed list for
that tier, or a feed rotation starts governing it, and it expires on its own after 14 days. It is
kept on disk, so a restart does not bring an ended event's bosses back.

**Costumed bosses keep their costume.** pokemon-go-api carries a form id for each boss (for example
`CHARIZARD_GOGGLES_2026`) but names a costumed boss as the plain species with the plain sprite. The
server now matches that form id against the live event page rotations for the same tier and species,
and a hit takes the page's name, costume sprite, shiny flag and end date, so the card reads
"Charizard wearing Friede's goggles" rather than "Charizard". A plain card of the same species in the
same tier is then dropped rather than listed twice. A costumed boss named only on an event page is
built locally like any other, taking its typing and stats from the species inside its name. The form
id is only used for the match and is never served, so the `/api/raids` response shape is unchanged.

The admin scraper check reports how many live rotations came from event pages and how many bosses they
supplied, so if LeekDuck reshapes a Raids section the numbers fall to zero visibly rather than the
page quietly getting shorter. It also counts costumed bosses no live event page names (a number that
rises when the Raids section reader stops working mid event) and names any card being held off the
grid after its event ended.

Those pages are re read on a 12 hour cycle normally, and **four times as often** (every 3 hours) while
their event is running or is due to open within a day. They are now the only source for a whole class
of rotation, and a 12 hour cycle against a one day window leaves the site half a rotation stale.

**Past rotations are kept.** The served raid list is warehoused on every rebuild, as a boss dimension
and a narrow appearance row per rotation, so a boss can be looked up by when it last ran. The raid
cache file itself is overwritten on every refresh and the events feed prunes a rotation shortly after
it ends, so without this nothing could answer what was in tier 5 last week. Each recorded appearance
also keeps whether the boss came from the raid feed or was built here from the rotation schedule, so a
later reader can tell a published boss from an inferred one. See the [Database Guide](Database-Guide).

**Locally computed cards.** Raid catch CP is fixed by the game at level 20, or level 25 when the
weather is boosted, with IVs floored at 10, which reproduces the published ranges exactly.

A **Mega** boss is the exception worth stating: it is fought as the Mega and **caught as the base
species**, so its CP range is computed from the base stat line, not the Mega's. Quoting the Mega's own
line put Mega Skarmory at 2049 to 2137 where 1139 to 1204 is right. The counter table still scores
against the Mega, because that is what you are fighting.

Megas need their own dataset, because nothing else the app carries describes them: `pokemon.json` and
`pokemon_types.json` have no Mega rows, and a Mega cannot be derived from its base species either. It
keeps the base stamina, but its attack, defense and typing all change. Mega Gyarados is 292/247/216
and Water plus Dark, where Gyarados is 237/186/216 and Water plus Flying, so borrowing the base
species would rank the counter table against the wrong weaknesses entirely. Those stats come from
pokemon-go-api's Mega pokedex slice, fetched on the same schedule as the raid list, and a Mega with
no entry in it produces no card at all rather than one built on a guess.

The server decides **which** bosses are listed, using the widest reading of each window; the browser
decides **what the timing says to you**, by reading the schedule's floating timestamps on your own
clock. The countdown pills therefore need no timezone setting, and there is none to configure.

Everything else happens client side in `ts/raids.ts` and the shared modules.

Counter rankings are computed in `ts/shared/counters.ts` (`calcCounters`). It iterates every Pokemon in the game data, looks up its full move pool (including elite moves, with Shadow, Mega, and Primal variants falling back to their base form's moveset), evaluates every fast plus charged move combination with the damage model, keeps each Pokemon's best pairing, and returns the top 20 by DPS. The default assumption is **level 40 (CP multiplier 0.7903) with 15/15/15 IVs**; the boss's effective defense is its base defense plus 15, scaled by the same multiplier.

The boss's defense is resolved by `bossDefense`, which falls back to the base species when the exact
form is not in the Pokemon list. That fallback matters: bosses are named with a space separated form
prefix ("Shadow Slowpoke", "Alolan Sandshrew", "Mega Blaziken") while the list holds base species
only, so before it existed 14 of 19 bosses in a live rotation resolved nothing and were scored
against a flat placeholder. Ranking within one boss was unaffected, since the defense is a constant
divisor, but every absolute DPS and TDO figure was wrong. `npm run check:box` asserts every boss on
the live board resolves a real stat.

A costumed boss is named the way its event page names it ("Charizard wearing Friede's goggles",
"Captain's Cap Pikachu"), which no prefix list can strip. When the name matches nothing, the lookup
searches it for the **longest species name appearing as whole words**, longest first so a short name
sitting inside a longer one never wins; a name that is only a species is never answered with itself.
The card's Pokedex blurb, genus and Legendary badge use the same lookup, since a costume label is not
something PokeAPI knows. `node scripts/check-costume-boss-counters.mjs` asserts every costumed boss on
the live board resolves a real stat.

The single Pokemon check (`calcSinglePokemon`) uses your configured CP multiplier and IVs instead.
`calcMovesetRange` is the same evaluation keeping both ends of the move pool rather than only the
best, which is what the box section renders. Shadow form applies a **1.2x attack bonus** and a **5/6 defense multiplier** (Shadows hit harder but take 20 percent more damage, which shrinks the TDO estimate); Purified has no combat modifier.

The damage formulas live in `ts/shared/damage.ts`: per hit damage is `floor(0.5 * power * attack / defense * effectiveness) + 1`, cycle DPS combines fast and charged moves over a full energy cycle, and TDO multiplies DPS by an estimated survival time based on the attacker's HP. A fast move that gains no energy scores 0 rather than `NaN`; that guard is load bearing for this table, because a single `NaN` made the ranking comparator inconsistent and reordered the whole list, not just its own row. Type effectiveness comes from the PoGoAPI type chart. See [DPS-Calculator](DPS-Calculator) for the formulas in full.

## Looking to actually do that raid?

Once you know which boss you want and who counters it, head to the [Raid Finder](Raid-Finder) on the Trainers page (`/trainers`) to join a matchmaking queue, get connected with a host, and coordinate in real time. The Raid Finder is in early alpha.
