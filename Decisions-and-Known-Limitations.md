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

Navigation/exploration and settings are separate compact surfaces. Search,
Center, Aircraft, Ships, Auto/Light/Dark, and Trails stay immediately
available; secondary controls use two native More disclosures with only one
open at a time. Search remains mounted, active HISTORY controls stay outside
both disclosures, and one urgent recovery action may be promoted without
duplication.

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

### Evidence-backed no-code blockers

Date-specific route enrichment and airport boards are not implemented without
authorized sources. Public deployment is not claimed without permanent
Cloudflare credentials. The measurable blockers are #44, #46, and #39.

### Strict edge boundary

Cloudflare Worker routes are fixed, input validated, response bounded, and not
general forwarders. Deployment requires exact current `main`, protected
credentials, serialized production execution, and post-deploy smoke.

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
- Public production deployment remains blocked by #39.
- Digitraffic is regionally focused and sends one global MQTT stream.
- A view needing more than a 100 km enclosing query pauses live context.
- Photon sees explicitly submitted search text and normal network metadata.
- Static aircraft metadata may be missing, ambiguous, or older than live data.
- Airports and ports are contextual subsets, not operational truth.
- AWC coverage depends on reporting stations and the pinned airport projection.
- No selected-flight route enrichment until #44 is satisfied.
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
- exact-first input handling and transient cluster identity;
- compact task ownership, deterministic focus return, and reachable urgent/
  HISTORY actions;
- a genuinely touchable map at supported mobile sizes;
- bounded resource use and no exposed secrets.

Canonical detail:
[docs/decisions.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md).
