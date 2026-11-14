# Architecture

## Live trains

Trains are a fourth live traffic family with their own lifecycle. `useTrains`
polls a source only while TRAINS is on, the page is visible, HISTORY and
captured views are inactive, and the settled safe traffic viewport overlaps
one of its rail-network rectangles. `TrainController` keeps one scheduler,
generation and abort controller per source, with at most one request in
flight every 15 s (Elron 60 s) and `Retry-After` or doubling `429` back-off. Pausing aborts
only the in-flight request, and late responses are discarded. A failing
source never affects the other train sources or traffic families.

Requests carry no map coordinates; each regional snapshot is normalized into
application-owned `TrainPosition` records and filtered locally to the view.
One persistent `traffic-trains` GeoJSON source draws flat markers, labels and
selection; from zoom 9 the shared 3D model layer draws a trainset for trains
with a reported or derived course. The model is chosen only from source-reported
fields: Elron FLIRT; Fintraffic S Pendolino and IC/PYO InterCity; MBTA and
LIRR diesel push-pull; LIRR M7/M9 electric units; reported freight; otherwise
generic. Fleet sets are tinted in operator liveries per theme. Theme changes
reinstall the layers from current data without a new request.

Elron's fixed same-origin `/api/trains/elron` route reads Elron's public
train-map JSON in the Worker, validates and bounds it, converts Tallinn times
to UTC and returns JSON with its own 60 s edge-cache key and cadence. Stable
identity is service date plus train number. Details show train number, line,
origin/departure, destination/arrival, delay and last stop where reported, in
the source's time zone; Fintraffic, Entur and MBTA supply what they report.
No photo or schedule download is added.

Train overview models use a 48 px pre-aspect floor and 3:1 maximum ratio;
actual rendered meshes measure about 29 x 10 CSS px in the matched views.
Labels start at zoom 9, and fallback dots have a 2 px contrasting stroke.
Close-up models retain their original geometry; other classes are unchanged.

Train credits are not attached to that GeoJSON source. `App` derives
`trainCreditSourceIds` with the same `activeTrainSources` viewport predicate
that gates requests; `TrafficMap` updates a single canonical-order `Trains:`
item through `InitiallyCompactAttributionControl.setCustomAttribution`.
Updating credits preserves an open disclosure. The item is empty outside
coverage, with TRAINS off, in HISTORY or in captured views. Selected details
and Settings keep their existing source credits. Expanded mobile/narrow
credits scroll within a 40%-of-visual-viewport cap.

[Canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#live-trains)

## Aircraft capture Save and complete Ships In view

Capture owns a frozen identity-only Saved seed from `createSavedTrafficObject`
before ordinary selection is cleared. The captured header reuses
`SavedObjectControl` and the existing Saved persistence owner. Observation
updates, interpolation and hold cannot rebind the saved aircraft; no
camera/position/playback enters Saved.

`rankVesselsInView` now retains every original filtered unexpired viewport ship,
with measured values ordered as before and missing measurements last by MMSI.
The existing `inViewPage` and result/focus mechanism bound each page to 20;
the map's active filters, truthful source states and full-canvas eligibility
remain authoritative. There is no new provider, scheduler, preference, map
instance or persistence mechanism. The previous shortlist decision/evidence
is historical.

## Reviewed correctness ownership (#603)

History recording intent is independent from status intent: overlapping
retention cannot suppress a committed Enable/Clear admission or conceal
suspension. Digitraffic REST endpoints share Retry-After deadlines across
query/pause changes, with platform-bounded timer waits. Excessively future
positions are rejected before cache admission or freshness advancement.
Reconnect borrowing cannot override newer native static unavailable values.

Manual movement fences delayed startup framing by view-request identity;
a newer explicit destination can still frame. Modified, composing and
already-consumed map keys do not claim camera intent. These corrections add
no scheduler, schema, persistence or timing default.
[Canonical contracts](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md)
and [measured acceptance](Local-Development-and-Testing#correctness-regression-acceptance-603)
retain cancellation, failure and lifecycle boundaries.

## Exact-object link ownership (#553)

A versioned public context is separate from live entities, orbital output and
history. Identity/corroboration/snapshot-keyed sender ownership fences aborted
A-to-B-to-A results. One explicit request creates a link; subsequent Copy reuses
it until monotonic expiry. Clipboard fallback exposes a selectable URL.
The same request owner renders the header Share arrow beside X; feedback is
portaled into the one existing body scroller. Header activation reveals the
feedback without a duplicate control lifetime or nested scroll region.

The root token handoff does no D1 read/counter. `main.tsx` detects/strips an
object fragment once before StrictMode/analytics, reserving startup camera
ownership. A receipt makes at most one normal navigation; stable ref-backed
framing reuses unobstructed-space padding without rebuilding the map, shrinking
the full-canvas query or changing ordinary Home/Share view fits.

Dated context and finite exact-selection intent are distinct. Only qualified
current recipient-owned data can establish normal selection. A validated
orbital receipt supplies a session-only effective-layer override, not a
preference write; manual orbital choice during resolution wins. Matching
waits for the exact receipt to be committed, so an older effect cannot clear
new intent using an obsolete layer signature. Current exact owner, snapshot/
clock and corroboration remain mandatory. Ordinary links also apply display
filters. Safe geographic footprints
use containment; invalid globe geometry requires native exact-ID visibility,
not guessed whole-world counts.

Synchronous layer/filter changes cancel pending work. Explicit orbital
re-enable for the retained shared receipt alone creates one finite attempt,
bounded by 30s and the original pre-transport-anchored monotonic expiry.
It never resolves/navigates again or passively renews. Manual intent, another
selection, HISTORY/capture and expiry still win. No synthetic marker/count/
trail/history, outside lookup or repeating camera/selection loop is added.
Home may still update silently.

An optional strict orbital-only `view: "from-here"` discriminator extends
the same version-1 context. Its finite startup branch qualifies current
exact owner/identity/designator/snapshot and invokes the existing capture
before ordinary filter/dated-footprint checks. Only the initial explicit
viewer intent gets that ordering; saved filters stay unchanged and later
manual intent cancels it. Capture qualification precedes cancellation so
unsupported entry retains truthful ordinary fallback. No stored subpoint
is promoted to a current eye. Auto-only placement, pause acknowledgement,
authoritative clocks and valid-selection Return retain their existing owners.

Captured Share stays keyed by capture revision and mounted through temporary
placement unreadiness; disable it rather than unmounting the request/cache
owner. Theme/style/resize must not lose a copied URL or create a second link.

One D1 store in the existing Worker owns minimal links, atomic UTC-day
admission and 30-day kind/identifier counters. Shared production SQL and
transactional batches couple cap/counter/record changes. Server expiry controls
validity independently of bounded deletion. Existing scheduled maintenance
cleans sharing independently of orbital acquisition, including disabled sharing
with a retained binding. Private console queries need no public admin endpoint,
reporting secret, new dependency, provider, renderer or browser scheduler.
[Canonical ownership](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#exact-object-link-ownership-and-storage)
and [activation/rollback](Release-Operations#exact-object-sharing-553)
record the full boundaries.

## Earth day/night ownership (#563)

The #570 refinement turns the local approximate solar subpoint into a bounded
512x512 Mercator alpha field with a smooth 12-degree night-side transition.
One persistent URL-less `earth-day-night` image source receives decoded
`ImageData` synchronously through public `updateImage`. One `earth-night`
raster layer below symbols uses linear sampling: no drawn terminator,
polygon bands, image request, canvas animation or asynchronous image callback.
Existing displayed time supplies minute buckets; Pause freezes shade and
model together. Ordinary zoom 3.5-5 fades it; capture retains it. Theme changes
recolor cached alpha; style replacement reinstalls current image/paint on the
same map. No request, timer, physical-lighting model or camera owner is added.

## Captured orbital ownership (#508)

The moving #514, framing/input/context #529 and travel-aligned #549 refinements
retain #508 ownership;
[actual production evidence](Release-Operations#travel-aligned-earth-facing-view-549)
is separate from this ownership contract.
`acceptedPositionForCapture` atomically validates/copies the exact owner's
accepted point and actual snapshot, with immutable capture/navigation
revisions. App waits for both existing controllers' keyed pause
acknowledgements and owning-generation match before camera placement; an
older React snapshot or equal NORAD in the other channel is not interchangeable.

`paused-capture` fences ordinary reads/output while preserving catalogs,
clock anchors, caches and distinct
2h/12h acquisition/retry deadlines. Existing expiry-timer ownership observes
clock/hard age; there is no extra scheduler. Enter/release ordering composes
with HISTORY, hidden and layer-off without transient acquisition.

While playing, only the owning selected identity/digest/retrieval/model-time
is propagated at the existing 1Hz cadence through the same worker/hub.
Starlink IDs are canonicalized before propagation; nonowners receive null,
not a whole catalog. Pause/hidden stop unnecessary selected work, while
authoritative validity continues. Transition/Return destroys the prior
worker generation and resumes ordinary work through original reconciliation.

`orbitalTravelBearing` derives optional `travelBearingDegrees` from the
existing SGP4 position/velocity, resolving local east/north after subtracting
Earth rotation. It does not alter the existing inertial speed or infer
spacecraft attitude. Ordinary position modeling adds the field; crossing
and track samples skip the calculation. No extra SGP4 call, physical worker,
worker channel, source or scheduler is added. The existing hub preserves the field when
mapping public Starlink IDs.

Circular interpolation uses the shortest heading arc and preserves exact
endpoints; unknown endpoints never invent direction. Defined invalid headings
fail validation. The native camera stores manual yaw as an offset from the
moving travel reference, accepting a new held reference only after successful
placement. Unknown direction uses neutral/last accepted reference and is
disclosed. Failed placement cannot leak an unseen reference into later
unknown-direction output. Initial oblique fallback changes pitch to nadir
at the same azimuth, not yaw by 180 degrees.

One native map/canvas receives the feature-local public FromTo/spherical
camera attachment. Entry/style/resize use a bounded two-render handoff and
five-second readiness deadline, not private native mutation or per-frame
correction. A small active-only render loop interpolates two validated
endpoints without extrapolation or per-frame SGP4. Pause reports/freezes
the actual displayed pose; resume uses the valid current model.
Native pitch 80 leaves headroom for maximum look 79; every exit restores
the original maximum. High Earth-framed views use public aspect-aware FOV
and native atmosphere at the exact eye; low views retain the original FOV.
Invalid framing rejects rather than accepting native clamping.
Mouse-only inversion and signed nadir crossing preserve touch/keyboard
directions; bounded full/yaw/pitch proposals retain only accepted state.
Moving display limits pause at the last actually painted pose/time.
Disposal restores original FOV, current theme's base sky, raw camera, exact prior handler states and
canvas attributes, fences late input/render/timers, and explicitly surfaces
restoration failure through the existing map-error path.
Explicit Return/X/canvas Escape use a revision-fenced callback that retains
the originating selection only for the same valid owning generation before
ordinary worker resumption. The capture-paused handoff cannot erase it.
New navigation and automatic/error exits use the non-restoring path.

Normal query/navigation/share state and Home remain separate. App atomically
retains the exact eligible pre-entry TrafficViewport object and full polygon.
The ordinary query memo and mounted traffic controllers reuse that reference:
no entry pause/resume, forced aircraft poll, MQTT reconnect or capture query.
Ordinary visibility/offline/HISTORY, backoff, REST/reconnect and quota gates
remain. Ineligible entry does not revive a prior area's acquisition.

Low native-ready views reuse the bounded incumbent traffic sampler with
interpolation/picking/hover/trails/optional work off. High Earth-framed views
omit glyphs. Previous-local-area status is scoped independently of modeled
time; sampled drawing cannot manufacture counts, Find members or history.
In View's unavailable branch follows its hooks, retaining mounted filters/page.
No peer source/worker extension shipped after native true-height NO-GO.
Viewer poses cannot drive depth/context acquisition. New navigation wins
over old Return. No dependency, provider, physical worker, persistence or generic
multi-object mode framework is added.
[Canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#captured-orbital-camera-ownership-508)
and [experience](Orbital-Tracking#captured-orbital-view-508)
record the complete boundaries.

## Local tools and exact optional squawk

Canvas-owned F/C use typed current Find/Center handles and consume only a
handled eligible key. No document listener, simulated click or alternate
navigation controller is introduced. One native scale belongs to the existing
map-control lifetime; a narrow wrapper validates its actual center segment,
label/width and supported geometry without private MapLibre fields.

The local ruler has App-owned ephemeral tuple-bounded state and a synchronous
revision ref. One persistent GeoJSON source and three glyph-free layers
rehydrate current data/paint after style changes; they never enter picking,
traffic counts, freshness, trails or history. A feature-scoped input runtime
checks actual live pose/center clearance and owns placement before every
pick. Revisions fence older picks, cluster success/error and photo dwell.
Double-click zoom restores its exact prior state; cleanup removes listeners
and fences late commands before map removal.

The existing controls suspend/resume and inspector presentation ownership
retain one mounted detail body. New task/full-inspector intent cancels an
unfinished ruler instead of reviving stale focus. Committed navigation,
Show path/Return and HISTORY clear it through existing paths. No provider,
timer, cache, persistence, map/worker or camera scheduler is added.

One pure `aircraftSquawk.ts` helper accepts string-only outer trim followed
by four ASCII octal digits. Live normalization, new history projection and
historical entity reconstruction share it; only the optional displayed field
is omitted when invalid. Legacy raw-row validation/repair and stored bytes,
identity, versions, consent and retention remain unchanged. There is no
schema migration, padding, coercion or emergency inference.
See [canonical ownership](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#local-map-tools-and-temporary-input-ownership)
and [acceptance](Local-Development-and-Testing#local-map-tools-and-squawk-acceptance-470-473).

## Mobile presentation and scoped lookup

`App` owns selection separately from ephemeral inspector intent.
`TrafficControls` observes the actual native exclusive peer state; the same
`DetailsPanel`/body remains mounted while compact, hidden and inert. Closing
a task restores inspector intent/scroll; Details/Back exchanges that surface
without resetting providers or selection. Responsive transitions reconcile
native open state, aria-expanded and visible focus, not CSS alone.

`ObjectFind` composes existing local matching, bounded read-only received
marine metadata and complete already-loaded context/orbital catalogs. It
does not widen subscriptions, load catalogs while typing or prolong cached
observations. Remote discovery uses a separate application-owned DTO and
explicit cancellable operation, never `TrafficEntity`. Original position,
metadata, retrieval and publication clocks stay distinct.

Find's explicit static-catalog demand joins the same `useAirports`/`usePorts`
owner and fulfilled cache, not a parallel loader. Exact-ID navigation then
opens the existing static inspector with an opaque result focus origin.
Catalog-owned selection can outlive hidden markers; ordinary map-origin
off-layer clearing remains. Airport clearing waits for the current committed
view's settled report before the existing viewport/grace rule. Compact entry
uses existing suspend/Back ownership without a new presentation framework.

Fixed browser POST `/api/find/aircraft` and `/api/find/ships` validate bounded
`{by,q}` before qualified fixed upstream GETs. Aircraft identifier and point
work share the same private relay, one global in-flight/20s/Retry-After
admission and persistent deadlines. Ship identity REST results discard
untimed geometry. A separate explicit `{by:"position",q:<exact MMSI>}` on the
same route requests the fixed Open Waters newest point over 24 hours.
Strict zero/one geometry and aligned original clocks, exact MMSI, echoed
window, complete credits and body caps are validated at both boundaries.

A reused separate operation controller leaves the fulfilled identity list
mounted. The two controllers share actual HTTP Retry-After, not another
polling lifecycle. An exact operation owner and existing monotonic camera
intent fence A-B-A, newer navigation/selection and late callbacks.
TrafficMap's stable preflight capability checks existing uncovered-point
padding before App commits navigation and clears context. Missing/failed/
unsupported reports preserve camera, selection and trails. Successful
ordinary navigation preserves Home, filters, preferences and mounted
providers; only ordinary reception can establish live traffic/selection.
No extra traffic scheduler, credential, service, cache, persistence or
provider-health coupling is added.
See [navigation/scopes](Map-Navigation-Location-and-Themes#scoped-find-not-a-single-global-search)
and the [canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).

## Native workspace ownership, not navigation

The feature-scoped `fullscreen.ts` helper and thin `useFullscreen` hook
capture the existing `main.app-shell`. Standard native methods run directly
from trusted activation with their original receiver. Live
`document.fullscreenElement` ownership, not dimensions or a CSS class,
determines active state. Missing/disabled capability is explicit.

One immediate in-flight lock and revision/lifetime fences handle promise/
event ordering, rejection, failed exit and obsolete callbacks. Native error
events have no attempt ID: they reconcile ownership, while only the matching
promise owns failure feedback. A foreign fullscreen owner is never exited
or adopted; cleanup removes listeners and fences callbacks without automatic
reentry. Post-commit focus restoration preserves invocation/exit ownership.
Existing local Escape handlers defer only inside this owned workspace.

No `commitNavigation`, coverage revision, camera reconstruction, Home change,
map/style replacement, provider reset or second resize controller. MapLibre's
existing container ResizeObserver handles actual native target resize;
App's incumbent visual-viewport measurement also receives fullscreenchange.
Ordinary settled full-canvas filtering and 100km eligibility still apply,
including possible count/selection changes. Cadence, Retry-After, MQTT reuse
and orbital deadlines remain authoritative.

There is no backend, dependency, persistent/share field, prefix shim or CSS
imitation. See [navigation](Map-Navigation-Location-and-Themes#native-workspace-fullscreen)
and [canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).

## Bearing-only orientation ownership

App claims the incumbent explicit camera intent and publishes one consumed
reset revision carrying the current view-request ID. It does not call
`commitNavigation` or increment that coverage revision. `consumeNorthReset`
fences obsolete work and uses the existing map's public
`resetNorth({ duration })`, never rounded-center reconstruction or
`resetNorthPitch`. Missing/stale commands are consumed without later replay;
native errors reach the existing map-error channel.

Keep HISTORY, valid selection, captured snapshot/Return, label and form input.
Native settled reporting still derives the full-canvas footprint, so normal
filtering may change counts. No new listener, scheduler, provider lifecycle,
preference, persistence or device-heading API. See
[the canonical contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md)
and [navigation](Map-Navigation-Location-and-Themes#reset-north-without-returning-home).

## Independent modeled depths

`BathymetryRuntime` reuses the sole map's settled viewport and style hooks.
Its persistent raster/value sources sit below operational overlays. Matching
World Base Layer image/land-mask tiles are composed locally; rendered native
ocean features gate sparse real grid-value candidates. No image-color
inversion, negative-elevation land mask, second renderer or polling loop.

`DepthValuesController` owns at most two unresolved reads across all
generations, twelve stable cell candidates, one total batch deadline and
bounded fulfilled-only TTL/LRU caching. Tile composition has its own bounded
cache/decoder cleanup. Off/hidden/offline/unmount cancel owned work; late
callbacks cannot restore obsolete values or caches. Retry-After survives
toggles. Theme rehydration restores source/layer placement without resetting
traffic, Home, journeys or orbital clocks.

Optional depth errors are consumed before generic map fallback. Model values
do not enter traffic entities, freshness, trails, details selection, device
history or the shell cache; static context remains distinct in HISTORY.
See [configuration](Configuration#modeled-depth-bounds) and the
[canonical contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).

## Captured journey ownership

Explicit Show path creates one bounded immutable session snapshot and uses
the existing camera-intent/settled-report path for one fit. It is not a live
entity, normal trail, count/search member, photo/metadata target or history
record. Wide fits preserve the 100 km live cutoff; committed navigation,
selection, HISTORY and obsolete asynchronous generations clear or fence it.
Theme rehydration restores its separate source/layers without new acquisition.
Marine history and exact coded ports fail independently; graph loading is
on demand and never changes the live vessel's observed position. See
[journey behavior](Aircraft-Plausible-Routes#captured-aircraft-and-ship-journeys)
and [canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).

## Runtime shape

```text
Browser
  ├─ React application state and semantic panels
  ├─ floating status card + right rail/mobile dock + inward task panels
  ├─ one persistent MapLibre GL JS map
  ├─ OpenFreeMap style, OpenMapTiles tiles, OpenStreetMap attribution
  ├─ Worker-emitted MapLibre runtime asset
  ├─ ADSB controller → same-origin /api/aircraft
  ├─ composite marine controller
  │    ├─ Digitraffic REST bootstrap + one direct MQTT stream
  │    └─ same-origin /api/marine/stream
  ├─ Photon adapter → explicit named-place requests
  ├─ explicit discovery → fixed POST /api/find/aircraft or /api/find/ships
  ├─ lazy immutable aircraft/airport/port data
  ├─ explicit airport-board controller → same-origin /api/airports/board
  ├─ weather controller → same-origin /api/weather/metar
  ├─ bundled ICAO24/MMSI country-allocation tables
  ├─ selected route controller → direct ADSB.lol standing-data JSON
  ├─ explicit captured journey → bounded history/coded ports and lazy water graph
  ├─ default-on depth context → matched ocean tiles and bounded real grid values
  ├─ selected photo controller → direct Planespotters hex endpoint
  ├─ selected/hovered vessel photo → bundled IMO match or Open Waters IMO/MMSI
  ├─ ORBITS controller → same-origin complete catalog → dedicated SGP4 worker
  ├─ exact-NORAD orbital enrichment manifest → validated session Blob URLs
  ├─ bounded volatile history + opt-in IndexedDB history/playback
  ├─ versioned preferences + explicit share-fragment startup state
  └─ generated shell-only Service Worker

Vite development middleware or Cloudflare Worker
  ├─ exact validated aircraft proxy
  │    └─ Workers VPC Service → private Tunnel → OCI loopback relay
  │         └─ fixed ADSB.lol upstream
  ├─ fixed lookup POSTs → aircraft private admission / anonymous ship identities
  ├─ marine WebSocket gateway → one shared SQLite Durable Object
  │    ├─ fixed AISStream native stream
  │    └─ fixed Open Waters native stream + metadata-only REST
  ├─ fixed vessel-photo metadata route → Open Waters; direct Commons images
  ├─ fixed airport-board route → independent quota coordinator → AeroDataBox
  ├─ exact validated METAR route → fixed AWC upstream
  ├─ fixed orbital catalog reader → default schema 1 / fixed-Accept schema 2
  ├─ protected two-hour Cron → SQLite coordinator → five fixed CelesTrak groups
  └─ static assets fallback
```

MapLibre is intentionally not the owner of provider, selection, discovery,
weather, or layer-preference state. React and application-domain modules retain
plain values so style rehydration and optional data failures cannot recreate
providers or lose user state.

## In view is derived presentation, not another data owner

`domain/inView.ts` derives current filtered aircraft/ship availability and combines
complete curated/Starlink position sets within the safe orbital footprint.
Exact-NORAD deduplication keeps an eligible selected owner, otherwise the
deterministic preferred source; it never splices elements, positions or clocks.
Shown count is a union of matching shown identities, not a sum of source counts.
Selected exceptions and future passes remain separate from in-view totals.

`InViewPanel` is presentational. It reuses discovery/search/pagination helpers,
20-row aircraft/orbit pages and ordinary selection/enrichment callbacks.
Ships caps the entire shortlist at 20 using the existing vessel result bound.
Longest and Deepest draught use only positive finite reported measurements;
the other measurement and exact MMSI break ties without mutating input or
splicing observations. Full filtered, rankable and listed counts stay distinct.
Current More / Find search and filters still constrain the candidates.
Missing measurements and selected-outside-shortlist context are explicit.
The rank controls replace the search-row space; removed-row focus returns
to the active ranking control. Partial marine errors retain useful live data.
`TrafficControls`
owns the native exclusive disclosure, desktop/mobile entry and focus return.
One outer panel scrolls; opening/search/ranking/paging add no provider or camera work.
The retired Starlink visibility field is ignored by the v1 allowlist, while
the parent ORBITS preference feeds both independent existing controllers.
Provider cadence, clocks, worker ownership, pause reasons, history and the
single MapLibre instance remain unchanged.

## On-demand airport boards

The existing airport inspector consumes an application-owned board model,
not raw provider records or traffic entities. Explicit Load/Reload alone
starts work; selection, direction, theme and resize do not. Identity/revision
fences reject obsolete A-to-B-to-A results. Close, changed selection, hidden,
offline, HISTORY and unmount cancel the consumer and discard flight records.
Boards never enter traffic freshness, trails, matching, preferences, private
history or the service-worker cache.

The fixed same-origin boundary accepts only canonical ICAO and forwards no
browser credentials or arbitrary headers. `AirportBoardCoordinator`, singleton
`airport-boards-v1`, is independent from the marine/orbital owners. SQL
`airport_board_admission` persists only operational quota/reset/retry
reservations; complete short-lived boards live in a bounded memory LRU.
Provider hard limits and actual billing countdowns are verified by a free
health request only when an explicit load needs quota bootstrap/revalidation.
Reservations precede forwarding and uncertain spend is never refunded.
There is no new host, periodic refresh, airport Cron, KV or flight archive.

The airport-only compact toolbar, sticky name and mobile height budget
preserve the inherited inspector and one outer scroll owner. Other inspectors,
map geometry, right-side controls and provider controllers are unchanged.

## Interface composition

All six object kinds use the shared `DetailsPanel` aside with their original
title linkage, refs, modifiers and App close callbacks. A compact fixed
identity/action header holds Show path and reserves clearance for the
corner-attached 44px, icon-only, object-labelled X. The body has its full
width and one scroller, not the former all-content 58px gutter. Mobile body
budgets compensate the header while retaining whole photos and the airport
board's special budget. Unhandled focused Escape invokes the same close
callback; background updates do not refocus the panel.

Menu text first needs an action/decision, actual fact, meaningful condition or
evidenced rights/privacy/safety purpose. Toggle echoes, routine success and
ordinary-behavior tutorials are absent, not moved behind disclosures.
Necessary guidance stays short; names, rights, privacy and route/count limits
remain reachable, and current failures are not clipped. Shared nonvisual
descriptions stay outside closed disclosures and are verified through actual
browser AX output. Show path uses one north-up fit;
Return restores the immutable previous center, zoom and bearing without
changing Home, projection or provider ownership.

The existing shell viewport effect publishes visible width, height and
left/top offsets. The interface and native MapLibre control container use
that rectangle, with size-container queries for responsive layout and layout
dimensions/zero offsets as the no-VisualViewport fallback. Page magnification
does not counter-scale text, resize the map or alter provider geometry.

One shell-owned native wheel policy protects only compact closed header/dock
surfaces. It leaves ordinary/handled wheel events and noncompact targets
alone and is removed with the existing effect. Open panels retain one scroll
owner and permit pinch magnification; map gestures and browser keyboard/menu
zoom are not intercepted.

Photo controllers share the existing bounded lifecycle, not another traffic
scheduler. Vessel dynamic metadata uses only `/api/vessel-photos/{number}`,
an eight-second/128 KiB Worker boundary and a ten-second client deadline.
Complete success/empty metadata shares a 32-entry/one-hour tab cache;
failures, aborts and incomplete results do not. Images remain direct, credited,
anonymous Commons loads with no referrer or application persistence. Bundled
matches bypass this route.

Aircraft selection automatically attempts the existing direct Planespotters
lookup; stable hover and fulfilled-result sharing remain. Provider/photo
failure cannot alter live observations, cadence, selection or history.
Nine compiled exact-object orbital descriptions and separate Starlink service
context add no catalog request or propagation change.

The compact floating card retains truthful mode, counts, freshness and
Provider details without a full-width bar. The same mounted Places input,
results and privacy text live in desktop Settings or mobile Find. Center is visible
outside menus in the existing rail/dock and reuses session Home through the
existing navigation callback. No new model, location lookup or controller
was added. Desktop preserves the 76 px right button rail at
y=16, inward panels and opposite inspector. Mobile uses the five-action,
normally 58px dock with one expanded task/full inspector and retained compact
selection. Very narrow magnified layouts wrap the dock without shrinking text. More
remains the sole orbital scroll owner; theme, navigation and disclosure changes retain the
existing map, provider and worker lifecycles.

## Live 3D traffic models (#682)

One persistent MapLibre custom layer renders the bundled 18-model GLB through
WebGL2. Model installation and updates reuse the existing map/style lifecycle;
there is no DOM-marker layer, second map, provider controller or new dependency.
The same-origin model asset is included in the offline shell.

Aircraft use positive finite reported altitude, satellites use their modeled
altitude, and vessels remain at sea level. Aircraft and selected or featured
orbital objects have ground drop lines; near-camera footprints and projected
picking keep raised objects visible and selectable. Picking projects the
actual mesh bounds, including asymmetric geometry. Trails, selection context
and orbital tracks remain ground-anchored.

Unavailable assets, unsupported/lost WebGL2, clustering and captured views
retain the automatic flat-symbol path. The model layer is not a new traffic
source and does not change provider cadence or observation state.
[Model contract and production evidence](3D-Traffic-Models) link to the
[canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#3d-traffic-models-682)
and
[acceptance record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#3d-traffic-models-acceptance-682).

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

The #370 zoom-out hand-off is a deliberate display-only exception to the
former hide-all wide-view rule. App keeps only the last eligible footprint,
zoom and navigation revision; recent normalized observations remain owned by
the existing providers. There is no second observation cache or acquisition
lifecycle. `trafficZoomContext.ts` filters the old footprint and age, then
samples actual positions deterministically through the existing projection/
render path: at most twelve per kind, with 64 CSS px separation.

The render-only `zoomContext` property drives native zoom paint and disables
selection/interpolation. Context temporarily disables source clustering
without changing the saved preference. Existing sources, diff updates,
settled movement/resize, style rehydration and one MapLibre instance remain.
Live queries, counts/search, details, metadata/photos, trails and history
never consume the sample. Navigation invalidates it; HISTORY/offline hide
it without refreshing timestamps. The two-minute-or-shorter expiry and
zoom-7-to-3 fade are centralized in `src/config/appConfig.ts`.

Incremental source updates retain stable application IDs, add or replace
current properties, and remove only keys absent from the next feature.
Selection-driven updates therefore preserve marker artwork, heading, scale,
selection, stale state, identity, and geometry rather than clearing the
feature's property object.

Camera movement never creates a second scheduler. Aircraft starts remain
non-overlapping and at least 20 seconds apart; Digitraffic MQTT connection
attempts remain 15 seconds apart and its REST/metadata starts five minutes apart.
Hidden, offline, ineligible, and unmounted pauses compose while preserving
deadlines.

## Complementary marine lifecycle

The composite controller preserves Digitraffic startup and lifecycle while
one browser transport receives attributed application-owned observations from
the optional shared relay. Newer observed positions win exact-MMSI conflicts;
ties prefer Digitraffic, then Open Waters, then AISStream. Only compatible
missing static fields are enriched. Motion/navigation fields never come from
an older losing source.

The relay subscribes to the bounded union of eligible views using conservative
rounded boxes, then filters every viewer separately. Camera changes replace
subscriptions without reconnecting either upstream. A second viewer cannot
evict the first viewer's interest, and unsafe/over-capacity requests cannot
fall back to world ingestion. One acknowledged pending snapshot per viewer,
sequence/revision fences and a ten-second slow-reader deadline bound delivery.

Positions and metadata remain in bounded memory. Last-viewer departure stops
upstreams and clears their caches; SQLite stores only quota reservations and
retry deadlines. Source failure stays partial and cannot clear another
source's observations or affect the aircraft relay, orbit coordinator,
weather, photos or static assets.

A reconnect can legitimately encounter an empty cold relay. The browser keeps
raw pre-disconnect observations and compatible static context only until each
original position expiry, refiltering them to the current view. Repeated
disconnects cannot turn enriched copies into immortal metadata. A normal newer
same-source report still owns its unavailable fields; the recovery exception
does not weaken ordinary normalization.

Native Open Waters events preserve the observation clock; REST `seen` is
metadata-only. Trails retain source-separated observed segments and playback
deduplicates hulls. IndexedDB version 2 fences incompatible old readers without
changing the record schema, stores, consent or existing history.

## Static and optional context

- Aircraft metadata: lazily imported Mictronics ICAO24 shards with
  registration-consistency checks.
- Airports: one pinned reduced OurAirports file with 5,280 large/medium
  airports.
- Ports: one pinned generalized Natural Earth file.
- Weather: airport-derived ICAO station IDs drive bounded AWC requests.

The static map order is ports, airports, weather, modeled orbital points, then
live traffic/trails. Picking is traffic/cluster first, orbital second, then
weather, airport, and port. Traffic, orbital, weather, airport, and port
selection are mutually exclusive.

## Selected-detail enrichment boundaries

Country allocation is a bundled synchronous lookup over the selected entity's
existing ICAO24 or ordinary ship-station MMSI. Generated tables are validated
at build time and imported with the application bundle. Unknown,
special-purpose, conflicting, invalid, and excluded rows produce no detail
instead of a guessed country. Opening details creates no request or persistent
record.

The same exact-ICAO24 and ordinary-MMSI lookups supply a render-only `flagIcon`
on their existing traffic sources. Decorative `traffic-aircraft-flags` and
`traffic-vessel-flags` layers share synchronously bundled MIT-licensed pixels,
per-kind visibility, stale opacity and idempotent style restoration.
All 192 aircraft countries are already in the unchanged 226-image set.
Fixed 14x11 CSS-pixel flags stay upright outside rotating silhouettes;
aircraft scale has its own offset and vessel placement stays unchanged.
Clusters/unavailable countries have none; picking stays on the original
aircraft/hull symbol. No domain/history field, request, scheduler, provider
lifecycle, persistence, DOM marker or second source/map is added. The flag
means allocation country, not operator nationality or independently verified
current registration.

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
the client feature while the checked-in default remains false. One automatic
selected-details attempt or a 500 ms fine-pointer hover dwell makes one direct
browser request using the six-character ICAO24. Only the exact
Planespotters API, `cdn.planespotters.net`, `t.plnspttrs.net`, and photo-page
origins are accepted; URLs remain unchanged, the image loads from the provider
CDN, and visible photographer credit links to the source page.
Successful/no-photo JSON may remain in a 32-entry, one-hour current-tab cache.
Image bytes and provider data are never rehosted or persisted by the
application.

Bundled vessel photos are a synchronous application-owned projection from
valid IMO, entity ID and manifest version. Other selected/stably hovered
vessels use the bounded Open Waters number lookup described above, with a
full entity/kind/number identity and revision. MMSI reassignment is explicit;
name, callsign, destination, class, sister-ship and fuzzy fallbacks do not exist.
HISTORY, missing usable identity, search-only, marker-only and sub-dwell states
start no photo work.

The browser loads the matched image from
`/vessel-photos/2026-10-02-v1/` only when the details card renders or a
fine-pointer hover remains stable for 500 ms. Visible text preserves author,
fixed Commons revision, selected license, modification notice where space
permits, and the historical/not-live limitation. Dynamic images instead load
directly from validated Commons origins with their own artist/file/license.

Orbital purpose and imagery use another isolated application-owned projection.
Manifest `2026-10-07-v1` contains nine official descriptions, exact COSMOS 1953
community metadata and the two retained
Hubble/ISS photographs. Separately labeled Starlink service context is not
an individual mission or operational-status claim. A curated result requires
exact current NORAD ID, object name, international
designator, and SATCAT type, then remains tagged by feature ID, catalog digest,
manifest version, and selection revision. Purpose is compiled text supported
by the cited NASA/JAXA mission page; it cannot affect orbital propagation,
crossings, catalog state, provider health, traffic, history, or camera state.

Schema 2 explicitly distinguishes `mission-purpose` from `community-metadata`.
The latter requires a pinned Wikidata revision/CC0 and appears as Community
context in details, nearby rows and hover. The 16-record bound, identity
fence and provider/model isolation are unchanged. An N2YO reference is a
passive external link, not an embed or metadata request.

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

Coordinate navigation is local. The valid decimal grammar remains strict;
numeric-only comma-separated attempts with broken dots, signs, spacing or
exponents are rejected locally before the named-query path. Names containing
commas/numbers remain queries. Photon search is typed, cancellable, bounded,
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

The independent Auto globe/Flat preference uses native zoom interpolation on
this map. Both domain assessors share the existing 32-point full-canvas sample.
Public pole bounds and project/unproject round trips on a separate one-pixel
outward guard reject unsafe globe geometry; finite sky-to-limb coordinates
are not surface proof. The actual display polygon and 100 km limit stay intact.
Orbital current points/selection/tracks remain independent of unsafe crossing
geometry and of traffic pause/freshness.

Initial and replacement styles use the same loader. `transformStyle` sets
projection before native camera migration; an unready superseded style is
discarded so it cannot block replacement. Initial negative polar share cameras
are replayed only while their original navigation and interaction generation
still own the view. Theme/style/camera changes do not recreate providers,
refetch orbital catalogs or reset their clocks/expiry.

Native back-side clipping is assessed with actual pixels and point/touch
input. Broad line/circle feature-query results can include clipped geometry
and do not justify an additional speculative picking filter.

Vessel features carry only an application-owned render image ID derived from
the existing normalized AIS taxonomy and exact reviewed type overrides.
All nine source-truthful vessel designs use recognizable hull/deck geometry.
Structural tests and actual Light/Dark rendering at normal length scales
replace arbitrary pairwise-outline thresholds. Length normalization, bearings,
flags, selection and stopped/stale treatments remain. These are category
symbols, not exact hull depictions.
Orbital features carry only the image ID selected by exact SATCAT `PAY`,
`R/B`, `DEB`, or `UNK`. Theme rehydration updates the same bounded image IDs
instead of adding a second image set, rebuilding a source, or recreating the
map.

Interactive photo hover popups disable MapLibre's automatic focus transfer,
track pointer and focus across the complete popup container, close on Escape
with focus returned to the canvas, and revalidate the exact rendered entity on
map renders. A moved, clustered, expired, hidden, or identity-changed marker
cannot leave a stale photo visible.

Opaque white Light/slate Dark surfaces, shared typography/spacing, and solid
three-pixel focus rings form one presentation system. The compact status
header retains mode, counts, regional qualification, and freshness; native
Provider details exposes independent messages/errors on every screen size.
Escape closes that disclosure and restores summary focus.

The Operations and Location & Settings panels are application-owned DOM, not
map state. Their **Explore map** and **View & settings** native More
disclosures are mutually exclusive, keep search
state mounted, leave active HISTORY controls and one urgent recovery action
reachable, and return focus to a visible owner when disclosed content closes.
The location field remains immediate; Appearance groups Auto/Light/Dark and
Trails inside settings without remounting controls.
Operations separates secondary work into session-only Layers, Find, Context,
Orbits, and Sources views. Orbits contains separate Nearby and complete
Catalog views without another disclosure. Each disclosure body is its only
vertical scroll owner. Result lists and 20-row Catalog pages expand inside
that body rather than creating nested overflow; the labelled focusable region
supports touch, wheel, Page Down, and Tab navigation within 58% of the current
visual viewport. The task selector scrolls away so it cannot cover the final
result on a short screen.

Live selected details and mobile HISTORY playback have separate space
budgets. A historical detail sheet temporarily hides the mobile rail without
resetting disclosure state; closing it restores the rail. Playback controls
remain reachable. The pending deletion message appears once in the existing
history status, while distinct supplementary notices remain.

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
through one named SQLite Durable Object. It reads only the fixed ordered
`visual`, `stations`, `weather`, `gnss`, and `science` GP/OMM and SATCAT URL
pairs. Each group must join completely before the union. Newest valid OMM
epoch wins across groups; identity/type conflict or equal-epoch propagation
conflict rejects the complete refresh.

The validated visual pair produces an exact public schema-1 snapshot before a
newer cross-group winner can substitute its propagation fields. One internal
publication-version-1 envelope stores that member beside the canonical public
schema-2 snapshot and is written once to
`orbital:catalog:v2:curated-v1`. The envelope is never served. The retained
`orbital:catalog:v1` key and immutable v1/v2 visual assets remain read-only,
and failed KV persistence leaves both prior public representations intact.

The browser uses the literal `GET /api/orbits/catalog`. Requests without the
exact fixed vendor media type receive the newest valid schema 1. The new
client sends
`Accept: application/vnd.livetrafficstan.orbital-catalog+json;version=2`.
Both public representations carry distinct weak digest ETags, their own
conditional `304`, and `Vary: Accept`; the other representation's validator
returns `200`. Equal newest timestamps with differing digests fail closed.
Browser requests never trigger CelesTrak work.

The browser creates one dedicated module worker after explicit ORBITS enable.
It anchors time to the same-origin response clock, propagates current subpoints
at most once per second, predicts bounded local-view crossings, and cancels
obsolete snapshot/view/selection/filter revisions. Camera changes never fetch
a catalog or restart the scheduler. One prediction remains in flight with only
the latest desired request retained.

Persistent GeoJSON orbital points, selected highlight, and predicted track are
installed through the existing one-map style lifecycle. They survive valid
style rehydration without recreating MapLibre. The points source keeps every
safe current modeled position. Exact type/source-group eligibility, raw
settled zoom tiers, and selection are applied through the existing layer
filter and selectable-ID set:

- raw zoom below 2: first 192 matching safe positions;
- raw zoom 2 through below 4: first 384;
- raw zoom 4 and above: every matching safe position through the 512-record
  contract cap;
- one exact safe selected object outside the tier or filters: a labeled
  selected exception only while map display is available.

Tier order is stable schema-v2 `displayOrder`; rank-hidden objects cannot be
picked. Before a settled raw zoom exists, no SHOWN or subset claim is made.
Traffic picking keeps priority, orbital comes before static context, and
orbital selection never moves the camera.

Current orbital points use a persistent symbol layer with generated payload,
rocket-body, debris, and unknown-object images. The selected highlight remains
a separate neutral circle and the predicted track remains a separate line, so
class artwork does not alter selection or prediction semantics.

The immutable schema-2 bootstrap `curated-2026-09-30-v1` contains 462 records
(`369 PAY`, `91 R/B`, `2 DEB`) from the fixed five groups. It is 239,460 bytes
with canonical digest
`5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`
and file SHA-256
`9716c21b171085c66f48f57396aec745917e7f30211dc48f4f94d3687d6159`.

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
production. The eight-file bundled vessel-photo manifest and exact-IMO hover
remain local; other reported IMO/MMSI identities use the bounded Open Waters
media route described above. Marine predecessor source
`65eb71bad7b873c7980096f6e92a477e76fd6102` was installed by run
`37247800498` as version `5c6538ce-7fde-44ac-b288-e005f8d3d67b`.
The latest application and Worker identities are in
[Release Operations](Release-Operations). The separate shared marine relay adds
AISStream and Open Waters without changing private aircraft infrastructure
or orbital acquisition. The marine activation/rollback stages passed smoke, and
[Release Operations](Release-Operations) records actual production rendering,
source attribution and recovery. It preserves
`aircraft_delivery=oci-private-relay`, orbital KV namespace
`59178d55418247c4bab473b52a5dc07d`, Cron `17 */2 * * *`, and both protected
curated/Starlink catalog flags.

The existing style installer also applies atlas paint only to the exact
default OpenFreeMap URL for the active theme. It reuses existing water,
vegetation, road, building and label layers; wood is shown from zoom 5.
Custom/fallback styles preserve their original paint; the independently
selected projection still applies. Leaving an atlas
theme when both themes share its stock URL performs one full same-URL reset
through the existing loader, so `style.load` rehydrates overlays correctly.
The richer default cartography adds five land-cover layers, one land-use
fill, one named/rank-qualified native POI symbol layer and one bounded
fill-extrusion building layer on the same existing vector source. #522
exposes ordinary top-down rail/land-use/urban detail and earlier known Light
road labels. Native POI collision handling and existing Noto Sans stay below
place labels. Static station/ferry/civic names never enter traffic,
selection, counts, discovery, optional lookups or private history; actual
tile content and native placement determine visible names.
Approximate source/level-derived height is used only at close zoom;
unknown/default, hidden, malformed or excessive heights stay flat. It adds
no vector source, image, provider, paint cache, parallel loader, terrain,
projection change or camera action.

The independent relief attachment adds one native raster-DEM source
and hillshade layer while the default-on session RELIEF state is enabled. Source
zoom is capped at 7; shading is visible at 4 to below 14 and below water. There
is no `setTerrain`, geographic-eye adjustment, new worker, periodic scheduler,
fetch controller, persisted field or second renderer. The attachment lives
inside the same map lifecycle, restores current enabled/paint state after
`style.load`, and refuses custom/fallback styles. Toggles use installed-style
readiness rather than waiting for all ordinary map tiles to finish.

Source-generation IDs fence obsolete errors. An active optional-source
failure removes only relief, layer before source; it cannot replace the
basemap, reconnect providers, interrupt capture or invalidate exact Return.
An explicit off/on retries; ordinary theme work does not revive failure.
App visibility/status is session-only; reload/Reset restores the central on
default, without a persisted field. Existing
DEPTHS/RELIEF controls share one 44px two-column row, no extra dock task.
[Canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md)
and [source terms](Data-Providers-Licensing-and-Attribution#optional-land-relief-518)
retain ownership, approximation and tile-area disclosure.

The same single MapLibre lifecycle now renders roughly 22-37 CSS px
maritime-blue vessel symbols with coarse cargo/passenger/tanker/tug line art,
normalizes all nine contour spans before applying valid AIS length, reports
compact orbital rendered/pass counts, labels only exact reviewed Hubble and ISS
identities in the curated point layer, and uses 30 km initial/Home/Center
framing. **Resume live** restores retained unsafe views through the existing
navigation path. The default-off STARLINK child reuses the same physical
orbital worker but has separate persistent sources/layers and a separate
12-hour coordinator row. Its literal same-origin route now negotiates the
retained 150-record systematic schema 1 and a 512-record shell-balanced schema
2 with exact 128-record quotas in four inclination bands. One complete
GP/SATCAT normalization and one final KV bundle write produce both members.
None of those presentation changes adds a second map, Cron, provider
namespace, browser CelesTrak request, or runtime vessel photo provider.

The curated compatibility rollback/restoration record is:
`36807920596` / `2891a8b4-8111-4d7c-be93-1d355ebdf289` and
`36808295755` / `83b98933-a609-405e-b07c-3e4f4ded46e8`. The ordinary atomic bundle was
retrieved at `2026-10-01T02:17:32.034Z`: schema 2 served 462 records
(`369 PAY`, `91 R/B`, `2 DEB`) from `kv` with digest
`ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`;
same-refresh schema 1 served 156 records from `kv` with digest
`018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`.
All representation and envelope checks passed at
`2026-10-01T02:25:11.854Z`. The compatible aircraft relay remains at
`18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8`, with
`1f9a2fd322f141fe761d3bf00113e1ab60526e6c` retained as its rollback.
The #275 milestone's application rollback target was predecessor source
`bba0bf4f7a69939e3c07fbeb24470fa959f6f20a` at recorded version
`146e74df-c960-4a41-bc0c-6d5b9fa0d660`. Run `37129586003` proved that target;
run `37129687283` restored `d565b562...` /
`e9e473d1-fac5-4594-b62b-7ba68573efeb` without resetting the shared KV
namespace, Durable Object, cadence rows, Tunnel, or relay source. Both
Starlink representations retained byte-identical bodies and the fresh
`2026-10-03T14:17:23.055Z` publication.

The current UI release's real rollback target is `d565b562...` /
`e9e473d1-fac5-4594-b62b-7ba68573efeb`. The protected mechanism and historical
drills remain applicable; no new provider or data migration was introduced.
Later docs-only repository commits do not change the running application.

Canonical detail:
[docs/architecture.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).
