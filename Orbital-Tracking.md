# Orbital Tracking

## Scope and current production

Issue
[#162](https://github.com/vasilyevstan/LiveTrafficStan/issues/162)
established the default-off **ORBITS** layer. Issue
[#211](https://github.com/vasilyevstan/LiveTrafficStan/issues/211)
expands it to a curated multi-group catalog, deterministic zoom tiers,
complete local discovery, predecessor-compatible schema negotiation, and
measured 512-record performance.
Issue
[#239](https://github.com/vasilyevstan/LiveTrafficStan/issues/239)
restores compact rendered/pass counts and makes exact reviewed Hubble and ISS
objects recognizable on the map.
Issue
[#257](https://github.com/vasilyevstan/LiveTrafficStan/issues/257)
adds a separate default-off bounded Starlink child that validates the complete
official paired population but publishes only a deterministic 150-record
inclination/RAAN systematic sample.

The current exact application release is
[`bba0bf4f`](https://github.com/vasilyevstan/LiveTrafficStan/commit/bba0bf4f7a69939e3c07fbeb24470fa959f6f20a),
deployed by protected run
[36997443034](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36997443034),
successful attempt 3. Protected restoration run
[36998245095](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36998245095)
returned it as running Cloudflare version
`146e74df-c960-4a41-bc0c-6d5b9fa0d660`. It uses KV namespace
`59178d55418247c4bab473b52a5dc07d` and Cron `17 */2 * * *`.

Coordinated delivery used:

- [#231](https://github.com/vasilyevstan/LiveTrafficStan/pull/231) for the
  nine vessel silhouettes;
- [#232](https://github.com/vasilyevstan/LiveTrafficStan/pull/232) for the
  schema-2 source contract and compatibility bundle;
- [#233](https://github.com/vasilyevstan/LiveTrafficStan/pull/233) for the
  browser controller, worker, map, and discovery surface;
- [#234](https://github.com/vasilyevstan/LiveTrafficStan/pull/234) for ancestry
  synchronization;
- [#235](https://github.com/vasilyevstan/LiveTrafficStan/pull/235) for release.
- [#243](https://github.com/vasilyevstan/LiveTrafficStan/pull/243) for compact
  rendered/pass counts and exact ISS/Hubble map labels;
- [#246](https://github.com/vasilyevstan/LiveTrafficStan/pull/246) for the
  checked map follow-up release.
- [#258](https://github.com/vasilyevstan/LiveTrafficStan/pull/258) and
  [#260](https://github.com/vasilyevstan/LiveTrafficStan/pull/260) for the
  bounded Starlink layer and release;
- [#264](https://github.com/vasilyevstan/LiveTrafficStan/pull/264) and
  [#267](https://github.com/vasilyevstan/LiveTrafficStan/pull/267) for
  bootstrap-derived cadence seeding and the coordinated production release.

Orbital objects remain modeled context, not traffic observations:

- exact type comes only from CelesTrak SATCAT;
- latitude, longitude, altitude, and velocity are propagated from GP/OMM
  elements with pinned `satellite.js` 7.1.0 SGP4;
- no point is live telemetry or an optical observation;
- a ground-track crossing does not prove illumination or naked-eye visibility;
- powered ascent, reentry, impact, conjunction, hazard, and operational status
  are outside this feature.

## Curated source contract

Schema/source-contract 2 uses the fixed ordered CelesTrak groups:

1. `visual`
2. `stations`
3. `weather`
4. `gnss`
5. `science`

The immutable bootstrap
`/orbital-data/curated-2026-09-30-v1/catalog.json` contains 462 unique records:

- `369 PAY`;
- `91 R/B`;
- `2 DEB`;
- 239,460 normalized bytes;
- canonical digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`;
- file SHA-256
  `9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`.

All five GP/SATCAT group pairs must validate independently before one strict
NORAD-ID union is built. Identity and SATCAT type must agree across groups.
Newest valid OMM epoch wins; an equal-epoch propagation conflict rejects the
complete refresh. Public records stay numerically ordered by NORAD ID.
`displayOrder` is derived only from reviewed group order plus numeric NORAD ID
and is the sole rank used by map tiers.

## Bounded Starlink child

STARLINK appears inside **Operations -> More -> Orbits** and starts off
independently. It becomes effective only while ORBITS, Live mode, and page
visibility are effective. The browser reads literal same-origin
`GET /api/orbits/starlink`; it never contacts CelesTrak or sends camera,
search, selection, Home, geolocation, cookie, credential, or arbitrary header
state.

The immutable `starlink-2026-10-02-v1` generation was built from one complete
paired acquisition:

- GP retrieved `2026-10-02T08:40:03Z`: 11,125 rows / 4,699,409 bytes;
- SATCAT retrieved `2026-10-02T08:40:05Z`: 11,125 rows / 3,684,028 bytes;
- zero extra SATCAT rows;
- 150 published records / 74,982 bytes;
- canonical digest
  `16233efe565c8f07f079ae4ad321219ae756931679d167fb2a3f2f52bf5a81d4`.

One physical orbital worker owns isolated `curated` and `starlink` logical
channels. Starlink has separate point/highlight/track sources and layers plus
owner-qualified IDs `orbital:starlink:<NORAD>`, so a duplicate NORAD cannot
borrow curated purpose, image, tooltip, halo, or selection. Exact payloads use
the flat-panel spacecraft image; `R/B`, `DEB`, and `UNK` retain their exact
type silhouettes. The list exposes 20 rows per page and uses Operations More
as the only vertical scroll owner.

A second SQLite row in the existing named coordinator permits at most one
actual Starlink GP start per 12 hours after curated work. On first activation,
an absent row is seeded from the immutable GP retrieval time, making
`2026-10-02T20:40:03Z` the first safe provider boundary while the bootstrap is
already usable. There is no second Cron, provider retry loop, partial
publication, browser-triggered refresh, or hidden full-constellation claim.

Exact production Chrome acceptance made zero Starlink request before enable
and exactly one same-origin `200` afterward, made zero browser CelesTrak
requests, reached all eight pages and rows 141-150, preserved owner-correct
details, restored Light -> Dark -> Light image bytes, retained one canvas and
one active physical orbital worker, and passed 390x568 trusted touch without
runtime/log/HTTP error.

The ordinary `2026-10-02T12:17Z` event was still before the exact
`20:40:03Z` admission boundary. At `12:17:59.818Z`, the Starlink route
returned the unchanged bootstrap source, GP/SATCAT/publication times,
11,125-record population, 150-record sample, canonical digest, and weak ETag.
The first eligible ordinary `22:17Z` event then produced the newer complete
generation without manual acquisition. At `22:19:00.327863Z`, the route
returned `source=kv` for exact release `bba0bf4f...`, with GP retrieval
`22:18:01.730Z`, SATCAT retrieval/publication `22:18:02.211Z`, serve time
`22:19:00.626Z`, population 11,125, sample 150, and digest/weak ETag
`3cd7476fd7d42aed1772a85d4f81c27322c73b088bf58ff217e39454f425f0d7`.
The newer GP clock proves replacement of the `08:40:03Z` bootstrap generation.

## Same-route predecessor compatibility

The public route remains literally:

```text
GET /api/orbits/catalog
```

It has no endpoint override, query version, or browser-selected provider.

- A default or predecessor request receives the newest valid public schema-1
  visual snapshot.
- The new client sends exactly:
  `Accept: application/vnd.livetrafficstan.orbital-catalog+json;version=2`.
- Only that fixed, non-user-derived media type receives public schema 2.
- Both representations return `Vary: Accept`.
- Each representation has its own weak digest ETag and conditional `304`.
- Supplying the other representation's ETag returns `200`, never a false
  cross-representation `304`.
- The private publication envelope is never exposed.

One admitted refresh performs the ten fixed sequential GP/SATCAT reads. The
validated visual pair produces the exact public schema-1 member before a newer
cross-group winner can replace its propagation fields. That member and the
canonical public schema-2 snapshot are stored together in one internal
publication-version-1 bundle and written once to
`orbital:catalog:v2:curated-v1`. The internal bundle version is independent
from both public schemas and coordinator state.

The retained `orbital:catalog:v1` value is never rewritten. Immutable
`/orbital-data/v1/visual-catalog.json` and
`/orbital-data/v2/visual-catalog.json` remain read-only compatibility and
rollback candidates. Default requests choose the newest valid schema-1
candidate among the current bundle, retained v1 KV, and both immutable assets.
Equal newest retrieval times with different digests fail closed. Failed KV
publication leaves both previous public representations intact.

Browser requests never start CelesTrak work. The protected Cron and named
SQLite Durable Object own cadence, in-progress state, provider
`Retry-After`, and terminal-block state. A scheduled event arriving seconds
before the exact two-hour gate may truthfully return `not-due`; the next later
event remains eligible.

## User experience and truthful counts

**ORBITS** remains a default-off primary Operations toggle beside
**AIRCRAFT** and **SHIPS**. The collapsed panel keeps the primary summary and
**VIEW** action visible. **VIEW** opens the existing Operations More
disclosure and the Orbits task without creating another disclosure, fetching,
selecting an object, or moving the camera.

Orbits has separate **Nearby** and **Catalog** views:

- **Nearby** lists current in-map objects first, then future crossings ordered
  by first approximate crossing time, with at most 20 detailed rows and a
  truthful total.
- **Catalog** searches the complete validated snapshot, not only current map
  positions.
- Operations More remains the only vertical scroll owner.
- `.orbital-results` stays unbounded with visible overflow; 20-row pages expand
  inside the outer region.

The state keeps these counts distinct:

- `catalogCount`;
- `acceptedCount`;
- `modeledNowCount`;
- `catalogMatchCount`;
- `modeledMatchCount`;
- `inFootprintCount`, or unavailable for unsafe geometry;
- `shownInFootprintCount`;
- `futureCrossingCount`;
- `listedRowCount`.

Current modeled, footprint, and shown counts come from one current safe-position
revision and the current settled viewport. A pending prediction can delay only
`futureCrossingCount`; it cannot suppress current footprint counts. Compact
wording such as **ORBITS · 192 SHOWN · 0 PASSES ≤90M** uses the actual
rendered in-footprint population and the compatible next-90-minute crossing
count. Pending prediction reports **PASSES UPDATING** and cannot suppress
current shown/in-map counts.

Successful empty, text-filtered empty, exact-filtered empty, zoom-hidden,
no-safe-position, map-unavailable, provider-unavailable, expired, offline, and
HISTORY-paused states remain distinct.

## Raw settled zoom tiers

The complete persistent `orbital-modeled-points` GeoJSON source contains every
safe current modeled position. The existing symbol-layer filter and matching
selectable-ID set apply exact filters and raw settled zoom locally:

- `map.getZoom() < 2`: at most 192 matching safe positions;
- `2 <= map.getZoom() < 4`: at most 384;
- `map.getZoom() >= 4`: all matching safe positions through the 512-record
  contract cap.

The rounded camera remains only for sharing and privacy. Tier boundaries use
the exact settled raw zoom. Before one exists, map display/counts are
unavailable; the app never substitutes zoom 0 or claims SHOWN.

One exact safe selected object outside the current tier or exact filters stays
rendered as **Selected exception** while map display is available. If the
object matches the filters but falls outside the tier, it is one matching
shown exception and reduces the actual hidden count. If it fails an exact
filter, matching SHOWN/MODELED/IN MAP counts remain unchanged and the
exception is reported separately. Rank-hidden objects cannot be picked.

Selecting a discoverable object never moves or fits the camera. If no settled
raw zoom exists, selected details state **Map display unavailable; no settled
map zoom is available** before any subset or exception wording.

## Complete local discovery

Catalog query is limited to 64 characters and matches:

- normalized object name;
- canonical NORAD catalog ID;
- international designator.

Ranking is deterministic: exact, prefix, substring, `displayOrder`, normalized
name, then numeric NORAD ID. There is no fuzzy matching, punctuation stripping,
purpose/mission inference, search bias, network request, persistence, or URL
state.

Exact filters are:

- type: All, Payload, Rocket body, Debris, Unknown;
- source group: All, Visual, Stations, Weather, GNSS, Science.

Text changes only the list. Type and source-group changes also alter local map
eligibility and coalesce one latest prediction request, but never fetch,
recreate provider controllers, reset cadence, or reconnect aircraft/marine.

Catalog uses 20 rows per page with truthful ranges and Previous/Next. Keyboard
focus is retained across paging, details Close returns to the originating row,
and Escape/collapse returns to a visible owner. An object without a safe
current position remains searchable as **Position unavailable** and cannot be
selected. An empty source designator remains valid unavailable data and is
rendered as **Designator unavailable**.

## Worker and map lifecycle

The browser creates one dedicated module worker only after explicit enable and
complete schema-2 validation. It:

- prepares SGP4 records once per accepted snapshot;
- publishes valid current positions at most once per second;
- keeps one prediction in flight plus only the latest desired
  view/selection/filter request;
- yields every eight objects so obsolete work can be replaced;
- acknowledges latest prediction start and fences obsolete catalog, position,
  prediction, and error messages;
- terminates for layer-off, hidden page, HISTORY, hard expiry, or unmount.

Camera, zoom, search, filters, selection, theme, style, ordinary hide/show,
and responsive resize do not refetch the catalog or reset the two-hour
boundary.

The map keeps one MapLibre instance and three persistent GeoJSON sources:

- complete safe current positions;
- selected highlight;
- selected predicted track.

Theme/style replacement reinstalls complete data, shown-ID filters, visibility,
all four type images, selection/highlight, track, and camera. Traffic and
traffic clusters keep picking priority; orbital points come next; weather,
airports, and ports follow. No DOM markers or second canvas are created.

## Reviewed purpose and image context

Manifest `2026-09-29-v1` remains deliberately narrow:

| NORAD ID | Required current identity | Purpose | Image |
| --- | --- | --- | --- |
| `20580` | `HST`, `1990-037B`, `PAY` | Space-based astronomical observatory | NASA photograph `s125e011615` |
| `25544` | `ISS (ZARYA)`, `1998-067A`, `PAY` | Crewed microgravity science laboratory | NASA photograph `s132e012212` |

Matching requires exact current NORAD ID, name, international designator, and
SATCAT type, then remains fenced by feature ID, snapshot digest, manifest
version, and selection revision. Purpose is a short paraphrase of the cited
NASA mission source. The application never infers mission, operator, owner,
payload purpose, stage purpose, or imagery from name, orbit, launch family,
source group, or neighboring records.

Those same exact reviewed identities may receive larger `HUBBLE` and `ISS`
labels in the existing orbital point layer. A usable active style font is
required; identity mismatch fails closed to the ordinary exact-SATCAT symbol.

Purpose text is request-free. One immutable same-origin image is requested
only after exact selection, with credentials/referrer omitted, redirects
rejected, a five-second deadline, streamed byte caps, exact media type/length,
and SHA-256 validation before a session Blob URL is created. A later tooltip
may reuse that fulfilled URL but cannot fetch. Failure remains terminal for the
tab. Every unreviewed object shows explicit purpose/image unavailable text; no
generic spacecraft or rocket picture is substituted.

Broader purpose/image expansion remains separately tracked and is not part of
the curated catalog release.

## Production acceptance and performance

Fresh exact-release Chrome `154.0.8037.59` acceptance passed 27/27 checks:

- zero catalog requests before ORBITS enable;
- exactly one fixed negotiated same-origin request afterward;
- zero browser CelesTrak requests;
- public schema/source contract 2, catalog `celestrak-curated-v1`, 462 records,
  canonical bootstrap digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`,
  and no exposed internal envelope;
- one MapLibre canvas and one active orbital worker;
- 450 safe modeled positions: 192 shown at raw zoom 1.5, 384 at zoom 3, and
  all 450 at zoom 4.5;
- all 24 Catalog pages, exact name/NORAD/designator query, exact type/group
  filters, and unavailable NORAD `69123`;
- rank-hidden NORAD `23802` shown as one selected exception without camera
  movement, with origin-row focus restored after Close;
- Light-to-Dark style restoration preserving all 450 source features, 193
  shown IDs, highlight, selection, and request count;
- 390x844 and 390x568 final-row and attribution reachability by wheel,
  Page Down, Tab, and trusted touch, with no horizontal overflow and a trusted
  map drag;
- independent aircraft, marine REST, and marine MQTT operation, followed by a
  truthful traffic pause at the intentionally ineligible world view;
- no runtime exception, console/log error, critical HTTP failure, or network
  failure.

The unchanged-tree hard-cap benchmark used 512 records and 501 safe current
positions:

- catalog preparation: 19.4 ms;
- search p95: 1.9 ms desktop / 5.6 ms at 4x CPU;
- filter p95: 1.5 ms desktop / 6.8 ms at 4x CPU;
- one-second position tick p95: 3.1 ms;
- complete 90-minute prediction p95: 478.7 ms;
- latest-request acknowledgement p95: 15.7 ms;
- main-thread tasks over 50 ms: zero;
- bounded soak: 602.74 seconds with one canvas, one active orbital worker, one
  request, and bounded post-GC heap/listener/timer counts.

Physical iOS Safari and Android Chrome were unavailable in the validation
environment. Chrome DPR/touch/visual-viewport/CPU evidence is real Chrome
evidence, but it is not a physical-device pass.

The exact map follow-up release repeated production acceptance in Chrome
`154.0.8037.59`. The measured world view reported
`ORBITS · 192 SHOWN · 0 PASSES ≤90M`; the persistent source held 454 safe
current positions and exactly two featured properties, `HUBBLE`/NORAD `20580`
and `ISS`/NORAD `25544`. The active `Noto Sans Regular` stack rendered both
labels. One catalog request occurred only after enable, zero browser CelesTrak
requests and zero theme-change catalog requests occurred, one canvas
persisted, 390x568 controls measured 329.4375 px against the 329.44 px budget,
attribution remained visible, and no runtime/log/HTTP error or long task over
50 ms occurred.

![Production orbital world view](https://github.com/user-attachments/assets/7856dd36-aca9-4d25-981f-5d75bdfea302)

![Production orbital mobile summary](https://github.com/user-attachments/assets/4fbe2001-338d-427a-95f8-b1397460dca9)

## Final publication and rollback record

The first ordinary atomic bundle was retrieved at
`2026-10-01T02:17:32.034Z`:

- schema 2 served from `kv` with 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), digest
  `ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`,
  and weak ETag
  `W/"ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443"`;
- same-refresh schema 1 served from `kv` with 156 records, digest
  `018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`,
  and weak ETag
  `W/"018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5"`.

Both representations reported the same retrieval instant, returned their own
conditional `304`, used distinct ETags, returned cross-representation
conditional `200`, carried `Vary: Accept`, and matched the exact visual
population. The private publication envelope remained hidden. All verifier
checks passed at `2026-10-01T02:25:11.854Z`.

The `00:17` scheduled invocation aligned just before the prior admission gate
opened at `2026-10-01T00:17:35.578Z` and correctly returned `not-due`. The
ordinary `02:17` schedule produced the bundle. No manual refresh and no
browser/on-demand provider request was used.

The earlier namespace-preserving pre-orbital rehearsal remains recorded in
runs `36488117751` and `36488245592`. The curated release additionally uses
target-contract-aware smoke:

- dual targets validate default schema 1, negotiated schema 2,
  `Vary: Accept`, distinct ETags, cross-representation behavior, and both
  validators;
- schema-2-only and schema-1-only targets validate their own default
  representation without dereferencing unavailable newer exports;
- orbital-disabled targets validate the target `404`.

The final schema-2 -> predecessor -> schema-2 proof will fill:

- rollback run / activated version:
  `36807920596` / `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- restoration run / restored version:
  `36808295755` / `83b98933-a609-405e-b07c-3e4f4ded46e8`.

The predecessor source is
`f98252f8a22619c67006e4a7c231eebca430dae2`, recorded as Cloudflare version
`2891a8b4-8111-4d7c-be93-1d355ebdf289`. Rollback and restoration preserve KV,
the named coordinator, exact target Cron state, exact-SHA smoke, and production
serialization. They do not trigger an extra provider refresh to recover the
retained schema-2 bundle.

The current map follow-up rollback target is the prior accepted application
source `538edd25afa49f62c13e93745b322099f662791d` at recorded Cloudflare version
`83b98933-a609-405e-b07c-3e4f4ded46e8`.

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
notice records exact source IDs, URLs, hashes, dimensions, byte counts, capture
dates, modification status, requested credit, and no-endorsement limitation.

Canonical detail:

- [docs/orbital-tracking.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-tracking.md)
- [docs/orbital-data-source-evaluation.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-data-source-evaluation.md)
- [docs/orbital-enrichment-source-evaluation.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-enrichment-source-evaluation.md)
