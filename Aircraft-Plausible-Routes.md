# Aircraft Plausible Routes

LiveTrafficStan can show optional callsign-based route context for one selected
live aircraft. The source is ADSB.lol's projection of VRS Standing Data. The
feature is intentionally described as **plausible**, not authoritative.

## How to use it

1. Select a live aircraft.
2. The app checks one plausible route automatically when the selected aircraft
   has an eligible identity.
3. Read **Plausible origin** and **Plausible destination** only as standing-data
   context checked against the aircraft's current position.
4. Use **Refresh** only when a fresh lookup is needed.

Hover, HISTORY, map movement, same-flight position updates, and theme changes
do not start a route request. Reopening a cached exact flight shows its route
without a request. Changing selection resets the details panel to the top so
the compact route status or result is immediately visible.

## What the result means

The browser requires:

- an exact normalized ICAO airline callsign;
- a canonical six-character ICAO24 address;
- a finite current position;
- valid bounded airport fields and coordinates; and
- a current position within the larger of 50 NM or 20 percent of at least one
  consecutive great-circle route segment.

That check rejects obvious mismatches but does not prove the route is current.
The result may be stale or wrong. It is not a filed flight plan, schedule,
date-specific departure or arrival, diversion, cancellation, airport board, or
operational status.

## Request and failure behavior

The browser makes one credential-free GET to the fixed
`https://vrs-standing-data.adsb.lol/routes` origin. It rejects redirects,
disables browser request caching, uses a ten-second deadline, and limits the
response to 32 KiB.

Only one route request is active. A readable numeric or HTTP-date
`Retry-After` is honored up to five minutes. Other provider failures use a
60-second fallback cooldown. While cooling down, manual retry or refresh is
disabled and the card shows an absolute retry time. No timer starts an
automatic retry, including when the deadline elapses while the aircraft stays
selected.

Successful exact-identity results may remain in a 32-entry, six-hour
current-tab cache. A cached result stays visible during cooldown, but refresh
remains disabled. Unavailable and failed results are not cached.

## Privacy, storage, and attribution

The request contains the normalized callsign in the provider URL and ordinary
browser network metadata. It sends no application credential. Route data,
URLs, airports, and attribution are not written to Web Storage, IndexedDB,
traffic history, the Service Worker, Worker Cache API, KV, R2, or a Durable
Object.

The result visibly credits
[ADSB.lol](https://www.adsb.lol/) and
[VRS Standing Data](https://github.com/vradarserver/standing-data). ADSB.lol
public data is identified as ODbL 1.0; the underlying VRS Standing Data
repository applies CC0 1.0.

## Release evidence

Automatic lookup and the compact card were delivered through Issue
[#155](https://github.com/vasilyevstan/LiveTrafficStan/issues/155), feature PR
[#156](https://github.com/vasilyevstan/LiveTrafficStan/pull/156), ancestry PR
[#157](https://github.com/vasilyevstan/LiveTrafficStan/pull/157), and release
PR [#158](https://github.com/vasilyevstan/LiveTrafficStan/pull/158).

- Production source:
  [`3370dfe`](https://github.com/vasilyevstan/LiveTrafficStan/commit/3370dfe3f1cc2614feff894643ed865978ec7edc)
- Exact-main validation:
  [36299844911](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36299844911)
- Deployment and smoke:
  [36299895010](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36299895010)
- Cloudflare version: `0cbc0b5d-2e7b-49f0-b649-a2d22ac3a83c`
- Deployed `index.html` SHA-256:
  `79cf1da10b42fccef71d5523f4076612c489912fc4a64967f8bead555e745574`

Rendered production acceptance selected live `BTI877`, observed exactly one
route request, rendered TLL to BCN, and observed no additional route request
after an aircraft polling refresh. A second live `FIN7DE` selection rendered
HEL to TLL. The card retained its short caveat and both attributions with one
MapLibre canvas and zero horizontal overflow at desktop and 390x844.

The original explicit-action/cooldown release remains historically recorded in
[#131](https://github.com/vasilyevstan/LiveTrafficStan/issues/131), PRs
[#132](https://github.com/vasilyevstan/LiveTrafficStan/pull/132) and
[#133](https://github.com/vasilyevstan/LiveTrafficStan/pull/133).
