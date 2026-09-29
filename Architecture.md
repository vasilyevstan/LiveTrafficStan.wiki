# Architecture

## Runtime shape

```text
Browser
  ├─ React application state and semantic panels
  ├─ compact Operations / Location & Settings task panels
  ├─ one persistent MapLibre GL JS map
  ├─ OpenFreeMap style, OpenMapTiles tiles, OpenStreetMap attribution
  ├─ Worker-emitted MapLibre runtime asset
  ├─ ADSB controller → same-origin /api/aircraft
  ├─ Digitraffic REST bootstrap + one direct MQTT stream
  ├─ Photon adapter → explicit named-place requests
  ├─ lazy immutable aircraft/airport/port data
  ├─ weather controller → same-origin /api/weather/metar
  ├─ bundled ICAO24/MMSI country-allocation tables
  ├─ selected route controller → direct ADSB.lol standing-data JSON
  ├─ selected photo controller → direct Planespotters hex endpoint
  ├─ selected vessel photo → bundled exact-IMO immutable asset
  ├─ ORBITS controller → same-origin complete catalog → dedicated SGP4 worker
  ├─ exact-NORAD orbital enrichment manifest → validated session Blob URLs
  ├─ bounded volatile history + opt-in IndexedDB history/playback
  ├─ versioned preferences + explicit share-fragment startup state
  └─ generated shell-only Service Worker

Vite development middleware or Cloudflare Worker
  ├─ exact validated aircraft proxy
  │    └─ Workers VPC Service → private Tunnel → OCI loopback relay
  │         └─ fixed ADSB.lol upstream
  ├─ exact validated METAR route → fixed AWC upstream
  ├─ fixed orbital catalog reader → Workers KV or exact-release bootstrap
  ├─ protected two-hour Cron → SQLite coordinator → fixed CelesTrak feeds
  └─ static assets fallback
```

MapLibre is intentionally not the owner of provider, selection, discovery,
weather, or layer-preference state. React and application-domain modules retain
plain values so style rehydration and optional data failures cannot recreate
providers or lose user state.

## Viewport and traffic pipeline

1. Build an application-owned unwrapped polygon from the four canvas corners.
2. Validate finite dimensions, pitch/rotation projection, and antimeridian
   shape.
3. Round the query center to the existing privacy precision.
4. Compute a conservative enclosing radius.
5. Pause if the application radius exceeds 100 km.
6. Convert the eligible aircraft transport request outward to whole nautical
   miles.
7. Fetch aircraft or reuse the session-lived marine stream/cache.
8. Normalize and freshness-filter provider records.
9. Filter display to the exact polygon.
10. Apply local vessel filters and optional separate clustering.
11. Publish one aircraft and one vessel GeoJSON source.

Incremental source updates retain stable application IDs, add or replace
current properties, and remove only keys absent from the next feature.
Selection-driven updates therefore preserve marker artwork, heading, scale,
selection, stale state, identity, and geometry rather than clearing the
feature's property object.

Camera movement never creates a second scheduler. Aircraft starts remain
non-overlapping and at least 20 seconds apart; MQTT connection attempts remain
15 seconds apart; marine REST/metadata starts remain five minutes apart.
Hidden, offline, ineligible, and unmounted pauses compose while preserving
deadlines.

## Static and optional context

- Aircraft metadata: lazily imported Mictronics ICAO24 shards with
  registration-consistency checks.
- Airports: one pinned reduced OurAirports file with 5,280 large/medium
  airports.
- Ports: one pinned generalized Natural Earth file.
- Weather: airport-derived ICAO station IDs drive bounded AWC requests.

The static map order is ports, airports, weather, then live traffic/trails.
Picking is traffic/cluster first, then weather, airport, and port. Traffic,
weather, airport, and port selection are mutually exclusive.

## Selected-detail enrichment boundaries

Country allocation is a bundled synchronous lookup over the selected entity's
existing ICAO24 or ordinary ship-station MMSI. Generated tables are validated
at build time and imported with the application bundle. Unknown,
special-purpose, conflicting, invalid, and excluded rows produce no detail
instead of a guessed country. Opening details creates no request or persistent
record.

Plausible route lookup is enabled by default. Selecting a new eligible live
aircraft makes one credential-free browser GET to the fixed ADSB.lol/VRS
standing-data origin. Hover and HISTORY remain passive. The selected aircraft
must have a normalizable airline callsign, six-character ICAO24, and finite
current position. The provider callsign and airport/coordinate schema are
validated, then every consecutive great-circle segment is checked locally; the
aircraft must be within the larger of 50 NM or 20 percent of segment length.

Successful exact-identity routes may remain in a 32-entry, six-hour
current-tab cache. Same-flight position updates do not repeat the automatic
request; manual **Refresh** bypasses and replaces the cached entry.
Unavailable, malformed, incomplete, implausible, throttled, aborted, and
expired results are not cached. Routes never enter Web Storage, IndexedDB,
history, the Service Worker, Worker cache, KV, R2, or a Durable Object. The UI
places the compact status or result directly below the selected-aircraft
heading, resets the details scroll position when selection changes, labels the
origin and destination **Plausible**, and never presents the result as a filed
plan, schedule, date-specific occurrence, diversion, or operational status.

Readable provider `Retry-After` seconds or HTTP dates establish a
provider-wide current-controller cooldown capped at five minutes. Other
provider failures use a 60-second fallback. Cached results remain visible, but
manual retry or refresh is disabled until the deadline; no timer or automatic
retry exists.

Selected-aircraft photos deliberately bypass the Worker. Production enables
the client feature while the checked-in default remains false. An explicit
**Load photo** action or a 500 ms fine-pointer hover dwell makes one direct
browser request using the six-character ICAO24. Only the exact
Planespotters API, `cdn.planespotters.net`, `t.plnspttrs.net`, and photo-page
origins are accepted; URLs remain unchanged, the image loads from the provider
CDN, and visible photographer credit links to the source page.
Successful/no-photo JSON may remain in a 32-entry, one-hour current-tab cache.
Image bytes and provider data are never rehosted or persisted by the
application.

Selected-vessel reference photos are a separate synchronous application-owned
projection. The selected or stably hovered live vessel's existing `imo` must
be a checksum-valid seven-digit value and exactly match the reviewed bundled
manifest. The result is tagged by entity ID, exact IMO, and manifest version.
No MMSI, name, callsign, destination, type, class, sister-ship, fuzzy, or
image-similarity fallback exists. Missing, invalid, unmatched, historical,
search-only, touch-only, marker-only, and sub-dwell states show no photo.

The browser loads the matched image from
`/vessel-photos/2026-09-26-v1/` only when the details card renders or a
fine-pointer hover remains stable for 500 ms. Visible text preserves author,
fixed Commons revision, selected license, modification notice where space
permits, and the historical/not-live limitation. Wikimedia and Wikidata are
review evidence, not runtime providers.

Orbital purpose and imagery use another isolated application-owned projection.
Manifest `2026-09-29-v1` contains only Hubble NORAD `20580` and ISS NORAD
`25544`. A result requires exact current NORAD ID, object name, international
designator, and SATCAT type, then remains tagged by feature ID, catalog digest,
manifest version, and selection revision. Purpose is compiled text supported
by the cited NASA mission page; it cannot affect orbital propagation,
crossings, catalog state, provider health, traffic, history, or camera state.

An orbital image request starts only when exact selected details need the
reviewed immutable same-origin path. One session-scoped loader omits
credentials and referrer, rejects redirects, applies a five-second deadline,
streams under the exact byte count, verifies media type, final byte count, and
SHA-256, and creates a Blob URL only after complete validation. Concurrent
callers share one promise. Fulfilled URLs are reused by details and tooltips;
tooltips receive only already-validated path-to-Blob mappings and therefore
cannot fetch. Obsolete work is aborted, failures remain terminal for that tab,
and Blob URLs are revoked during invalidation or teardown. Unreviewed objects
remain explicitly unavailable instead of receiving generic imagery.

## Weather lifecycle

The browser accepts only a root-relative same-origin weather endpoint. The
Worker accepts only canonical sorted unique uppercase four-letter ICAO IDs,
maximum 50.

- fixed upstream: `https://aviationweather.gov/api/data/metar`;
- timeout: 8 seconds;
- response cap: 256 KiB;
- redirects and unsafe content types rejected;
- only 200 and 204 accepted;
- empty 200 is an error; JSON `[]` is a valid empty observation set;
- starts remain at least 60 seconds apart and honor longer `Retry-After`;
- reports become stale after 75 minutes and expire after 120 minutes;
- visibility and station-set generation guards reject obsolete callbacks.

There is no startup request and no recurring weather poller.

## Search and location

Coordinate navigation is local. Photon search is typed, cancellable, bounded,
explicit-submit, and cached in memory. One-shot location is rounded before
application use and guarded by navigation revision so late success cannot
override an explicit move.

## Map lifecycle and style rehydration

The application creates one MapLibre instance and uses `setStyle()` for theme
changes. After every style generation it reinstalls:

- theme-keyed aircraft and nine-class vessel images;
- aircraft and vessel sources/layers;
- optional cluster layers;
- ports, airports, and weather;
- four theme-keyed orbital class images plus orbital points, selected track,
  selection, and current tooltip context;
- trails, visibility, ordering, selection, and interpolation frame.

Generation guards stop stale style callbacks and late async work.

Vessel features carry only an application-owned render image ID derived from
the existing normalized AIS taxonomy and exact reviewed type overrides.
Orbital features carry only the image ID selected by exact SATCAT `PAY`,
`R/B`, `DEB`, or `UNK`. Theme rehydration updates the same bounded image IDs
instead of adding a second image set, rebuilding a source, or recreating the
map.

Interactive photo hover popups disable MapLibre's automatic focus transfer,
track pointer and focus across the complete popup container, close on Escape
with focus returned to the canvas, and revalidate the exact rendered entity on
map renders. A moved, clustered, expired, hidden, or identity-changed marker
cannot leave a stale photo visible.

The Operations and Location & Settings panels are application-owned DOM, not
map state. Their native More disclosures are mutually exclusive, keep search
state mounted, leave active HISTORY controls and one urgent recovery action
reachable, and return focus to a visible owner when disclosed content closes.
Operations separates secondary work into session-only Layers, Find, Context,
Orbits, and Sources views. Each disclosure body is its only vertical scroll
owner. Result lists, including the bounded orbital list, expand inside that
body rather than creating nested overflow; the labelled focusable region
supports touch, wheel, Page Down, and Tab navigation within 58% of the current
visual viewport. The task selector scrolls away so it cannot cover the final
result on a short screen.

The duplicate traffic legend is intentionally absent. Application-owned text
in filters, status summaries, tooltips, and selected details continues to
convey altitude, movement, vessel type, and limitations without relying on
color alone.

## Preferences, history, and playback

`livetrafficstan.preferences.v1` stores only allowlisted non-sensitive display
choices: theme, presentation units, six layer flags, structured vessel filters,
and selected-trail settings. Explicit share fragments can override supported
startup state without writing it to storage. Camera, Home/location, searches,
selection, provider state, observations, playback, and history authorization
remain outside the preference blob.

Volatile provider-observed history is always bounded. Durable history is
default-off and records only provider-qualified normalized observations after
explicit consent. IndexedDB transactions enforce authorization epochs, 1/6/24
hour retention, 100,000-record and 32 MiB logical limits, cross-tab Clear/
Disable invalidation, strict stored-row validation, and failure visibility.

Historical playback freezes an available range and changes display time only.
Eligible live acquisition continues behind it; scrubbing never queries a
provider or changes the viewport query.

## Application shell and offline lifecycle

The build generates stable `/sw.js` from exact Vite output and worker policy.
The normal shell contains root/index, hashed application assets, manifest,
favicon, and versioned icons only, with a 4 MiB uncompressed budget.

APIs, MQTT, OpenFreeMap resources, Photon, AWC, route/aircraft-photo responses,
versioned vessel-photo assets, static context datasets, and private history
bypass the Service Worker. Root navigation is network-first; exact shell
assets are cache-first; unrelated routes receive no cached HTML fallback.

First install does not claim or prompt. A waiting update activates only after
**REFRESH APP**. Cached metadata tracks the actually active predecessor rather
than CacheStorage insertion order; activation retains current plus that
predecessor. Failed and interrupted inactive installs recover without replacing
an active cache.

If the external style cannot load, the existing MapLibre instance receives a
source-free theme background and reinstalls traffic/history overlays. This is
not an offline basemap. Reconnect retries the configured style in the same map.
The retirement build unregisters and deletes only LiveTrafficStan shell caches,
preserving preferences, history settings, unrelated caches, and IndexedDB.

## Orbital boundary

Orbital objects are not traffic entities. They have separate catalog,
propagation, prediction, selection, details, and failure state. They never
enter aircraft/vessel clustering, trails, freshness, history, metadata, or
photos.

The protected scheduler admits at most one provider start every two hours
through one named SQLite Durable Object. Only the fixed CelesTrak `visual`
GP/OMM and matching SATCAT URLs are permitted. A complete validated join is
published through one final KV write; browser requests can only read KV or the
validated exact-release bootstrap.

The browser creates one dedicated module worker after explicit ORBITS enable.
It anchors time to the same-origin response clock, propagates current subpoints
at most once per second, predicts bounded local-view crossings, and cancels
obsolete snapshot/view/selection revisions. Camera changes never fetch a
catalog or restart the scheduler.

Persistent GeoJSON orbital points, selected highlight, and predicted track are
installed through the existing one-map style lifecycle. They survive valid
style rehydration without recreating MapLibre. Traffic picking keeps priority;
orbital selection never moves the camera.

Current orbital points use a persistent symbol layer with generated payload,
rocket-body, debris, and unknown-object images. The selected highlight remains
a separate neutral circle and the predicted track remains a separate line, so
class artwork does not alter selection or prediction semantics.

## Deployment boundary

`worker/index.ts` dispatches only the exact aircraft and weather paths before
Cloudflare Static Assets fallback. Inputs are validated before upstream
access and targets are fixed in source. Protected `oci-private-relay` mode uses
one exact VPC Service binding and one Worker secret added only to the newly
constructed relay request. Missing private configuration returns local
`503 Retry-After` and never falls back to shared Cloudflare egress.
`wrangler.jsonc` also retains a deleted-state
`FlightRouteQuota` tombstone so Cloudflare can retire the obsolete namespace
created by the removed aviationstack evaluation.

The protected deployment workflow builds, dry-runs, deploys exact current
`main`, and runs production smoke at
<https://livetrafficstan.syntal.workers.dev>. It can explicitly select the
one-time `pwa-retirement` artifact before a pre-PWA rollback.

A separate protected rollback workflow shares the same serialized production
lock, verifies current-main and target ancestry, rebuilds the target source,
restores an exact recorded Cloudflare version, and requires current smoke
policy to pass. V1.6.0 was rolled back to accepted V1.5.3 version
`5b17eeb9-e6ad-4720-8a8e-c52725b18aba` in run `36188474191` and restored to
V1.6.0 version `8fc9005c-b47a-4bcb-98bd-2c3b6e9cc9ad` in run `36188545228`.

The plausible-route and client-only aircraft-photo flags are true in
production. The five-file vessel-photo manifest and stable exact-IMO hover are
also live without a runtime provider. Application source
`46cb2007bc0cc27d1905fab32db6149a91d17576` was restored successfully in run
`36488245592` as Cloudflare version
`0138d581-2162-491a-bcb5-619a97cf31fb` with
`aircraft_delivery=oci-private-relay`, orbital KV namespace
`59178d55418247c4bab473b52a5dc07d`, and Cron `17 */2 * * *`. The compatible
relay remains at
`1f9a2fd322f141fe761d3bf00113e1ab60526e6c`.

Canonical detail:
[docs/architecture.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).
