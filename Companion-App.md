# Companion App

> **Coming soon to Android users.** The app is in alpha (0.0.1) and is not published yet.
> This page describes what it does and how it talks to the site. There is no download
> link to give out at the moment.

hailsDotGO has an Android companion app: a native client for
[pogo.hails.app](https://pogo.hails.app) that also scans Pokemon straight off your screen
while you play. It signs in to the same account, reads the same data, and writes to the
same database as the website, so a shiny logged on your phone is on your profile before
you put it down.

It is a separate repository from the site itself.

## What it does

**IV Scanner.** Tap a floating bubble while looking at any Pokemon in Pokemon GO. The app
captures a single frame and reads it twice: on the device with Google ML Kit for an
instant answer, and against the site's own recognizer, which additionally reads the level
arc, recovers a nicknamed Pokemon from its candy label, and corrects a CP the game has
partly covered. The server reading replaces the local one when it arrives, and leaves any
field you have already corrected by hand alone. A screenshot shared into the app from
anywhere else takes the same path. See [IV Calculator](IV-Calculator).

**Pokemon Box.** Saves a scan, exact spread or approximate, and pages through everything
stored against your account. See [Pokemon Box](Pokemon-Box).

**Raids.** Bosses by tier with CP ranges, weather boosted ranges and shiny availability,
filterable by tier and type, each expanding to its top twenty counters. The counter maths
is ported from the website and unit tested for parity, so the ranking on the phone matches
the ranking in the browser. See [Raids and Counters](Raids-and-Counters).

**Raid Finder.** Join the matchmaking queue or host a lobby, with confirm, invite,
attendance reporting and post raid rating, the full state machine described in
[Raid Finder](Raid-Finder).

**Shinies.** Your collection, plus the whole shiny dex as a checklist with search and
caught or missing filters. Works offline. See [Shiny Tracking](Shiny-Tracking).

**Events.** Active and upcoming events with full detail pages. See [Events](Events).

**DPS and PvP tools**, the trainer directory, profiles, social, reports, the store and the
translator workspace. A growing number of these are native screens; the rest open signed
in inside the app, so nothing on the website is out of reach from the phone.

## Notifications

The app receives push notifications for the raid lifecycle: a match found, a lobby filled,
the thirty second confirm warning, a cancellation, and post raid feedback. Android uses
Firebase Cloud Messaging.

It also receives **event reminders**. Tapping the bell on an upcoming event subscribes to
it with a lead time; the server resolves that against the trainer's own timezone, sends one
push when the lead time arrives and another when the event starts, and re-resolves the lot
whenever the feed moves an event or drops it. Raid alerts and event reminders arrive on
separate Android notification channels, so the importance of one can be turned down without
touching the other.

The server speaks both FCM and Apple's APNs, and each is silently disabled when its
credentials are absent, so a self hosted instance without push configured simply never
sends one. The environment variables are listed in [Configuration](Configuration), and the
token registry is the `mobile_device_tokens` table in the [Database Guide](Database-Guide).

## How it talks to the site

Everything goes through `/api/mobile/v1`, a versioned prefix that exists so the app's
routes stay stable while the web API changes underneath. Authentication is a **Bearer
token**, which is the same session token the website keeps in a cookie, so a login is a
login either way and revoking one revokes the other.

That tree sits deliberately **outside** the CSRF group. CSRF is checked before
authentication is consulted, so a Bearer client hitting a web route is rejected as plain
text before its token is ever read. Every route the app needs is registered inside the
mobile group for that reason.

The full endpoint list, with methods, auth and rate limits, is in the
[API Reference](API-Reference).

## Privacy and permissions

The scanner captures the screen, so it is worth being plain about what happens to that
image. A capture is a **single frame**, held in memory only. It is never written to disk in
a release build and never stored on the server: the recognizer answers and the image is
gone. Server assisted scanning can be switched off entirely, in which case the on device
reader is the only one used.

| Permission | Why it is needed |
|---|---|
| `INTERNET` | Backend API calls |
| `FOREGROUND_SERVICE` | Keeps the capture service alive while scanning |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | Required by Android 10 and above for MediaProjection in a foreground service |
| `SYSTEM_ALERT_WINDOW` | The floating bubble that sits over Pokemon GO |
| `POST_NOTIFICATIONS` | Raid alerts on Android 13 and above |

The session token is kept in `EncryptedSharedPreferences`, AES-256-GCM through the Android
Keystore.

## Requirements and stack

| | |
|---|---|
| Platform | Android only, minSdk 26 (Android 8.0 Oreo) |
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| On device OCR | Google ML Kit Text Recognition |
| Pixel detectors | Custom bitmap analysis for the CP arc and the appraisal bars |
| Server OCR | The site's recognizer, with the on device pass as the offline fallback |
| Screen capture | MediaProjection, one frame, memory only |
| Networking | Retrofit 2, OkHttp 4 |
| Push | Firebase Cloud Messaging |

A physical device is recommended over an emulator, because the overlay bubble and
MediaProjection are what the app is built around.

## Building it

The app lives in its own repository and is built in Android Studio rather than through
this project's `deploy.ps1`. It needs an Android SDK path in `local.properties` and a
Firebase project for Cloud Messaging, both of which are copied from committed `.example`
files. Point it at a different backend by changing `BASE_URL` in `api/ApiClient.kt`.

That repository carries its own wiki for the app side: architecture, the OCR system,
Firebase setup, the build guide, and push notification notes. This page and the
[API Reference](API-Reference) cover the half that lives in the website.

## Related pages

- [API Reference](API-Reference) for every mobile endpoint
- [Configuration](Configuration) for the push credentials
- [Database Guide](Database-Guide) for `mobile_device_tokens` and `user_pokemon_box`
- [Raid Finder](Raid-Finder), [Shiny Tracking](Shiny-Tracking), [IV Calculator](IV-Calculator) for the features it mirrors
