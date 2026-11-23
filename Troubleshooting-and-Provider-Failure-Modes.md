# Troubleshooting and Provider Failure Modes

## Trains are missing, stale, or show a coverage note

- **"No live train source covers this view."** The view does not overlap
  the Finland, Norway, Boston, Long Island or Estonia rail rectangles. No feed is
  contacted; this is expected elsewhere.
- **"Zoom in to see trains."** The view is too large or tilted for the
  safe traffic footprint, the same rule as other traffic.
- **Hidden in HISTORY or a captured view.** Trains are live only.
- **A source is unavailable.** It failed, timed out or was rate limited.
  Earlier positions stay until they expire after ten minutes; other sources
  keep updating. Fintraffic can take up to 14 s. A `429` waits for
  `Retry-After` or a back-off of up to five minutes.
- **No `Trains:` item in the map credits.** The compact credits name only
  the feeds whose rail-network rectangles overlap the settled view, and only
  while TRAINS is on outside HISTORY and captured views. A view without
  coverage shows none. **Settings → Data credits** always
  names all five feeds and a selected train's details show its exact credit.
- **Dots instead of 3D trains.** Models need zoom 9 or closer and a course.
  Without a reported bearing, a course needs two positions at least 30 m
  apart; a stopped train stays a dot.
- **LIRR lag notice.** The MTA feed timestamp is more than one minute old.
  Locally, `/api/trains/lirr` exists only under `npm run preview:worker`.
- **Elron reports are sparse or unnamed.** The unofficial converter may omit
  services or mis-match trips; a separate feed licence is unspecified.
  Refreshes are one minute apart. Without a public number, "Elron train" is
  intentional; without two moving reports, a dot is intentional.
  `/api/trains/elron` also requires the Worker preview locally.
- **CSP errors.** `public/_headers` `connect-src` must include
  `https://rata.digitraffic.fi`, `https://api.entur.io` and
  `https://api-v3.mbta.com`.

[Canonical guide](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md#trains-are-missing-stale-or-show-a-coverage-note)

## Publication succeeded but METAR smoke is unavailable (#667)

The operation record and smoke result are different facts. A qualified final
exact-release METAR `504` keeps Actions failed while checking airport boards,
orbital/Starlink catalogs and Digitraffic. The report marks each check passed,
failed or not-run; additional failures override the provider-only result.
Missing reports are incomplete, never success. All other errors retain
fail-fast behavior, and existing retry limits remain unchanged.

If the result is `metar-unavailable` and every other check passed, METAR success
is still unverified but no release regression has been demonstrated.
Investigate availability before assuming rollback is needed. A 504, matching
headers or timeout text cannot prove which upstream/proxy deadline fired.
Identity, asset, policy and contract failures stay strict. Do not relabel failed
runs green or repeatedly probe providers merely to obtain a green receipt.

See [the canonical diagnostic and rollback guidance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md#deployment-metar-checks)
and the verified [release receipt](Release-Operations#truthful-metar-unavailability-and-complete-smoke-diagnostics-667).

## Shared identity does not become live details (#553)

Shared object is dated sender-supplied context, not proof of a current report.
Missing reception, hidden layers/filters, explicit ORBITS off, invalid models or absent
coverage cannot fabricate normal selection. A 24-hour-valid link does not renew
observations/elements. A validated satellite link enables ORBITS for this
session unless an explicit choice wins during resolution; ordinary startup
and saved preferences stay unchanged. Manual off remains off. Explicit
re-enable grants one finite opportunity without another resolve/navigation;
passive updates cannot renew it. No outside lookup, following or late camera
correction is added. Other manual navigation/layer/filter changes cancel old intent.

Expired or physically deleted links say **expired or unavailable**. Rate-limit,
transport and storage/disabled-service failures have different feedback; the
ordinary map remains usable. Link resolution needs network. Do not clear site
data, reset provider state or repeatedly retry before a displayed deadline.
Use the Share arrow beside X. Clipboard denial leaves a selectable URL in the
existing body scroller, and cached Copy creates no new link.

For a link made inside **View from here**, current exact-owner model
qualification opens the viewer automatically, not a replay of the saved
sender point/time/look. Auto is required. Flat, unavailable/invalid models
or a consumed/canceled startup opportunity leave a brief fallback; the
link's 24-hour lifetime cannot extend model validity. A later manual action
wins, and no retry loop or forced lookup is added. During theme/resize,
Share may be temporarily disabled; the same mounted Copy owner keeps its
already-created URL. Old strict shells may reject marked links: use ordinary
REFRESH APP, not site-data clearing.

No Share object action can mean an old shell or disabled deployment, not a
permission-setting failure. Use ordinary REFRESH APP when a new shell is
offered. Actual activation is tracked on
[#553](https://github.com/vasilyevstan/LiveTrafficStan/issues/553), separately
from accepted local code. Private statistics are in the authenticated D1
console, not public GitHub reports or custom Web Analytics events.
The early subscription-read HTTP403 occurred before any resource write.
Actual setup40081713255 later passed Free/shared-account and D1 qualification;
deployment40082635395 activated sharing. [#558](https://github.com/vasilyevstan/LiveTrafficStan/issues/558)
is resolved, not a current access blocker or missing personal approval.
Do not rerun qualification, extract/broaden credentials or reset the live store
for this client-only follow-up.
The pre-existing short-phone expanded orbital-inspector limitation is #554;
this feature does not redesign it. [Full recovery guidance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md#a-shared-object-does-not-open-as-live-details)
and [usage](Map-Navigation-Location-and-Themes#share-this-exact-object-553)
retain the ordinary-map fallback.

## Ordinary map detail is not noticeable (#522)

The #518 automatic land-cover additions were genuinely subtle; relief and
tilted buildings did not prove a richer ordinary map. #522 separately adds
visible existing-vector city land use, rail corridors, earlier Light street
names and Dark urban shading. At city zoom, real named station/ferry context
appears where the tiles provide it, without a new switch or tilted camera.

An old tab can use ordinary Settings / REFRESH APP. Do not clear preferences,
history or provider caches. Custom/fallback styles intentionally stay
unchanged. Missing POI names can reflect source zoom/rank/coverage or native
collisions, not a live-provider outage; an allowed class is not guaranteed
data. [Usage and bounds](Map-Navigation-Location-and-Themes#ordinary-top-down-detail-522)
and [actual delivery](Release-Operations#ordinary-top-down-detail-522)
distinguish the follow-up from the initial optional relief/building proof.

## Map detail and relief (#518)

For 3D buildings, zoom into a city beyond 14.5 and tilt the map; full source
height appears at 15.5. Heights are approximate source/level-derived values,
not surveyed models. Missing/default/invalid/hidden parts intentionally stay
flat; do not infer a missing feed from those omissions.

RELIEF starts on, including reload and Reset preferences. Use Layers to switch
it off for this session; off is not a saved preference.
It shades regional land at zoom 4 to below 14, not whole-globe or close-street
detail. It never raises terrain or changes the orbital eye. DEPTHS remains
a separate water context with its existing preference and source semantics.
Custom/fallback styles are unsupported rather than silently rewritten.

An unavailable relief status is local to that optional source: other map,
aircraft, marine and orbital functions remain independent. Off/on retries;
ordinary theme/style work does not retry a failed activation. CSP permits
only the fixed dataset-scoped source. Do not add wildcard AWS, a proxy,
credentials, site-data clearing or a forced traffic/orbital refresh.
Open credits may cover Layers on a short phone; close the credits disclosure
before changing the covered layer. Full source/rights/privacy limits remain
in [Data Providers](Data-Providers-Licensing-and-Attribution#optional-land-relief-518).
Old application tabs can use ordinary Settings / REFRESH APP without
deleting preferences or private history.

## Captured orbital recovery (#508)

The moving #514 and framing/input/context #529 refinements extend the
original #510 captured-only release.
Old tabs can use Settings / REFRESH APP
without clearing preferences or private history. Enable ORBITS (Layers on
phones), select a modeled object and expand Details. Entry needs an already
accepted modeled position in Auto; Flat/unsafe/polar poses get a reason
instead of a projection switch or clamped height. Catalog identity alone
cannot acquire an eye. An ocean subpoint may truthfully show only water,
not a missing spacecraft photograph. Low entry starts obliquely; high entry
centers/fits Earth to the actual desktop or portrait aspect without lowering
the eye. Native high-view atmosphere is not imagery, terrain or an optical
view. Mouse-only inversion does not change touch/arrow/ordinary-map directions.
The eye moves at normal modeled speed. GEO may
truthfully be nearly still. Reduced-motion users start paused; explicit
Play is available. Pause freezes the actual displayed time/height; Play
uses the current valid model, not replay.

Explicit Return/X/owned Escape retain the originating satellite when its
owning generation remains valid. New navigation and automatic/error exits
do not revive obsolete selection. The quiet day/night tint has a soft
transition, not a drawn line. It freezes with Pause and fades away at ordinary
map zooms 3.5-5; absence at street scale is intentional. A fully day- or night-
facing pose need not include the transition. This local approximation is not satellite illumination
or optical visibility and needs no solar-provider refresh or site-data reset.

Buildings can remain visually flat because their real height is subpixel
from orbit; heights are never exaggerated. True-height satellite peers failed
the bounded lightweight rendering proof and are absent, not a missing switch.
Previous local area reports may keep updating at ordinary cadence, but only
low native-ready views draw the bounded read-only ground annotations.
High-view missing glyphs are intentional; these reports are not worldwide
or spacecraft-visible coverage. Ineligible entry has no active traffic area.
In View is unavailable until Return without losing its filters/page.

View-limit input keeps accepted state. A moving boundary pauses at the last
actually displayed pose/time with a map-limit reason. Return/X are reachable
while compact; fullscreen owns Escape first. Find does not navigate, whereas
Center is new ordinary navigation. Offline can retain valid capture/cached
tiles; clock invalidity, hard expiry, owning-generation loss or five-second selected-model stall Returns once
with explanation. Do not force provider work to extend the capture.
If native restoration also fails, **could not be restored** ends capture and
offers Center/reload through the existing map-error surface, not a successful
Return or authentication failure. No site-data deletion is required.
Return also restores original native FOV/pitch limits and current-theme sky.
[Canonical recovery](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md#captured-orbital-view-is-unavailable-or-returns-508)
and [supported experience](Orbital-Tracking#captured-orbital-view-508)
retain the exact limits.

## Native orbital source and expected scheduled waits

Space-Track GP is primary after the October 17 complete native curated/
Starlink publications and real-browser selection. [Current evidence](Release-Operations#native-orbital-primary-2026-10-17)
supersedes the historical CelesTrak recovery as current source status.

Old open/installed clients can still request legacy formats and see an expired
legacy warning. Use ordinary **REFRESH APP** to load the schema-3 client;
do not delete preferences/history or assume browser Retry starts acquisition.
The public routes are cache-only. One native parent operation admits at most
every two hours and actual Starlink GP at most every twelve hours. Cron 17/47
ticks can legitimately skip before the exact persisted deadline; the next
half-hour tick is not a hang or a reason to reset state.

Keep authentication/transport/partial-population/missing-reference/held/expired
failures distinct. Preserve Retry-After, terminal and physical fences; inspect
the bounded outcome instead of forcing a second owner, enabling the retired
qualifier, silently dropping IDs or switching to another source to escape a
stop. Primary-source choice does not guarantee perpetual upstream availability.
The independent aircraft-relay 504 is #500, not a native orbital failure or
evidence of invalid orbital credentials.

## Visitor analytics: resolved collector 404 (#448)

Use account **Web Analytics -> trackstan.xyz**, not Worker requests. The
protected delayed read after accepted collection returned one page view /
one visit, sampling interval 1, in its recorded previous-24-hour window.
Visits are not unique people;
blockers/old browsers/networks can undercount. Primary-only `spa:false`
does not turn controls into content pages.

The initial official reports received POST 404 despite the correct token,
Origin and Referer; network extra-info exposed the failure behind CORS.
After authorized manual setup on 2026-10-13, the same-token POST returned 204,
the account reported `autoInstall:false`, and new exact-host data appeared
after an initial complete zero result. No app redeployment was needed.
Valid OPTIONS, script download or older totals are not fresh POST acceptance.

The referrer/CSP and service-worker POST/cross-origin bypass are correct
under the measured contract; the exact internal rejection condition remains
unknown. For recurrence, verify **Manage site -> Enable with JS Snippet
installation**, collection enabled/global scope and applicable rules; allow
a bounded aggregation interval before checking totals. Use Cloudflare support
with sanitized timestamp/CF-Ray if official reports still fail. Do not
repeat the denied manual-mode PUT, broaden/export
credentials, change supported module parsing speculatively, or add a collector
patch/proxy/custom POST. The detailed evidence/resolution is
[#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448).
Keep no-transform even when disabling the manual bootstrap.

## Mobile search and crowded panels

Use phone **Find** or desktop **More -> Find**, without a class/scope picker.
Typing searches received objects/cached identities/loaded catalogs locally;
press **Search** for compatible existing online sources and static demand.
Settings opens the same retained input, not another Places form.
Map filters remain in **Layers -> Map filters**:
default non-yachts need known length >=50m, and unknown dimensions, absent
reception or expiry can exclude them. Received metadata is a separate
bounded source scope. In view -> Ships remains a 20-ship ranking, not a
global directory; its Find action opens discovery. Do not reset filters or
eligibility automatically to manufacture a result.

Explicit Search supports anonymous name-prefix or exact-MMSI ship lookup,
and compatible exact aircraft ICAO24/registration/callsign. Optional `icao24:`,
`reg:`, `callsign:` or `mmsi:` text resolves ambiguity without a picker.
Ship prefixes need two characters; results cap at 50 and can be truncated.
Free exact IMO is unavailable. Identity REST `seen` is not a position clock,
so returned geometry cannot enable navigation. Choose a row's separate
**Locate** for its newest original-clock report in the last 24 hours.
**Position unavailable: no reports in the last 24 hours** is a successful
empty window, not proof that the vessel does not exist or a hidden HTTP error.
Source/validation errors, timeout and rate limiting keep their own messages.
Retry only explicitly after the shown cooldown/Retry-After; identity and
position work share actual source backoff. Closing Find or newer navigation,
selection, draft changes, HISTORY, hidden or offline state invalidates
pending Locate work. It never changes Home/filters to manufacture reception.
If framing is unavailable, close a menu or enlarge the view; context remains.
Above absolute latitude 85 is a conservative framing rejection, not a source
coverage claim. Cached metadata remains identity-only until explicit Locate.
Flags are registry/allocation country, not current country/city. No per-row
position or geocoder request invents a locality. Search never enables ORBITS;
use its explicit control in Layers or Sources. Find rows no longer expand into
metadata paragraphs: the short age uses the original report clock, precise
clocks remain in native titles/time attributes, and full contributing credits
remain in Sources. No current location is inferred from a registry flag.
Aircraft coordinates need original `now/seen_pos`;
receipt time cannot repair missing age. Empty, truncated, unavailable and
rate-limited remain distinct, not proof that an object does not exist.

A busy aircraft lookup may share relay admission with ordinary point reception.
Honor the displayed Retry-After/cooldown; do not reset admission, create a
direct fallback or retry automatically. A native wide view pauses point
work under the same 100km rule without disabling explicit lookup.
Loaded orbital/static catalogs require their explicit load/enable action;
typing does not download them. Search errors leave other providers usable.

The corner popup is attribution, not cookie consent. Its toggle closes it;
all map/data/depth credits remain available. The released
[#449](https://github.com/vasilyevstan/LiveTrafficStan/issues/449) workspace
starts credits compact once and respects user expansion through themes.
One expanded task/full inspector prevents panel stacking; Details/Back
restores the same body/query/scroll, and X actually deselects. An older
installed tab needs ordinary **REFRESH APP**, not site-data/history deletion.
See [scopes and limitations](Map-Navigation-Location-and-Themes#scoped-find-not-a-single-global-search).

## Native fullscreen unavailable, declined or not exiting

Use **Settings -> Enter fullscreen**. An older installed tab needs
ordinary **REFRESH APP**, not site-data/history deletion. Browser F11 and
installed standalone mode are separate from app-owned native fullscreen.

"Native fullscreen is unavailable here" means the standard capability/API
check failed or is disallowed. Support varies by engine/device/embedded
policy; modern desktop Safari and partial iPad support must not be confused
with iPhone whole-element support. Actual capability, not user-agent
classification, determines the disabled action. No CSS imitation or prefix
shim is offered.

"Fullscreen was declined. Try again" is an unsuccessful native entry.
Retry explicitly through the visible action; the browser error cannot
reliably identify a more specific policy reason. Pending activation cannot
start another command, and no automatic retry/reentry is attempted.

"Could not exit. Use the browser exit control" leaves the contextual Exit
reachable. Use the browser-owned exit affordance, normally Escape; app
handlers defer while this workspace owns native fullscreen. Another owner's
fullscreen is never dismissed. The inspector X closes details, not
fullscreen. Physical Escape was not verified because scoped macOS input
was denied; native API exit and the browser-owned contract remain distinct.

Actual fullscreen resize can change counts/eligibility without navigation or
a provider reset. Native Chrome also reset measured pre-entry page scale 2
to scale 1; do not mistake the nominal screenshot for enlarged fullscreen
text or add app counter-scaling. See [navigation](Map-Navigation-Location-and-Themes#native-workspace-fullscreen)
and [qualified testing](Local-Development-and-Testing#native-workspace-fullscreen-434).

## Inspector controls or explanations look oversized

Use ordinary **REFRESH APP** for an older installed tab; do not clear site
data, private history or preferences. The X belongs to a compact fixed
header corner, with a full-width body scroller; Show path sits beside the
identity. Redundant state echoes and routine explanations are removed, not
relocated. Necessary guidance stays short; actual facts, meaningful failures
and required source/privacy/safety information remain without clipping.
Online source failure is UNAVAILABLE rather than browser OFFLINE. ORBITS-off
help points to Layers, and Use location remains explicit. Blocked acquisition
keeps the current home usable; ordinary success has no extra paragraph.

## Water shading or approximate numbers are unavailable

Check **More -> Layers -> DEPTHS** and its separate status. Older installed
tabs need normal **REFRESH APP**, not site-data/history deletion. Shading and
numbers are independent: an unsupported browser image-composition API or
failed tile pair can leave valid numbers usable, while no numeric coverage
does not mean zero depth.

Numbers require zoom 10+, sparse eligible rendered ocean cells and a complete
validated source response. Inland water, missing vector water classification,
regional gaps, null/NaN/land cells and unsafe geometry do not produce invented
values. Regional boxes can over-cover the actual DTM; empty does not silently
fall back to a different vertical datum. Shading has an older product vintage
than the numeric grid.

An imagery error remains explicit until an off/on or ordinary reactivation
retry; automatic tile recovery is not silently advertised as a recovered
status. Honor source Retry-After. Cached valid values can remain useful
during backoff; toggling cannot bypass it, and no polling retry is added.
Depth failure must not replace the basemap or reset traffic/orbital providers.
The [source contract](Data-Providers-Licensing-and-Attribution#modeled-water-depth-sources)
explains why approximate models must never be used for navigation or clearance.

## Show path is partial or cannot fit

The inspector deliberately says captured/not-live. The first received point
is not departure; history gaps, unknown coded endpoints and missing graph
coverage remain visible. Portnet may return old, future or inconsistent calls:
those cannot establish a current voyage. A nearby port or raw destination
string is not substituted, and a failed water route never becomes a straight
ship line. Source failure is distinct from an empty history result.

A wide fit pauses ordinary live traffic under the unchanged 100 km rule.
Show path uses a single north-up fit. Hide/X removes the overlay without
moving; Return restores the prior local camera, including its bearing.
Manual movement and resize do not refit. Polar, excessive-span or
globe-occluded geometry may remain explicitly unframed. New selection,
navigation or HISTORY clears stale captured context. A source failure does
not reset aircraft, marine or orbital acquisition; retry is explicit and
respects the displayed cooldown. See [journey behavior](Aircraft-Plausible-Routes#captured-aircraft-and-ship-journeys).

## Airport board absent, empty, expired or unavailable

Enable **More -> Layers -> AIRPORTS**, select an airport with a valid ICAO,
then choose **Load board**. If an older installed tab lacks the control,
use the ordinary **REFRESH APP** action; do not clear preferences or history.
Deployment needs matching browser/Worker flags, binding and protected key.
Plain Vite preview does not provide the authenticated backend.

Loading is deliberate. Selecting an airport, switching arrivals/departures,
resizing, changing theme or returning to the page does not load/retry a board.
Close, hidden, offline and HISTORY discard records; active display expires at
30 minutes. Reopening an airport cannot bypass the shared retry deadline.
Wait for the displayed allowance/retry message and retry explicitly when
eligible; do not repeatedly reload or add polling to evade the shared budget.

"No arrivals/departures were returned" is a valid empty direction.
"No board is available" is unknown coverage, not zero flights.
The provider supplies no general row source-update time; retrieval time and
flight-event clocks must not be called source freshness. The six-hour window
is anchored to the displayed original request, including shared cached results.
Reported status is not a map-aircraft match or an airport-wide availability SLA.

Board failures are local to this inspector. An aircraft-only `503` also
occurred before airport activation and is not evidence that a successful
board broke traffic. Keep provider statuses separate. Operational rollback
must use the compatible boards-off Worker in [Release Operations](Release-Operations),
preserving coordinator quota state and all other production flags.

## Globe, Flat and wide-view pauses

**Settings -> Appearance -> AUTO GLOBE / FLAT** is separate from theme.
Map zoom drives the smooth 11-12 globe/Mercator transition; browser page
magnification does not change projection.

A globe limb, pole or unsafe surface pauses aircraft/ships just as an
over-100-km footprint does. Zoom in, reduce tilt or use Center; no global live
coverage is implied. Enabled orbital ground subpoints/tracks may remain,
while map/crossing counts truthfully say unavailable.

Zoom-out from a recent local view can leave a labelled **Last local sample**:
at most twelve aircraft and twelve ships inside their own last local areas.
Click or tap to read the observation time. Dots expire within two minutes or
the existing shorter provider expiry. They are not wider live reception;
live counts and trails do not include them. Initial wide startup, explicit navigation,
HISTORY and offline mode cannot display an inappropriate inherited sample.
History return does not refresh observation age.

ORBITS stays opt-in and has no artificial minimum-zoom gap to fill. Real
modeled objects can be outside a particular local view; zooming out does not
enable the layer or fetch its catalog automatically.

Theme/fallback installation must preserve projection and valid camera
ownership. Finite unprojected coordinates alone do not prove a safe surface,
and a broad feature query is not rendered/back-side picking proof. Flat can
constrain a negative polar camera that Mercator cannot represent.

Older saved preferences remain usable. Pre-globe application versions ignore
the stored projection field but reject new projection-bearing share links;
use a current application for those links. Do not clear site data or private
history to change projection or recover from browser magnification.

## Controls disappeared during browser magnification

First use the browser's reset zoom: Cmd+0 on macOS or Ctrl+0 on Windows/Linux.
This preserves preferences, permissions and private history. Activate a
waiting **Refresh app** update rather than clearing site data. Reload can
retain native page magnification and its offsets.

The repaired interface follows `visualViewport` width, height, offsetLeft and
offsetTop. Header, dock, panels and native credits must fit that rectangle
without counter-scaling text or resizing the map canvas. Height-only CSS or a
window-resize-only check does not cover page pinch.

Compact closed header/dock surfaces deliberately ignore page-pinch/Ctrl-wheel,
including intentional Ctrl-wheel on those surfaces. Use browser keyboard/menu
zoom or an open readable panel for page magnification. Ordinary scrolling and
map gestures remain available.

## Map does not initialize

The application catches synchronous MapLibre construction failure and keeps
the header, controls, and status panels mounted.

Check:

- WebGL/browser support;
- configured style URLs and network access;
- whether the emitted MapLibre worker loads;
- browser diagnostics and content blockers.

Do not create providers, listeners, timers, or style work without a map
instance.

If **Basemap unavailable** appears over a plain Light/Dark background, the map
instance is still usable. OpenFreeMap resources are external and are not
Service Worker cached. Retained local history may render over the source-free
background; reconnect retries the configured style in the same canvas.

## Traffic disappeared after zooming out, rotation, or pitch

This is often expected. If the full canvas needs more than a 100 km enclosing
query or has unsafe projection geometry, TrackStan hides live traffic/trails,
pauses acquisition, and shows zoom/tilt guidance. The bounded last-local
sample described above is a separate display-only zoom-out aid.

Zoom in or reduce tilt. Do not expect clamped partial coverage.

## Selected traffic disappears after click or tap

V1.6.0 preserves every rendered traffic property and the exact camera through
selection-driven and ordinary incremental source updates. A selected aircraft
or vessel should retain its marker, halo, details, and observed trail.

First distinguish an intentional eligibility change:

- the Aircraft or Ships layer was hidden;
- a vessel filter excluded the entity;
- explicit navigation or mutually exclusive airport/port/weather context was
  selected;
- the provider record truly expired or was removed.

If an otherwise eligible marker disappears on selection or refresh, confirm
that an installed waiting update has been activated with **REFRESH APP**, then
record the entity ID, input method, theme, layer/filter state, and whether
details also closed. Treat recurrence on V1.6.0 as a regression.

## Aircraft or vessel state looks wrong

V1.6.0 does not use ordinary altitude/state circles around traffic.

- Aircraft altitude is encoded by one of five theme-aware colors.
- Aircraft and vessels use distinct wing/hull silhouettes.
- The nine vessel category symbols use pointed hulls and nautical details,
  not exact hull depictions. Judge recognition in the real rendered map,
  including both themes and length sizes, not arbitrary outline-overlap scores.
- A small red dot means the provider reported a finite non-negative speed below
  one knot.
- Missing, invalid, or negative speed is unknown and must not receive the red
  dot.
- Selection uses a neutral halo.

On a fine pointer, hover shows a short summary. Vessel text says **AIS
destination**, not route. Hover must not start route, metadata, traffic
provider, reconnect, or polling work. The isolated exception is aircraft photo
loading after a 500 ms dwell when the production photo flag is enabled, or one
bundled IMO image or a bounded Open Waters IMO/MMSI lookup for a live vessel.

## Plausible route is unavailable or implausible

The route feature is enabled in production:

- a newly selected eligible live aircraft starts one request;
- hover, HISTORY, and same-flight position updates must not make a request;
- the aircraft needs a normalizable airline callsign, six-character ICAO24,
  and finite current position;
- the browser makes one credential-free request to the fixed ADSB.lol/VRS
  standing-data origin;
- returned callsign, airports, coordinates, and route length must validate;
- the aircraft must fit at least one consecutive great-circle segment within
  the larger of 50 NM or 20 percent of segment length;
- successful exact-identity results may be reused in the current tab for six
  hours;
- manual **Refresh** intentionally makes one new request.

Not found, incomplete, implausible, throttled, oversized, malformed, timeout,
and cancellation states remain local to the route section and are not cached.
A readable `Retry-After` is capped at five minutes. Other provider failures
use a 60-second fallback. During either interval the action says **Retry
later**, shows the retry time, and remains disabled; waiting never starts a
request automatically. A previously cached exact-identity result may remain
visible while its refresh action is disabled.

A successful **Plausible** result may still be stale or wrong. It is
standing-data context, not a filed flight plan, date-specific schedule,
diversion, or operational status. No route key, Worker endpoint, quota store,
or Durable Object is used.

## Aircraft photo is unavailable

Aircraft photos are enabled in production. A new live selection starts one
automatic exact-ICAO24 attempt; a 500 ms fine-pointer dwell is another trigger.
An explicit retry remains available without an automatic retry loop.

The browser calls Planespotters directly. A CORS failure, no-photo result,
throttle, timeout, invalid response, or selection race remains local to the
photo surface. Do not proxy/rehost the image or rewrite returned URLs. Current
accepted image origins are exactly `cdn.planespotters.net` and
`t.plnspttrs.net`; wildcard provider domains are rejected.

An automated/headless failure alone is not proof that ordinary users cannot
load photos. On 2026-10-05 an earlier CORS failure was not reproduced by normal
Chrome on the actual production origin: CS-TJN's 200x134 image loaded with
credit and the unchanged source link. Verify the real client/origin and
published access rules; do not spoof headers, proxy/rehost or weaken CORS.

## Vessel reference photo is missing or wrong

Vessel photos prefer the eight reviewed bundled references:

- a selected live vessel is eligible immediately, and a fine-pointer hover is
  eligible only after remaining stable for 500 ms;
- its AIS-reported IMO must be a checksum-valid seven-digit value;
- that exact IMO must exist in manifest version `2026-10-02-v1`;
- other valid IMO/MMSI identities may use the dynamic path below;
- HISTORY, missing usable identity, search-only, marker-only and sub-dwell
  states make no photo request; touch selection is supported;
- the UI never substitutes by name, callsign, destination, vessel type,
  class, sister ship, or visual similarity.

For a missing expected image, inspect the exact IMO and request under
`/vessel-photos/2026-10-02-v1/`. It must return the declared image MIME and
`Cache-Control: public, max-age=31536000, immutable`. Run
`npm run check:vessel-photos` to verify manifest, fixed source paths, rights,
license notice, dimensions, bytes, SHA-256, historical immutability, and
directory inventory.

For other reported numbers, inspect `/api/vessel-photos/{number}` and the
visible status. Genuine empty is missing coverage; `429` or `503` with
Retry-After requires waiting. In particular, Open Waters' incomplete
900-second empty cache must not be reported as "no photo". Invalid metadata,
unsupported license, timeout and image failure stay local to photos.

Valid images load directly from exact Commons hosts with anonymous CORS and
no referrer. Verify CSP and actual decoded dimensions, not only JSON `200`.
The historical file name may differ from the current AIS name. MMSI results
carry a reassignment/category-match caveat, not independently reviewed hull
identity. No dynamic photo data enters history or PWA persistence.

If identity or reuse rights become disputed, remove only that entry and asset
under a new manifest version and deploy it. Do not edit an immutable published
path in place and do not add a substitute hull. The checker permits a reduced
manifest so a takedown is not blocked on finding a replacement.

## Aircraft is waiting or rate-limited

- Settled camera changes update the latest desired query.
- Starts remain at least 20 seconds apart and never overlap.
- `Retry-After` can extend the wait.
- A stale request cannot publish into a newer viewport.

The current cached display may remain visible while the next eligible request
waits.

## Aircraft is unavailable or temporarily waiting

Current production uses `oci-private-relay`: the same-origin Worker validates
the exact point path, adds its protected relay credential, and sends the
request through the fixed VPC Service, private Tunnel, and loopback OCI relay.

- `503` plus numeric `Retry-After` and
  `X-LiveTrafficStan-Relay-Status: admission` is relay-local admission or
  persisted backoff. That request did not reach ADSB.fi; the scheduler
  retries once after that guidance without spending its 20-second cadence,
  then returns to cadence, without reporting an empty sky. Persistent
  admission for one viewer while others succeed was the #740 starvation
  defect, fixed by 2-second shared relay starts.
- an unmarked `503` is the provider's response and is not treated as local
  admission.
- `401` means the Worker and relay secrets do not match.
- `502` means VPC/Tunnel/upstream connection, redirect, or body-limit failure.
- `504` means the bounded upstream deadline expired.
- provider `429` means ADSB.fi throttled the stable OCI identity and is a stop
  condition for operator review.

Do not change User-Agent, spoof client IP headers, expose a public CORS relay,
rotate infrastructure identity, or fall back to shared Cloudflare egress.
Marine, map, search, weather, static context, history, routes, and aircraft
photos remain independently usable.

During map follow-up deployment run `36887715303`, attempt 1 published exact
source `560a9bb409a92036996e391500ec36b1d7b0e728` as version
`45cccadf-0456-4812-aed3-54286886a3c0`; the exact release header, Static
Assets, orbital route, and non-aircraft behavior were healthy, while only the
unchanged private aircraft path returned `502`. The supported
`DIAGNOSTICREBOOT` produced `STOPPING -> STARTING -> RUNNING`. Four bounded
public probes remained `502`, then real `200 application/json` returned. The
same authorized workflow inputs passed complete smoke on attempt 2 as version
`6b6043b8-3a14-49c0-8af3-b5843f8eb09f`. Do not roll back a healthy independent
application release for this isolated known relay recurrence.

The smaller-marker release repeated that independent failure mode. Run
`36908605830`, attempt 1, deployed exact source `9e1d8c23...`, while only
aircraft smoke returned `502`. Diagnostic reboot produced
`STOPPING -> STARTING -> RUNNING`; four bounded probes remained `502`, one
returned `504`, and the next returned real exact-release aircraft JSON.
Attempt 2 passed unchanged as version
`d83f68ae-907e-4b2d-a086-00b4fde00372`. Recover the relay independently; do
not roll back unrelated healthy application changes.

The traffic-recovery release repeated the aircraft-only recurrence. Run
`36996396517` deployed exact source `bba0bf4f...`, then only aircraft returned
`502`. One exact-instance `DIAGNOSTICREBOOT` was requested at
`2026-10-02T10:41:00Z`; OCI reached `STOPPING` at `10:41:02Z`, `STARTING` at
`10:42:10Z`, and `RUNNING` at `10:42:50Z`. Four bounded 20-second probes
remained `502`; the fifth returned real aircraft JSON at `10:44:21Z`.
Unchanged run `36997137283` then met a separate AWC METAR `504` after aircraft
passed, and unchanged run `36997443034` passed complete smoke. Do not reboot
OCI for an isolated weather-provider failure.

## Marine data is empty or disconnected

Digitraffic is regionally focused. AISStream and Open Waters add complementary
reception where available; no connected empty stream proves that no vessels
exist. **Provider details** distinguishes sources and partial failures.

Check:

- secure Digitraffic MQTT and same-origin marine WebSocket connectivity;
- Digitraffic REST bootstrap and individual supplemental source status;
- whether the view is eligible;
- whether filters exclude unknown values;
- preserved Digitraffic reconnect/REST deadlines and supplemental 15-120-second
  reconnect backoff;
- matched browser/runtime supplement flags, protected provider credentials and
  explicit viewer/geographic/daily-budget admission errors.

Aircraft and useful observations from unaffected marine sources should remain
usable. Do not restart the aircraft VM, disable validation, buy capacity or
reconnect per camera event to hide a marine-only failure.

Native Open Waters position time establishes freshness. REST `seen` can move
after a metadata message and must not be used to resurrect a position. Missing
class/type/length means unknown, not zero Class B, and a yacht still requires
reported sailing/pleasure type and known length at least 8 m.

After a cold relay restart, the browser may retain still-valid pre-disconnect
observations and compatible metadata until their original expiry. Selection
should not disappear solely because the first reconnect snapshot is empty.
Expired or out-of-view records must still clear.

Database version 2 preserves existing local history and fences old readers
that would discard new providers. Restore updated code with the supplement
disabled when rolling back; never delete history or force the database back
to version 1.

## Browser location timed out

Permission and acquisition are different. A granted request can still fail to
produce a fix within 20 seconds.

- Keep the current session Home.
- Use explicit Retry, coordinates, or named search.
- Ensure system location services are available.
- Do not expect continuous tracking or stored coordinates.
- Late callbacks cannot override a newer explicit navigation.

## Coordinate input and named-place search

Coordinate entry remains local and available.
Use decimal `latitude, longitude`, for example `59.437, 24.754`, within
-90..90 and -180..180. Broken numeric attempts such as `59..450, 24.760`,
`--59.450, 24.760` and `59.450, ++24.760` show a local input error with no
Photon request or camera change. Correct the input; a geocoder outage cannot
prevent valid local navigation. Ordinary place names with commas or numbers,
such as `Paris, 75000`, remain explicit named searches.

If a named search fails, check:

- explicit submit was used;
- `VITE_GEOCODER_ENDPOINT` points to the intended Photon endpoint;
- Photon availability/rate response;
- browser network/CORS diagnostics;
- whether the request was canceled by a newer query.

The search text is disclosed to Photon only after submission.

## Aircraft metadata is missing

The live marker remains valid. Metadata may be absent because:

- the relevant shard has not loaded;
- the ICAO24 key is missing;
- registration conflicts with the live record;
- the static record is malformed, ambiguous, or older;
- the optional asset request failed.

Retry or select another aircraft; do not infer operator or type.

## Airport or port context failed

Both are optional static datasets with isolated failure and explicit Retry.
They never affect live traffic. Airports are not boards or operational status;
ports are not port-call truth.

## Clusters are missing or movement looks less smooth

Clustering is default-off and separate for AIR and SEA. It is visible only
through its configured zoom range and needs at least three points. Per-frame
interpolation is intentionally suspended while clustering is enabled.

Click a cluster to expand. Cluster IDs cannot open entity details or trails.

## METAR is waiting, empty, stale, or unavailable

- Weather is default-off and has no recurring poller.
- First enable or station-set changes may wait for the 60-second start gate.
- Longer `Retry-After` is honored.
- Views with zero eligible stations or more than 50 make no request.
- Reports stale after 75 minutes and disappear after 120 minutes.
- Empty HTTP 200, malformed data, unsafe content type, redirects, timeout, and
  unsupported success statuses are errors.
- HTTP 204 or JSON `[]` is a truthful empty response.

Use explicit Refresh/Retry after the displayed gate. Weather failure does not
block traffic, airports, ports, or map interaction.

## Theme does not follow the system

Only Auto follows `prefers-color-scheme`. Explicit Light or Dark intentionally
ignores system changes. Missing/invalid/inaccessible storage resolves to Light.

If a style fails, the failure is isolated; provider state and camera should
remain intact.

## Private history is empty, suspended, or did not survive reload

- Durable history is off by default; select **ENABLE LOCAL** and wait for the
  ready state before expecting writes.
- Only provider-qualified observations are stored. Interpolation frames, METAR,
  static metadata, destination/ETA enrichment, and browser location are
  excluded.
- Retention stops at the first 1/6/24-hour, 100,000-record, or 32 MiB logical
  limit.
- Quota, transaction, and corruption failures are visible and suspend writes
  rather than pretending success.
- **CLEAR HISTORY** and **DISABLE LOCAL** invalidate pending work and other tabs;
  they are intentionally destructive for stored traffic rows.
- HISTORY playback uses the frozen available range. Gaps remain gaps, and
  scrubbing never queries providers.

Preferences and `livetrafficstan.history.settings.v1` are separate. Resetting
preferences does not clear history consent/data; disabling history does.

## Installed shell is not ready or an update is waiting

Service Worker registration occurs only in a production build, secure context,
and supporting browser. `npm run dev` intentionally does not register it.

Check that:

- `/manifest.webmanifest`, both PNG icons, and `/sw.js` return successfully;
- `/sw.js` is JavaScript, revalidated, and allowed at scope `/`;
- the generated shell remains below 4 MiB and all ten allowlisted responses are
  available;
- provider, map, search, weather, context, and history responses do not appear
  in a `livetrafficstan-shell-*` cache.

First install does not claim the open page or show **REFRESH APP**. Reload once
after the shell reports ready. A later waiting worker activates only after
**REFRESH APP** and reloads each controlled tab once.

At most current and predecessor shell caches are expected. A failed precache
leaves the active generation usable. An incomplete inactive cache is rebuilt on
the next install; an active cache is never replaced in place.

## Cold offline startup

An installed controlled shell can start offline, but this does not make live
traffic or OpenFreeMap available:

- live aircraft/marine status explicitly pauses or reports unavailable;
- external basemap tiles are not cached;
- a plain local background keeps one MapLibre canvas;
- explicitly retained IndexedDB observations can be viewed only as HISTORY.

Reconnect restores normal provider boundaries and retries the external map
style in the same canvas.

## Retiring the Service Worker

Before deploying a release that no longer registers a worker, build and deploy
the protected `pwa-retirement` artifact from exact current `main`. Keep stable
`/sw.js` available for dormant registrations.

Successful retirement removes the registration and only
`livetrafficstan-shell-*` caches. Preferences, history settings, unrelated
caches, and IndexedDB rows must remain. If they do not, treat it as a rollback
regression.

## Mobile map cannot be dragged

At supported narrow sizes each collapsed task panel should remain within 112
CSS px without internal scrolling. Only one More disclosure opens at a time;
the combined expanded stack should occupy at most 58% of the current visual
viewport and scroll internally. Drag from a visibly unobscured point below it.
At 390x844, 390x568, and a 315x517-class view a map strip must remain
touchable.

If the panels cover the full map, record viewport size, panel bounds, and the
attempted touch coordinates as a regression.

## Operations More stops before all orbital results

Operations More is the only vertical scroll owner. On mobile, touch-drag,
wheel, Page Down, or Tab through the labelled focusable region to reach the
final orbital result.

If results appear clipped behind a second scroll area, inspect computed styles:

- `.app-shell` must expose `--app-visual-viewport-height` equal to
  `window.visualViewport.height` when available;
- `.control-panel__more-body` must fill the space below the summary and use
  `overflow-y: auto` plus `touch-action: pan-y`;
- `.orbital-results` must use `max-height: none` and `overflow: visible`;
- `.control-panel__tasks` must scroll away instead of remaining sticky above
  the final result.

A private orbital-list height cap is a regression. A bounds-only assertion is
also insufficient: hit-test the center of the final result with
`document.elementFromPoint()` and confirm the result itself is topmost. After
an update, use **Refresh app** if an older shell serves the previous CSS.

## ORBITS is missing, stale, paused, or empty

The October 12 persisted HTTP403 stop is **recovered**, not a current outage.
The normal October 14 06:17Z event published fresh curated and Starlink data;
full public validators and native exact-NORAD selection passed for both.
See [the recovery receipt](Release-Operations#current-production-orbital-recovery-454).
The earlier vendor rejection reason remains unknown, not proof of a
permanent ban or an application policy violation.

An older tab can retain the prior failure: use ordinary **REFRESH APP** when
offered, or reload, then enable ORBITS and recheck if needed. Never delete
site preferences, permissions or private history. **RECHECK ORBITS/STARLINK**
reads only cached data and cannot trigger provider work. A healthy local
view can have zero objects; current positions and the bounded sample vary.

Read `X-LiveTrafficStan-Orbital-Refresh-*` on the existing cache routes.
Recovery `verified` means validated source preparation; validate complete
public bodies separately to prove publication. `admitted`, `held` and
`blocked` are not success. The reviewed exact-stop amendment is consumed in
the same actor with full prior state and deadlines preserved. Another denial
reblocks; inconclusive work keeps the physical fence even under old rollback
readers. No redeploy/reset can legitimately replenish it. For a new stop,
retain its fixed source stage/status and deadlines for evidenced review,
not denial bodies, arbitrary headers or IPs.

ORBITS starts off. Use the primary **ORBITS** toggle beside **AIRCRAFT** and
**SHIPS**, or open:

<https://livetrafficstan.syntal.workers.dev/?release=538edd25#v=1&orbits=1>

An enabled view can truthfully show fewer markers than the complete modeled
population. Raw settled zoom below 2 shows at most 192 matching safe
positions, zoom 2 through below 4 shows at most 384, and zoom 4 or above shows
all matching safe positions through 512. A selected safe object may remain as
one labeled selected exception. Before a settled raw zoom exists, map display
is unavailable and the UI must not claim SHOWN.

Check the always-visible summary before treating an empty or reduced map as a
failure. **ORBITS - 192 SHOWN / 450 MODELED** is a valid world-tier state.
Local state separately reports in-map objects and future passes. A pending
prediction may delay only the pass count; it cannot suppress current modeled,
matching, footprint, or shown counts. **VIEW** opens the existing More
disclosure and focuses the first relevant row without another request,
automatic selection, or camera movement.

Catalog searches the complete validated snapshot even when an object has no
safe current position. Use exact name, NORAD ID, or international designator;
exact type/source-group filters; and Previous/Next across 20-row pages.
**Position unavailable** and **Designator unavailable** are valid data states.
No result after text/filtering, no safe position, zoom-hidden state,
map-unavailable state, provider-unavailable state, expiry, and offline state
must remain visibly distinct.

To verify the world tier visually, use the explicit camera:

<https://livetrafficstan.syntal.workers.dev/?release=538edd25#v=1&lat=0&lon=0&zoom=0&bearing=0&pitch=0&orbits=1>

The browser must make zero catalog requests before enable and one request to
the literal `/api/orbits/catalog` route after enable with:

```text
Accept: application/vnd.livetrafficstan.orbital-catalog+json;version=2
```

Search, filters, paging, selection, camera/zoom, theme/style, hide/show, and
HISTORY must not make another catalog request. Any browser request to
`celestrak.org` is a defect.

Interpret the catalog response:

- `404`: the deployed Worker flag is off and the Cron should also be absent;
- negotiated `200` from `kv` or `bootstrap`: a complete schema-2 curated
  snapshot is serving;
- default `200`: the newest valid schema-1 visual representation is serving
  for predecessor clients;
- `503`: no valid candidate for the requested representation passed strict
  validation.

Responses must include `Vary: Accept`. Default schema 1 and negotiated schema
2 use distinct weak digest ETags and their own conditional `304`. An ETag from
the other representation must yield `200`. The body must be the requested
public schema, never the private publication envelope.

UI states remain distinct: Loading, Refreshing, Stale, Offline, Unavailable,
Clock invalid, hidden-page pause, HISTORY pause, invalid footprint, and a
complete catalog with no currently valid propagated position. Do not treat any
of these as an empty-sky success.

If a scheduled refresh fails, retain the previous complete bundle and
immutable candidates. Check Cron `17 */2 * * *`, KV namespace
`59178d55418247c4bab473b52a5dc07d`, schema-2 key
`orbital:catalog:v2:curated-v1`, retained read-only
`orbital:catalog:v1`, coordinator binding, and aggregate
status/byte/count/digest evidence. One successful refresh performs one final
KV write containing both public representations; it must not rewrite the v1
key or fetch a second visual pair. Do not print provider payloads, repeatedly
trigger acquisition, delete the namespace, change groups, or add a fallback.

Rollback to a pre-orbital target must use the protected workflow so the Cron
is removed while the Durable Object namespace remains preserved through the
compatibility export.

### A curated refresh reports missing pinned IDs (#616, #683)

`Last-Outcome-Reason` of `Space-Track curated GP records N of M, missing <ids>,
unpinned <ids>` means the fixed GP query returned fewer complete rows than the
pinned reference requires, so nothing was published and the previous snapshot
ages toward its 24-hour hard expiry; ORBITS then says the catalog is too old.
The reason names at most three missing IDs plus a count, and Space-Track does
not register every decay at the same moment, so a one-ID diagnostic can hide a
second decayed member that fails the next attempt (#683 found 67687 beside
28485).

Before authoring a reviewed removal:

1. Read each named ID's CelesTrak SATCAT record and require
   `OPS_STATUS_CODE: D` with a `DECAY_DATE`, plus an independent source when
   one exists. Record each response's retrieval time, size and SHA-256.
2. Audit every pinned ID once against CelesTrak's published `satcat.csv`,
   recording its retrieval time, size, row count and SHA-256, and remove every
   decayed member in the same revision so one release repairs the whole set.
3. Keep objects that are merely low, or whose element set is old, pinned and
   list them in the Issue. A removal needs a decay record, not a prediction.
4. Publish the change as a new `curated-reference-<date>-vN` id with the
   original `retrievedAt` and `sha256`, and update the pinned id/count tests
   and docs.

These SATCAT reads are offline review requests, not an application request
path. Do not loosen the completeness rule, expiry or element-age limits, force
acquisition, shorten the cadence or reset the coordinator: the next ordinary
admitted curated attempt after deployment publishes the repaired snapshot.
Three pinned objects decayed in 13 days (67686, 67687, 28485); how to handle
that class of outage is the open decision in
[#709](https://github.com/vasilyevstan/LiveTrafficStan/issues/709).

## STARLINK is unavailable or shows fewer objects than expected

The bounded Starlink sample follows ORBITS; there is no separate STARLINK
on/off button. No `/api/orbits/starlink` request or Starlink worker channel
should exist unless ORBITS, Live mode and page visibility are effective.
Turning ORBITS off clears selection/track and disposes the channel.
Legacy `starlinkVisible=false` or valid shared `starlink=0` cannot suppress
the sample. The inert stored field may remain immediately after hydration;
the next ordinary preference save removes it. Do not clear site data.

For current objects, open In view below desktop Settings or from Settings on
mobile. Its aircraft total counts individuals rather than cluster symbols;
fading last-local context and HISTORY do not enter it. Orbital rows deduplicate
exact NORAD identities within the safe footprint and preserve whole-source
ownership/clocks. Shown/total, partial, offline, selected-outside and unsafe
geometry remain distinct. Counts unavailable is not zero satellites, and the
bounded sample is not the entire constellation. Search/paging are local;
ordinary row selection can still initiate its normal selected-object lookups.

Ships deliberately shows at most 20 Longest or Deepest draught matches.
Its ranked population can be smaller than in view because the selected
measurement is unreported or invalid. Unknown is not zero; a view with ships
but no usable draught is not an empty view. More / Find retains ship search
and filters, and the rest of the map population is not removed by ranking.
Reported draught is not water depth or clearance. Hidden/offline/partial,
HISTORY and ineligible-view states retain their distinct qualifications.

The layer is intentionally bounded, not the complete constellation. Schema 1
is the retained 150-record systematic predecessor. Schema 2 contains exactly
512 records with `128/128/128/128` fixed inclination-shell quotas. Use the
separate population, sample, modeled, in-map, shown, and pass counts; zero
shown or zero passes is not evidence that the route failed.

Interpret literal `GET /api/orbits/starlink`:

- `404`: the protected Starlink flag or parent orbital flag is off;
- `200` with source `bootstrap` or `kv`: one complete validated selected
  representation;
- `304`: the same identity/digest/publication/serve/release headers must be
  repeated;
- `503`: no candidate passed validation or equal-generation digests conflict.

Missing, legacy, or wildcard `Accept` receives schema 1. Exact schema-2
preference receives schema 2 when fresh, while a combined schema-2/schema-1
request may receive fresher schema 1 in the same request. Independent ETags
must not produce cross-representation `304`; the other representation's ETag
must return `200`. Exact `q=0` exclusions override a wildcard.

The browser must make exactly one same-origin request after first effective
enable and zero requests to `celestrak.org`. Search, paging, selection, camera,
theme, parent off/on, and re-enable of a fulfilled current snapshot must not
refetch.

Do not manually refresh CelesTrak. The second coordinator row permits one
actual GP start per 12 hours after curated work. A fresh row is seeded from GP
retrieval `2026-10-02T08:40:03Z`, so `not-due` before
`2026-10-02T20:40:03Z` is expected while the immutable bootstrap continues to
serve. A non-payload record using the flat-panel payload symbol or inheriting
curated purpose/image is an owner/type boundary defect.

The release observer found the ordinary `2026-10-03T12:17Z` window still on
the prior schema-1 KV generation through `12:28:56Z`. The ordinary `14:17Z`
event then published one aligned fresh 150/512-record bundle at
`14:17:23.055Z`. Both production bodies passed full validation and survived
protected rollback/restoration byte-identically. The earlier unchanged
observation did not prove an admission reason or justify a forced refresh.

For a future unchanged event, preserve the last-good snapshot and inspect the
shared coordinator outcome, global `Retry-After`/terminal state, in-progress
lock, complete-pair validation, and final KV write. Do not call the scheduler
or provider manually. A 512-record sample can correctly contain zero points in
a smaller southern-Finland/Estonia view: compare the settled viewport, current
modeled time, and exact records before diagnosing missing markers. The release
also observed six/two shown points in full Estonia/Finland desktop/mobile
views; neither observation promises a minimum count at every place/time.

## Orbital purpose or image is unavailable

Purpose and real imagery remain source-bounded. Manifest `2026-10-07-v1`
retains photographs only for:

- NORAD `20580` when the current identity is exactly
  `HST` / `1990-037B` / `PAY`;
- NORAD `25544` when the current identity is exactly
  `ISS (ZARYA)` / `1998-067A` / `PAY`.

Terra, Aqua, Midori II, ALOS-2, Hitomi, XRISM and ACS3 have exact descriptions
without substitute images. Starlink service context is separately labeled,
not a verified individual mission or operational-status claim.

COSMOS 1953 / NORAD `19210` additionally has **Community context** with
revision-pinned Wikidata CC0 historical launch/class/vehicle facts. Missing
official English mission text and image are intentional. The separate
community label and no-current-operation caveat must remain in details,
nearby rows and hover. Text is compiled and remains usable offline; N2YO is
only an explicit external link, not a missing-key or runtime-API dependency.

Every rocket body, debris record, and other unreviewed payload must show the
explicit unavailable fallback. Do not infer purpose from the object name,
orbit, owner, launch family, or associated payload, and do not add a generic
spacecraft image.

For an expected Hubble or ISS image, inspect the exact immutable path under
`/orbital-enrichment/2026-10-07-v1/`. It must return `200 image/jpeg` with
`Cache-Control: public, max-age=31536000, immutable`, the manifest byte count,
and the manifest SHA-256. The application deliberately initiates the request
as `Fetch`, validates the complete response, and only then renders a `blob:`
URL; an `Image`-initiated network row is not expected.

No request occurs before exact selection. Hover can display only an image
already validated by selected details. Any hover request, NASA request,
theme-triggered request, or repeated request after re-selection is a defect.
Redirect, timeout, media-type, size, digest, decode, or missing-asset failure
remains terminal for that running tab and does not retry automatically.

Run `npm run check:orbital-enrichment` to verify exact current CelesTrak
identity, purpose/image provenance, co-located NASA notice, immutable
inventory, dimensions, byte counts, and SHA-256. A rights or identity
correction requires a new manifest/path or removal; never modify published
immutable bytes or substitute another object.

## Production deployment or rollback failed

Production is live at <https://livetrafficstan.syntal.workers.dev> on Workers
Free. Deployment and rollback both use the protected `production` environment
and shared `production-deployment` concurrency lock.

The deployment workflow requires exact current `main`, rebuilds and dry-runs
the artifact, publishes one Worker/Static Assets version, and runs exact-bundle
smoke. The rollback workflow requires current-main and target-source SHAs, an
ancestor target, a recorded Cloudflare version ID, target artifact/flags, and
the same smoke policy.

Rollback smoke feature-detects the checked-out target without statically
dereferencing newer exports:

- a dual-representation target validates default schema 1, negotiated schema
  2, `Vary: Accept`, distinct ETags/cross-representation behavior, and both
  target validators;
- a schema-2-only or schema-1-only target validates its single default
  representation with its own version and validator;
- an orbital-disabled target validates `404`.

The same compatibility principle loads the vessel-photo manifest only when the
target contains it. A legitimate older release must therefore remain
restorable without repeated retries or extra provider load.

Cloudflare can report success before every edge serves the new Static Assets or
Worker release. Current smoke retries transient status responses and
successful-but-stale static bytes over one bounded 60-second schedule while
retaining exact SHA-256 equality. It applies the same
0/1/2/4/8/15/30-second schedule to a Worker release probe only when the
response already has exact rejected-route status, `no-store`, no CORS, and a
different valid lowercase 40-hex release SHA. Missing/malformed headers,
redirects, status, cache, and CORS failures remain immediate failures.

For `oci-private-relay`, smoke then retries only marked local admission with
numeric 1-30 second guidance, exact release, `no-store`, and no CORS. It is
bounded to twelve attempts, 330 seconds of guided sleep, and nine minutes end
to end; unmarked provider `503`, provider `429`, authentication, VPC, redirect,
body, and deadline failures fail activation. Aircraft-relay source `18082a1e...`
proved real JSON, marked `503 Retry-After: 20`, and real JSON after the wait.

The curated catalog base release remains
`538edd25afa49f62c13e93745b322099f662791d`, deployed by run
`36788698617` as version `83b98933-a609-405e-b07c-3e4f4ded46e8`. The current
application is `65eb71bad7b873c7980096f6e92a477e76fd6102`, deployed by run
`37247800498` as version `5c6538ce-7fde-44ac-b288-e005f8d3d67b`.
All marine activation/rollback stages passed smoke without changing the
private aircraft infrastructure or orbital acquisition. The earlier
`1afa175d...` #174 recovery and failed ship deployment remain historical evidence.
The [native guest diagnosis](https://github.com/vasilyevstan/LiveTrafficStan/issues/174#issuecomment-5980728396)
found automatic `dnf makecache --timer` fetching 184 MB of metadata immediately
before guest telemetry stopped, plus earlier retained DNF OOM kills.
Only `dnf-makecache.timer` was disabled. Keep manual package upgrades, security
agents, kdump, swap, networking and provider admission unchanged. The measured
1 GB VM has 498 MiB usable RAM after a 448 MiB crash reservation.

Do not infer a route-lifetime failure from assigned IPv6 or silent console
diagnostics. The same generic `502 Aircraft upstream unavailable` can come
from either the Worker or relay; a Worker release header does not identify
the failing boundary. When journald has no previous boot, inspect the retained
system log. Missing PSI is unavailable telemetry, not zero pressure.
OCI Run Command TEXT output is capped at 1,024 bytes here: require compact
output, its explicit completion footer and `data.content` exit code.
See [Release Operations](Release-Operations) for the restart and
recurrence-window record. The ordinary
curated bundle was retrieved
at `2026-10-01T02:17:32.034Z`: schema 2 served 462 records
(`369 PAY`, `91 R/B`, `2 DEB`) from `kv` with digest
`ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`;
same-refresh schema 1 served 156 records from `kv` with digest
`018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`.
All conditional, ETag, `Vary`, population-match, and envelope checks passed at
`2026-10-01T02:25:11.854Z`. The `00:17` schedule returned `not-due` before
the prior gate opened at `00:17:35.578`; no manual refresh or
browser/on-demand provider request was used. The schema-2 -> predecessor ->
schema-2 operational record is run `36807920596`, version
`2891a8b4-8111-4d7c-be93-1d355ebdf289`, run `36808295755`, and version
`83b98933-a609-405e-b07c-3e4f4ded46e8`.

Do not place Cloudflare credentials in `VITE_*` variables, source, client
assets, screenshots, logs, or Issue comments. If a rollback smoke fails after
the version command succeeds, distinguish propagation, upstream smoke failure,
and target-build mismatch. Rollback inputs record whether the target originally
set `VITE_AIRCRAFT_ENDPOINT`; pre-delivery-mode V1.5.3 requires the implicit
source default for byte-identical reconstruction. Rerun only after the
demonstrated condition is resolved, and never leave production on the older
version merely to preserve evidence.

The canonical deployment supplies the protected relay token atomically through
a mode-600 temporary Wrangler `--secrets-file` and removes it in an `always()`
cleanup. Do not restore a standalone `wrangler secret put`: it cannot mutate a
secret while an older recorded Worker version is active after rollback.

Canonical runbook:
[docs/troubleshooting.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md).
