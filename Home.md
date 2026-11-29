# TrackStan

TrackStan V1.6.0 is a lightweight live map of aircraft and significant
vessels with truthful traffic identity, motion, altitude, country, and speed
presentation, plus an optional modeled orbital-object layer; optional search
and static context; private local playback; and an installable application
shell. It combines best-effort provider observations and licensed context
with one persistent MapLibre map, without user accounts or
persistent location tracking. Shared backend state contains operational
quota/retry fences and, when object sharing is enabled, bounded public link
records and aggregate counters, not a vessel-history archive.

**Public application:** <https://trackstan.xyz>

**Application-review and curation follow-up (2026-11-29, #746/#735).** The
twenty accepted #747–#764 remediations and approved curation follow-up are
deployed from application/Worker SHA
`e4fbef103189585c34e19dc98a0179c26240beb5` via checked release PR #771.
[Production receipt](Release-Operations#application-review-and-curation-follow-up-2026-11-29)
records exact validation, all eight post-relay smoke groups, static-byte
identity, relay evidence and rollback versions. The bundled curation reference
is v6/443. The 14:17 and 14:49 observer receipts report v5/449 with the same
snapshot digest but different publication timestamps. Raw bodies and headers
could not be recovered; because the digest includes both snapshot timestamps,
neither publication time is verified and no new 14:17 KV write can be inferred.
The 14:49 receipt reports the e4 coordinator did not attempt curated
publication. Keep #735 open until a normal v6/443 publication and its producer
are verified. The monthly reminder is create-only and does not mutate
membership or fetch provider data. Deployed-zone rules remain uninspected and
native workerd memory safety remains unproven, not completed fixes. Later Wiki
or documentation commits do not change the running application SHA.

**Compact map credits are live (2026-11-24).** Full provider credits stay in
Sources and existing details, not a duplicate banner on the map. The native
basemap control starts collapsed at every size and opens to one unclipped
line. Production `d6ff141` passed real Chrome checks at 320, 390, 853 and
1280 px in both themes, with the same map canvas throughout.
[Production receipt](Release-Operations#compact-map-credits-2026-11-24)
records the exact build, measured geometry and relay release-alignment recovery.

**ADSB.fi aircraft migration and repair acceptance (2026-11-20).** Current
live aircraft now use ADSB.fi through the existing private OCI relay, with
linked personal/non-commercial terms, not ODbL. Legacy ADSB.lol history and
the separate plausible-route service keep their original credits. The checked
release also accepts the light-theme globe-transition washout, missing dark
city-dot sprite, low-perigee pins and bounded smoke-header fixes.
[Production receipt](Release-Operations#adsbfi-migration-and-repair-acceptance-2026-11-20)
records all eight canonical smoke checks passed on `2727758`, while retaining
earlier failed deployments and the unresolved historical relay 504 cause.

**Live trains are live (2026-11-14).** TRAINS is on by default and shows
real-time positions from regional feeds: Fintraffic (Finland),
Entur (Norway), the MBTA (Boston commuter rail) and the MTA Long Island Rail
Road, plus Elron's public train map in Estonia. Elron refreshes once a minute
and is disclosed as unofficial, with no published open-data licence; no
passenger GPS is collected. Selected trains show the train number, line, origin
and departure, destination and arrival, delay and last stop where the source
reports them. Mainline and commuter trains appear, plus freight where a source reports
it. From zoom 9, original 3D trainsets point along the reported or derived
course: Elron FLIRT, VR Pendolino and InterCity, US push-pull and electric
units in operator liveries, otherwise generic train and freight models; a train without a course stays a stronger dot.
Wider overview models now render about 29 x 10 CSS px, versus 24 x 6 before,
and labels appear from zoom 9. Elsewhere
the layer says no live train source covers the view.
[Architecture](Architecture#live-trains),
[sources and attribution](Data-Providers-Licensing-and-Attribution#live-trains),
[acceptance evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#live-trains-acceptance)
and [current production receipt](Release-Operations#fleet-train-models-and-elron-train-details-2026-11-14).

**3D traffic models (#682) are live (2026-11-13).** Eighteen
repository-original aircraft, vessel and orbital silhouettes render through
one persistent WebGL2 custom layer. Altitude-aware placement, mesh-aware
selection and automatic flat-marker fallback preserve the existing map and
provider lifecycles; the GLB is included in the offline shell.
[Model details](3D-Traffic-Models),
[architecture](Architecture#live-3d-traffic-models-682),
[acceptance evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#3d-traffic-models-acceptance-682)
and [production receipt](Release-Operations#3d-traffic-models-at-real-altitude-2026-11-13).

**Reviewed correctness fixes (#603) are live.** History recording survives
retention changes; marine recovery retains retry deadlines, valid report clocks
and authoritative unavailable metadata. Startup camera movement and
browser-owned keys retain their intent, without a saved-data migration or
production feature change.
[Acceptance](Local-Development-and-Testing#correctness-regression-acceptance-603)
and [actual release](Release-Operations#reviewed-correctness-corrections-603)
keep local browser evidence separate from production smoke.

**Menu clarity correction (#594):** menus omit toggle echoes, routine success
and normal-behavior explanations rather than hiding them elsewhere. Controls,
facts, actionable failures and required source/privacy/safety notices remain.
[Accepted evidence](Local-Development-and-Testing#necessary-menu-copy-594)
and [release](Release-Operations#necessary-menu-copy-594) distinguish this
correction from the earlier two-line benchmark.

**Default Relief and direct satellite views (#585/#587) are live.** Relief
starts on, including reload/Reset; off remains session-only. Menus retain
short instructions, errors and required source/privacy credits, not duplicate
explanations. The **Share arrow beside X in View from here** creates a link
that automatically opens the same satellite's valid **current modeled view**,
not the sender's recorded time or look offsets. Auto is required; Flat or
unavailable models keep a truthful fallback.
[Usage](Orbital-Tracking#incoming-satellite-links-563),
[measured acceptance](Local-Development-and-Testing#default-relief-and-direct-view-links-585587)
and [actual release](Release-Operations#default-relief-and-direct-view-links-585587)
retain the source and evidence limits.

**One compact Find (#578):** phone **Find**, desktop **More -> Find**, or
Settings's **Find objects or places** uses the same retained input, without
object-class/scope/method pickers. Results show flag, name/ID, inline
View/Go/Locate and one short source/age label, not expandable metadata
paragraphs. Typing stays local; **Search** explicitly includes compatible
existing sources and static demand. Registry flags are not current location;
ship **Locate** remains explicit. Search never enables ORBITS.
[Using Find](Map-Navigation-Location-and-Themes#one-find-explicit-online-search),
[measured evidence](Local-Development-and-Testing#unified-compact-find-578)
and [actual delivery](Release-Operations#unified-compact-find-578).

**Locate ships outside the view (#574) is live (2026-10-24):** after explicit identity search,
choose a row's **Locate** for its newest original-clock report over24 hours.
The existing map moves once at useful local zoom, keeping query/list/focus.
Missing reports, errors and unsafe framing leave the view and context intact; there
is no invented live marker or global feed. Newer user intent wins.
[Usage](Map-Navigation-Location-and-Themes#scoped-find-not-a-single-global-search),
[bounds/privacy](Data-Providers-Licensing-and-Attribution#explicit-outside-view-lookup),
[measured acceptance](Local-Development-and-Testing#explicit-outside-view-ship-locate-574)
and [actual delivery](Release-Operations#explicit-outside-view-ship-locate-574)
distinguish public release from local fixtures and documentation commits.

**Object sharing and soft Earth context (#563/#570) are live.** The header Share arrow,
incoming session ORBITS activation and valid selection after explicit Return
retain their accepted behavior. Earth shading transitions softly into night
without a drawn boundary. Ordinary startup/saved preferences stay unchanged.
The [soft-shading receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/570)
records that historical application/Worker separately from documentation commits.
The [preceding sharing release/update acceptance](Release-Operations#shared-orbital-entry-and-earth-context-563)
remains historical qualification and rollback evidence.

**Exact-object links (#553) are live (2026-10-24).** Actual protected
Free-account/D1 qualification and enabled exact-main deployment passed;
[#558](https://github.com/vasilyevstan/LiveTrafficStan/issues/558) is resolved.
The application creates a 12-character public aircraft,
vessel or satellite link valid for 24 hours, distinct from Share view. It opens identity and dated,
rounded context; current recipient data may establish normal exact details.
A validated satellite link enables ORBITS for that session unless an explicit
layer choice wins; ordinary startup, saved preferences, filters and Home are
unchanged. No outside identifier lookup or following is added. The Share
arrow is beside X, with Copy/selectable-URL feedback in the existing body.
Counters stay private in the existing Cloudflare D1 console, not
native Web Analytics or public Actions summaries.
[Usage](Map-Navigation-Location-and-Themes#share-this-exact-object-553),
[privacy](Data-Providers-Licensing-and-Attribution#public-object-links-553),
[acceptance](Local-Development-and-Testing#exact-object-sharing-553)
and [actual delivery status](Release-Operations#exact-object-sharing-553)
record actual public links and an ordinary installed update separately from
local fixtures. Independent short-phone expanded
orbital-inspector geometry is #554, related to #540, not fixed by this slice.

**Find static locations with markers off (#526):** explicit Load reuses the
existing validated airport/port assets without enabling the overlays. Go
opens existing static details; phone Back restores Find and X deselects.
There is no selected-only pin, forced board/weather lookup or Home change.
Initial JS grows only 343 compressed bytes / 0.0586%.
[Usage](Map-Navigation-Location-and-Themes#scoped-find-not-a-single-global-search),
[evidence](Local-Development-and-Testing#static-find-without-markers-526)
and [public delivery](Release-Operations#static-find-without-markers-526).

**Visible ordinary map detail (#522):** top-down city/regional maps now show
real land-use areas, rail corridors, earlier Light street names, retained
Dark urban shading and ranked named station/ferry/landmark context where
the existing tiles supply it. No RELIEF switch or tilt is needed. These are
static map names, not live selectable traffic. The same vectors/renderer
are reused; initial JS grows just 683 compressed bytes /0.1168%.
[Usage and bounds](Map-Navigation-Location-and-Themes#ordinary-top-down-detail-522),
[measured evidence](Local-Development-and-Testing#ordinary-top-down-detail-522)
and [delivery receipt](Release-Operations#ordinary-top-down-detail-522)
keep perceptual proof separate from layer installation.

**Relief/building detail (#518, default-on in #585):** Light/Dark automatically distinguish
more land cover and show approximate height-backed buildings at close zoom.
Zoom into a city and tilt to see 3D. **Layers / RELIEF** (More on desktop)
starts on for coarse regional mountain shading; off lasts this session and
reload/Reset restores on. It is not raised
terrain or navigation guidance. No new dependency or renderer is added;
the historical initial release's matched JavaScript grew 0.3202%.
[Try it and understand the limits](Map-Navigation-Location-and-Themes#richer-map-detail-518),
[source/privacy terms](Data-Providers-Licensing-and-Attribution#optional-land-relief-518)
and [actual public release](Release-Operations#lightweight-map-detail-518)
are documented together. Old tabs can use Settings / REFRESH APP.

**Moving 3D orbital view (#514, refined in #529/#549):** Auto-projection **View from
here** preserves the actual modeled eye. Low views start obliquely with a
curved horizon; high views center and fit Earth to the available aspect.
The Earth-facing forward reference now follows horizontal modeled travel
rather than fixed north, retaining your manual look offset as the object moves.
Unavailable direction is explicitly disclosed, not inferred as attitude.
Mouse drag is inverted in this viewer only; touch and arrows keep their
existing directions. **Pause/Play** holds the displayed pose
or resumes current valid time, and **Return** restores the original map and
retains the originating satellite when its owning model remains valid.
New navigation and automatic/error exits do not revive old selection.
A quiet local night tint with a soft, outline-free transition follows displayed
time, including Pause, on wide Earth and View from here. It is approximate
surface context, not spacecraft lighting or optical-visibility prediction.
Reduced motion starts paused. Curated and bounded Starlink objects qualify
independently; Flat is not changed. This adds no renderer, provider, physical
worker or saved state, and is not live telemetry, photography or optical viewing.
Eligible previous-local-area traffic can continue updating at ordinary
cadence, with read-only ground annotations in low views and scoped reports
without tiny glyphs in high Earth-framed views. This is not spacecraft-visible
or global traffic. True-height satellite peers failed the lightweight proof
and remain omitted; building heights are not exaggerated.
[Usage and boundaries](Orbital-Tracking#captured-orbital-view-508)
and [measured acceptance](Local-Development-and-Testing#travel-aligned-earth-facing-view-549)
distinguish local fixtures from actual production evidence.
Enable ORBITS (Layers on phones), select a modeled object, open Details and
choose View from here. Old tabs can use Settings / REFRESH APP; do not clear
preferences or private history.

**Loaded airport-board search (#535):** open airport Details, explicitly
**Load board**, then use **Search loaded flights** for a reported flight
number or an origin/destination airport name/code. It filters only loaded
rows without another request or quota charge; **No matching loaded flights**
does not mean cancelled or nonexistent.
[Usage](Map-Navigation-Location-and-Themes#one-find-explicit-online-search)
and [evidence](Local-Development-and-Testing#local-search-within-a-loaded-board-535).

For a satellite, enter a name, NORAD or COSPAR identifier; try **25544** for
ISS. The local draft stays through explicit **Enable ORBITS** in Layers or
Sources. Search never enables it automatically. A qualified
satellite **Go** moves the map and opens
matching details; phone **Back** restores Find/query/focus. This is not the
separate **View from here** camera. Coverage remains accepted curated records
and the bounded Starlink sample, not every satellite.

Disabled Go explains the actual limitation. COSMOS2619 /NORAD100460 needs
newer source elements, independently tracked in
[#545](https://github.com/vasilyevstan/LiveTrafficStan/issues/545); a new
retrieval label does not bypass the14-day element limit. In-view aircraft/ships
remain selectable; qualified outside-view aircraft retain **Go to last report**.
Ship identity search discards untimed metadata geometry; a row's separate
**Locate** now requests one newest original-clock report over 24 hours.
The camera moves once only when that report and safe framing qualify.
Missing reports and failures preserve the view; no live marker is invented.
For an old tab, use Settings / **REFRESH APP** when offered, or an ordinary
browser reload otherwise; do not clear preferences or private history.
[Usage](Map-Navigation-Location-and-Themes#scoped-find-not-a-single-global-search)
and [measured acceptance](Local-Development-and-Testing#focused-find-and-actionable-satellite-navigation-544).

The initial exact-object sharing release used source
**`479a03b96a3a5a1847c40d781f0325edc60356c8`**, Worker
**`0f7ce603-d149-4476-a8f5-58df3f293f84`**. The
[exact-object release receipt](Release-Operations#exact-object-sharing-553)
distinguishes this runtime from later documentation-only commits and retains
earlier releases as historical/rollback evidence.

**Orbital source restored on 2026-10-17:** Space-Track GP is the production
primary and checked deployment default. Ordinary acquisitions published all
461 curated members and a 512-object sample from 11,150 validated Starlink
rows on both origins. Actual mouse/emulated-touch selection of both owners
passed on desktop and narrow layouts. The existing two-/twelve-hour authority,
hard expiry and one map remain. This is modeled context, not live or complete
constellation coverage. The separate aircraft-relay 504 remains tracked in
[#500](https://github.com/vasilyevstan/LiveTrafficStan/issues/500).
Existing old-client tabs can use ordinary **REFRESH APP**, without deleting
preferences/history or forcing a GP read.

**Local map tools released on 2026-10-16:** canvas-focused **F/Find** and
**C/Center**, a passive approximate center scale and **Settings ->
Measure distance**. Scale/ruler require explicit Flat/top-down safe local
views; the ruler is temporary/session-only, not a route or navigation tool.
Reported squawk accepts only four ASCII octal digits without rewriting old
history. [Usage and limits](Map-Navigation-Location-and-Themes#local-map-tools)
and [measured acceptance](Local-Development-and-Testing#local-map-tools-and-squawk-acceptance-470-473)
retain the exact supported scope and qualified browser evidence.

**Mobile workspace/search released on 2026-10-15:** the phone dock is
**Center, Layers, Find, In view, Settings**. One expanded task/full inspector
keeps selection compact rather than stacking two reading panels. Real
315x517 selected/task union measures 61.24%, with 160px useful body and a
120x120 hit-tested map region. Explicit free ships/aircraft lookup now reaches
beyond the view without pretending those results are live map traffic.
At that historical release ships were identity-only; the later explicit
Locate extension is documented above. Aircraft navigation requires an
original position clock. The historical class/scope UI is superseded by #578
above. [Using Find](Map-Navigation-Location-and-Themes#one-find-explicit-online-search)
explains catalogs, receiver coverage and the free IMO gap.

**Historical orbital recovery verified on 2026-10-14:** the normal scheduled event
published fresh curated data and the bounded 512-record Starlink sample.
Real production markers and exact-NORAD selection passed for both sources.
[#454](https://github.com/vasilyevstan/LiveTrafficStan/issues/454) and
[#457](https://github.com/vasilyevstan/LiveTrafficStan/issues/457) record the
same-producer, single-use reviewed recovery. No replacement or expiry
extension was needed; positions remain modeled, not live/full-constellation.

The historical fullscreen canonical receipt #438/#439 publishes documentation-only main
`529c8726ab40a015a369ec9a55749de0229f0c6b`; exact-main Validation
38144874544 passed. Documentation and Wiki publication do not redeploy the
application; final public verification is recorded on
[#434](https://github.com/vasilyevstan/LiveTrafficStan/issues/434).

The existing <https://livetrafficstan.syntal.workers.dev> address remains
available. Preferences, permissions, installed apps and private history stay
separate for each origin; no automatic migration or redirect is imposed.

The header, browser title and install name are **TrackStan**. The neutral
radar artwork and existing repository/Worker, provider headers, saved-data
namespaces, immutable icon paths and root installed-app identity remain.
Existing tabs use the ordinary **REFRESH APP** action; launcher-label updates
remain browser/OS-controlled.

Browser page magnification now keeps the header, dock, panels and credits
inside the visible viewport without shrinking enlarged text or changing the
map canvas. Compact closed controls ignore accidental page-pinch/Ctrl-wheel;
browser keyboard/menu zoom, open-panel magnification and map gestures remain
available. [Navigation and zoom](Map-Navigation-Location-and-Themes) explains
the distinction and the nondestructive reset-zoom recovery.

![Historical TrackStan Light interface before the five-action mobile workspace](https://github.com/user-attachments/assets/c746e50e-a12a-4241-b4ce-84a5b5a66f2d)

## What V1.6.0 provides

- A primary-only, global/EU Cloudflare Web Analytics bootstrap with
  `spa:false`, opaque result DOM attribution and no custom events, persistent
  visitor IDs or app dashboard. **Fresh collection is verified** after
  authorized manual account setup: one official POST returned 204 and new
  exact-host data appeared after aggregation.
  [#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448) preserves
  the resolved blocker; page views/visits are not unique-person counts.
  See [privacy and metrics](Data-Providers-Licensing-and-Attribution#visitor-analytics).
- **Settings -> Enter fullscreen** uses native browser fullscreen for
  the whole map workspace. A contextual 44px Exit beside Reset north stays
  reachable with panels, HISTORY and captured paths. No CSS imitation or
  saved fullscreen preference; unsupported browsers show an unavailable
  action. See [fullscreen](Map-Navigation-Location-and-Themes#native-workspace-fullscreen).
- A contextual **Reset north** compass recovers bearing without returning
  Home or changing location, zoom, tilt or projection. It preserves HISTORY
  and captured paths; Center still returns to session Home.
  See [orientation recovery](Map-Navigation-Location-and-Themes#reset-north-without-returning-home).
- **DEPTHS** is on by default: subdued water-only model shading at ordinary
  zoom and sparse automatic approximate metre labels close up. More / Layers
  offers the remembered off switch. Sources, different imagery/grid vintages
  and LAT/MSL limitations stay explicit; this is not navigation, tide or
  clearance information. See [water depths](Map-Navigation-Location-and-Themes#modeled-water-depths).
- Object inspectors have a compact fixed identity/action header, a persistent
  corner-attached 44px X and one full-width body scroller. **Show path** sits
  beside the identity, not in a separate tall row. Menu text supports actions,
  facts, meaningful conditions or required source/privacy/safety information.
  Toggle echoes and routine explanations are omitted, not relocated.
  Necessary guidance stays short; full names, failures and required notices
  remain reachable without clipping.
- **Show path** captures a non-live aircraft/ship journey, with separate past
  and remaining colors, observed gaps and explicit estimates. Fit once,
  north-up; Hide/X without movement, or Return to the prior local camera,
  including its original bearing. Ships use
  bounded received history and supported water-network sections, never an
  arbitrary straight shore connector. See [captured journeys](Aircraft-Plausible-Routes#captured-aircraft-and-ship-journeys).
- ADSB.fi aircraft, live up to 250 NM transport / 463 km view, on one
  non-overlapping 20-second scheduler per viewer through the same-origin
  Worker, fixed Workers VPC Service, private Cloudflare Tunnel, and isolated
  OCI relay. The relay shares at most one upstream start per 2 seconds across
  all viewers. Relay admission and provider failures remain
  truthful and affect aircraft only.
- Live Fintraffic Digitraffic vessels initialized by REST and updated through
  one MQTT connection, complemented by AISStream and Open Waters AIS through
  one shared, demand-driven Worker relay. Exact-MMSI fusion keeps the newest
  observed position and compatible attributed metadata, not duplicate hulls.
- Nine distinct map-scale vessel silhouettes for the existing truthful AIS
  presentation classes: generic, cargo, tanker, passenger, fishing, exact
  type-52 tug/service, sailing, pleasure, and high-speed. Sailing and pleasure
  overrides require known length from 8 m and the existing filters. Any
  reported speed includes stopped and unknown-speed yachts; positions become
  stale after two minutes and expire after ten. Supplemental Class B coverage
  remains best effort; missing type or dimensions are not guessed.
  The released palette is maritime blue. Pointed bows, decks, containers,
  tanks, wheelhouses, sails, outriggers and twin hulls make the nine designs
  recognizable at actual map scale. Structural tests and Light/Dark browser
  evidence replace arbitrary outline-difference thresholds.
- Compact upright country flags beside eligible ship hulls, using the existing
  ordinary-MMSI allocation and bundled MIT-licensed artwork. Unknown/special
  identities have no flag; this is not independent current-registry verification.
- Full-canvas traffic scope following settled pan, zoom, rotation, pitch,
  Center, and resize, with a 30 km initial/Home/Center framing and truthful
  100 km eligibility boundary.
- A default-off ORBITS layer with production-primary Space-Track GP and an
  explicit legacy CelesTrak mode. Native curated membership pins the reviewed
  `visual`, `stations`, `weather`, `gnss`, and `science` groups to a dated
  461-ID reference; elements/types refresh independently, while membership
  revisions require review. The retained immutable schema-2 bootstrap
  contains 462 records: 369 payloads, 91 rocket bodies, and 2 debris objects.
  Current safe positions are modeled locally with SGP4. Raw settled zoom
  selects stable `displayOrder` tiers of 192 below zoom 2, 384 from zoom 2
  through below zoom 4, and all matching safe positions from zoom 4, with one
  explicit selected exception. **VIEW** opens the existing Operations More
  disclosure; separate Nearby and complete Catalog views add local exact
  search, type/source-group filters, truthful counts, and 20-row paging without
  another request or camera move. The collapsed summary reports rendered
  in-map objects plus next-90-minute passes, and says **PASSES UPDATING** while
  a compatible prediction is pending. Exact reviewed Hubble and ISS identities
  use larger `HUBBLE` and `ISS` labels in the existing point layer. The layer
  remains explicitly modeled data, not live telemetry or optical visibility.
- Orbital `PAY`, `R/B`, `DEB`, and `UNK` classes use satellite, spent-stage,
  fragment, and unknown-object symbols instead of color-only dots. Exact
  SATCAT type remains the sole classifier; the artwork does not claim the
  exact physical shape of an object.
- Coordinate navigation, explicit-submit Photon named-place search, and
  privacy-safe one-shot browser location.
- White Light and slate Dark surfaces, system typography, consistent cards,
  and solid keyboard focus rings. Auto follows the system preference; all
  themes retain one persistent MapLibre instance.
- Four aircraft silhouettes rendered in five theme-aware altitude colors,
  distinct vessel hulls, and small red dots only for valid reported speeds
  below one knot. Unknown speed is never presented as stopped.
- Fine-pointer hover summaries: callsign/type/registration for aircraft and
  name/flag/AIS destination for vessels. After a 500 ms dwell, aircraft may
  load one exact-ICAO24 provider photo. Vessels prefer reviewed bundled IMO
  images, then use a bounded Open Waters IMO/MMSI lookup. Both paths remain isolated from
  traffic scheduling.
- Selected details with bundled request-free ICAO24 or MMSI country allocation
  and vessel speed in both km/h and knots.
- Eight reviewed bundled vessel images remain first choice. Other reported
  IMO/MMSI identities can load a credited Commons photo through Open Waters;
  provider-number matches and MMSI reassignment are explicitly qualified.
  Images remain historical, not live confirmation of the AIS transmitter.
- Nine exact orbital descriptions cover Hubble, ISS, Terra, Aqua, Midori II,
  ALOS-2, Hitomi, XRISM and ACS3. Hubble/ISS retain reviewed NASA photographs;
  the seven additions are description-only. Starlink has separately labeled
  general service context, not an inferred individual purpose or status.
- Local current-aircraft and vessel search plus typed vessel filters.
- A collapsed **In view** panel below desktop Settings, opened directly from
  the phone dock. Aircraft and Orbits use local search and
  20-row pages, honest individual/exact-NORAD counts and normal selection.
  Ships adds a capped 20-result **Longest / Deepest draught** shortlist from
  the same filtered observations, with reported measurements and explicit
  unknowns. Ranking leaves the map unchanged; its Find action opens ship search.
  The bounded Starlink sample follows ORBITS, which remains opt-in.
- Licensed selected-aircraft metadata, optional OurAirports context, optional
  Natural Earth port context, separate AIR/SEA clustering, and bounded
  NOAA/NWS Aviation Weather Center METAR/SPECI observations.
- Production-enabled AeroDataBox arrivals/departures: enable **More -> Layers
  -> AIRPORTS**, select an airport, then **Load board**. Both directions share
  one six-hour window; loading is explicit, not polling. The free allowance
  is shared across the app, not per visitor. Reported board rows remain
  separate from map aircraft and static OurAirports facts.
- Exact-first marker selection plus a touch-only unique-marker fallback.
- Selected traffic retains its marker, neutral halo, details, trail, and exact
  camera through incremental source updates and theme changes.
- A compact floating card keeps traffic mode, counts, marine coverage
  qualification and freshness visible. **Provider details** reveals independent
  source messages, service names, original contributors and photo credits on
  desktop and mobile. More -> Sources keeps the same provenance accessible;
  the corner uses concise credits without duplicating orbital attribution. Global sources
  do not mean complete worldwide reception or a whole-world traffic viewport.
- Desktop retains Center, Aircraft, Ships, ORBITS, More and Settings in the
  right rail. Phones use Center, Layers, Find, In view and Settings in a
  normally 58px-high dock; Aircraft/Ships/ORBITS switches live in Layers.
  Center is outside menus and returns to session Home without another GPS
  lookup. Browser-granted location supplies one rounded Home; prompt/denied
  preserve the configured fallback. The same Places input/results/privacy
  model appears in mobile Find or desktop Settings; explicit Use location
  stays in Settings. Panels open inward; the desktop
  inspector is opposite. More separates Layers, Find, Context, Orbits and
  Sources; Settings includes Appearance, location, history and preferences.
  A selected object's same mounted body compacts for a task. Details replaces
  that task; Back restores it and its scroll. X actually deselects.
- Mutually exclusive native **More** disclosures, active HISTORY controls and
  urgent recovery outside collapsed content, deterministic focus return, and a
  touchable map strip at both 390x844 and 390x568.
- One vertical scroll owner per open More disclosure. The shared stack follows
  the current visual viewport rather than only the layout viewport, and the
  task selector scrolls away instead of covering the final result. Orbital
  results expand inside Operations rather than creating hidden nested
  scrolling. The duplicate traffic legend remains intentionally omitted.
- Configurable selected trails and default-off private origin-local IndexedDB
  history with bounded retention, playback, scrub, speed, and Return to Live.
  Attributed supplemental marine observations use the same opt-in limits.
  Database version 2 preserves existing rows and prevents incompatible older
  readers from deleting unfamiliar providers; rollback uses the updated
  reader with supplementation disabled.
- Selected live details and mobile playback reserve separate space. Historical
  details temporarily replace the mobile tool rail; closing restores the
  same rail/disclosure state, while playback remains reachable.
- Smooth automatic globe on the same map, with native interpolation to a
  flat local view between map zoom 11 and 12. **Settings -> Appearance ->
  AUTO GLOBE / FLAT** supplies the separate persistent/shared preference.
  Browser magnification is not map zoom; no new toolbar control or renderer
  is added. Unsafe limb/pole footprints pause traffic and leave orbital
  map/crossing counts unavailable rather than inventing global coverage.
- Versioned preferences, including projection, and explicit rounded share links that never
  automatically save Home, search text, selection, or history.
- An installable shell that caches only versioned application files, supports
  explicit updates and two-generation handover, and truthfully distinguishes
  retained HISTORY from unavailable live traffic and uncached basemap tiles.
- A production-enabled selected-aircraft **Plausible route**: no
  hover/HISTORY request, one direct ADSB.lol/VRS standing-data request when a
  new eligible live aircraft is selected, exact normalized callsign
  validation, local geographic plausibility, and a bounded six-hour current-tab
  success cache. Same-flight position updates stay passive. Provider
  `Retry-After` or a bounded local cooldown disables manual retry without
  scheduling one. The compact result is explicitly not a filed flight plan.
- Production-enabled rights-bounded Planespotters aircraft photos through one
  automatic selected-details attempt or 500 ms fine-pointer dwell: exact ICAO24 lookup,
  direct unchanged provider image, visible photographer credit/source link,
  bounded current-tab JSON only, and no proxying or persistence. A matching
  hover result updates already-open selected details without another request.
- A live Cloudflare Workers Free deployment containing the client, Static
  Assets, strict aircraft/weather routes, exact-SHA smoke, and protected
  prior-version rollback/restoration.

## Start locally

```bash
git clone https://github.com/vasilyevstan/LiveTrafficStan.git
cd LiveTrafficStan
npm install
npm run dev
```

Open <http://localhost:5173>. Checked-in defaults require no provider API key.
Vite supplies the local fixed aircraft and weather proxy routes.

## Provider and context summary

| Purpose | Source | Access / rights |
| --- | --- | --- |
| Map | OpenFreeMap, OpenMapTiles, OpenStreetMap | Direct browser access; visible attribution |
| Aircraft | ADSB.fi | Personal non-commercial use with home-page credit (not ODbL); same-origin Worker through private OCI relay |
| Marine | Digitraffic + AISStream + Open Waters AIS | Direct Digitraffic REST/MQTT plus shared same-origin supplementation; CC BY 4.0, documented AISStream service use and Open Waters original-source terms/credits |
| Trains | Fintraffic, Entur, MBTA, MTA LIRR | Direct Fintraffic, Entur and MBTA browser requests plus a fixed same-origin LIRR route; CC BY 4.0, NLOD 2.0, MassDOT license and MTA feed terms with visible credits |
| Place search | Photon / OpenStreetMap | Explicit submitted query; OSM attribution |
| Aircraft metadata | Mictronics aircraft database projection | Pinned ODC-By/DbCL static shards |
| Country allocation | Pinned MID and ICAO24 projections | Bundled Apache-2.0/CC0 lookup; no runtime request |
| Airports | OurAirports | Pinned public-domain large/medium projection |
| Airport arrivals/departures | AeroDataBox RapidAPI Basic | Noncommercial on-demand display; shared free hard allowance, linked attribution, server-held credential, no flight archive |
| Ports | Natural Earth | Pinned public-domain generalized projection |
| METAR/SPECI | NOAA/NWS Aviation Weather Center | Same-origin proxy; generally U.S. public domain unless marked otherwise |
| Modeled orbital objects | Space-Track GP primary; explicit legacy CelesTrak GP/SATCAT | Protected single-owner snapshots; visible source/type attribution and dated membership reference; locally modeled SGP4, not live |
| Orbital context/images | NASA/JAXA mission pages, NASA images, Wikidata CC0; separate Starlink context | Nine official descriptions, one labeled community record and two photographs; exact identity, revision, source and limitations |
| Selected-aircraft plausible route | ADSB.lol / VRS Standing Data | One direct browser request on committed live selection; ADSB.lol ODbL 1.0 and standing data CC0 1.0 |
| Selected-aircraft photos | Planespotters | Direct browser request and unchanged provider-hosted image; enabled in production |
| Selected-vessel photos | Reviewed Commons assets plus Open Waters / Wikimedia Commons | Eight bundled IMO matches, otherwise reported IMO/MMSI lookup; visible per-image source, artist and license |

TrackStan source is Apache-2.0. Distributed derivatives must preserve
applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime and bundled data keep their separate licenses, provenance,
and visible attribution.

## Where to go next

- [Product and V1.6.0 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Orbital Tracking](Orbital-Tracking)
- [Aircraft Plausible Routes](Aircraft-Plausible-Routes)
- [Vessel Reference Photos](Vessel-Reference-Photos)
- [Architecture](Architecture)
- [Infrastructure and Hosting](Infrastructure-and-Hosting)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Release Operations](Release-Operations)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

Current production adds #428's contextual compass through #429/#430.
Its actual installed update and touch/keyboard bearing-only resets are
recorded in [Release Operations](Release-Operations), retaining the failed
immediate relay smoke and later unchanged strict passes. The earlier compact
inspector, real MEGASTAR photo/path, off/manual copy, depth and journey
acceptance remains historical and unchanged. One map, saved/install identity,
provider inputs and the 100 km live-traffic boundary remain; prior rollback
receipts are not overwritten.
Documentation/Wiki publication does not redeploy the running application.

On-demand airport boards (#46) remain enabled. Their #381/#382 activation,
actual compatible disabled rollback, final restoration and real EETN board
acceptance are preserved as historical/rollback evidence, not replaced by
this frontend-only change.

It also rejects malformed numeric coordinate attempts locally
(#297): repeated dots/signs show an input error, make no Photon request and
leave the view usable. Valid coordinates, ordinary named queries and session
Home remain unchanged. The fix was delivered through #377/#378.

It retains reviewed COSMOS 1953 community context (#369) without
a new tracking provider, metadata request or N2YO scrape. The nine official
descriptions and two NASA images remain. It retains the sampled zoom-out hand-off #370,
smooth globe #163 and the separate browser-zoom controls repair #359.
A labelled, read-only last-local aircraft/ship sample fades through wider
zooms without changing the 100 km live-query limit or enabling ORBITS.
[Release Operations](Release-Operations) records the
exact running application/Worker, real installed-app update and production
rendering; earlier receipts below remain historical.

Production also adds dynamic photos, recognizable ships, expanded orbital
context and compact source credits while retaining Digitraffic, AISStream and
Open Waters, normal yacht filtering and vessel country flags. Aircraft markers
now also have small, upright registration-allocation country flags, reusing
the same bundled artwork and selected-detail country text without a request.
See [Release Operations](Release-Operations) for the compatible rollback and
actual rendered-browser evidence; the earlier #174 aircraft repair remains
historical evidence, not a new infrastructure change.
The domain-activation application was `2fffb5a1556f883a014ce88ec8f721e76424671e`
on both origins. Successful deployment
[37417266192](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37417266192)
installed Worker `d4800a30-8303-4180-b591-c744aef9668b` and published
`trackstan.xyz` at `2026-10-06T05:11:53Z`. Both origins passed full smoke;
the new origin also passed trusted HTTPS and native Chrome acceptance with
real vector traffic, marine WebSockets, BALTIC WHALE and PH-BHH photos, and
both orbital catalogs/purpose contexts. One initial aircraft `503` recovered
through the existing lifecycle; continuous provider availability is not claimed.
The owner removed the two parking records, resolving
[#350](https://github.com/vasilyevstan/LiveTrafficStan/issues/350) without
changing credentials or retrying denied DNS access. Earlier partial deployment
and access-failure evidence remains in [Release Operations](Release-Operations).
This is the historical domain receipt, not the source of the later naming
release. TrackStan branding and primary Center are delivered under #354/#355;
the current exact application/Worker receipt is in
[Release Operations](Release-Operations). Later receipt-only commits do not
redeploy the application.

The accepted aircraft-flag release remains historical and rollback evidence:

- aircraft-flag application source:
  [`99baed2d`](https://github.com/vasilyevstan/LiveTrafficStan/commit/99baed2dece100f9066f31fecb215df26e781911);
- protected deployment (full production smoke passed):
  [37386217568](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37386217568);
- aircraft-flag Cloudflare version:
  `aa62b10d-03d6-40d4-bdd2-2cdd2dacaeff`;
- coordinated release:
  [#341](https://github.com/vasilyevstan/LiveTrafficStan/pull/341) implementation
  and [#342](https://github.com/vasilyevstan/LiveTrafficStan/pull/342) release;
- [actual aircraft-flag acceptance](https://github.com/vasilyevstan/LiveTrafficStan/pull/342#issuecomment-6005079795):
  11 real Amsterdam-area aircraft and 11 matching Netherlands/UK flags;
  native selection of G-JZBE / ICAO24 `407181` / EXS75NE shows United Kingdom.
  One canvas, 226 unchanged flag images, no extra flag requests or browser
  errors; local fixtures separately cover Light/Dark, mobile, rotation,
  clustering, stale/stopped/selected state and expiry;
- [actual production evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/333#issuecomment-6001037124):
  real BALTIC WHALE and CS-TJN pictures, Terra/Hubble/unreviewed/Starlink
  context, named sources, complete 390x844/568 touch-accessible images and
  credits, one retained map, and no horizontal overflow;
- that release's compatible rollback: prior imagery application `de9d8603...` /
  `90338910-c837-46a5-9f55-c4eb513dd885`. Its earlier rollback/restoration
  evidence, including the first failed immediate SHA check, remains historical.
  No duplicate rollback drill was added for this render-only flag release;
- map treatment: blue water, forests/parks, warm roads and clearer harbour/
  building footprints in both themes, using the existing vector data.
  Custom/fallback styles, traffic artwork and compact controls are preserved;
  that atlas pass did not add terrain, globe mode or geometric 3D buildings;
- orbital KV/Cron: namespace `59178d55418247c4bab473b52a5dc07d`,
  schedule `17 */2 * * *`;
- immutable schema-2 bootstrap:
  `curated-2026-09-30-v1`, 462 records (`369 PAY`, `91 R/B`, `2 DEB`),
  239,460 bytes, canonical digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`,
  file SHA-256
  `9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`;
- immutable shell-balanced Starlink sample:
  `starlink-shell-balanced-2026-10-02-v1`, 512 records with exact
  `128/128/128/128` inclination-shell quotas, 254,275 bytes, digest
  `56db2f4d7ea342fa8b1e74f4e2f6567d1f6d416caedeefc021eed3d8a04b71c2`;
- retained predecessor:
  `starlink-2026-10-02-v1`, 150 records from the same 11,125 validated
  GP/SATCAT records, digest
  `16233efe565c8f07f079ae4ad321219ae756931679d167fb2a3f2f52bf5a81d4`;
- vessel photos: generation `2026-10-02-v1`, eight exact IMO entries,
  951,872 bundled bytes;
- historical protected rollback/restoration:
  [36998162009](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36998162009)
  to the predecessor and
  [36998245095](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36998245095)
  back to the then-current `main`;
- literal catalog route: default/predecessor requests receive the newest valid
  schema 1, while the exact fixed vendor `Accept` receives schema 2; each
  representation has its own ETag and conditional `304`, responses use
  `Vary: Accept`, the other representation's validator returns `200`, and the
  internal same-refresh publication bundle is never exposed;
- one successful scheduled refresh validates all five fixed source groups,
  derives the exact visual schema-1 member before cross-group winner
  substitution, and publishes both public representations through one final
  write to the schema-2 KV key. The retained v1 KV key and immutable v1/v2
  visual assets remain read-only rollback candidates;
- exact-release Chrome 154 acceptance passed 27/27 checks: zero startup
  catalog requests, one negotiated same-origin request after enable, zero
  browser CelesTrak requests, 450 safe modeled positions shown as 192/384/450
  across the three raw-zoom tiers, all 24 Catalog pages, selected-exception
  NORAD `23802` without camera movement, unavailable-position NORAD `69123`,
  style restoration, 390x844/390x568 reachability and trusted touch, one map,
  one orbital worker, and independent aircraft/marine operation;
- unchanged-tree 512-record performance: search p95 `1.9 ms` desktop /
  `5.6 ms` at 4x CPU, filters `1.5 / 6.8 ms`, position tick `3.1 ms`,
  prediction `478.7 ms`, latest acknowledgement `15.7 ms`, zero tasks over
  50 ms, and a 602.74-second bounded soak.

The shell-balanced candidate passed 128 files / 962 tests and a 4x-CPU
ten-minute combined-worker soak. One physical worker accepted 462 curated plus
512 Starlink records with position p95 `8.2 ms`, prediction p95 `501.2 ms`,
latest-request acknowledgement `8.5 ms`, and only `6,696` bytes post-warmup
post-GC growth. Chrome 154 reached all 26 pages and rows 501-512, proved exact
192/384/512 tiers plus a 193-ID selected exception, retained one canvas and
one physical worker, restored theme/selection state, and passed 390x844 and
390x568 DPR 2 reachability and trusted touch.

Immediate production negotiation selected fresh schema 1 from KV for default,
wildcard, and combined requests while exact schema 2 exposed the immutable
bootstrap. Both representations had independent ETags/`304`,
cross-representation validators returned `200`, `Vary: Accept` was present,
and schema-2 `q=0` exclusion selected schema 1.

The ordinary `2026-10-03T12:17Z` observation window remained on the prior
schema-1 KV generation through `12:28:56Z`. No scheduler call or manual
CelesTrak request was used. The ordinary `14:17Z` event then published one
fresh, aligned 150/512-record KV generation at `14:17:23.055Z`. Full record,
canonical-digest, quota, and ten-case negotiation checks passed; the real
browser preference now receives fresh schema 2.

Exact production Chrome `154.0.8037.95`, without response fixtures, passed
the 512-record, 26-page, 192/384/512-tier, one-map/one-worker lifecycle and
390x844/390x568 touch/reachability checks. At `14:30Z`, views covering Estonia
and Finland showed six Starlinks / 86 next-90-minute passes on desktop and
two / 63 on the narrower mobile canvas. These are modeled observations at
that time and viewport, not guaranteed density or optical visibility.
[Production screenshots and evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/275#issuecomment-5970127249)
state the Chrome-emulation, not physical-device, limitation.

Protected rollback `37129586003` and restoration `37129687283` passed, with
both fresh KV representations retained byte-identically. Those are historical
#275 milestone checks. The separate overall redesign in
[#276](https://github.com/vasilyevstan/LiveTrafficStan/issues/276) subsequently
first shipped through #280-#282, then gained a genuinely different structure
in #288 after the user found the first change too subtle. #291 moved the
buttons right and reduced the bar; the user then explicitly rejected retaining
a full-width bar. #295/#300 restore a very compact floating card and put
navigation in Settings. Impeccable's installed context/distill/craft-floor
guidance and detector informed the refinement, not the original implementation.

Production measured the 280x88 px card in both themes, inset 16 px on desktop
and 12 px on mobile. The 76 px right rail, inward panels, opposite inspector
and 70 px mobile dock remain. Cached navigation, selected final rows,
shortened visual height and HISTORY passed.
[Current production screenshots and evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/300#issuecomment-5974937301)
retain the normal app-update notice and distinguish real traffic from local
fixtures and physical-device testing. The aircraft-only failure was already
present in the predecessor baseline; the existing recovery procedure restored
it, without a permanent #174 fix. The immediate rollback predecessor is
#291's `cd05a38f...` / `89313ed1-b31a-467d-86b5-4cf8d558af9c`, not a later
docs-only commit.

For predecessor release #267, the first eligible ordinary `22:17Z` Cron
published the replacement without a manual scheduler or provider invocation.
The first strictly
post-`22:18Z` observation, requested at `22:19:00.327863Z`, returned
`source=kv` for exact release `bba0bf4f...`: GP retrieval
`22:18:01.730Z`, SATCAT retrieval/publication `22:18:02.211Z`, serve time
`22:19:00.626Z`, population 11,125, sample 150, and digest/weak ETag
`3cd7476fd7d42aed1772a85d4f81c27322c73b088bf58ff217e39454f425f0d7`.

That predecessor's exact production Chrome `154.0.8037.59` follow-up
acceptance retained one
MapLibre canvas and reported `ORBITS · 192 SHOWN · 0 PASSES ≤90M` in the
measured world view. The 454 safe current orbital features contained exactly
two reviewed labels, `HUBBLE` and `ISS`; the browser made one same-origin
catalog request only after enable, zero CelesTrak requests, no theme-change
refetch, and no long task over 50 ms. Initial desktop, desktop Center, and
mobile Center matched the exact 30 km camera fit with zero zoom delta; the
complete canvases remained 71.63 km and 76.34 km from Home, one deterministic
`34 NM` request served all states, and six aircraft rendered.

![Production maritime-blue vessel symbols](https://github.com/user-attachments/assets/68548ff8-3f22-4fa8-931b-edc6106caff4)

![Production orbital world view with ISS and Hubble labels](https://github.com/user-attachments/assets/7856dd36-aca9-4d25-981f-5d75bdfea302)

![Production 30 km Home framing](https://github.com/user-attachments/assets/be5394ed-daa5-4495-b6b4-1030e831f7e2)

The first ordinary atomic publication was retrieved at
`2026-10-01T02:17:32.034Z`. Schema 2 served from `kv` with 462 records
(`369 PAY`, `91 R/B`, `2 DEB`) and digest/ETag identity
`ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`.
Same-refresh schema 1 served from `kv` with 156 records and digest/ETag
identity
`018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`.
Both had their own conditional `304`, distinct ETags, cross-representation
conditional `200`, exact visual-population agreement, `Vary: Accept`, and no
exposed internal envelope. All verifier checks passed at
`2026-10-01T02:25:11.854Z`. The weak ETags were respectively
`W/"ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443"`
and
`W/"018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5"`.
The `00:17` schedule correctly returned `not-due` just before the prior gate
opened at `2026-10-01T00:17:35.578Z`; the ordinary `02:17` schedule published
without manual refresh or browser/on-demand provider work.

The protected rollback/restoration record is:

- protected schema-1 rollback run `36807920596`, activated version
  `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- schema-2 restoration run `36808295755`, restored version
  `83b98933-a609-405e-b07c-3e4f4ded46e8`.

The historical map follow-up could be rolled back byte-exactly to source
`538edd25afa49f62c13e93745b322099f662791d` and recorded version
`83b98933-a609-405e-b07c-3e4f4ded46e8`. Do not use that pre-coordinator
version as the current airport-board fallback; use the compatible disabled
version in [Release Operations](Release-Operations).

The public `X-LiveTrafficStan-Release` header identifies the running
application source. Broader orbital purpose/image coverage remains separately
tracked and must stay exact-identity reviewed; the application does not infer
purpose, mission, operator, or imagery. Physical iOS Safari and Android Chrome
were unavailable for this release evidence and are not claimed. The former
airport-board access dependency in
[#46](https://github.com/vasilyevstan/LiveTrafficStan/issues/46) is resolved;
the bounded feature and current receipt are described above.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
