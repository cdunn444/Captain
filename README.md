# Captain

Concierge yacht services in one place. Captain is the booking app for a private
yacht management firm — clients book charters, cruises, and boat care from their
phone instead of scattered texts, calls, and emails, and the management team
confirms requests and runs the day's schedule from the same app.

## What it does

**For clients** (Home · Book · Trips · Settings):

- **Home** — a daily brief: live marine weather for Nantucket Harbor
  (Open-Meteo) drives a dynamic upsell ("Glass calm today — shall we ready
  *Serendipity* for an evening cruise?"), plus today's bookings and a
  schedule-scarcity nudge ("6–8 PM is spoken for, but 5–7 PM is still open").
- **Book** — service tiles (charter, sunset cruise, fishing, lessons, cleaning,
  provisioning, maintenance, tender & toys) → day picker → live availability
  grid (booked slots are visible across all clients, so requests never collide)
  → request → pending confirmation. After booking, a contextual cross-sell:
  a charter offers provisioning, a fishing trip offers a post-trip detail.
- **Trips** — upcoming requests with status chips (pending / confirmed /
  declined), cancellation, and past history.

**For the firm** (switch to Management in Settings):

- **Requests** — a queue of pending bookings across all clients with
  one-tap Confirm / Decline.
- **Schedule** — a 7-day harbor calendar with a per-day timeline of every
  booking, color-coded by client, pending requests dashed.

Weather rules are the upsell engine: rough water sells dockside detailing,
rain sells provisioning, calm clear evenings sell sunset cruises, light chop
sells fishing. Bookings created from an upsell carry an `upsellOf` reference —
the conversion metric that matters when a real backend lands.

## Running it

No build step, no dependencies. Serve the folder statically:

```
python3 -m http.server 8000
# → http://localhost:8000
```

Handy while developing: DevTools → Application → Service Workers → "Update on
reload" (or bump `CACHE` in `sw.js`) to defeat the offline cache. Force a
weather branch with `?wx=calm`, `?wx=breezy`, or `?wx=storm`.

## Deploying

Enable GitHub Pages on this repo (Settings → Pages → Deploy from a branch →
your branch, `/ (root)`). Then install on a phone from the browser:
Safari → Share → **Add to Home Screen**. It runs standalone with the
Captain helm icon.

## Demo build notes

This is a v1 prototype: all data is seeded demo data persisted in
`localStorage` (three demo clients; reset it in Settings → Reset demo data).
There is no real auth — the Client / Management toggle in Settings stands in
for it. The entire data layer is one `store` object with async, backend-shaped
methods (`listBookings`, `getAvailability`, `createBooking`,
`updateBookingStatus`, …), so swapping localStorage for Supabase/Firebase — and
the role toggle for real sign-in — touches no UI code.

Weather is live (Open-Meteo, keyless, fetched client-side and cached for 30
minutes; stale readings are served if the API is unreachable, and the app
degrades to schedule-based upsells with no forecast at all).

## Layout

```
index.html            the entire app — styles, views, store, weather engine
sw.js                 network-first service worker
manifest.webmanifest  PWA install metadata
icons/                helm mark (SVG source + rasterized sizes)
```
