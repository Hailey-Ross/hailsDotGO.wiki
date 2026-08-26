# Events

The Events page at `/events` tracks every current and upcoming Pokemon GO event: Community Days, raid weekends, Spotlight Hours, GO Battle League rotations, seasonal events, and more. Cards show live countdowns, and clicking a card opens a detail view with bonuses, featured Pokemon, research, and shiny debuts. The whole list can also be subscribed to as a calendar feed, with the correct time in every subscriber's own timezone.

## Browsing events

Events are split into two sections:

- **Current**: events running right now, sorted by which ends soonest (events with no end time sort last)
- **Upcoming**: future events, sorted by which starts soonest

Each card shows the event artwork, a category badge (its heading or event type), the name, the start and end times, and a **countdown chip**: "starts in 2d 5h" for upcoming events or "ends in 3h 41m" for current ones. Countdowns refresh every minute, and past events are filtered out entirely. Names carry their real punctuation: the feed writes characters such as an ampersand in escaped form, and the server decodes them once when it stores the feed, so an event called "PokemonXP & 2026 Worlds" reads that way on the card, in the detail panel, in the artwork's alt text, and in anything you save to a calendar.

All times are displayed in **your local time** using your language's date format. Most Pokemon GO events run on local time, so what you see is when the event actually happens for you.

## Event details

Click a card to open the detail modal. It shows the artwork, badge, name, and start and end times, then the full event writeup: bonuses, featured and boosted spawns, raid bosses, field or special research, and which Pokemon debut or appear as shinies (marked with a sparkle). A link at the bottom opens the original LeekDuck page.

If the full writeup is not available for an event, the modal falls back to structured data from the feed: Community Day spawns, bonuses, shinies, and special research steps; raid day bosses and shinies; Spotlight Hour Pokemon and bonus; and the current Research Breakthrough reward.

That fallback is not permanent. A writeup can be missing simply because the server has not scraped that page yet, which is normal for a minute or two after a restart, so a failed load is remembered for only a minute. Open the event again after that and the full writeup is fetched a second time, instead of the event staying stuck on the fallback for the rest of your visit.

## Subscribe to a calendar

The **Subscribe to calendar** panel at the top of the page turns the event list into a calendar feed you can add to Google Calendar, Apple Calendar, or any app that reads iCalendar (`.ics`) links. Once subscribed, the events sit alongside your own, and you can set native reminders and alarms on them.

Tick the kinds of events you want (Community Day, Spotlight Hour, Raids, GO Battle League, Research, or **Everything**), then either **Copy link** and paste it into your calendar app's "add by URL" option, or use **Add to Google Calendar** to open Google with the feed preselected. The link uses the `webcal://` scheme, so most desktop and mobile apps hand it straight to the calendar. The feed refreshes on its own as new events are announced, so you subscribe once and leave it.

### Getting the times right

This is the part other Pokemon GO calendars usually get wrong. The feed marks each event as one of two kinds, and the calendar keeps them distinct:

- **Local events** (Spotlight Hour, Community Day, Raid Hour, and the like) happen at the same wall clock time in every region, for example 6pm local. They are written to the calendar as **floating** times with no timezone, so your app shows them at that time in whatever zone you are in.
- **Global events** (GO Battle League rotations and other worldwide moments) happen at one instant everywhere. They are written in **UTC**, so your app converts them to your local time.

Because the two kinds are never flattened into a single fixed timezone, a subscriber anywhere sees Spotlight Hour at 6pm their time and a global rotation at the correct converted time, with no manual offset to apply.

### Adding a single event

You do not have to subscribe to the whole feed to save one event. Click any event to open its detail popup, and near the times you will find two buttons. Both use the same floating versus UTC rule as the feed, so the saved event carries the correct time for wherever you are, and you can set an alarm on it.

On a phone, the **Add to calendar** button is a link to `/events/event.ics?id=<eventID>`, a one event `.ics` served with `Content-Type: text/calendar` so the phone opens it in its native calendar app: Apple Calendar on iOS (where the add sheet lets you pick which account to save into, including a Google account) and Google Calendar on Android. This is deliberately a real URL rather than an in browser blob, because a blob download of a calendar file is unreliable in mobile Safari. The single event `.ics` is generated by `EventICS` in `internal/handlers/events_ics.go`, sharing the `writeVEVENT` helper with the feed.

The **Add to Google Calendar** button is a plain `calendar.google.com/calendar/render` web link on every platform. A browser cannot reliably launch the Google Calendar app's event editor from a link (an Android `intent://` deep link was tried and dropped for that reason), so the only dependable route into a native calendar app is the `.ics` link above. That is why the two buttons swap emphasis by platform: on desktop the Google button is the primary action and the `.ics` is labelled **Download .ics**, while on a phone the `.ics` link leads (labelled **Add to calendar**) because it opens the native app, and the Google web link sits alongside it as the secondary choice. For a floating (local) event the Google link also carries a `ctz=` parameter naming your timezone, so Google lands it at the same wall clock time you see.

## Under the hood

The page is rendered by `ts/events.ts` from two server endpoints; see [Data-Sources](Data-Sources) for the upstream attribution.

**Event list.** `/api/events` serves the event feed fetched from the ScrapedDuck project (the `bigfoott/ScrapedDuck` data branch on GitHub), which machine reads LeekDuck. The server refreshes it on a slow cycle, comfortably above ScrapedDuck's requested minimum interval. Most feed timestamps are timezone-less ISO strings (for example `2026-06-20T14:00:00.000`) that JavaScript parses as local time, matching the local time semantics of most events; globally fixed events instead carry a `Z` (UTC) suffix. See [Getting the times right](#getting-the-times-right) for how the calendar feed preserves that distinction. The feed ships its `name` and `heading` fields already HTML escaped, so they are decoded once, as the feed is stored, which is the single point everything else reads from: the card, the modal, the image alt text, the Google Calendar link and the `.ics` feed all get the real character without any of them having to decode anything. The decode is deliberately narrow (only those two fields arrive escaped) and deliberately strict (only a properly terminated entity is decoded, and only when the decode consumes the whole token), so a title carrying a bare ampersand, which upstream titles do routinely, cannot be mangled.

**Calendar feed.** `/events/calendar.ics` serves the same event list as an iCalendar file (`internal/handlers/events_ics.go`). An optional `?types=` query filters to a comma separated set of event types, which the Subscribe panel builds from its toggles; an absent or empty value includes everything, and unrecognized tokens are ignored. Each event becomes a `VEVENT` with a stable `UID`, and its `DTSTART`/`DTEND` follow the source: a `Z` suffixed (UTC) time is emitted as UTC, and a timezone-less time is emitted floating so calendar clients read it in the viewer's own zone. Text fields are escaped and long lines folded per RFC 5545, and the calendar advertises a six hour refresh interval so subscribers re-poll periodically. The route is public and rate limited, and it honors the same maintenance switch as the Events page.

**Detail content.** `/api/events/{id}` serves the body of the matching LeekDuck event page, scraped server side on its own slow cycle with polite delays between page fetches. The HTML is **sanitized server side with bluemonday** before it is stored or served, only `leekduck.com` URLs are ever fetched, and relative links are resolved against the LeekDuck origin. The client caches each detail for the session and injects it directly; if a detail is empty or fails to load, it renders the structured `extraData` fallback instead, and remembers that failure for a minute rather than for the session, so a page the server had not reached yet is retried on the next open.

**Cleaning the body.** Sanitizing is not the whole job. bluemonday drops an element it does not allow but keeps the text inside it, so upstream widgets that could never work here arrived as unreadable prose: a view switch whose hidden radio inputs had been removed rendered as the bare run of text "DetailedCompact", and the LEGO store finder's search box, country list and map frame flattened into one run together line of country names. So a cleanup pass runs over the page's main content block before it is sanitized, and takes out the parts that carry no meaning once they leave LeekDuck: the event's own title and type, which the modal already prints above the body; that dead view switch; the compact chip copy of a GO Pass reward list, keeping the rank by rank table, which is the readable one; a GO Pass panel published before its rewards exist, which otherwise drew an empty title and an empty score; the store finder's controls and its map frame, keeping its heading, its description and its link to the official map; and the spacer paragraphs left around the adverts that were already stripped, which used to open almost every event with a stack of blank lines. An embedded video becomes a plain link to the video rather than vanishing, since the embed itself can never survive sanitizing.

**Cached pages know which rules made them.** Scraped pages are cached on disk, so a change to those cleanup rules would otherwise not reach a trainer until each page aged past the normal refresh window. Each cache is stamped with a version of the rules that produced it, and one written under older rules is marked stale so the next refresh pass re-scrapes it. Those pages are kept and served in the meantime, so changing the rules never blanks every event body until the refresh has finished.

**Images.** The sanitizer keeps only `src`, `alt`, `loading` and `class` on an image, so upstream `width`, `height` and inline `style` attributes never arrive and the site stylesheet is the only thing deciding how big a picture is. Every image in an event body has a size chosen here, with a cap (`max-width: 100%` and a maximum height) behind them all, so markup that changes upstream cannot render oversized and pull the modal apart.

Translated UI strings (section titles, "starts in", and so on) reach the script through the inline `EV` object defined in `templates/events.html`; see [Localization](Localization) for how that pattern works.
