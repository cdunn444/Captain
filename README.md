# Captain

Concierge yacht services in one place. Captain is the booking app for a private
yacht management firm — clients book charters, cruises, and boat care from their
phone instead of scattered texts, calls, and emails, and the management team
confirms requests and runs the day's schedule from the same app.

## What it does

**For clients** (Home · Book · Trips · Settings):

- **Home** — a boater's brief: live conditions for Nantucket Sound (Open-Meteo),
  **tide times with rate of rise/fall** (NOAA), a link to the full NOAA nearshore
  forecast, and one plain, informational line ("Light air and easy seas — good
  stretch to be out"). Plus today's bookings and, when the firm schedules
  something for you, a **"New from your captain"** card.
- **Book** — each service has its own flow that fits how it actually works:
  - **Charter / Lesson** — day → start time → duration → comments, booked against
    a live availability grid (booked hours are visible across all clients, so
    requests never collide). Charters can add **provisioning** with one toggle.
  - **Fishing Charter** — pick a *day only*; the captain sets the exact time by
    the tide and you're notified.
  - **Cleaning** / **Provisioning** — pick a day and **morning or afternoon**
    (no fussy duration), with a comment box for what needs attention.
  - **Open / Close Boat** — open (optionally "by 10 AM") or close, with a
    provisioning add-on.
- **Trips** — upcoming and a **Service history** section (every past visit with
  the crew who serviced the boat — "Serviced by James Doyle"). Status chips,
  cancel-with-a-message, the assigned crew on confirmed trips, and one-tap
  **Add to calendar** (Google Calendar or Apple/.ics).

**For the firm** (switch to Management in Settings):

- **Requests** — pending client requests (Confirm expands into a crew picker,
  so accept-and-assign is one gesture; crew who are off that day are greyed
  out). Fishing day-requests get **Set time & confirm**. A **Change requested**
  section surfaces firm bookings a client asked to adjust, and a collapsed log
  of recent cancellations shows each stated reason.
- **Schedule** — a 7-day harbor calendar. Timed bookings sit on the hour
  timeline (color-coded by client, assigned crew on each block, unassigned work
  flagged); half-day and day-request items ride a strip above it. Crew days off
  are noted per day. Tapping anything opens a detail sheet to assign/reassign,
  set a fishing time, add it to a calendar, or cancel with a message — plus the
  boat's recent service history.
- **Book** — manual bookings for the white-glove path (a client calls or stops
  by the dock). The firm enters it on the client's behalf; it's **confirmed
  immediately and holds the slot**, and the client is **notified** (not asked to
  approve) — they can tap "Request a change" if the timing doesn't work.
- **Team** (in Settings) — the crew roster with roles and descriptions; add or
  remove employees and mark **days off** (which then block assignment and show
  on the schedule).

The Home brief is a utility, not a sales engine: conditions and tides help the
client decide when to be on the water, and booking-ahead visibility protects the
firm from last-minute collisions.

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

## Weather & tides data

Conditions come from **Open-Meteo** (keyless, fetched in the browser). Tides come
from **NOAA CO-OPS** (Tides & Currents, station 8449130 — Nantucket Island):
next high/low, whether the tide is rising or falling, and an approximate rate.
The "Full nearshore forecast" link goes to the **NWS** Nantucket Sound coastal
waters page. All of it is keyless and fetched client-side, cached (30 min for
conditions, 6 hr for tides), and degrades gracefully — a stale reading if the
API is briefly unreachable, and the NOAA link as the guaranteed floor if tide
data can't be fetched at all. Station and marina are config constants at the top
of the script. (Note: NOAA/weather.gov are reachable from a real browser; the
live tide fetch just needs a device on the open internet to confirm.)

## Roadmap: the backend phase

Blocked on shared data + a server (Supabase or Firebase slot in behind the
existing `store` API):

- **Push notifications** — "your booking was confirmed" on a locked phone.
  Installed PWAs support Web Push on iOS (16.4+) and Android, so nothing in the
  current build blocks it; it just needs a push server and real accounts.
- **Set-and-forget personal calendars** — a subscribable, self-updating calendar
  feed per client and crew member, so bookings appear and change in their own
  calendar without opening the app (a hosted per-person feed + OAuth). The
  per-booking Add-to-calendar links cover the everyday need until then.

## Layout

```
index.html            the entire app — styles, views, store, weather engine
sw.js                 network-first service worker
manifest.webmanifest  PWA install metadata
icons/                helm mark (SVG source + rasterized sizes)
```
