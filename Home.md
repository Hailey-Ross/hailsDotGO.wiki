# FlexDex

FlexDex is a fan-made Pokemon GO companion web app built in Go, with a TypeScript frontend compiled by esbuild and a MySQL database behind it. It bundles raid listings, battle math, event tracking, shiny collecting, and a full community layer (trainer directory, raid matchmaking in early alpha, trust and awards) into one self-hostable site. The site and its Android app share the FlexDex name; the repository, Go binary, systemd service and server paths keep the original hailsDotGO name. A free public instance runs at **[pogo.hails.app](https://pogo.hails.app)**.

## Highlights

- Live raid bosses and Max Battles with counter recommendations
- DPS calculator, PvP IV ranker, and a full events page sourced from LeekDuck, with a subscribable calendar feed that keeps every subscriber's local time correct
- Personal shiny collection tracker with costume, event, and duplicate tracking
- Regional shiny forms (Alolan, Galarian, Hisuian, Paldean) tracked as their own collection cards, plus per-pattern Vivillon and per-letter Unown tracking
- Data-driven costume system that renders costumed shinies on public trainer profiles
- IV Calculator screenshot scanning that reads the level arc and identifies nicknamed Pokemon by their candy
- Raid Finder with matchmaking queues, lobbies, and a behavioral trust system (early alpha)
- In-app bug reports and player (bad-actor) reports with a threaded reporter and staff messenger
- Multi-language UI with a built-in translator workspace and GitHub sync
- Public JSON API with rate limits and an unthrottled private mirror
- **FlexDex for Android**, a companion app on the same account and database, with a scanner that reads a Pokemon straight off your screen

## Find your path

### For players

Curious what each feature does? Start with [Raids and Counters](Raids-and-Counters), [DPS Calculator](DPS-Calculator), [IV Calculator](IV-Calculator), [PvP IV Ranker](PvP-IV-Ranker), [Events](Events), [Shiny Tracking](Shiny-Tracking), [Trainer Directory](Trainer-Directory), [Raid Finder](Raid-Finder) (early alpha), [Trust and Awards](Trust-and-Awards), [Bug Reports](Bug-Reports), [Player Reports](Player-Reports), and the [Store](Store). On a phone, see the [Companion App](Companion-App).

### For self-hosters

Run your own instance: [Releases and Upgrading](Releases-and-Upgrading) is the recommended starting point for installing a stable tagged version (and for moving an existing install up), [Getting Started](Getting-Started) walks through the first install in detail, [Configuration](Configuration) covers every environment variable, the [Database Guide](Database-Guide) explains the schema and migrations, [Deployment](Deployment) covers putting it on a Linux server, and [Operations](Operations) covers day-2 upkeep.

### For contributors

Hack on the code: [Building and Development](Building-and-Development) for the build pipeline and dev loop, the [Frontend Guide](Frontend-Guide) for the TypeScript side, [Localization](Localization) and the [Translator Workspace](Translator-Workspace) for translations, and [Architecture](Architecture) for how it all fits together.

> Prefer tagged [releases](https://github.com/Hailey-Ross/hailsDotGO/releases) over cloning `main` directly. `main` reflects active development and is not guaranteed to be stable.
