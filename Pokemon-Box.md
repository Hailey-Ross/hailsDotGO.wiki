# Pokemon Box

`/box`, in the sidebar as **My Pokémon**. Logged in only.

The box is the set of Pokémon a trainer has saved. It is not just a record: the
[Raids](Raids-and-Counters) page scores everything in your box against whichever boss you have
open, so what is in here decides what that page can tell you.

## Getting Pokémon in

Two routes, and they suit different situations.

**Save to Box from the [IV Calculator](IV-Calculator).** Best for a fresh catch whose IVs you do
not know. The calculator works them out from CP, HP and stardust, and saves the full candidate set
when it cannot narrow the spread to a single answer.

**Add by hand, on this page.** Best for a Pokémon whose appraisal you already know. Pick the
species, set CP, level and the three IVs, mark it Normal, Shadow or Purified, and add an optional
note. There is a link across to the calculator for the case where you do not know the IVs.

Until this page existed, those were not both available: the calculator was the only way in, plus
the companion app, which has not been released.

## What is stored

| Field | Notes |
|---|---|
| Species and form | Form is the game's own form name (Normal, Alola, Galarian, Therian, costumes) |
| Shadow / purified | A separate axis from form, added in migration 47. `NULL` means not recorded, which is different from "no" |
| CP and level | Level is a half step value, 1 to 50 |
| The three IVs | Nullable. When the calculator could not pin the spread down, the candidate set is stored instead |
| Note | Free text, up to 160 characters |

## Form art

A box entry draws the sprite of the form it actually is, not the species' default one.

That needs saying because it cannot be worked out from the dex number. Both Zacian rows in the
game data carry `pokemon_id` 888, so a page that drew the dex sprite showed Hero of Many Battles
next to the text "(Crowned_sword)". The species plus the stored form name is the only pair that
identifies the art, so the server resolves it once and hands it to every client, the website and
the [companion app](Companion-App) alike.

Most forms have no distinct art and correctly fall back to the species sprite: every costume,
every Mega, and forms such as Necrozma Ultra and Galarian Zen Darmanitan. Around eighty do
resolve to their own picture, including the regional forms, the Tauros paldean breeds, the
Crowned formes, the Therian formes, the Oricorio styles, the Unown letters and the Vivillon
patterns. The sprite is never the shiny one; the box has no shiny concept, which is what the
[Shiny Tracking](Shiny-Tracking) collection is for.

## Limit

Each account can store up to **9000** Pokémon. Attempting to save a 9001st returns HTTP 409 with
`{"error": "It's over 9000!"}`. Remove old entries to free up space.

## Validation

`POST /api/iv/pokemon` bounds CP (10 to 9999), level (1 to 50), the three IVs (0 to 15), the form
string and the note length, and enforces the box limit. The IV bounds and the form check were added
when this page shipped: before that the endpoint was only reachable from the calculator, which
could not produce an out of range value.

## Endpoints

All require a session, and all sit behind CSRF.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/iv/pokemon?limit=&offset=` | List, newest first. Default limit 50, maximum 200 |
| `POST` | `/api/iv/pokemon` | Add one |
| `DELETE` | `/api/iv/pokemon/{id}` | Remove one, immediately and permanently |

## How the Raids page uses it

See [Raids and Counters](Raids-and-Counters). In short: every entry is scored against the open boss
and ranked, the best five shown with the rest behind an expander. Because the box records which
Pokémon you own but not which moves they know, each row shows the best and the worst moveset rather
than a single figure. An entry whose IVs were never resolved is scored on the average of its
candidates and marked as approximate.
