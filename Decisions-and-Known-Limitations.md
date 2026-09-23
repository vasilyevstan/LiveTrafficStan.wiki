# Decisions and Known Limitations

## Key decisions

### Static-first, application-owned models

React and domain code own serializable state; adapters own raw provider
protocols. There is no user database or general backend. Optional datasets are
pinned, versioned, immutable, and loaded only when needed.

### Provider-safe viewport traffic

Session Home, camera, viewport footprint, and provider query remain distinct.
Eligible views use an enclosing-circle request and exact polygon filtering.
Wide or unsafe views pause rather than clamping or pretending to cover only
part of the canvas.

### Explicit navigation and one-shot privacy

Coordinate entry is local. Named search is explicit-submit through Photon.
Browser location is rounded, one-shot, session-only, and cannot override newer
explicit navigation.

### Auto is a preference, not a third map state

Stored preference is `auto|light|dark`; resolved rendering remains Light or
Dark. Only Auto follows system changes. All styles reuse one MapLibre instance.

### Incremental map updates preserve complete traffic state

Traffic features retain stable application IDs. Incremental MapLibre updates
add or replace current properties and remove only keys actually absent from the
next feature; property removal is never combined with retained replacement
properties. Selection therefore preserves marker artwork, heading, scale,
selected state, stale state, identity, details, trails, and camera through
ordinary updates and style rehydration.

### Controls are compact task-based disclosures

Operations and Location & Settings are separate compact surfaces. Center,
Aircraft, Ships, the location field, Auto/Light/Dark, and Trails stay
immediately available; secondary controls use two native More disclosures with
only one open at a time. Search remains mounted, active HISTORY controls stay
outside both disclosures, and one urgent recovery action may be promoted
without duplication.

### Traffic state uses bounded shape, altitude color, and a stopped dot

Aircraft shape communicates only a bounded provider-reported family, while
five theme-aware colors communicate altitude bands. Vessel hulls remain
visually distinct. A small red dot is reserved for a finite non-negative speed
below one knot; unknown speed stays neutral. Selection uses a neutral halo.
This replaces ordinary altitude/state circles that obscured the marker and
mixed unrelated meanings.

Fine-pointer hover summarizes already-loaded fields. Aircraft show
callsign/type/registration fallback; vessels show name/flag/**AIS
destination**, not an inferred complete route. The one deliberate exception is
the production-enabled aircraft-photo path after a 500 ms dwell; it remains
isolated from traffic schedulers and other enrichment.

### Country and vessel units are presentation-only enrichment

ICAO24 and ordinary MMSI country allocation comes from validated bundled
tables and adds no runtime request or stored observation field. Vessel speed is
normalized once in metric units and formatted in both km/h and knots in
details. The exact one-knot motion boundary remains `1.852 km/h`.

### Local discovery does not schedule providers

Aircraft and vessel search and vessel filters operate on current normalized
traffic. Airport and port context are static. None adds provider polling.

### Clusters are transient map state

AIR and SEA cluster separately. Cluster IDs never enter application identity,
selection, trails, history, or fallback picking. Interpolation is suspended
while clustering is enabled.

### Observed weather only

METAR/SPECI uses explicit ICAO station IDs from the pinned airport projection.
It is observed terminal weather, not a forecast, radar/chart, route, board, or
airport status. Acquisition has no recurring poller.

### Guarded route code does not imply production authorization

The route foundation is disabled by default and requires an explicit action,
exact live identity, a server-held key, one global attempt guard, and bounded
current-tab success reuse. It remains unavailable in production until #44
records account-specific display, attribution, retention, and sample evidence.

### Aircraft photos use the direct browser boundary

The checked-in aircraft-photo default remains false, but the protected
production build enables the Planespotters direct-browser/no-proxy contract.
Exact-origin CORS, unchanged provider thumbnail loading, visible credit/source
linking, bounded tab-only JSON, and absence from persistent/cache storage are
verified. Vessel photos require a separate exact-IMO, manually reviewed rights
source or manifest in #114.

### Evidence-backed external blockers

Public Cloudflare deployment and aircraft photos are now proven. The remaining
measurable blockers are reliable ADSB.lol access from shared Cloudflare egress
in #11, route authorization in #44, airport boards in #46, and vessel photos
in #114.

### Strict edge boundary and rollback

Cloudflare Worker routes are fixed, input validated, response bounded, and not
general forwarders. Deployment requires exact current `main`, protected
credentials, serialized production execution, and post-deploy smoke. Rollback
uses the same protected production lock, exact version/source inputs, current
smoke policy, and a required restoration operation.

### Private history is explicit, local, and bounded

Durable observations require user opt-in and remain in origin-local IndexedDB.
Only allowlisted normalized provider observations with provenance and source
time are stored. Retention stops at the first time, count, or logical-byte
limit. No export, sharing, synchronization, backend, or Service Worker live
cache is implied.

### Preferences and sharing exclude sensitive state

The versioned preference record contains only display choices. Explicit share
fragments use rounded camera values and supported controls, apply atomically,
and never automatically store browser Home/location, searches, selection,
provider state, observations, playback, or history consent/data.

### Offline shell is not offline live traffic or an offline basemap

The Service Worker caches only versioned application-shell files. Provider,
map, search, weather, context, and history responses bypass it. Cold offline
startup labels live traffic unavailable and uses a source-free background only
to render retained private history truthfully.

### Updates and retirement preserve user data

First install never claims the page. Waiting updates require explicit refresh
and retain only current plus the actual active predecessor. A protected
retirement artifact removes application-shell control/cache state without
deleting preferences or IndexedDB history.

## Known limitations

- Public providers offer no application SLA.
- Production is live on Workers Free at
  `https://livetrafficstan.syntal.workers.dev`.
- ADSB.lol may intermittently return `429` to shared Cloudflare Worker egress;
  the UI reports aircraft unavailable and does not synthesize an empty success.
- Digitraffic is regionally focused and sends one global MQTT stream.
- A view needing more than a 100 km enclosing query pauses live context.
- Photon sees explicitly submitted search text and normal network metadata.
- Static aircraft metadata may be missing, ambiguous, or older than live data.
- Airports and ports are contextual subsets, not operational truth.
- AWC coverage depends on reporting stations and the pinned airport projection.
- Selected-flight route code is present but production-disabled until #44 is
  satisfied.
- Aircraft photos are production-enabled; vessel photos remain absent pending
  #114.
- No airport arrival/departure boards until #46 is satisfied.
- Private history is device/origin-local only; there is no export, account,
  cloud backup, synchronization, or shared history.
- Offline startup has no external basemap and never presents cached live
  provider output as current.
- Share links are explicit snapshots, not continuously synchronized sessions.
- The main MapLibre bundle is intentionally substantial; MQTT is split.

## Change policy

Provider, deployment, map, and enrichment changes must preserve:

- full-canvas truthfulness and provider-safe cadence;
- legal access, immutable source decisions, and visible attribution;
- honest unknown values and timestamps;
- independent optional/live-provider failures;
- one-shot location privacy and explicit search disclosure;
- one persistent MapLibre lifecycle;
- complete property retention across incremental source updates;
- truthful shape/altitude/motion separation and request-bounded photo hover;
- request-free country allocation and presentation-only dual vessel speed;
- exact-first input handling and transient cluster identity;
- compact task ownership, deterministic focus return, and reachable urgent/
  HISTORY actions;
- a genuinely touchable map at supported mobile sizes;
- bounded resource use and no exposed secrets.

Canonical detail:
[docs/decisions.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md).
