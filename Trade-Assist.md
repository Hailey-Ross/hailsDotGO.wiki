# Trade Assist

Trade Assist helps trainers arrange shiny trades. Trainers mark shinies they are **Willing to Trade**, ask each other
for trades, and agree on the details in **Messaging** using ready made messages, so nobody has to type anything.
When both trainers confirm that the trade happened in Pokemon GO, the two shinies move between their collections
automatically.

Trade Assist is switched off by default. Staff can use it while it is off, so they can try it first.

## For trainers

### Marking shinies for trade
Open an entry in your **Dex** and turn on **Willing to Trade**, with an optional reason: Duplicate, Not for me, or
Event spare. Marked entries show a small **For trade** tag. To mark several at once, use **Select for trade** on the
Caught list.

- If your profile is private (or your shiny collection is hidden), nobody can see your marks. You can still share your
  list privately with a trainer once you start a conversation with them.
- Evolving a shiny removes its mark.
- Editing a shiny that is part of a trade (its form, region, costume or event) keeps it in the trade, but your partner
  is asked to review the change before anything can go ahead.

### Finding trades
On another trainer's profile, the **For trade** filter shows only the shinies they offer. Open one and tap
**Want this** to start a conversation asking for it.

### Friends and connect requests
Friends (you follow each other) can trade right away. Everyone else first sends a **connect request**:

- A request waits up to 15 days for an answer. Once accepted, the two of you can start trades for 15 days.
- A declined request only ever shows as "Not available". You can ask again once the original 15 days have passed.
- Blocking someone ends any request, connection and open trade between you.

### Messaging
**Messaging** has three tabs: **Trades** (open and agreed), **Requests** (connect requests) and **Closed**. On phones
it is the speech bubble beside the bell and a tile in **More**; on wide screens it sits in the side navigation under
"You". Its badge counts what needs your attention, and trade news also appears in the bell and as phone
notifications in your language.

In a conversation:

1. Each of you picks a shiny: **Offer one of mine**, or **Pick from their list** (their public list, or the one they
   share with you in this conversation).
2. The trainer who did not make the last change taps **Agree to this trade**. A shiny you asked for counts only
   once its owner has answered.
3. Plan it with ready made messages: suggest a time, send your trainer code, mention you need to become Good Friends
   first, and so on. You can send six messages a minute in one conversation.
4. After trading in the game, each of you answers **Did the trade happen?**
   - Both say yes: the shinies move between your collections (marked as caught by trade, today).
   - One says no: the trade closes as not verified, and nothing moves.
   - If one trainer confirms and the other never answers, the quiet trainer gets a reminder after 3 days, and after 7
     days the trade closes as "Unverified, possibly completed".
   - Once either of you has answered, the two shinies in the trade are locked: they cannot be unmarked, edited,
     evolved or removed until the trade is settled.

Conversations with no messages for 14 days disappear from both trainers' lists.

### Limits
To keep things friendly, trainers can start a limited number of connect requests and trades each day, and only so many
can wait for an answer at once. The limits grow automatically as the community grows. Sending requests very quickly
pauses new requests for a while, with the message "Slow down, our server is still processing your requests."

### Privacy and safety
- Nothing typed by a trainer is ever stored: every message is a ready made one.
- A private profile's trainer name is never shown in trade notices or phone notifications.
- You can report a trainer from a conversation; the report points staff to that conversation.

## For staff
The admin panel has a **Trades** page for moderators and admins. It lists trainers flagged for review (several trades
they said did not happen, or never answered, within 90 days), trainers the system noticed sending requests unusually
fast, and running pauses. Staff can start or end a pause, clear a record, and read any conversation (including hidden
ones) when a report points at it. Staff can never be paused, and nobody can clear their own records.

## For self-hosters
- **Database:** Trade Assist needs migration section 56 (`go run ./cmd/migrate`). New installs get it from
  `schema.sql`.
- **Switch:** Admin panel, **Pages**, "Trade Assist and Messaging (section)". Off by default.
- **Background sweep:** runs every 15 minutes inside the app (expiries, reminders, hiding idle conversations, and
  deleting hidden conversations after a year unless a report points at them). Nothing to configure.
- **Push:** trade notifications use the Android channel `trades`.

## For app builders
The companion app uses these Bearer authenticated routes under `/api/mobile/v1` (all answer 404 while Trade Assist is
off, except for staff). The `trades` key in `GET /api/mobile/v1/maintenance` says whether it is on.

| Route | What it does |
| --- | --- |
| `POST /shinies/{id}/trade` | Mark or unmark one of your shinies. |
| `GET /trades/contacts`, `POST /trades/contacts`, `POST /trades/contacts/{id}/accept`, `/decline` | Connect requests. |
| `GET /trades/threads`, `POST /trades/threads`, `GET /trades/threads/{id}` | Conversations. |
| `POST /trades/threads/{id}/messages`, `POST /trades/threads/{id}/confirm` | Send a ready made message; confirm the trade. |
| `GET /trades/threads/{id}/list` | The partner's tradeable shinies. |
| `GET /trades/notices` | Notices and unread counts. |

Message and button texts are in the localization bundle under `trade.*`.
