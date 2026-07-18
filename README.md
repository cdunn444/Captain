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
- **Trips** — upcoming requests with status chips (pending / proposed /
  confirmed / declined), cancellation with an optional message to the crew,
  past history, the assigned crew member on confirmed bookings ("Your captain —
  James Doyle"), and one-tap **Add to calendar** (Google Calendar link or
  Apple/.ics download).

**For the firm** (switch to Management in Settings):

- **Requests** — a queue of pending bookings across all clients. Confirming
  expands into a crew picker, so accept-and-assign is one gesture. Below it:
  bookings awaiting client confirmation (withdrawable), and a collapsed log of
  recent cancellations with the client's stated reason.
- **Schedule** — a 7-day harbor calendar with a per-day timeline of every
  booking, color-coded by client, pending requests dashed, assigned crew on
  each block (unassigned confirmed work is flagged). Tapping a block opens a
  detail sheet to assign/reassign crew or cancel with a message.
- **Book** — manual bookings for the white-glove path: a client calls or
  stops by the dock, the firm enters the booking on their behalf (pick client
  → service → time). It holds the slot immediately and the client is asked to
  confirm in their app. Declines, cancels, and withdrawals all carry an
  optional "why" shown to the other party.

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

## Roadmap: the backend phase

Two headline features are blocked on shared data + a server (Supabase or
Firebase slot in behind the existing `store` API):

- **Push notifications** — "your booking was confirmed" on a locked phone.
  Installed PWAs support Web Push on iOS (16.4+) and Android, so nothing in
  the current build blocks it; it just needs a push server and real accounts.
- **Two-way Google Calendar sync** — events that appear, update, and cancel
  themselves in the client's calendar (OAuth + server-held tokens). Until
  then, the per-booking Add-to-calendar links cover the everyday need.

## Layout

```
index.html            the entire app — styles, views, store, weather engine
sw.js                 network-first service worker
manifest.webmanifest  PWA install metadata
icons/                helm mark (SVG source + rasterized sizes)
```
