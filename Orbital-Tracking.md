# Orbital Tracking

## Curated recovery and reviewed retirements (#683)

The current reviewed reference is `curated-reference-2026-10-17-v3`, with
458 members. SWIFT (28485) and LEOPARD (67687) were retired after primary
SATCAT decay evidence and an audit of every pinned member; the existing
ISS, Hubble and Tiangong memberships are unchanged. The expired catalog
recovered through normal scheduled acquisition at **2026-11-14
17:47:28.966 UTC**, after release #708 deployed the revised reference.

Production desktop/phone Find and Go opened the matching NORAD details and
moved the map for all three familiar targets without additional catalog reads.
See the [release evidence](Release-Operations#train-credits-and-orbital-reference-v3-2026-11-14).
The 24-hour hard expiry and complete-publication rule are unchanged.
[#709](https://github.com/vasilyevstan/LiveTrafficStan/issues/709) records
the remaining decay-driven availability question; no automated pruning or
runtime SATCAT acquisition was introduced.

## Find aliases and curated recovery (#616)

Find recognizes **ISS / International Space Station** (NORAD 25544),
**Hubble / Hubble Space Telescope** (20580) and **Tiangong** (48274), using
the existing exact/prefix/substring ranking. Provider labels remain
`ISS (ZARYA)`, `HST` and `CSS (TIANHE-1)`; `Huble` is not autocorrected.
Saved matching shares the reviewed aliases without changing saved data.

Expired curated rows stay excluded at the unchanged 24-hour boundary.
Find shows the dated coverage problem and offers a storage-only curated
recheck even if Starlink works; rechecking cannot initiate upstream GP work
or make matching cached data fresh.

The earlier #616 recovery restored a complete, fresh **460-member**
curated snapshot on **2026-10-29 at 01:17:29.965 UTC** after independent
decay evidence justified removing only NORAD 67686 from the reviewed
reference. [Release and public acceptance](Release-Operations#curated-orbital-recovery-616)
distinguish native recovery from aggregate/Starlink success and local
fixtures. Public desktop/phone Find and Go passed for all three targets;
Those final passing cases did not fix or disprove the earlier enriched-phone
framing guards. The independent short-phone footprint defects #540/#554 were
subsequently delivered through #628/#631; the accepted
[map-first phone measurements](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#map-first-phone-workspace-540--554--641)
and [successful production deployment](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41239579483)
establish that separate fix, not a new physical-phone or live-provider claim.

## Incoming satellite links (#563)

A validated exact-object link enables ORBITS for the current session unless
an explicit orbital-layer choice wins while it resolves. Ordinary startup
and the saved preference are unchanged. Existing curated/bounded-Starlink
channels load normally; there is no outside identifier lookup or direct GP
acquisition. Exact current owner/NORAD, corroboration, model/clock validity,
filters and native visibility must confirm ordinary selection. Otherwise
dated Shared object context remains truthful. Manual off wins; explicit
re-enable can grant one finite opportunity without another resolution or
camera move. Use the Share arrow beside X in normal details for ordinary
dated-position links.

**View from here also has Share (#587).** That link automatically enters
the same exact owner's satellite at its valid **current modeled position**,
not the sender's saved point, time or look offsets. Initial filters and the
dated footprint do not veto this explicit viewer intent; saved filters stay
unchanged and later manual intent wins. It reuses the same one-shot startup,
normal channels, 24-hour link lifetime and current model/clock/hard-expiry
guards. No catalog expansion, new endpoint or replay is added. Auto is
required; Flat or unavailable models leave a truthful ordinary-map fallback.
Theme/resize keep the same mounted Share/Copy owner, temporarily disabled
while placement is unready.

## Captured orbital view (#508)

The moving 3D refinement #514, framing/input/context refinement #529 and
travel alignment #549 extend the original #508 captured view; see the
[current production receipt](Release-Operations#default-relief-and-direct-view-links-585587).
Select a curated or bounded-sample Starlink object with an accepted modeled
position, then choose **View from here** in details. On phones, enable ORBITS
in Layers and expand Details after selection. Old tabs can use Settings /
REFRESH APP without clearing site data. Identity-only catalog
results do not acquire or propagate a new position to enable the action.
Auto only: Flat and unsafe/polar poses get an explicit reason, never a silent
projection change, moved eye or lowered height.

Entry captures the exact owner's accepted snapshot. Low views retain the
72-degree oblique surface-target construction and curved horizon. When the
Earth fits the original vertical field of view, a high view instead starts
centered/nadir with native aspect-aware Earth framing and atmosphere.
This is cartographic framing, not a spacecraft lens or a closer eye.
The eye advances at normal modeled speed using only that selected object's
accepted positions. Mouse drag is inverted only in this viewer; one-finger
touch/pen and map-focused arrows retain their existing directions. Looking
changes orientation only, with signed construction angles through nadir
bounded to 79 degrees, not a fixed physical off-nadir angle at every altitude.
Rejected combined input tries the independent axes within three native
placements and never advances rejected hidden state. A moving display limit
pauses at the last actually painted pose/time with a reason.
This is an approximate spherical Earth map using SGP4 geodetic height, not
live telemetry, spacecraft attitude, optical visibility, terrain or a camera
feed. A geostationary object may genuinely move very little.

Subdued night tint with a soft transition and no drawn boundary is calculated
locally from displayed time in minute buckets. Pause freezes model and shade
together. Ordinary wide-map shading fades between zoom 3.5 and 5, while
View from here retains it. The 12-degree transition is illustrative, not
physical twilight,
terrain-shadow, satellite eclipse/lighting or optical-visibility prediction.
It adds no provider, request, timer, permanent control or saved preference.

**Forward follows modeled travel (#549).** The initial Earth-facing view
uses the object's horizontal Earth-relative direction of travel, rather
than fixed geographic north. In a straight-down view, forward is screen-up.
The reference follows the moving model while retaining your deliberate
mouse/touch/arrow look offset; it does not cancel your look-around input.
Pause holds the displayed pose and reference. This is derived modeled travel,
not spacecraft attitude. If usable direction is unavailable, the view
discloses it and retains the last accepted reference, or neutral north on
entry. An unsafe initial oblique pose may use straight-down framing at the
same azimuth; it never reverses forward by 180 degrees to fit the map.
Model & source identifies the forward reference. The same existing SGP4
position/velocity supplies it, without another propagation or data request.

**Pause** freezes the actual displayed eye/time/height, not source-age or
expiry checks. **Play** resumes from the valid current model without replay
or accelerated simulation. Reduced-motion users start paused and can
explicitly Play. Phones start compact with object, Modeled/Paused time/height
and reachable 44px Pause/Play, Return/X. Details opens the existing scroll body;
Model & source retains the
full identity, exact reported type, NORAD, element/retrieval times, digest,
source credit and applicable membership reference. Starlink is still only
the existing bounded sample.

Both orbital controllers acknowledge the capture before placement. Catalog
reads and crossing prediction stay paused; only the owning selected object
propagates at the existing 1Hz cadence in the same shared worker while playing.
Pause/hidden stop unnecessary selected work and active-only animation.
Interpolation uses at most two accepted endpoints, one-second delay and no
extrapolation or per-frame SGP4. Existing clock/
expiry observation remains, with distinct curated 2h/6h/24h and Starlink
12h/18h/24h revalidation/stale/expiry rules.

At entry, an already active eligible local traffic query and its exact full
display polygon are retained. The same mounted aircraft/marine controllers
can keep receiving reports for **Previous local area**: aircraft attempts
retain the ordinary 20-second cadence/backoff and existing marine connections
remain subject to their normal gates. This has sustained network cost,
not global acquisition or coverage physically visible from the satellite.
Looking, resizing and changing theme never create another query. Ineligible
entry stays paused and cannot revive an older area.

Low native-ready views may draw the existing bounded read-only ground sample:
at most 12 per kind, 64px spacing and ordinary expiry. Aircraft are
ground-projected annotations, not true-height aircraft. High Earth-framed
views omit tiny glyphs while scoped provider reports can continue. Picking,
hover, interpolation, trails and optional selected-object work remain off.
In View is explicitly unavailable without unmounting its filter/page state;
Find can open, but discovery stays paused. Real received observations retain
existing recording consent; viewer/model poses never become observations.
Ordinary basemap tiles may still load.

Other satellites are omitted: the bounded native true-height proof failed
high/raised-limb rendering and useful real-scale size. There is no flat-dot
substitute or extra peer worker/source. Buildings retain real source-derived
heights; at orbital distances they can be subpixel. No height exaggeration,
terrain or imagery pipeline is added.

Return, X and canvas Escape restore the complete raw previous camera,
original native FOV/pitch limit, current theme's base sky and handler states;
native fullscreen owns Escape first. Explicit Return/X/owned Escape retain the originating
satellite when the same owning generation still qualifies; normal visibility,
filter and current-output rules apply after resumption. Newer navigation and
automatic/error exits do not resurrect obsolete selection. Find can open without
moving the eye. New Center/navigation/location/HISTORY/layer/projection intent
ends capture, with newer navigation winning over old Return. Old location
callbacks can update Home silently but cannot steal the eye.
Hidden retains capture ownership; visibility validates before showing it.
Offline alone can retain a valid capture and available tiles; invalid clock,
hard expiry, owning-generation loss or five-second selected-model stall
Returns once with an explanation.

If native restoration also fails, capture ends and the existing map-error
surface says **could not be restored**, with Center/reload recovery rather
than a false successful Return. There is no persistence, recording, share
representation, new provider/endpoint, dependency, renderer or physical worker.
Existing acquisition/modeling timer owners remain. Aircraft/ship viewpoints
remain omitted after their independent
precision/usefulness NO-GO.
See [canonical complete contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-tracking.md#captured-orbital-views-508),
[bounds](Configuration#captured-orbital-view-508),
[ownership](Architecture#captured-orbital-ownership-508)
and [qualified evidence](Local-Development-and-Testing#travel-aligned-earth-facing-view-549).

## Scope and current production

Space-Track GP is the production primary and checked deployment default after
ordinary acquisitions published 461 curated records at October 17 16:47 UTC
and a bounded 512-record sample from all 11,150 native Starlink rows at
14:47 UTC. Both origins passed complete schema-3/digest/clock checks; actual
desktop/narrow mouse/emulated-touch selection and GP/type attribution passed.
The [current receipt](Release-Operations#native-orbital-primary-2026-10-17)
preserves exact identities, timings, source limits and the separate aircraft
504. The October 14 CelesTrak recovery remains historical, not current proof.

Native membership pins 461 exact IDs/ordered groups from the validated
October 17 12:17 CelesTrak reference. Names, elements and reported types come
from fresh native GP; membership additions/removals require reviewed reference
updates. Starlink uses its declared dynamic public/undecayed/payload/name/epoch
predicate, not a promise of full-constellation or CelesTrak-group equivalence.
All source rows validate before the unchanged 128-per-shell sample is chosen.
There is no native SATCAT read, type inference or automatic acquisition failover.

The same original DO/SQL authority admits one authenticated GP topic per
two-hour parent attempt, prioritizing Starlink only when its actual twelve-hour
row is due. Native Cron `17,47 * * * *` checks eligibility, not twice-hourly
acquisition; source stops, physical fences, Retry-After and expiry remain.
The independent qualifier is disabled. Browsers use only the two fixed
same-origin routes, preferring schema 3 with complete legacy compatibility.
Basic SSA redistribution authorization and no-charge-current-access limits
are detailed in [source rights](Data-Providers-Licensing-and-Attribution#native-space-track-gp-primary).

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
introduced a separate default-off bounded Starlink child that validates the complete
official paired population but publishes only a deterministic 150-record
inclination/RAAN systematic sample.
Issue
[#271](https://github.com/vasilyevstan/LiveTrafficStan/issues/271)
retains that predecessor and adds the 512-record shell-balanced representation.

Issue [#386](https://github.com/vasilyevstan/LiveTrafficStan/issues/386) removes
the independent Starlink switch: its bounded sample now follows ORBITS, which
remains opt-in. The new In view panel deduplicates current-footprint NORADs and
keeps shown/total, unavailable geometry and source-split future passes distinct.

Issue [#369](https://github.com/vasilyevstan/LiveTrafficStan/issues/369) adds
reviewed COSMOS 1953 community facts in schema-2 manifest `2026-10-07-v1`.
Nine official descriptions and two NASA images are unchanged. Source kind,
exact revision, CC0 and the not-verified-mission/current-operation caveat are
visible; no metadata request or new tracking provider is introduced. The
[release receipt](Release-Operations) identifies the current application.

The earlier nine-record enrichment was delivered in application
[`de9d8603`](https://github.com/vasilyevstan/LiveTrafficStan/commit/de9d8603bebe1797a1b57cd0b9f99fe343858f8b),
deployed by protected run
[37355581014](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37355581014)
as Cloudflare version
`90338910-c837-46a5-9f55-c4eb513dd885`. Full smoke and compatible rollback/
restoration passed, with the first immediate rollback SHA-check failure
preserved in the [release receipt](Release-Operations). That page identifies
the latest running application; the subsequent aircraft-flag release leaves
these enrichment, catalog and propagation contracts unchanged.
Manifest `2026-10-05-v1` supplied nine exact descriptions and the two
retained NASA pictures, plus separate Starlink service context. Actual
production Terra, Hubble, unreviewed ATLAS CENTAUR 2 and Starlink cards were
verified without fixtures. Acquisition, propagation and catalog contracts
are unchanged. It uses KV namespace
`59178d55418247c4bab473b52a5dc07d` and Cron `17 */2 * * *`.

The #307 atlas map preserves the #300 compact layout and #275 orbital source,
sampling, acquisition and compatibility contracts. Production retained all
26 pages, selected final-row focus at 315x517, and the shortened visual
viewport, with one request per catalog and the existing shared worker.
The #282/#288/#291 UI, density, publication and rollback records below remain
historical evidence rather than newly repeated experiments.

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

- reported type comes from native GP `OBJECT_TYPE` in primary mode, or exact
  CelesTrak SATCAT in explicit legacy mode; unsupported values stay unknown;
- latitude, longitude, altitude, and velocity are propagated from GP/OMM
  elements with pinned `satellite.js` 7.1.0 SGP4;
- no point is live telemetry or an optical observation;
- a ground-track crossing does not prove illumination or naked-eye visibility;
- powered ascent, reentry, impact, conjunction, hazard, and operational status
  are outside this feature.

## Globe and crossing geometry

Smooth globe #163 adds native zoom interpolation and a separate persistent
Flat preference to the same map, without changing acquisition, source
contracts, SGP4, clocks, expiry or worker ownership.

Safe local views in either projection use the existing polygon semantics.
Visible globe limbs, sky or included poles fail closed before local/whole-world
classification. Valid current modeled points and selected tracks can remain
while map/crossing counts are unavailable; no guessed globe-wide crossing
count is substituted. Flat retains the complete Mercator-world behavior.

Markers represent modeled ground subpoints, not 3-D orbital altitude geometry
or live observations. Native rendering and actual point/touch picking exclude
back-side objects. The [navigation guide](Map-Navigation-Location-and-Themes)
and [release receipt](Release-Operations) explain controls and separate real
production evidence from the earlier local native fixtures.

<a id="curated-source-contract"></a>

## Retained legacy curated source contract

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

Desktop Starlink source/sample context remains inside **More -> Orbits**.
Phones use **Layers -> ORBITS** to enable the sources and the single **Find**
for complete loaded-catalog discovery, without a separate Starlink on/off
button. The sample follows ORBITS while Live mode
and page visibility are effective. Legacy saved `starlinkVisible` is ignored
on hydration and omitted on the next ordinary save; valid old `starlink=0/1`
share fields are ignored without losing unrelated state. Existing version-1
storage is not rewritten at startup. The browser reads literal same-origin
`GET /api/orbits/starlink`; it never contacts CelesTrak or sends camera,
search, selection, Home, geolocation, cookie, credential, or arbitrary header
state.

The immutable predecessor and shell-balanced generations were built from one
complete paired acquisition:

- GP retrieved `2026-10-02T08:40:03Z`: 11,125 rows / 4,699,409 bytes;
- SATCAT retrieved `2026-10-02T08:40:05Z`: 11,125 rows / 3,684,028 bytes;
- zero extra SATCAT rows;
- schema 1: 150 records / 74,982 bytes / digest
  `16233efe565c8f07f079ae4ad321219ae756931679d167fb2a3f2f52bf5a81d4`.
- schema 2: 512 records / 254,275 bytes / exact `128/128/128/128` shell
  quotas / digest
  `56db2f4d7ea342fa8b1e74f4e2f6567d1f6d416caedeefc021eed3d8a04b71c2`.

The literal route negotiates both representations. Missing, legacy, and
wildcard `Accept` values select schema 1. The browser prefers schema 2 and
permits schema 1 as a same-request freshness fallback. Each representation has
its own ETag/`304`, opposite validators return `200`, responses include
`Vary: Accept`, and explicit media exclusions override wildcard acceptance.

One physical orbital worker owns isolated `curated` and `starlink` logical
channels. Starlink has separate point/highlight/track sources and layers plus
owner-qualified IDs `orbital:starlink:<NORAD>`, so a duplicate NORAD cannot
borrow curated purpose, image, tooltip, halo, or selection. Exact payloads use
the flat-panel spacecraft image; `R/B`, `DEB`, and `UNK` retain their exact
type silhouettes. Lists expose 20 rows per page inside their single outer
task-body scroll owner.

**In view** is a separate collapsed peer below desktop Settings, opened
directly from the five-action phone dock. Its Aircraft and Orbits categories reuse local search,
20-row paging and ordinary selection without camera movement or acquisition.
The independent Ships category caps a Longest/Deepest draught shortlist at
20 from current filtered marine observations; its ranking and reported
measurements do not affect orbital counts, clocks, catalogs or selection.
Aircraft totals count current filtered individuals, not clusters or fading
context. Orbital rows combine safe current-footprint positions by exact NORAD,
preserving one complete owning source object and its clocks. Shown totals are
unique; source counts may overlap, and future passes stay source-split.
Selected outside-view/filter context does not inflate totals. Unsafe geometry
reports counts unavailable rather than zero. Each open panel has one outer
scroll owner; desktop More retains its full catalog/crossing path, while
Find searches the complete accepted loaded catalogs without an object-class picker.

A second SQLite row in the existing named coordinator permits at most one
actual Starlink GP start per 12 hours after curated work. On first activation,
an absent row is seeded from the immutable GP retrieval time, making
`2026-10-02T20:40:03Z` the first safe provider boundary while the bootstrap is
already usable. There is no second Cron, provider retry loop, partial
publication, browser-triggered refresh, or hidden full-constellation claim.

Candidate Chrome acceptance made zero Starlink request before enable and
exactly one same-origin `200` afterward, made zero browser CelesTrak requests,
reached all 26 pages and rows 501-512, proved exact 192/384/512 tiers plus a
193-ID selected exception, preserved owner-correct details, restored Light ->
Dark -> Light state, retained one canvas and one physical orbital worker, and
passed 390x844/390x568 DPR 2 touch and reachability without runtime/log/HTTP
error.

Release #275 deployed exact application source `d565b562...` as Worker version
`e9e473d1-fac5-4594-b62b-7ba68573efeb`. Immediate production negotiation
returned fresh schema 1 from KV for default/wildcard/combined requests and the
immutable schema-2 bootstrap for exact schema 2. The ordinary
`2026-10-03T12:17Z` observation remained on the prior schema-1 generation
through `12:28:56Z`; no manual scheduler or provider request was made.

The ordinary `14:17Z` event then published one aligned 150/512-record
generation at `2026-10-03T14:17:23.055Z`. Both actual KV bodies passed complete
record/digest validation, four exact 128-record quotas, and all ten
negotiation/ETag cases. Fresh schema 2 has digest
`cebc2fd1dfe8b58e6dce30ca15dfa1ec0e327d7e1272d2f79690116a6a41356b`.

Chrome `154.0.8037.95` repeated the lifecycle, 26-page, exact-tier, selected
exception, theme, one-map/one-worker, and responsive-touch acceptance against
that actual production response with interception disabled. At `14:30Z`,
Estonia/Finland desktop and mobile views showed six/two Starlinks and 86/63
next-90-minute map passes. Smaller views can correctly be empty; these
observations are not a minimum-density promise. Protected rollback
`37129586003` and restoration `37129687283` retained both fresh KV bodies,
digests, ETags, and publication clocks byte-identically.
[Actual screenshots and measured evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/275#issuecomment-5970127249)
remain distinct from candidate fixtures and unavailable physical-device
acceptance.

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

**ORBITS** remains default-off beside AIRCRAFT and SHIPS in the desktop rail
or phone Layers. The desktop collapsed panel keeps its primary summary and
**VIEW** action visible. Desktop **VIEW** opens the existing Operations More
disclosure and the Orbits task without creating another disclosure, fetching,
selecting an object, or moving the camera.

The single **Find** includes whole-loaded-catalog discovery, distinct from
In view's current-footprint counts. If ORBITS is off, explicitly enable it
in Layers or Find's **Sources**. Typing or pressing Search
does not enable ORBITS or contact CelesTrak. The unified Find draft never
alters the map's orbital filters. See
[one Find and its source limits](Map-Navigation-Location-and-Themes#one-find-explicit-online-search).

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

Unavailable, clock-invalid and paused sources omit map/pass counts instead
of claiming empty success or perpetual **Updating**. If validated cached
data has expired while producer updates are stopped, the UI says **Source
updates are paused; cached orbital data expired.** **RECHECK ORBITS** and
**RECHECK STARLINK** only reread the same-origin cache; no browser action
can restart CelesTrak. Ordinary safe retained positions may still be counted
during refreshing/offline states.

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

Manifest `2026-10-07-v1` retains these two reviewed photographs:

| NORAD ID | Required current identity | Purpose | Image |
| --- | --- | --- | --- |
| `20580` | `HST`, `1990-037B`, `PAY` | Space-based astronomical observatory | NASA photograph `s125e011615` |
| `25544` | `ISS (ZARYA)`, `1998-067A`, `PAY` | Crewed microgravity science laboratory | NASA photograph `s132e012212` |

Seven exact description-only records add Terra (`25994`), Aqua (`27424`),
Midori II (`27597`), ALOS-2 (`39766`), Hitomi (`41337`), XRISM (`57800`) and
ACS3 (`59588`). Their official NASA/JAXA source pages, retrieval dates and
HTML digests are pinned in the manifest. Starlink details separately explain
general internet service from its official site, with an explicit
not-individual-purpose/not-operational-status caveat.

COSMOS 1953 (`19210`, `1988-050A`, `PAY`) has separate **Community context**.
Wikidata revision `1609633724` records a 1988-06-14 launch, Tselina-D class
and Tsyklon-3 launch vehicle. The source has no English individual description;
the app summarizes structured historical facts without inventing mission or
current operational status. Its source/revision, CC0, retrieval/review dates
and exact identity remain visible in details. Nearby rows and actual map hover
keep the community label. Its image is unavailable, not substituted.
The [canonical source review](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-enrichment-source-evaluation.md)
pins the primary and related-label JSON digests.

All selected objects offer an explicit N2YO reference. The app neither copies
N2YO's website paragraphs nor calls its API; its documented API lacks those
descriptions. Wikidata, license and N2YO pages load only when a user follows
a normal link. This reviewed snapshot is capped at 16 records, not an
automatic all-satellite metadata importer.

Matching requires exact current NORAD ID, name, international designator, and
SATCAT type, then remains fenced by feature ID, snapshot digest, manifest
version, and selection revision. Purpose is a short paraphrase of the cited
NASA/JAXA mission source. The application never infers mission, operator, owner,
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

The historical map-follow-up rollback target was the prior accepted application
source `538edd25afa49f62c13e93745b322099f662791d` at recorded Cloudflare version
`83b98933-a609-405e-b07c-3e4f4ded46e8`. The #275 shell-balanced release
instead proved `bba0bf4f...` / `146e74df-c960-4a41-bc0c-6d5b9fa0d660` in
run `37129586003` and restored `d565b562...` /
`e9e473d1-fac5-4594-b62b-7ba68573efeb` in run `37129687283`.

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
