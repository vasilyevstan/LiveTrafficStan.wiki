# Configuration

## Live trains

`TRAIN_CONFIG` (`src/config/trainConfig.ts`, re-exported from `appConfig.ts`)
holds timing; `src/providers/rail/trainSources.ts` holds names, coverage
rectangles, terms and attribution. There are no environment overrides, keys
or endpoint settings.

| Setting | Value |
| --- | --- |
| Default layer | TRAINS on; preference and share key `trains` |
| Poll cadence | 15 s per source; Elron 60 s; one request in flight |
| `429` back-off | `Retry-After`, otherwise doubling to 5 min |
| Deadline | 8 s; Fintraffic 14 s |
| Response limits | 512 KiB, 1,000 trains, 60 s future tolerance |
| Stale / expired | 2 min / 10 min |
| Derived course | two positions 30 m to 3 min apart |
| 3D models | zoom 9 and closer, with a course |
| LIRR Worker | 8 s deadline, 512 KiB cap, 15 s edge reuse |
| Elron Worker | fixed `/api/trains/elron`, 8 s deadline, 512 KiB cap, 60 s edge reuse |
| Train overview | 48 px pre-aspect floor, 3:1 maximum ratio; labels from zoom 9 |

[Canonical configuration](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#live-trains)

## Aircraft capture Save and complete Ships In view

Aircraft View from here has the ordinary identity-only Save/Remove header
action, including preparation, pause and hold. It retains the canonical
aircraft identity before selection clears, uses action-time saving and stores
no position, camera or playback. Existing browser-profile Saved limits and
privacy feedback apply; captured aircraft Share is not added.

Ships In view lists every unexpired received ship in the viewport matching
active map filters, with existing 20-row pages. Longest/Deepest draught sorts
measured ships first; unknown/nonpositive/nonfinite measurements remain
unavailable and their ships are listed last by MMSI. The default 50 m,
include-unknown-length option and yacht eligibility remain authoritative.
This explicitly supersedes the former top-20 measurement shortlist, not
Find, map filters or provider coverage. No production flag changes.

Aircraft In view ranks by reported altitude by default, with Fastest speed as
the alternate. Exact/prefix/substring search relevance remains primary;
measurements use the selected units, unavailable values are listed last, and
ties use the secondary measurement followed by ICAO24/entity identity. The
ranking is component-local and does not change map population or provider work.

[Canonical configuration](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md)

TrackStan's checked-in default build needs no provider key and exposes no
provider credential to the browser.

## Shared theme, light sky and Find framing

Version-1 object contexts optionally include concrete `theme: "light" | "dark"`.
New Share view fragments also capture the effective visible mode, not Auto;
older Auto fragments remain compatible. This is a visit-only override, not a
saved-preference transfer or schema migration. Theme changes invalidate an
object sender's cached link/obsolete work without resetting its creation cooldown.

`LIGHT_MAP_SKY` in `src/config/appConfig.ts` owns the default-Light
`#b7d5ed` sky/background and `#e1edf4` horizon/fog. Custom, Dark and fallback
styles are excluded. `FIND_VIEW_RADIUS_KM` owns one-shot radii of 25/20/40/40/50/
1,500km for aircraft/vessels/airports/ports/places/satellites. These are Find
frames, not changes to shared-object frames or the 100km traffic coverage rule.
No new flag, provider endpoint, scheduler or dependency is required.

## Exact object sharing (#553)

Source defaults are off. Repository variables `OBJECT_SHARING_ENABLED` and
`OBJECT_SHARES_DATABASE_ID` wire the matching enabled browser/Worker build and
qualified reserved D1 binding through the existing exact-main deployment.
Local `VITE_OBJECT_SHARING_ENABLED` exposes the sender action; it is not an
endpoint override. Keep the D1 UUID when disabling so cleanup can continue.

`OBJECT_SHARE_CONFIG`, reused by `APP_CONFIG.objectSharing`, centralizes:

| Contract | Initial bound |
| --- | --- |
| Public token / lifetime | 12 base64url characters, 72 random bits / 24 hours from server creation |
| Global UTC-day caps | 100 creations /1,000 valid resolutions |
| Record / response / label | 1,024 /2,048 UTF-8 bytes /80 JS string units |
| Coordinates | Three decimals; actual observed/model time, not invented current position |
| Request / creation cooldown | 5s /5s; cached Copy reuses its link |
| One-shot exact matching | At most 30s and never after link expiry |
| Framing radius | Aircraft 12km, vessels 3km, orbital subpoint context 1,500km |
| Aggregate retention / deletion | 30 UTC days / 200 expired links and 200 old aggregate rows per scheduled event |

Rolling TTL across midnight permits about 200 active links, not a hard 100-record
limit. Caps are not an abuse/request ceiling or a promise of unlimited free map
users. Private fixed daily/top-10 queries use the existing D1 account console;
created links are not sent messages and resolutions are not people.

The accessible Share arrow is immediately beside X; Copy, errors and the
selectable URL use the existing inspector body. A validated incoming satellite
link enables ORBITS for that session, not in saved preferences or ordinary
startup. Explicit orbital choice during resolution wins. Manual off stays
off; explicit re-enable grants one matching opportunity of at most 30s and
never past the original link deadline, without another resolve or navigation.
Other layer/filter changes cancel the old intent; passive updates cannot renew it.

The Share arrow also appears in **View from here**. Its view intent is strict
orbital-only `view: "from-here"` in the existing version-1 record; new links
also retain the effective theme described above.
The recipient enters the same exact owner's valid current model, not stored
sender-time coordinates or look offsets. Auto is required; initial display
filters/dated footprint do not veto this explicit view request, but saved
filters remain unchanged and later manual intent wins. The same finite startup
window, storage/TTL/caps and one resolution remain. Theme/resize temporarily
disable the same mounted Share owner, preserving cached Copy rather than
creating another record.

[Canonical bounds](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#share-this-exact-object),
[setup/private queries](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#exact-object-sharing-operations)
and [actual activation status](Release-Operations#exact-object-sharing-553)
retain the release gate and rollback distinction.

## Earth day/night context (#563)

The #570 refinement of `EARTH_DAY_NIGHT_CONFIG` uses displayed-time buckets
of 60,000ms and a locally generated 512x512 shade image. A 12-degree night-side
transition and native linear sampling replace the drawn boundary/polygon bands.
The subdued tint is fully visible through zoom 3.5, fading to zero at 5.
View from here retains it; Pause freezes displayed model and shade together.
The cached 256KiB alpha field produces a 1MiB decoded image, not a download
or animated canvas. Theme recoloring reuses alpha. The existing native/style/
time paths add no provider, request, timer, control or saved preference.
This is approximate surface context, not physical twilight, terrain shadows, satellite lighting or
optical visibility. Explicit Return/X/owned Escape also retain a still-valid
originating satellite, unlike new navigation or automatic/error exits.
[Canonical bounds](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#earth-daynight-context-563)
and [experience](Orbital-Tracking#captured-orbital-view-508) retain those limits.

## Ordinary top-down detail (#522)

Exact default Light/Dark styles gain existing-vector industrial/commercial/
civic/cemetery land use from zoom 9, main railways from 10 and urban shading
through city zooms. Light major/minor/path street names start at 11/13/14.5;
Dark retains its existing early labels. Named transport/civic POIs start at
12 with native rank at most 3 and ordinary collision handling. Actual
zoom-13 Tallinn examples are stations/ferry terminals, not every hospital.

`BASEMAP_DETAIL_CONFIG` owns the bounds. No preference, control, source,
lookup, dependency or renderer is added; relief and camera settings are
unchanged. Existing Noto Sans can fetch an additional glyph range (about
24 kB in two matched Light cases). Static map names never become live
objects. [Usage](Map-Navigation-Location-and-Themes#ordinary-top-down-detail-522)
and [evidence](Local-Development-and-Testing#ordinary-top-down-detail-522)
explain the source and cost limits.

## Map detail and optional relief (#518)

Default Light/Dark maps distinguish grass, farmland, rock, sand and wetland
using the existing vectors. Approximate source/level-derived 3D buildings
grow from zoom 14.5 to full height at 15.5. Tilt the close city map to see
them; unknown/default heights, hidden outlines, invalid bases and heights
not strictly above 5m and below 1,000m stay flat. No extra vector feed is added.

**Layers / RELIEF** starts on for subdued regional hillshade, paired with
DEPTHS in the existing row. Switching it off lasts this session; reload and
Reset preferences restore on. `BASEMAP_DETAIL_CONFIG.reliefVisibleByDefault`
owns the default. It adds no saved/share/history field or deployment flag.

`BASEMAP_DETAIL_CONFIG` centralizes those zoom/height bounds, the fixed
public Terrarium template, max source zoom 7, hillshade zoom 4 to below 14,
and 0.45 shading exaggeration. This is not geometric terrain, current survey,
water depth or navigation guidance. Custom/fallback styles get no source.
Failures affect relief only; off/on explicitly retries.
[Full settings](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#map-detail-and-optional-relief)
and [source/privacy terms](Data-Providers-Licensing-and-Attribution#optional-land-relief-518)
explain tile-area disclosure, composite rights and coarse resolution.

## Captured orbital view (#508)

This released feature has no deployment flag, endpoint override or saved
camera preference. Its Share action adds only the orbital view intent described
above, never look offsets or a replay clock. `ORBITAL_VIEW_CONFIG` in `appConfig.ts`
centralizes the low view's 72-degree initial surface-target construction,
79-degree signed look bound,
80-degree temporary native maximum, 0.2 degrees per CSS pointer pixel,
6 degrees per arrow key, one-second interpolation delay and five-second
readiness/selected-output deadlines. Those construction angles are not fixed
physical off-nadir angles at every height. High Earth framing uses fraction
0.85 of the limiting canvas dimension, accepted native FOV range 0.1-150
degrees and high-only atmosphere blend 1. Invalid dimensions/FOV reject,
never clamp. Mouse uses the negative pointer step; touch/pen stay positive.
The native maximum has numerical headroom; original FOV, maximum pitch and
the current theme's base sky restore on every exit, including newer navigation.
Auto is required; a Flat preference is never changed.

The #549 forward reference is derived Earth-relative horizontal travel,
not fixed north or spacecraft attitude. Camera yaw stores the user's offset
from that moving reference. `minimumTravelSpeedKmPerSecond = 0.00001`
sets the minimum usable horizontal speed to 0.01m/s. Missing/near-stationary
direction retains and discloses the last accepted reference, or neutral
north at entry. Only successful native placement accepts a new reference;
rejected input cannot change a hidden basis. Initial native-limit fallback
uses nadir at the same azimuth, not a 180-degree reversal. No new control,
saved setting, worker tick or propagation is added.

Normal-speed selected modeling reuses the existing 1Hz interval. At most two
accepted endpoints are interpolated; no extrapolation or accelerated time.
Pause freezes the actual displayed pose/time, and reduced motion starts
paused. Play resumes the current valid model. Hidden/Pause stop active-only
rendering and unnecessary selected work; acquisition/prediction remain paused.

The derived native latitude limit is approximately 85.051129 degrees.
Existing accepted source altitude/element/clock bounds and further native
pose checks apply without clamping. Capture reuses the expiry timer at the
shorter of remaining hard age plus 1ms or existing position interval,
preserving curated 2h and Starlink 12h revalidation and 24h hard expiry.
Return resumes only through existing deadline-aware reconciliation.
An eligible previous-local-area query may keep its ordinary 20-second
aircraft cadence and existing marine reception. Low native-ready drawing
reuses the incumbent 12-per-kind/64px sample and observation expiry;
high Earth-framed drawing is omitted. No provider bounds, feed subscriptions,
global coverage, new satellite-peer work or physical building heights change.
See [canonical configuration](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#captured-orbital-view-508),
[usage](Orbital-Tracking#captured-orbital-view-508) and
[production receipt](Release-Operations#travel-aligned-earth-facing-view-549).

## Local map tool bounds

All behavioral bounds remain in `src/config/appConfig.ts`; no deployment
input, endpoint, preference/share field or dependency is added.

| Contract | Bound |
| --- | --- |
| Scale/ruler support | Explicit Flat, actual Mercator, pitch within 0.5 degrees, safe eligible full-canvas local geometry |
| Passive scale | One native control, maximum 100 CSS px; center-only approximation; 0.5% spherical agreement with pixel-rounding allowance |
| Ruler | Two session-only endpoints; derived 200km maximum pair; 128 total rendered coordinates; 0.05-degree sampling step |
| Placement clearance | Actual-center 120x120 square, 81 public hit tests; actions at least 44px |
| Readout | m/km or existing NM, at most three significant digits; equal valid points may be zero |
| Lifetime | No requests, scheduler, persistence, history entry or second map/worker |

Unsupported geometry is not clamped into support. The whole scale hides
when invalid/obscured; the ruler clears unsafe points and keeps a usable
Cancel while its strip is unavailable. Temporary style loading preserves
valid points. The scale yields its anchor during ruler placement and
conflicting compact surfaces rather than covering controls/credits.
Map-focused F/C reuse current Find/Center availability; they are not global
shortcuts. [Navigation](Map-Navigation-Location-and-Themes#local-map-tools)
and [canonical configuration](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md)
describe support and clearing behavior.

## Scoped discovery and explicit lookup

The compact workspace applies at visible width <=760px, or coarse-pointer
landscape <=1024x480. The normal five-action dock is 58px with a 4px surface
gap; very narrow magnification wraps. Presentation/query intent is session
state, not a new preference or persisted location.

Lookup bounds are centralized in `src/config/appConfig.ts`:

| Contract | Bound |
| --- | --- |
| Browser routes/body | Fixed POST `/api/find/aircraft`, `/api/find/ships`; only `{by,q}`, 2 KiB |
| Total deadline / normalized response | Eight seconds /256 KiB streamed |
| Result/source-record caps | 50 /500 |
| Interaction | One active revision per object controller; explicit Search/cancel; no auto-retry, typing request, object-result cache or persistence |
| Aircraft admission | Shared with point work: one global in-flight/start per 2s and persistent Retry-After |
| Ship identifiers | Anonymous name/MMSI prefix, at least two characters; exact MMSI; no free exact IMO |
| Position policy | Original aircraft `now`/`seen_pos`; ship REST geometry always discarded |

One Find input/draft replaces class/scope/method pickers on both layouts.
Typing searches received observations, existing bounded metadata and loaded
catalogs locally. Explicit Search uses compatible ship/aircraft methods,
Photon and first-use static demand. It sends non-coordinate text in Photon's
URL, without Home/view bias. Strict coordinates stay local. A source outage
does not disable coordinates or other result types.

Current map filters remain separately in Layers. Exact matches rank first;
received exact identities win deduplication without splicing source clocks,
and mixed results page at20 rows. Registry flags mean MMSI/ICAO24 country
context, not current location; ship search supplies no city. No browser endpoint
override, `VITE_` credential, deployment flag, new binding or service is added.
Rows contain identity/action and one source/age label, not an expandable
metadata report. Exact clocks remain in native titles/time attributes; full
credits and a limits link remain under Sources. Flag country/basis remains
available through its accessible name and native tooltip.
The first named **Search** adds only session demand to the existing static hooks;
markers and saved preferences stay unchanged. Loading/error/retry remain
visible with markers off; loaded assets are reused. **Go to airport/port**
opens existing static details without a selected-only pin or forced board,
weather or lookup request. Compact details use the existing Back/task path.
See [all canonical bounds](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#scoped-object-discovery)
and [using Find](Map-Navigation-Location-and-Themes#one-find-explicit-online-search).

## Fixed visitor analytics

`WEB_ANALYTICS_CONFIG` contains a public installation token, enabled flag,
exact `https://trackstan.xyz` origin and official hosted script. It is not a
management credential or endpoint override. Ordinary production only:
one manual module per document, `spa:false`, global/EU scope; local,
preview, backup Workers and retirement builds remain unmeasured.

Root/index no-transform remains a duplicate-injection guard; the account's
manual JS installation is now verified as `autoInstall:false`.
The official collector is the only added CSP connection host; script and
collector remain network-only, outside installed caches. Disable through a
checked `enabled=false` change **while keeping no-transform**.
No provider, lifecycle, preference, credential, binding or history change.

Protected fixed read/statistics operations reuse exact-main validation,
main-only credentials and production serialization. Statistics exports only
exact-host 24-hour totals/sample interval, not raw visitors. Authorized
Manage site setup on 2026-10-13 retained the token; a fresh official POST
returned 204 and delayed statistics showed one view/visit, sample interval 1.
No app redeployment or credential change was required. The resolved history is
[#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448).
Do not speculate about token, script type, collector or permission changes.
See [canonical configuration](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#fixed-visitor-analytics)
and [runtime status](Release-Operations#current-production-analytics-bootstrap-440).

## Menu feedback

Controls express their own state: enabled Relief, Auto globe, normal app
readiness and successful preference/location updates have no extra paragraph.
Pending actions, actionable failures, unavailable/unsupported reasons, actual
counts/clocks and required source/privacy/safety information remain.
An online source failure says UNAVAILABLE, not browser OFFLINE.

Find has a visibly named Search action and retains the pre-submit Photon URL/
OpenStreetMap disclosure. History distinguishes its 60-minute session buffer
from the selected 1/6/24-hour saved retention and browser eviction. Sources
retains complete rights, privacy, datum and model qualifications once where
needed. No provider, camera, storage or timing setting changes.

## Native workspace fullscreen

No environment/deployment flag, duration setting, preference/share field,
credential or new dependency is added. Availability requires a connected
app-shell, callable standard request/exit methods and
`document.fullscreenEnabled === true`. Active means live
`document.fullscreenElement` is that exact shell. There is no vendor-prefix
or CSS fallback; F11 and installed standalone mode are not app-owned state.

Entry is in Settings, with a minimum 44x44px target. Active native
ownership reveals one contextual Exit beside North. The compact workspace
positions companions/error status through its shared surface/dock geometry.
North OR Exit stays reachable in HISTORY without exposing other hidden
historical actions or allocating one row per companion.
Only fullscreen short-desktop/landscape rail targets are compacted.

Browser exits and actual canvas resize remain native. No orientation lock,
keyboard lock, automatic retry/reentry or provider/resize scheduler.
See [navigation](Map-Navigation-Location-and-Themes#native-workspace-fullscreen)
and [canonical configuration](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#native-workspace-fullscreen).

## Compass / reset north

`src/config/appConfig.ts` owns `navigation.northResetToleranceDegrees=1`
and `navigation.northResetDurationMs=250`. Use wrapped settled bearing for
visibility; retain native center/zoom/pitch/projection for execution.
Reduced motion sets duration to zero. No environment flag, saved preference
or sensor is added.

The target is 44x44px. An open historical mobile inspector temporarily gives
North OR native Exit shared companion clearance, not a row per action;
all other hidden actions remain hidden. Native credits retain
normal precedence. See [navigation](Map-Navigation-Location-and-Themes#reset-north-without-returning-home)
and the [canonical settings](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md#compass--reset-north).

## Modeled-depth bounds

`BATHYMETRY_CONFIG` in `src/config/appConfig.ts` owns this browser-only
context. No endpoint override, deployment flag, key, new binding or service.

| Setting | Bound |
| --- | --- |
| Matched raster inputs | 256px PNGs; source zoom capped at 12; 512 KiB per input |
| Composed tile cache | 32 fulfilled entries /30 minutes |
| Automatic grid values | Zoom 10+; 160px separation; at most 12 candidates |
| Numeric acquisition | At most two unresolved requests, including obsolete generations; one eight-second batch deadline |
| Numeric body/cache | 16 KiB per value; 128 fulfilled entries /20 minutes |
| Model range/query precision | Up to 12,000m; four decimal coordinate places |
| Rate limiting | Source Retry-After; 60-second fallback; no timed polling/retry |

`depthsVisible` defaults true without rewriting legacy stored preferences.
Explicit saved false survives; strict share parameter `depths=0|1` overrides
only when present, so an older link preserves saved off. No sample or Home
coordinate is persisted by this feature. Unchanged open views do not refresh
merely because a cache TTL expires.

A whole viewport inside one configured European/Caribbean box uses EMODnet
LAT values; other safe local views use GEBCO nominal MSL values. A regional
coverage gap stays empty rather than silently mixing datums. The published
World Base Layer shading has a different, older source vintage. Full boxes,
source contracts and caveats are in the
[canonical configuration](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md).

## Captured journey bounds

`JOURNEY_CONFIG` in `src/config/appConfig.ts` owns geometry, acquisition and
camera bounds; no new deployment flag or credential is needed.

| Source | Bound |
| --- | --- |
| Open Waters history | One explicit anonymous GET; up to 24 hours/1,000 positions; 256 KiB/10 s; eight fulfilled entries for five minutes |
| Digitraffic Portnet | One exact-MMSI call query and at most two coded-port reads; 512 KiB per response, one total 10 s deadline; eight fulfilled contexts for five minutes |
| Water network | One fulfilled SHA-verified graph; 640 KiB/5 s; 5 km snap ceiling with no endpoint connector; 512 points per section |
| Captured overview | At most 4,096 total points; one north-up fit (bearing 0); Return restores prior bearing; explicit unsupported geometry |

Rate limits/backoff are explicit, failures are not cached, and there is no
automatic retry/pagination/polling. History/context URLs reveal the requested
public vessel identity/window, not browser-derived Home. Imported observations
are never written to optional device history. See the
[canonical table](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md)
for every normalization and graph limit.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_CENTER_LATITUDE` | `59.437` | Fallback session Home latitude |
| `VITE_CENTER_LONGITUDE` | `24.7536` | Fallback session Home longitude |
| `VITE_CENTER_LABEL` | `Tallinn, Estonia` | Fallback session Home label |
| `VITE_MAP_STYLE_URL` | OpenFreeMap Positron | Light style with default atlas paint |
| `VITE_MAP_DARK_STYLE_URL` | OpenFreeMap Dark | Dark style with default atlas paint |
| `VITE_AIRCRAFT_ENDPOINT` | `/api/aircraft` | Same-origin aircraft proxy |
| `VITE_AIRCRAFT_PHOTO_ENABLED` | `false` | Exact `true` enables only the direct-browser Planespotters evaluation UI |
| `VITE_FLIGHT_ROUTE_ENABLED` | `true` | Exact `false` hides explicit ADSB.lol plausible-route lookup |
| `VITE_GEOCODER_ENDPOINT` | `https://photon.komoot.io/api/` | Explicit-submit Photon search |
| `VITE_WEATHER_ENDPOINT` | `/api/weather/metar` | Same-origin METAR proxy |
| `VITE_MARINE_MQTT_ENDPOINT` | Fintraffic secure WebSocket MQTT | Live vessel updates |
| `VITE_MARINE_REST_ENDPOINT` | Fintraffic location API | Vessel bootstrap and fallback |
| `VITE_MARINE_SUPPLEMENT_ENABLED` | `false` | Exact `true` combines AISStream/Open Waters with Digitraffic through the fixed same-origin marine socket |
| `VITE_AIRPORT_BOARDS_ENABLED` | `false` | Exact `true` exposes explicit airport-board loading through the fixed same-origin route |

Default map URLs are centralized in `DEFAULT_MAP_STYLE_URLS`. The atlas
treatment changes existing geography/label paint and exposes wood from zoom
5; it adds no source or provider. Custom URLs and the offline fallback bypass
it. When both themes share a stock URL, leaving its atlas-owning theme resets
the original style through the existing loader, preserving the map, camera,
selection and provider controllers.

The weather browser endpoint must be a root-relative same-origin path.
Absolute, protocol-relative, query-bearing, fragment-bearing, or root-only
weather overrides are rejected before station IDs are sent. The aircraft
endpoint accepts HTTPS or a root-relative path; production uses the checked-in
same-origin proxy.

The plausible-route source URL is fixed in application code at the ADSB.lol
standing-data origin and is not environment-selectable. The route flag adds no
Worker route or credential. `VITE_AIRCRAFT_PHOTO_ENABLED` likewise contains no
credential and adds no proxy; enabled photo evaluation requests Planespotters
directly from the browser.

The marine supplement has no browser endpoint override: its route is literal
`/api/marine/stream`. Deployment input `marine_supplement_enabled` sets the
browser flag, Worker `MARINE_SUPPLEMENT_ENABLED` and independent
`MARINE_TRAFFIC_RELAY` binding together. Enabled production requires protected
`AISSTREAM_API_KEY` and `OPENWATERS_AIS_TOKEN`; neither is a `VITE_` variable.
The Open Waters account identity private key is not a Worker secret. The
deployment installs required secrets atomically with the exact code.

Airport boards use only `GET /api/airports/board?icao=<ICAO>`, with exactly one
canonical four-uppercase-letter ICAO parameter. There is no browser endpoint,
credential, direction, time-window or location override. Deployment input
`airport_boards_enabled` sets the browser flag, Worker
`AIRPORT_BOARDS_ENABLED` and independent `AIRPORT_BOARD_COORDINATOR` binding.
Production is enabled; the checked-in default remains off. Protected
`AERODATABOX_RAPIDAPI_KEY` is never a `VITE_` value and is installed atomically
with the other selected secrets. Its selection follows `AIRPORT_BOARDS_ENABLED`
independently of `MARINE_ENABLED`, so airport-only deployments still select
the key while disabled board mode does not.

`AIRPORT_BOARD_CONFIG`, re-exported by `appConfig.ts`, owns the fixed -60-minute
offset/six-hour window, both directions, ten-second server/twelve-second client
deadline, 1 MiB raw/512 KiB normalized bounds and 500 combined raw-row limit.
One coordinator admits a single upstream sequence with at most 16 matching
consumers. Its eight-airport complete-only memory LRU retains populated boards
for five minutes and empty/unknown boards for one minute. Display expires at
30 minutes; hidden/offline/HISTORY/close discards records. SQL retains only
quota/reset/retry reservations. Actual provider billing countdowns and hard
unit/request allowances survive recreation; no airport Cron or KV is added.
See [Release Operations](Release-Operations) for the compatible disabled
fallback and complete preserved-input deployment.

**Search loaded flights** filters only the displayed board's reported flight
numbers and other-airport name/IATA/ICAO, ignoring case and whitespace.
Arrivals search origins; departures search destinations. The existing
`AIRPORT_BOARD_CONFIG.maximumFilterLength` is100 characters. Provider order,
codeshares/statuses and loaded direction totals remain unchanged; **No
matching loaded flights** is neither cancellation nor nonexistence. Empty
boards and unavailable coverage keep their original meanings.

The query remains local, never entering a request, URL, preference or
traffic/history record. It survives direction changes and valid held
Reload/error, but resets for another airport or no valid displayed board.
Clear focuses the input; Escape clears a nonempty query without deselecting,
except that native fullscreen keeps precedence. Filtering uses no additional
request/quota and never changes cache/retry deadlines. Only the existing
explicit Load/Reload can acquire a board. See
[the #535 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/535).

Satellite search is separate from that airport-board filter. Use phone
**Find** or desktop **More -> Find**, with no class/scope picker.
A satellite name, NORAD or COSPAR accepts a local draft before explicit
**Enable ORBITS** in Layers or **Sources**, retaining it through loading.
For example, **25544** identifies ISS within an accepted curated catalog.
Typing makes no request, layer change or preference save. Search does not
automatically enable or download orbital catalogs.
Results still cover only accepted curated records and the bounded512-record
Starlink sample, not every satellite or a complete constellation.

**Go to satellite** revalidates the exact current owner/snapshot and qualified
modeled point, navigates and opens that object's existing details. Phone
**Back** restores Find/query/focus; X deselects. This is ordinary modeled-point
navigation, not the separate **View from here** camera. A disabled action
explains old/future elements, ORBITS-off, modeling pauses or no safe current
position. Loaded-off catalogs still offer **Enable ORBITS** without another
fulfilled-catalog read. One quiet **Times, source & limits** retains required
source/time, bounded-coverage and not-live/not-optical caveats.

The14-day element limit remains. A new retrieval/publication label does not
make an old epoch current; newer source elements, not a forced browser Retry,
are needed for the demonstrated COSMOS2619 /NORAD100460 dependency
[#545](https://github.com/vasilyevstan/LiveTrafficStan/issues/545).
Ship identity search is not a position lookup; its row's explicit **Locate**
separately requests one original-clock report. Received metadata still
provides no untimed map location. Use **View** to select a currently
received ship/aircraft; **Locate** and qualified aircraft last-report navigation
do not synthesize live selection.

Locate reuses `/api/find/ships`, an eight-second total timeout and five-second
ship cooldown. Central `DISCOVERY_CONFIG` bounds the request to the newest
zero/one point in 24 hours using `interval=0&limit=1`, a 32KiB response,
eight complete credits and a 2,048-codepoint combined credit limit.
Retrieval snapshots older than ten minutes are rejected; that is not a
ten-minute observation limit. Original position age is shown within the
24-hour source window. Framing uses a 5km radius, safe absolute latitude
at most 85 degrees and the actual uncovered canvas; the traffic footprint
still uses its ordinary full-canvas 100km limit.
Actual source Retry-After is shared with identity search. There is no cache,
automatic retry, poller, account, dependency, binding, flag or persistence.
The [#544 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/544)
remains historical; [#574](https://github.com/vasilyevstan/LiveTrafficStan/issues/574)
records the separate timestamped Locate extension.

The orbital browser route is fixed at `/api/orbits/catalog` and has no
environment override. Production-only Worker variable
`ORBITAL_CATALOG_ENABLED=true` enables the dedicated KV binding, named SQLite
coordinator, same-origin route, and Cron `17 */2 * * *`. It is not accepted
from an HTTP request and is separate from the user preference: ORBITS still
starts off until explicitly enabled or shared with `orbits=1`.

The Starlink browser route is fixed at `/api/orbits/starlink` and also has no
environment override. Protected
`STARLINK_CATALOG_ENABLED=true` requires
`ORBITAL_CATALOG_ENABLED=true`, reuses the same KV namespace, named coordinator,
and Cron, and activates a second 12-hour source row rather than another
scheduler. There is no independent STARLINK visibility preference: the sample
follows ORBITS, which remains off by default. The source flag is still an
independent server-side deployment choice, not a browser switch.

In view starts collapsed below desktop Settings and opens directly from the
five-action mobile dock. Aircraft/Orbits use the existing `orbital.discovery.pageSize` of 20
and ordinary local search. Ships caps the entire Longest/Deepest draught
shortlist at the existing `VESSEL_RESULT_LIMIT` of 20. Ranking is component-local,
not a saved preference or map filter; ship search remains in More / Find.
There is no new request, timeout, acquisition or persistence setting.

Orbital enrichment has no environment flag, endpoint override, credential,
Worker route, or provider scheduler. Schema-2 manifest `2026-10-07-v1`, its nine
official descriptions, one revision-pinned Wikidata CC0 community record,
separate Starlink context and two
immutable same-origin image paths are compiled application inputs. Selection
uses the orbital five-second timeout, and the manifest supplies the exact
media type, byte count, dimensions, and SHA-256 required before Blob display.
The reviewed-record cap remains 16. No build or browser request is needed for
the compiled context; future source review deliberately publishes a new version.

## Checked-in operational defaults

### Projection

`auto | flat` is an additive field in `livetrafficstan.preferences.v1`.
Missing/invalid values use automatic globe. It is independent of theme;
reset restores Auto globe without changing private-history storage.
Explicit `projection=auto|flat` share fields override saved values for that
view, while older fragments inherit the saved/default choice.

`MAP_PROJECTION_CONFIG` in `src/config/appConfig.ts` selects native
`{ type: 'globe' }` and owns a one-CSS-pixel outward surface guard with
0.01 px round-trip tolerance. Native zoom 11-12 interpolation needs no
environment variable, custom animation or provider setting. Flat uses
Mercator throughout. The guard is not part of the actual display polygon.

Shared camera validation accepts zoom -6 through 22 to accommodate native
polar latitude adjustment (about -5.52 at latitude 85). The engine's minimum
zoom is not changed. Projection initializes before a shared camera is replayed,
and newer navigation/manual input cancels that replay. Choosing Flat may
constrain a camera Mercator cannot represent.

### Viewport

- Settle delay: 350 ms.
- Privacy rounding: three decimals.
- Initial/Home/Center framing: 30 km.
- Maximum eligible enclosing radius: 100 km.
- Globe limb/sky/pole geometry fails closed before radius or whole-world
  classification; orbital current points remain separate from crossing counts.
- Touch fallback: 8 CSS pixels after exact miss.

### Zoom-out local context

`ZOOM_TRAFFIC_CONTEXT_CONFIG` in `src/config/appConfig.ts` is display-only,
not a new stored preference or environment/deployment flag:

- Maximum twelve aircraft and twelve ships, each from its own last eligible footprint.
- Minimum 64 CSS px separation within each kind, with unchanged coordinates.
- Maximum age two minutes, or the existing provider expiry if shorter.
- Inspectable dots remain visible while the current map footprint is representable.

The 100 km marine and 463 km (250 NM) aircraft live-query limits and provider deadlines stay unchanged.
Wide startup has no sample; committed navigation clears its footprint.
History/offline hide it and never reset observation age. Ordinary layer and
ship-filter preferences still apply.

### Browser location and Center

The browser's native location permission is authoritative, not a stored
application preference. Granted permission performs one rounded lookup at
startup or after a permission change. Prompt/denied retain usable configured
Home; **Settings -> Use location** is the explicit permission/retry action.
Permission belongs to each origin separately.

Location uses `getCurrentPosition`, never `watchPosition`, with a 20-second
timeout, five-minute maximum cached-position age and three-decimal rounding.
Acquisition failures are distinct from permission denial. Later manual
navigation wins over a pending result, which may still update Home silently.
The primary **Center** button returns to Home without another acquisition.
Neither Home nor search coordinates are automatically persisted.

### Aircraft

- Minimum request-start spacing per viewer: 20 seconds.
- Requests do not overlap.
- Maximum ADSB.fi transport radius: 250 NM; display eligibility 463 km.
- The private relay starts at most one upstream request per 2 seconds across
  all viewers (half ADSB.fi's documented 1 request/second). A marked
  relay-admission `503` is retried once after its `Retry-After` without
  spending the 20-second cadence.
- `Retry-After` and newer deadlines remain authoritative.
- Four aircraft silhouettes use five altitude-color bands.
- Selected country allocation is bundled and request-free.
- Photo lookup is disabled in the checked-in default but enabled by the
  production deployment. Selected details start one automatic attempt; fine-pointer
  hover uses a 500 ms dwell. Both retain the eight-second deadline, 32 KiB
  response cap, and 32-entry/one-hour tab cache.
- Plausible route lookup is enabled by default; one request for each newly
  selected eligible live aircraft, no repeat on same-flight position updates,
  ten-second client deadline, 32 KiB response cap, local great-circle
  plausibility validation, 32-entry/six-hour success cache, 60-second failure
  cooldown, and five-minute maximum accepted `Retry-After`.

### Traffic motion and vessel presentation

- One knot is exactly `1.852 km/h`.
- A finite non-negative reported speed below one knot receives the small red
  stopped/slow marker.
- Missing, non-finite, or negative speed remains unknown and neutral.
- Vessel details show the same normalized speed in km/h and knots.
- **Heading (bow)** reports the bow direction; **Course over ground** reports
  travel direction over ground. Each reads its own normalized field, using
  the existing whole-degree `deg` format. Unreported fields are independently
  omitted; zero is valid and equal values retain both labels.
- This applies to live and historical details without inferring direction
  from speed or positions, adding requests or changing stored observations.
  Moving markers keep their course-first orientation; slow/stopped and
  unknown-motion markers remain north-up. Aircraft **Direction** is unchanged.
- Vessel symbols use a maritime-blue palette; cargo/container, passenger,
  tanker, and tug use coarse line art without changing exact AIS mapping.
- Valid AIS length uses
  `clamp(0.8 + (lengthMeters - 20) / 260, 0.8, 1.6)` after per-image
  normalization to a common 56-source-pixel longitudinal span. Missing or
  invalid length uses a neutral 40 m fallback.

### Marine

- Vessel photos prefer the eight reviewed bundled IMOs. Other identities use
  the literal `/api/vessel-photos/{number}` route; no endpoint override,
  provider key or deployment binding is added.
- Dynamic metadata: eight-second Worker / ten-second client deadline, 128 KiB
  body, at most eight candidate photos, 32 fulfilled cache entries / one hour.
  The existing 500 ms dwell is reused. There is no automatic retry or persistence.
- Source and timing constants live in `src/config/vesselPhotoConfig.ts` and
  are exposed through `appConfig.ts`. MMSI fallback is ordinary-vessel-only
  and explicitly not independent hull verification.

- Digitraffic MQTT reconnect start spacing: 15 seconds.
- Digitraffic REST and metadata start gates: 5 minutes.
- Digitraffic keeps one connection and one requested vessel/topic union.
- Supplemental connections are shared across admitted eligible viewers.
  Reconnect backoff is 15-120 seconds; subscription/publication batching is
  one second. Open Waters metadata has a five-second changed-query gate and
  five-minute unchanged-view refresh; REST never supplies live positions.
- Stale/expiry thresholds remain two/ten minutes. The browser retains raw
  pre-disconnect observations only to their original expiry so a cold relay
  snapshot does not immediately erase a still-valid selected vessel.
- Admission caps include 128 viewers, 20,000 output records and 80,000 daily
  request equivalents. Frames, source memory and pending client output are
  bounded separately; capacity failure is explicit, not silent sampling.
- Limits are centralized in `src/config/marineStreamConfig.ts` and re-exported
  through `appConfig.ts`. Checked-in defaults remain keyless and supplemental
  requests remain disabled without the build flag.
- Vessel reference photos have no environment flag or provider endpoint.
  Version `2026-10-02-v1` is a synchronous exact-IMO lookup over eight bundled
  files for selected details or the existing 500 ms stable fine-pointer hover;
  it never changes marine acquisition.

### Optional static context

- Ports: off by default.
- Airports: off by default.
- Assets load only after first enable and then reuse fulfilled in-memory state.

### Clustering

- Off by default.
- AIR and SEA remain separate.
- Radius: 42 CSS px.
- Minimum count: 3.
- Maximum cluster zoom: 10.

### Weather

- Off by default.
- Minimum request-start spacing: 60 seconds.
- Maximum 50 sorted unique station IDs.
- Timeout: 8 seconds.
- Response cap: 256 KiB.
- Stale after 75 minutes; expired after 120 minutes.
- No startup request and no recurring poller.

### Orbital

- Off by default; `orbits=1` is the explicit share-state opt-in.
- Catalog endpoint: literal same-origin `GET /api/orbits/catalog`; there is no
  endpoint override, query version, or browser provider selector.
- The current client sends the fixed, non-user-derived
  schema-3 media preference with schema 2 at lower quality.
  Default requests remain schema 1 for predecessor clients.
- Production source/default: `orbital_source=space-track`; `celestrak` is an
  explicit legacy choice, not acquisition failover. Native keys are
  `orbital:space-track:curated:v3` / `orbital:space-track:starlink:v3`, separate
  from retained legacy keys/bootstrap bytes.
- Native curated membership is the dated 458-ID
  `curated-reference-2026-10-17-v3`, not automatic group expansion; its reviewed
  revisions remove only decayed members from the original 461 IDs: NORAD 67686
  (v2, #616) and then 28485 and 67687 (v3, #683).
  The single GP owner preserves the original two-hour parent,
  actual-Starlink twelve-hour, source-stop/physical/retry and expiry fences.
- Native eligibility Cron: `17,47 * * * *`; legacy: `17 */2 * * *`.
  Not-due ticks do no upstream work. One admitted attempt logs in then acquires
  exactly one GP topic; due Starlink first, otherwise curated.
- Public responses use representation-specific weak ETags, conditional `304`,
  cross-representation `200`, and `Vary: Accept`.
- Maximum browser catalog response: 512 KiB and 512 records.
- Immutable schema-2 bootstrap:
  `/orbital-data/curated-2026-09-30-v1/catalog.json`, 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), 239,460 bytes.
- Schema-2 KV key: `orbital:catalog:v2:curated-v1`; the value is one internal
  publication-version-1 bundle containing public schema 2 plus the
  same-refresh public schema-1 visual member.
- Retained predecessor key: `orbital:catalog:v1`; it remains read-only.
- Catalog/image timeout: 5 seconds.
- Same-origin catalog revalidation: 2 hours.
- Stale after 6 hours; hard expiry after 24 hours.
- Modeled-position cadence: at most once per second.
- Raw settled zoom tiers: below 2 = 192 matching safe positions, 2 through
  below 4 = 384, and 4 or above = all matching safe positions through 512.
- Catalog query/page limits: 64 characters and 20 rows.
- Crossing horizon/sample: 90 minutes / 30 seconds.
- Compact summary: rendered in-map count plus compatible next-90-minute pass
  count; pending prediction reports `PASSES UPDATING`.
- Nearby result/track bounds: 20 detailed rows; 15 minutes and 31 points.
- Maximum accepted initial clock skew: 2 minutes.
- Enrichment manifest limits: 16 records, 512 KiB per image, 1 MiB total;
  manifest `2026-10-07-v1` contains ten reviewed records (nine official
  mission-purpose and one community-metadata record), with two images
  totaling 95,457 bytes.
- Exact reviewed Hubble `20580` and ISS `25544` identities may use larger
  `HUBBLE`/`ISS` labels in the existing symbol layer when the active style has
  a usable font.
- Starlink endpoint: literal same-origin `GET /api/orbits/starlink`; there is
  no endpoint override or browser-selected provider.
- Browser Starlink schema preference: schema 3, then 2, then 1 at lower quality;
  missing/legacy/wildcard requests remain schema 1.
- Starlink response limit: 512 KiB / 512 complete records.
- Schema 1: exact retained 150-record
  `inclination-raan-systematic-v1` representation.
- Schema 2: exactly 512 records, 128 per fixed inclination shell, selected by
  `inclination-shell-raan-phase-grid-v1`.
- Starlink cadence: one actual GP start per 12 hours; native mode selects due
  Starlink before curated, while legacy mode performs it after curated. No
  browser-triggered refresh, immediate retry, truncation, or fallback group.
- Starlink publication: one complete normalization and one final native schema-3
  write, or an aligned schema-1/schema-2 bundle in explicit legacy mode.

## Browser storage

`livetrafficstan.preferences.v1` is a validated versioned JSON record containing
only:

- `auto|light|dark` theme preference;
- metric or aviation/nautical presentation units;
- aircraft, vessel, orbital, port, airport, cluster, and weather visibility;
- structured vessel filters without search text;
- selected-trail visibility and 5/15/30/60-minute duration.

Legacy `layers.starlinkVisible` is ignored when v1 preferences are hydrated.
The existing hook does not rewrite that record at startup; the next ordinary
preference save omits the retired field. Valid old `starlink=0/1` share fields
are accepted but ignored, and new links omit them. Unrelated preferences,
navigation and private-history consent/data are retained.

The legacy `livetrafficstan.theme` key is safely migrated/mirrored for rollback.
Missing, invalid, inaccessible, unsupported, old-version, or overlong data
falls back to documented defaults.

Explicit sharing uses a maximum 2,048-character URL fragment. Supported camera
coordinates are rounded to three decimals. Opening a link applies it for that
session but does not automatically save it.

`livetrafficstan.history.settings.v1` stores private-history consent and
retention choice separately. Durable observations live in
`livetrafficstan-history` IndexedDB only after explicit opt-in. Clear and
Disable remove rows atomically; no user history is uploaded.

The application does not persist browser Home/location, search text/results,
selected objects, provider state, playback position, METAR, static metadata,
country allocation, plausible routes, photo JSON/URLs/credit/image bytes,
orbital catalog/enrichment/selection/Blob URLs, an automatic camera, or the
open/closed state of either More disclosure. Typed search state survives
disclosure switching only while the application remains mounted.

Successful selected-aircraft plausible routes may remain only in the current
tab's bounded memory cache. Successful/no-photo Planespotters JSON may
likewise remain only in its bounded current-tab cache. Neither cache survives
a tab close. Route cooldown state is likewise current-controller memory only:
it is not persisted, does not schedule a retry, and is cleared by a reload.

## Installable shell

`npm run build` emits the normal generated Service Worker. The 4 MiB-bounded
shell contains only root/index, hashed build assets, manifest, favicon, and
versioned icons. Live/provider/map/search/weather/route/aircraft-photo/context/
history responses, versioned vessel-photo files, and orbital-enrichment images
are excluded.

`npm run build:pwa-retire` emits the one-time no-registration retirement
artifact. In the protected production workflow select `pwa-retirement` for the
exact current-main SHA before rolling back to a release that no longer
registers a worker. Keep stable `/sw.js` available for dormant registrations.

## Cloudflare deployment

The checked-in workflow expects protected repository/environment values:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN`
- `AIRCRAFT_RELAY_AUTH_TOKEN`

These are deployment credentials, not `VITE_*` values. Never place them in
client assets or commit them. They are configured only in the protected
`production` environment. The relay token is written to a mode-600 temporary
Wrangler secrets file, supplied atomically with the exact Worker deployment,
and removed afterward; it is not mutated through a separate deployment step.
The live Workers Free origin is
<https://livetrafficstan.syntal.workers.dev>.

Plausible routes require no secret, Worker variable, or runtime storage. The
protected production build keeps `VITE_FLIGHT_ROUTE_ENABLED=true` and reads the
fixed ADSB.lol standing-data origin directly from the browser. The deleted
`FlightRouteQuota` declaration in `wrangler.jsonc` is lifecycle-only metadata
for retiring the obsolete namespace; no runtime binding or class exists. The
direct aircraft-photo flag is also true in production and never uses a Worker
secret or proxy. Vessel reference photos require no flag or secret and are
served as versioned immutable Static Assets.

Production selects one protected aircraft-delivery value:

- `worker-proxy`: same-origin Worker with shared Cloudflare egress;
- `oci-private-relay`: same browser route through the exact VPC Service,
  private Tunnel, and OCI loopback relay;
- `adsb-lol-direct`: dormant provider-approved browser-CORS mode.

Private mode is current production. The relay secret is installed only as a
Worker secret and is never a `VITE_*` value. Missing binding/secret or VPC
failure is explicit aircraft unavailability with no shared-egress fallback.

Production also enables `marine_supplement_enabled=true` on the checked
application release. The same-source disabled version is the rehearsed
history-compatible fallback; changing the checked-in default is unnecessary.
Provider keys remain server-only and the marine binding remains independent
from orbital configuration.

Current production also records orbital KV namespace
`59178d55418247c4bab473b52a5dc07d`. The namespace ID is a non-secret resource
identifier; Cloudflare account credentials remain only in the protected
`production` environment.

## Local commands

```bash
npm install
npm run dev
npm run lint
npm run typecheck
npm test -- --run
npm run check:aircraft-metadata
npm run check:country-allocations
npm run check:vessel-photos
npm run check:orbital-catalog
npm run check:orbital-starlink-catalog
npm run check:orbital-enrichment
npm run check:airports
npm run check:ports
npm run build
npm run build:pwa-retire
npm run check:deploy
```

For local rendered testing of the real same-origin bootstrap route:

```bash
npm run build
npx wrangler dev --local \
  --var ORBITAL_CATALOG_ENABLED:true \
  --var ORBITAL_STARLINK_CATALOG_ENABLED:true
```

Ordinary `npm run dev` does not emulate production KV, the coordinator, or
Cron, and the browser never contacts CelesTrak directly.
