# Orbital Tracking

## Current production status

LiveTrafficStan production includes a default-off **ORBITS** layer:

<https://livetrafficstan.syntal.workers.dev/?release=18082a1e#v=1&orbits=1>

It models a bounded 156-object CelesTrak `visual` catalog containing payloads,
cataloged rocket bodies, debris, and unknown objects. These are propagated
positions from orbital elements, not live telemetry or observations.

Current application identity:

- application source:
  [`18082a1e`](https://github.com/vasilyevstan/LiveTrafficStan/commit/18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8);
- exact merged-`main` validation:
  [36641143297](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36641143297);
- canonical deployment:
  [36642794309](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36642794309);
- Cloudflare version: `fea1642f-8b45-4801-89ae-d2a9dca554a6`;
- client asset: `assets/index-8clesHre.js`;
- deployed `index.html` SHA-256:
  `8f7da07d43d096de68adde373597d3f337ff46ec07557e429977cfa114bc16b1`;
- KV namespace: `59178d55418247c4bab473b52a5dc07d`;
- Cron: `17 */2 * * *`;
- schema: `1`;
- activation record count: `156`;
- current bootstrap digest:
  `f6183329084286f4fbb5cdfcea16e827e751569e7d5919d9e8222eadf95f017d`;
- current bootstrap retrieval time: `2026-09-29T18:52:12.000Z`;
- stable weak validator:
  `W/"f6183329084286f4fbb5cdfcea16e827e751569e7d5919d9e8222eadf95f017d"`.
- enrichment manifest: `2026-09-29-v1`, two exact-NORAD records, two
  immutable NASA JPEGs, `95,457` total bytes.

The protected deployment and full smoke passed. The first exact-source
orbital-enrichment deployment
[36627068064](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36627068064)
successfully deployed version `7b1233c9-3461-440b-ac5f-1d30b02c0525`; the
application, orbital route, and enrichment assets were healthy, but smoke
found the recurrent private-relay guest/network outage through aircraft HTTP
`502`. A supported OCI diagnostic reboot moved the unchanged instance through
`STOPPING`, `STARTING`, and `RUNNING`. Bounded probes recovered to real ADSB
JSON, and the canonical rerun above passed without an application rollback,
provider change, privacy change, or source change.

Publication recovery source
[`7899c992`](https://github.com/vasilyevstan/LiveTrafficStan/commit/7899c99212f01bb56489033fc9cd442178df7ea0)
deployed in
[36616140867](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36616140867)
with the stable project identity, independent coordinator schema, reviewed
`v2` coordinator, and the current fresh bootstrap. The route still returned
`X-LiveTrafficStan-Orbital-Source: bootstrap` at
`2026-09-29T20:31:40.271Z`, after the next `20:17Z` schedule; the first
successful scheduled KV publication remains open in
[#162](https://github.com/vasilyevstan/LiveTrafficStan/issues/162).

## What the layer means

- **Payload**, **Rocket body**, **Debris**, and **Unknown** come only from
  CelesTrak SATCAT `OBJECT_TYPE`.
- The four classes use satellite, spent-stage, fragment, and unknown-object
  symbols rather than color-only dots. The generated profiles communicate
  catalog class only, not an exact spacecraft shape.
- Current latitude, longitude, altitude, and velocity are modeled locally with
  pinned `satellite.js` 7.1.0 SGP4.
- A local view can list objects currently over the map and the first modeled
  sub-satellite ground-track crossing in the next 90 minutes.
- A selected object receives one bounded 15-minute predicted ground track.
- A whole-world view lists all valid current modeled subpoints instead of
  inventing a useful future-crossing rank.

A ground-track crossing does not prove illumination, naked-eye visibility,
operational status, powered ascent, reentry, impact, conjunction, or hazard.

## Reviewed purpose and image context

Manifest `2026-09-29-v1` adds authoritative selected-object context for
exactly two reviewed catalog identities:

| NORAD ID | Required current identity | Purpose | Image |
| --- | --- | --- | --- |
| `20580` | `HST`, `1990-037B`, `PAY` | Space-based astronomical observatory | NASA photograph `s125e011615`, 437x640 |
| `25544` | `ISS (ZARYA)`, `1998-067A`, `PAY` | Crewed microgravity science laboratory | NASA photograph `s132e012212`, 640x425 |

The lookup requires the canonical NORAD ID, current CelesTrak name,
international designator, and exact SATCAT type. It is additionally fenced by
the current feature ID, catalog snapshot digest, and manifest version. A
rename, redesignation, type change, missing record, duplicate, or stale
selection fails closed.

Purpose is a short paraphrase of the cited NASA mission source. It is never
inferred from object name, owner, launch family, orbit, catalog group, or
neighboring records. Every rocket body, debris record, and other unreviewed
payload shows an explicit purpose/image-unavailable fallback; the app never
substitutes a generic rocket, satellite, mission, or stock image.

The two photographs are byte-for-byte copies of reviewed NASA Image and Video
Library JPEG alternates under immutable same-origin paths. The UI keeps
**Photo: NASA**, the exact source link, usage-policy link, and no-endorsement
caveat visible. NASA content is generally not subject to copyright in the
United States, but NASA identifiers and insignia remain protected and are not
used as LiveTrafficStan branding.

Purpose labels require no request. An image is fetched only after exact
selection, with credentials and referrer omitted, redirects rejected, a
five-second deadline, exact media type/byte count, and SHA-256 validation.
Only then does the application create a session Blob URL. Details and later
tooltips share that validated URL; hover, theme, re-selection, and camera
movement cannot request an image. Failure is terminal for the running tab, and
obsolete work is aborted.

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
- one symbol layer driven by the feature `markerIcon`, all four orbital images
  installed in both themes, 156 whole-world source features, and recognizable
  payload/rocket-body profiles rather than circles;
- a live desktop status of `LIVE / 4 aircraft / 33 ships shown`, with all four
  aircraft visibly rendered alongside the modeled layer;
- current time-dependent summaries such as
  **ORBITS · 0 IN VIEW · 3 PASSES ≤90M** at desktop and later lower pass
  counts as the anchored time/view changed;
- zero enrichment-image requests before selection;
- exactly one uncached same-origin validated fetch each for Hubble and ISS;
- one identical validated ISS Blob URL in selected details and its later
  compact tooltip, with no hover, theme, or re-selection fetch;
- Hubble and ISS purpose text fenced correctly through A-to-B-to-A selection;
- NORAD `733`, an exact `R/B` record, retained the truthful no-purpose/no-image
  fallback and made no image request;
- a forced image failure remained terminal for the tab and did not retry;
- deterministic tests and the clean local production build separately covered
  **0 IN VIEW · 1 PASS ≤90M** and focus on COSMOS 2550 / NORAD 48865;
- exact A-to-B-to-A selection with no stale details;
- selection retained through Dark style rehydration without a refetch;
- a measured 16 px separation between status and controls at 1024, 900, and
  761 CSS pixels;
- 390x844, 390x568, and 315x517-class controls within the visual-viewport
  disclosure budget, without horizontal overflow and with attribution visible;
- selected ISS details measured 303.83 px high with a 159.98 px image at
  390x844, and 115 px high with an 87.98 px image at 390x568; both reached the
  exact scroll maximum while retaining source, rights, and map attribution;
- all 20 bounded results in the one Operations More scroll region, with no
  nested orbital-list overflow; touch, wheel, Page Down, and 25 Tab steps each
  reached the topmost final result;
- exact stack measurements of 489.515625 px against 489.52 px at 390x844 and
  329.4375 px against 329.44 px at 390x568, plus 299.859375 px against
  299.86 px with an 844 px layout / 517 px visual viewport;
- compact expanded attribution without duplicate custom OpenFreeMap or
  CelesTrak entries;
- no runtime exception and no four-times-throttled 60-second orbital-idle task
  over 50 ms.

This evidence was repeated against production source `18082a1e...` at both
390x844 and 390x568. Each run made one same-origin catalog request, contacted
no browser CelesTrak endpoint, retained one canvas through A-to-B-to-A
selection, Dark style restoration, hide/show, and touch movement, and kept
attribution visible. The exact production route still served the complete
schema-v1 156-record bootstrap with digest
`f6183329084286f4fbb5cdfcea16e827e751569e7d5919d9e8222eadf95f017d`.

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

The two reviewed enrichment images follow NASA's Images and Media Usage
Guidelines and remain outside the repository Apache-2.0 grant. The co-located
asset notice records exact source IDs, URLs, retrieval hashes, dimensions,
bytes, SHA-256 values, capture dates, modification status, requested credit,
and the no-endorsement limitation.

Canonical detail:

- [docs/orbital-tracking.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-tracking.md)
- [docs/orbital-data-source-evaluation.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-data-source-evaluation.md)
- [docs/orbital-enrichment-source-evaluation.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-enrichment-source-evaluation.md)
