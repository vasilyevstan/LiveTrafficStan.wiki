# Aircraft Plausible Routes

LiveTrafficStan can show optional callsign-based route context for one selected
live aircraft. The source is ADSB.lol's projection of VRS Standing Data. The
feature is intentionally described as **plausible**, not authoritative.

## How to use it

1. Select a live aircraft.
2. Use **Find plausible route** directly below the aircraft heading.
3. Read **Plausible origin** and **Plausible destination** only as standing-data
   context checked against the aircraft's current position.
4. Use **Refresh plausible route** only when a fresh lookup is needed.

Selecting an aircraft, reopening details, map movement, hover, polling, theme
changes, and history playback do not start a route request. Changing selection
resets the details panel to the top so the action is immediately discoverable.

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
60-second fallback cooldown. While cooling down, the action is disabled and
shows an absolute retry time. No timer starts an automatic retry.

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

The discoverability and cooldown change was delivered through:

- feature PR [#132](https://github.com/vasilyevstan/LiveTrafficStan/pull/132);
- release PR [#133](https://github.com/vasilyevstan/LiveTrafficStan/pull/133);
- production source
  [`816c6e128a2a17f9430720784d8298eb45d0970f`](https://github.com/vasilyevstan/LiveTrafficStan/commit/816c6e128a2a17f9430720784d8298eb45d0970f);
- exact-main validation run
  [36244958711](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36244958711);
- successful production deployment and smoke run
  [36245204496](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36245204496);
- Cloudflare version `624059ce-bbd1-4e70-ba1a-b13d89d01201`.

Rendered production acceptance at desktop 1280x900, 390x844, and 390x568
verified one MapLibre canvas, no horizontal overflow, action placement before
telemetry, zero request on selection, one request on activation, selection
scroll reset, bounded cooldown, cached-route retention, reachable attribution,
and no browser exception or console error.

The live-aircraft position path remains separately affected by shared
Cloudflare egress throttling and is tracked in
[#11](https://github.com/vasilyevstan/LiveTrafficStan/issues/11) and
[#130](https://github.com/vasilyevstan/LiveTrafficStan/issues/130).
