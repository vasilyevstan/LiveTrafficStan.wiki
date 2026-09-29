# Orbital Tracking

## Current production status

LiveTrafficStan production includes a default-off **ORBITS** layer:

<https://livetrafficstan.syntal.workers.dev/?release=ddc414e#v=1&orbits=1>

It models a bounded 156-object CelesTrak `visual` catalog containing payloads,
cataloged rocket bodies, debris, and unknown objects. These are propagated
positions from orbital elements, not live telemetry or observations.

Current application identity:

- application source:
  [`ddc414e`](https://github.com/vasilyevstan/LiveTrafficStan/commit/ddc414e26dd8dacb5a9d4e1f528ccec44dc0bf4f);
- compact-controls deployment:
  [36599339842](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36599339842);
- Cloudflare version: `98147f84-68c6-49c0-84a3-bc7dc1481897`;
- client asset: `assets/index-Bm-WP8Xp.js`;
- deployed `index.html` SHA-256:
  `dc2f367f02764016570915cc3706494c7c0a6dbb0f1891800720a2994ba75e74`;
- KV namespace: `59178d55418247c4bab473b52a5dc07d`;
- Cron: `17 */2 * * *`;
- schema: `1`;
- activation record count: `156`;
- activation digest:
  `2cbe00a3285c7bdfd80fe07661b6a14b48279d0629e44c026c6306bb20453d5b`;
- activation retrieval time: `2026-09-28T18:45:06.958Z`;
- stable weak validator:
  `W/"2cbe00a3285c7bdfd80fe07661b6a14b48279d0629e44c026c6306bb20453d5b"`.

The protected deployment and full smoke passed. The first exact-source attempt
[36598727844](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36598727844)
deployed the application but found the recurrent private-relay guest/network
outage through aircraft HTTP `502`. A supported OCI diagnostic reboot restored
the unchanged VPC/Tunnel path to real `200` JSON; the canonical rerun above
passed deploy, smoke, and release recording without a source change.

The restoration installed its triggers at `2026-09-28T21:46:41Z`, before the
first eligible `22:17Z` schedule. Public observations from `22:19:30Z` through
`22:31:54Z` continued to return
`X-LiveTrafficStan-Orbital-Source: bootstrap` with the exact activation
retrieval time and digest. No compatible KV publication is claimed for that
window. The bootstrap kept the layer operational; the first successful
scheduled KV publication remains open in
[#162](https://github.com/vasilyevstan/LiveTrafficStan/issues/162).

## What the layer means

- **Payload**, **Rocket body**, **Debris**, and **Unknown** come only from
  CelesTrak SATCAT `OBJECT_TYPE`.
- Current latitude, longitude, altitude, and velocity are modeled locally with
  pinned `satellite.js` 7.1.0 SGP4.
- A local view can list objects currently over the map and the first modeled
  sub-satellite ground-track crossing in the next 90 minutes.
- A selected object receives one bounded 15-minute predicted ground track.
- A whole-world view lists all valid current modeled subpoints instead of
  inventing a useful future-crossing rank.

A ground-track crossing does not prove illumination, naked-eye visibility,
operational status, powered ascent, reentry, impact, conjunction, or hazard.

## User experience

ORBITS appears in the primary **Operations** row beside **AIRCRAFT** and
**SHIPS**. It still starts off unless a remembered preference or `orbits=1`
share fragment enables it. The detailed result list and attribution remain
under **Operations -> More**.

After enable, the collapsed Operations panel remains explicit even when no
modeled point is currently overhead. A local example is
**ORBITS · 0 IN VIEW · 1 PASS ≤90M**. **VIEW** opens the existing More
disclosure and moves keyboard focus to the first modeled-object result, or
back to the already-visible ORBITS toggle when no result exists. It does not
fetch again, select an object, or move the camera.

On wider layouts the upper-left status panel mirrors the same compact ORBITS
summary and labels an eligible enabled view **Visible traffic and orbital
area**. `LIVE`, `PARTIAL`, and `OFFLINE` continue to describe only aircraft
and marine providers. The mirrored orbital clause is visual context rather
than a second ARIA live announcement. Compact mobile layouts keep provider
detail text hidden while retaining the primary ORBITS toggle and summary.

The control distinguishes:

- disabled;
- loading;
- current modeled data;
- refreshing while retaining a complete snapshot;
- stale;
- offline;
- unavailable or expired;
- invalid device clock;
- page-hidden pause;
- HISTORY pause;
- a complete catalog with no currently valid propagated positions.

Selection is separate from aircraft, vessels, weather, airports, and ports.
Traffic keeps click/touch priority. Selecting an orbital object does not move
or fit the camera. Hiding ORBITS, HISTORY, committed navigation, expiry, or a
different mutually exclusive selection clears orbital details and track.

At wide views, aircraft and ships may pause under their unchanged 100 km query
limit while modeled orbital objects remain available.

## Acquisition and privacy boundary

Browsers never contact CelesTrak. The protected Cloudflare path is:

```text
Cron, at most once every two hours
  -> one named SQLite Durable Object cadence coordinator
  -> fixed CelesTrak visual GP/OMM JSON
  -> fixed matching SATCAT JSON
  -> strict complete join and validation
  -> one atomic Workers KV snapshot
  -> GET /api/orbits/catalog
  -> dedicated browser SGP4 worker
```

No viewport, Home, geolocation, selected object, cookie, authorization, or
arbitrary browser header reaches CelesTrak. Camera, theme, selection, details,
and layer interactions cannot start provider work.

Failed, partial, malformed, oversized, or mismatched refreshes never replace
the last complete snapshot. Redirects, `403`, and `404` block further
acquisition for operator review. `429` and readable `5xx Retry-After` guidance
delay later scheduled work without immediate retry or provider fallback.

## Browser and rollback evidence

Fresh-profile production acceptance proved:

- zero catalog requests before explicit enable;
- one same-origin catalog request after enable;
- zero browser CelesTrak requests;
- exactly one primary ORBITS toggle and no duplicate under **More**;
- matching Operations and upper-left ORBITS summaries;
- **VIEW** focus on the current first result without another request,
  selection, or camera movement;
- one unchanged MapLibre canvas;
- a live desktop status of `LIVE / 4 aircraft / 33 ships shown`, with all four
  aircraft visibly rendered alongside the modeled layer;
- current time-dependent summaries such as
  **ORBITS · 0 IN VIEW · 3 PASSES ≤90M** at desktop and later lower pass
  counts as the anchored time/view changed;
- deterministic tests and the clean local production build separately covered
  **0 IN VIEW · 1 PASS ≤90M** and focus on COSMOS 2550 / NORAD 48865;
- exact A-to-B-to-A selection with no stale details;
- selection retained through Dark style rehydration without a refetch;
- a measured 16 px separation between status and controls at 1024, 900, and
  761 CSS pixels;
- 390x844 and 390x568 controls within the 58vh disclosure budget, without
  horizontal overflow and with attribution visible;
- all 20 bounded results in the one Operations More scroll region, with no
  nested orbital-list overflow; touch, wheel, Page Down, and 38 Tab steps each
  reached the final result;
- exact stack measurements of 489.515625 px against 489.52 px at 390x844 and
  329.4375 px against 329.44 px at 390x568;
- compact expanded attribution without duplicate custom OpenFreeMap or
  CelesTrak entries;
- no runtime exception and no main-thread task over 50 ms.

Rollback run
[36488117751](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488117751)
rebuilt exact pre-orbital source
`3370dfe3f1cc2614feff894643ed865978ec7edc` with an unreachable live
coordinator export, no orbital binding, and no Cron. The catalog route returned
`404` with the target release and full target smoke passed. Restoration run
`36488245592` restored the retained namespace, coordinator binding, Cron,
catalog route, and complete production smoke.

Physical iOS Safari, Android Chrome, and supported-device drag-FPS evidence
remain explicit outstanding criteria in
[#162](https://github.com/vasilyevstan/LiveTrafficStan/issues/162). Optional
globe projection remains separate in
[#163](https://github.com/vasilyevstan/LiveTrafficStan/issues/163).

## Licensing and attribution

The catalog uses CelesTrak GP/OMM and SATCAT with visible attribution and exact
source/retrieval identity. CelesTrak does not publish a conventional formal
data-license grant covering every downstream caching question, so production
uses fixed, noncommercial, minimum-necessary, attributed, value-added
presentation and must stop acquisition if provider policy becomes
incompatible.

The propagation dependency is `satellite.js` 7.1.0 under the MIT License. That
software license does not replace or expand CelesTrak data rights.

Canonical detail:

- [docs/orbital-tracking.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-tracking.md)
- [docs/orbital-data-source-evaluation.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-data-source-evaluation.md)
