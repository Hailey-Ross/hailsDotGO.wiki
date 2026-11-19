# Support FlexDex (donations)

> **Not implemented yet.** Donations are not set up: payments are not configured, no items are offered, and the page
> says so. It stays visible on purpose. Everything below describes how it will work once it is switched on.

FlexDex is made and run by one person, for fun. The **Support FlexDex** page at `/support` (the old `/store` address
redirects there) is where people will be able to make an optional donation toward the site's running costs.
Everything on the site stays free for everyone.

## Cosmetics only

Since 2026-11-18, supporting the site only ever gives **cosmetics**, never an advantage:

- a **supporter badge** (DONATOR) and a **rainbow name** in the [Trainer Directory](Trainer-Directory),
- a **custom title**: a staff-reviewed custom tag in a color of your choosing (below),
- possibly, later, username effects and colors. Nothing beyond that is planned.

Removed on 2026-11-18, and no longer part of any donation: Raid Finder queue priority, pre-queueing for donors
(pre-queueing is staff only), a trust score bonus, and featuring supporters at the top of the directory. A database
that still holds the old "Priority Pass" item never offers or sells it, and fresh installs no longer seed it.

## Items

The seeded catalog (from `schema.sql`; admins can toggle items and add more):

| Item | Slug | Price | Billing | Benefit |
|---|---|---|---|---|
| Supporter Pack | `supporter` | $2.99 | Bimonthly (60 days) | `supporter`: submit a staff-reviewed custom title for your profile, recolor it, and show a supporter badge |

A `super_donator` benefit exists for higher-tier items; it now only means the supporter badge and the rainbow name.

Item types are `one_time`, `monthly`, or `bimonthly`. Monthly donations expire 30 days after completion and bimonthly
after 60; `one_time` never expire (and cannot be made again while still active). There is no auto-renewal: each term
is a separate checkout. Supporters can **cancel** an active monthly or bimonthly donation from the page, which ends it
immediately.

## Donation flow

1. The user posts `/store/checkout` with an item slug. The server creates a PayPal order (`intent: CAPTURE`, USD) with
   return and cancel URLs pointing back at the site, records a `pending` row keyed by the PayPal order id, and
   redirects the user to PayPal's approval page.
2. **Return path**: PayPal sends the user back to `/store/return?token=<orderID>`. The server captures the order,
   marks it `completed`, stamps the expiry from the item type, and shows the thank you message on `/support`.
3. **Cancel path**: `/store/cancel` marks the pending row `cancelled`.
4. **Webhook path**: PayPal also posts `CHECKOUT.ORDER.APPROVED` to `/api/store/webhook`. If the user approved payment
   but never made it back to the return URL, the webhook captures and completes it instead. The endpoint verifies the
   transmission signature against the configured webhook id via PayPal's verification API, always answers 200 so
   PayPal does not retry, and ignores anything that fails verification or is not pending. It is the one CSRF-exempt
   route in the app (see [Architecture](Architecture)).

The checkout, return, cancel and webhook routes keep their `/store/...` paths because PayPal is configured with them.

## Custom titles (Supporter Pack)

Supporters can request a custom colored tag, shown next to their name everywhere tags appear:

- **Submit** a name (up to 32 characters) and color from the Support or settings page. Submitting requires an active
  Supporter Pack.
- The request enters staff review with states `pending`, `approved`, `rejected`, or `revision`:
  - **Approved**: the tag is created and assigned. Staff approval double-checks the pack is still active.
  - **Rejected** (with a reason): a **7-day cooldown** starts before a fresh request can be submitted.
  - **Revision requested** (with notes): the user may resubmit immediately, no cooldown.
- You can only have one pending or approved request at a time. If an approved tag is later rejected, it is removed
  from the profile.
- **Color changes** to an approved tag are self-service but rate limited to **5 changes per 30 minutes**.

The review queue lives in the admin panel; see the [Admin Guide](Admin-Guide).

## Operator setup

Donations are off until both of these are true:

1. The `store_enabled` site setting is on (toggled from the admin Settings tab, Admin+). This also controls whether
   the Support link shows in the menus.
2. PayPal credentials are configured. Without them the page can still be shown, but it says donations are not set up
   yet (`PayPalReady` is false and order creation fails safely back to the page with an error message).

### PayPal configuration

Create a REST app in the PayPal developer dashboard and set these environment variables (see
[Configuration](Configuration) for the full env reference):

| Variable | Meaning |
|---|---|
| `PAYPAL_CLIENT_ID` | REST app client id |
| `PAYPAL_CLIENT_SECRET` | REST app secret |
| `PAYPAL_MODE` | `live` for production; anything else (or unset) uses the sandbox (`api-m.sandbox.paypal.com` vs `api-m.paypal.com`) |
| `PAYPAL_WEBHOOK_ID` | The id PayPal assigns when you register the webhook |

Register a webhook in the PayPal app pointing at `https://your.site/api/store/webhook`, subscribed to
**`CHECKOUT.ORDER.APPROVED`**, and put the resulting webhook id in `PAYPAL_WEBHOOK_ID`. Without it, webhook signature
verification fails closed and only the browser return path completes donations.

OAuth tokens are fetched with the client credentials grant and cached in-process until shortly before expiry.

### Managing the catalog

Items live in the `store_items` table (name, slug, description, price in cents, type, benefit, active, sort order).
The admin Donations tab lists them and toggles `active`; adding items or changing prices is done in the database.
Donations keep a full status history (`pending`, `completed`, `refunded`, `cancelled`) joined to the user and item.
