# Decisions and Known Limitations

## Key decisions

### Wider live aircraft and shared relay capacity (#729/#730/#740)

Without a receiver, ADSB.fi's documented public point endpoint is the
qualified no-key aircraft source. Live aircraft now reach 250 NM transport
and 463 km display (#738/#739), so planes stay live, clickable and moving to
about zoom 6 on a 1260×840 view near 60°N; wider views keep the dated
last-report sample. Ships keep the 100 km Digitraffic bound.

The relay's former single start per 20 seconds let one viewer phase-lock the
only slot, so concurrent viewers saw zero aircraft (#740). The relay now starts
at most one upstream request per 2 seconds (half ADSB.fi's documented rate),
and a browser retries a marked relay-admission `503` once without spending its
20-second cadence. Two concurrent production browsers each received HTTP 200
at 232 NM with 21 live aircraft in view (main `4dd1fb4`).

### Elron community feed and visibility (#710)

The user requested clearer trains and integration unless the project clearly
forbids use. The usable Elron converter preserves operator-map reports;
the earlier passenger-crowdsourcing description was wrong. No clear no-use
statement was found, but a separate feed licence remains unspecified and
must not be invented from software/static-data licences. Source and details
disclose that uncertainty and imperfect trip matching.

Reuse existing train models, bounded GTFS proxy and per-source lifecycle.
Elron alone uses a 60 s cadence and edge reuse; service-day/trip identity
allows course derivation from actual consecutive reports. No schedules, GPS
contributions, internal-map request or guessed train number. Improve train
overview width/size, dot contrast and label zoom without changing other models.
[Canonical decision](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md#elron-community-positions-and-clearer-trains-710)

### Live trains from free regional feeds

No reliable free worldwide train-position feed exists: global aggregators are
commercial, and most operators publish timetables or predictions rather than
positions. The first release uses Fintraffic, Entur, the MBTA and the MTA
LIRR, which publish real-time positions under reusable terms. Paid,
approval-only, schedule-only and display-restricted feeds were deferred.
Fintraffic, Entur and MBTA allow browser CORS without a secret, so they are
direct requests; the MTA protobuf has no CORS and asks for limited fetching,
so a fixed Worker route decodes it and reuses each result for 15 s per edge.
Rail-network rectangles gate polling (one Norway box polled Entur over
Helsinki in acceptance), and a camera-independent per-source scheduler keeps
panning from adding requests. Trains keep flat dots when no course exists,
so orientation is never invented.

### Viewport-scoped train credits (#705)

Historical decision, superseded by #743: full provider credits now remain in
Sources/details, with only a collapsed, one-line basemap control on the map.

After trains shipped, the expanded map credits listed four separate
`Trains: ...` items in every view, even Tallinn where no train feed applied then,
including the long MTA disclaimer. In production that box measured 23-46% of
a phone's visual viewport. The cause was attaching all four credits to the
`traffic-trains` source, so MapLibre listed every one whenever the layer was
visible.

The credit now follows the same evidence as the request: the feeds whose
rail-network rectangles overlap the settled traffic viewport (the predicate
that already gates polling) contribute their exact, unchanged credit strings
as one `Trains:` item, only while TRAINS is on and HISTORY and captured views
are inactive. Selected-train details retain their source's exact credit, and
**Settings → Data credits** still names every feed. The expanded box is capped
at 40% of the visual viewport and
scrolls, and the mobile shell uses 0.72rem text; desktop type is unchanged.
Rejected: shrinking the box with CSS alone, which would keep crediting unused
feeds, and shortening provider licence and disclaimer wording.

### Lightweight moving 3D orbital view (#514)

Upgrade the existing selected orbital view, not a new simulator. Oblique
entry makes the curved Earth legible; selected-only 1Hz propagation through
the incumbent worker plus two-endpoint delayed interpolation provides
normal-speed motion without extrapolation/per-frame SGP4. Pause freezes the
actual displayed pose/time; Play resumes current valid time. Reduced motion
starts paused and geostationary near-stillness remains truthful.

Keep source ownership/clock/expiry, exact raw Return, native input and one
map. 79-degree look/80-degree native headroom fixes the observed upper-limit
failure; every exit restores the previous limit. No engine, scenery, mesh,
dependency, provider, endpoint, physical worker or persistence was added.
The incremental initial-JS weight is 0.2748%, below 1%; phone expanded union
is at most 60.81%, with 44px actions and 120x120 map clearance.
[Measured acceptance](Local-Development-and-Testing#moving-3d-orbital-view-514)
and [public delivery](Release-Operations#moving-3d-orbital-view-2026-10-19)
are separate from the original captured-only receipt below. Do not reopen
the aircraft/ship NO-GO or introduce another optional review/release project.

### Qualified Auto-only captured orbital view (#508)

The orbital proof is independent of the earlier aircraft/ship NO-GO.
Aircraft failed fixed-eye precision across relevant Auto/resize poses; ships
failed usefulness despite valid assumed-height placement. Do not revive them
because orbital heights pass. Requested GPT-6.1 Sol /Claude Opus 5.5 /GPT-5.5
planning informed the implementation; native behavior, not agreement, decides.

Auto qualifies; Flat MEO still displaces the eye, so omit it rather than add
another renderer/eligibility subsystem, silently change projection, clamp
height or invent scenery. Use the existing map/inspector, atomic owner/
snapshot capture, keyed pauses and original expiry-timer ownership. A bounded
public two-render handoff replaces the observed high-altitude initial clamp,
not a per-frame correction loop.

The local result meets the 1% initial-JS gate at 0.7792%, with no dependency,
provider, worker, scheduler or persistence. Corrective phone overlays remain
below 29%, with 120x120 map clearance and 180/195px expanded reading. Truthful
restoration failure and newer navigation precedence are part of acceptance,
not optional polish. These local measurements are not physical-device proof.
[Canonical decision](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md#captured-orbital-views-use-a-qualified-auto-only-subset-508),
[preserved acceptance](Local-Development-and-Testing#captured-orbital-view-508)
and the [separate production receipt](Release-Operations#captured-orbital-view-2026-10-19)
record failed cases, bounded confirmation and actual public availability.

When the requested outcome is a public tryout, a dev merge is implementation
evidence, not delivered availability. Continue the checked release/deployment
and verify the actual public action/update path, or state the real blocker.
Keep technical safeguards and eligible automatic approvals; do not invent
another personal gate or repeat unchanged-source reviews.

### Mobile workspace and qualified outside-view lookup

[#449](https://github.com/vasilyevstan/LiveTrafficStan/issues/449) records the
requested UI specialist/cross-model architecture/source synthesis and measured
baseline: roughly 78% selected overlays, cramped reading space and deficient
targets. The accepted refinement preserves the incumbent Operate identity
and desktop defaults, not an unrelated redesign.

Five phone tasks, one expanded task/full inspector, compact retained
selection and one mounted hidden/inert body avoid duplicate renderers or a
sheet framework. Native peer state and visible focus are authoritative.
Details/Back restores intent/query/scroll; X truly deselects. Full credits
remain behind an initially compact 44px toggle. Measured 315x517 union is
61.24% with 160px useful body and a 120x120 hit-tested map region.

The user's later approved free/public lookup scope supersedes the original
no-remote-search restriction. Reuse received caches/loaded catalogs; explicit
fixed POSTs qualify exact aircraft identifiers and anonymous ship identities,
not global completeness. Ship REST geometry is rejected because `seen` is
metadata, and free exact IMO is unavailable. Aircraft navigation retains
original position time and never synthesizes live traffic/history.
Point/identifier requests share existing persistent private admission;
POST keeps text out of browser resource/analytics URLs. No account, paid
source, scraping, auto-retry, typeahead, persistence or new scheduler.

Native local Clear/scroll/focus and seven production cases pass. Failed
observers remain qualified; actual OS keyboard and physical-phone behavior
are not proved. See [acceptance](Local-Development-and-Testing#mobile-workspace-and-scoped-search-449).

### Analytics proof separates payload, transport and dashboard data

Opaque React DOM/heading IDs retain exact model selection while preventing
public object IDs from appearing in observed Web Vitals selectors. The
manual hosted module is primary-only and `spa:false`, with no-transform
preventing duplicate injection. It is a mutable normal-privilege vendor
script, not aggregate-only transport or a safely SRI-pinned asset.

Local payload/focus proof and a passing deployment are not ingestion proof.
The initial normal headed POSTs received 404 despite positive older totals.
After authorized manual setup, a native POST returned 204 and delayed
exact-host statistics showed one new view/visit. Inspect network extra-info,
correlate status with POST rather than OPTIONS, and keep collector acceptance
separate from received data.
[#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448) preserves
the resolved history; recovery does not establish every internal cause.
Current primary docs and observed parsing explicitly support module scripts;
an inaccurate generated answer does not justify changing accepted source.
Do not repeat unchanged reviews, denied writes or synthetic ingestion attempts.

### Depths are explicitly approximate context

The user approved default-on water shading and automatic close-zoom numbers,
not a click-only query or another mobile dock slot. The full-width 44px
DEPTHS control stays in More / Layers. Preserve the existing interface,
traffic contrast and operational overlays.

Use the published matching color/land-mask pair rather than assume a relief
WMS is transparent. Unmatched vintages produced coastal fringes; real values
come from separate validated grid queries, not image colors. Shading and
numbers disclose their different vintages and LAT/MSL reference. Regional
no-data stays unknown; neither a colored pixel nor a route illustration
establishes safe passage, tide or clearance.

Native acceptance exposed a receiver error that schema tests missed:
store Window.fetch behind a closure when invoking it through a class
property. The sibling bare-function call was already safe and was not
rewritten. Correct measured defects without redesigning unrelated surfaces;
retain observer-only failure qualifications rather than rerunning accepted
work to manufacture a clean receipt.

### Public branding preserves compatibility

TrackStan is the public wordmark, browser title and install name.
`LiveTrafficStan` remains the repository/Worker and compatibility namespace.
Retain root manifest identity, immutable icon URLs/bytes, provider headers,
storage/history/cache keys and the neutral radar artwork; a global rename
would create an unnecessary migration or new installed application.

### Static-first, application-owned models

React and domain code own serializable state; adapters own raw provider
protocols. There is no user database or general backend. Bundled datasets are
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

The compact floating card keeps provider status visible. The same Places
search/results/privacy model is in desktop Settings or phone Find.
Desktop retains its rail; mobile uses Center, Layers, Find, In view and
Settings. Desktop panels open inward and
details occupy the opposite side. Only one native task disclosure opens at
a time. Appearance groups Auto/Light/Dark and Trails inside settings rather
than occupying a permanent mobile row. Search remains mounted, HISTORY stays
outside both disclosures, and one urgent recovery action may be promoted
without duplication.

Center was explicitly promoted out of Settings under #355. It reuses the
existing session-Home callback and native browser permission lifecycle:
no per-click acquisition or continuous tracking. #449 replaces the old six-slot
phone composition without changing desktop defaults or this Home contract.

The overall redesign uses genuinely white Light and slate Dark panels,
restrained borders/shadows, readable text, and strong focus rings rather
than only changing button copy. A smaller status header keeps essential
traffic context visible; Provider details remains accessible on mobile.
Live detail and playback areas do not cover the final orbital result.
Historical selection temporarily replaces the mobile rail and restores it
without losing disclosure state when closed.

The first refresh #282 was too subtle for the requested structural change;
#288 introduced the masthead/rail/dock composition. The next request favored
the buttons but asked for minimalism, right-side controls and a smaller bar.
#291 therefore reduced heights to 56/104/120 px and removed redundant branding
and a decorative notice accent, not functionality. The official installed
Impeccable distill/craft guidance and detector informed this bounded refinement;
the earlier implementation was not created with it. No framework, dependency,
new provider or repeated specialist review was needed.

The user then explicitly rejected retaining any full-width upper bar.
#295/#300 restore a small floating card, rather than counting another height
reduction as completion. The installed Impeccable guidance and executable
were used directly. Moving existing navigation into Settings preserves one
mounted input/model and avoids another bar, disclosure or scheduler.

Operations More separates Layers, Find, Context, Orbits, and Sources into
session-only views while keeping inactive controlled content mounted. Orbits
contains separate Nearby and complete Catalog views without another
disclosure. The combined expanded stack owns 58% of the current visual
viewport, not only the layout viewport. Each open More body is its single
vertical scroll owner, and result lists/pages expand within it rather than
creating hidden nested scrolling. The task selector is deliberately not
sticky, so a short viewport cannot leave the final result present but covered.

The duplicate traffic legend is intentionally omitted. Existing filters,
status text, tooltips, selected details, silhouettes, and non-color labels
retain the same altitude, movement, and vessel-type meaning.

Rendered proof must distinguish font glyphs from vector tiles. A main-target
`.pbf` count or loaded style is insufficient; inspect rendered vector-source
features and the visible basemap, or worker-target tile traffic. Keep prior
successful interaction evidence when correcting only a terminal harness
assertion, and preserve the raw report plus the explicit continuation result.

The initial yacht investigation retained the former moving/from-8-metre rule.
The user subsequently approved correcting the mandatory motion/freshness gates
under #311. Release #316 now shows stopped 16 m pleasure craft SINILIND with
its Estonian flag in actual production. #296 still tracks the separate Class B
source-coverage dependency.
#297 separately tracks a pre-existing repeated-decimal coordinate-token gap;
neither finding was silently folded into the floating-card implementation.

### Traffic state uses bounded shape, altitude color, and a stopped dot

Aircraft shape communicates only a bounded provider-reported family, while
five theme-aware colors communicate altitude bands. Nine vessel hull classes
remain recognizable and source-truthful. The current designs prioritize
pointed hulls, decks and nautical features at actual map size rather than
arbitrary pairwise outline differences. Structural tests and real Light/Dark
rendering preserve that invariant while keeping length, headings and flags.
A small red dot is reserved for a finite
non-negative speed below one knot; unknown speed stays neutral. Selection uses
a neutral halo. This replaces ordinary altitude/state circles that obscured
the marker and mixed unrelated meanings.

Fine-pointer hover summarizes already-loaded fields. Aircraft show
callsign/type/registration fallback; vessels show name/flag/**AIS
destination**, not an inferred complete route. The one deliberate exception is
the production-enabled photo path after a 500 ms dwell: aircraft may make one
exact-ICAO24 provider request, while a vessel uses a reviewed bundled IMO image
or bounded Open Waters IMO/MMSI lookup. Selection also starts one automatic
attempt. Both remain isolated from traffic schedulers and
other enrichment.

The eight reviewed ship photos are not a worldwide photo library. Dynamic
number matching expands best-effort coverage without claiming reviewed hull
identity; MMSI reassignment, historical imagery and per-image rights stay
explicit. Source credits live in Provider details and Sources, with a compact
map corner. Description-only orbital records are useful without substituting
unverified images, and Starlink service context is not an individual mission.

### Reported vessel length controls size only after contour normalization

The nine exact AIS-derived render classes remain classification truth; vessel
dimensions never select a class. To avoid artwork bounds reversing perceived
size, every contour is normalized to a common 56-source-pixel longitudinal
span before the bounded reported-length scale is applied. Valid length uses
`clamp(0.8 + (lengthMeters - 20) / 260, 0.8, 1.6)`; invalid or absent length
uses a neutral 40 m fallback.

Exact AIS types `Sailing vessel` and `Pleasure craft` receive distinct yacht
silhouettes when known length is at least 8 m and existing filters permit them.
Any reported speed includes stopped and unknown speed. Finite non-future
positions become stale after two minutes and expire after ten. Digitraffic's
regional Class A observations are complemented by AISStream and Open Waters.
Supplementation preserves useful reception and functionality rather than
requiring every network to mirror Digitraffic. Class B alone never proves
yacht type/length, and no provider guarantees a specific vessel.

### Country and vessel units are presentation-only enrichment

ICAO24 and ordinary MMSI country allocation comes from validated bundled
tables and adds no runtime request or stored observation field. Vessel speed is
normalized once in metric units and formatted in both km/h and knots in
details. The exact one-knot motion boundary remains `1.852 km/h`.

The same ordinary-MMSI lookup supplies compact map flags, not a new current
registry service. Bundled MIT-licensed `lipis/flag-icons` pixels avoid OS emoji
differences and external image requests. Unknown, special, conflicting and
excluded identifiers remain unflagged. One screen-aligned decorative layer
shares the existing vessel source, visibility, opacity and theme restoration;
the AIS hull, heading, stopped dot, selected halo, picking and provider state
remain unchanged.

### Local discovery does not schedule providers

Aircraft and vessel search and vessel filters operate on current normalized
traffic. Airport and port context are static. None adds provider polling.

Orbital Catalog discovery likewise operates on the complete validated
same-origin snapshot. A maximum 64-character name/NORAD/designator query,
exact type/source-group filters, deterministic exact/prefix/substring ranking,
and 20-row paging are local only. Query text never changes map eligibility;
exact filters may coalesce one latest prediction request but do not fetch,
reset cadence, or recreate aircraft/marine/orbital providers.

### Curated orbital publication keeps old clients fresh atomically

The protected scheduler acquires only the fixed ordered `visual`, `stations`,
`weather`, `gnss`, and `science` GP/SATCAT pairs. It derives an exact public
schema-1 visual snapshot before cross-group winner substitution and the
canonical public schema-2 curated snapshot from the same already-fetched
validated inputs. Both are members of one private publication-version-1
bundle written once to `orbital:catalog:v2:curated-v1`.

The literal `/api/orbits/catalog` route defaults to the newest valid schema 1.
Only the fixed vendor `Accept` receives schema 2. Public representations keep
distinct ETags/conditional `304`s, `Vary: Accept`, and cross-representation
`200`; the internal envelope is never exposed. The retained v1 KV key and
immutable visual/curated assets remain read-only candidates. This preserves
predecessor tabs and rollback assets without a second provider request or
second/non-atomic KV write.

### Orbital density is a local display policy

Every safe current modeled position remains in one persistent GeoJSON source.
The exact raw settled zoom selects the first 192 matching positions below zoom
2, first 384 from zoom 2 through below 4, and all matching positions through
512 at zoom 4 or above, ordered only by schema-2 `displayOrder`. Rounded camera
state remains for sharing/privacy only.

One exact safe selection may remain as a textual selected exception while map
display is available. It does not falsify matching SHOWN/MODELED/IN MAP
counts, and rank-hidden objects cannot be picked. Without a settled raw zoom,
map display is unavailable and no SHOWN claim is made. Search, camera, theme,
style, and ordinary visibility changes do not refetch the catalog.

### Clusters are transient map state

AIR and SEA cluster separately. Cluster IDs never enter application identity,
selection, trails, history, or fallback picking. Interpolation is suspended
while clustering is enabled.

### Observed weather only

METAR/SPECI uses explicit ICAO station IDs from the pinned airport projection.
It is observed terminal weather, not a forecast, radar/chart, route, board, or
airport status. Acquisition has no recurring poller.

### Plausible routes use direct standing data and local truth checks

The route feature is enabled by default. A newly selected eligible live
aircraft starts one credential-free direct ADSB.lol/VRS standing-data request.
Hover, HISTORY, and same-flight position updates remain passive. The response
must have an exact normalized callsign and bounded airport geometry, and the
route must be compatible with the aircraft's current position.
Successful exact-identity results may be reused only in the bounded current-tab
cache. Readable `Retry-After` guidance is honored up to five minutes;
otherwise provider failure applies a 60-second local cooldown. Neither path
schedules an automatic retry, including after the cooldown expires.

The product puts a compact status/result directly below the aircraft heading,
labels **Plausible origin** and **Plausible destination**, and disclaims stale
or wrong data and filed-plan meaning. Manual refresh or retry remains available
when allowed. The removed aviationstack key, Worker route, global attempt
quota, and Durable Object are not restored. #44 is superseded by this narrower
scope.

### Aircraft photos use the direct browser boundary

The checked-in aircraft-photo default remains false, but the protected
production build enables the Planespotters direct-browser/no-proxy contract.
Exact-origin CORS, unchanged provider thumbnail loading, visible credit/source
linking, bounded tab-only JSON, and absence from persistent/cache storage are
verified.

### Vessel photos preserve reviewed matches and add bounded number lookup

The eight reviewed bundled IMO images remain first choice. Other valid
reported IMO/MMSI identities use Open Waters' existing media route and direct
licensed Commons images, not name, class, sister-ship or fuzzy substitution.
Metadata is bounded, cancellable and session-only. Source, artist, license,
historical-image and provider-match/reassignment caveats remain together.
Neither path enters the PWA shell or history.

### Orbital purpose and images use exact current catalog identity

The current orbital manifest has nine official descriptions, one separately
labeled COSMOS 1953 community record, and retains the
Hubble/ISS photographs. Current NORAD ID, CelesTrak name,
international designator, and SATCAT type must all match the reviewed record.
Purpose is paraphrased only from the cited authoritative NASA/JAXA source.
The app never infers mission, operator, stage purpose, or imagery from a name,
orbit, launch family, catalog group, or neighboring record.

Community context uses reviewed Wikidata CC0 structured facts with a pinned
revision and exact NORAD/COSPAR corroboration. It never becomes an official
individual mission or current operational claim. No English description or
photo is invented where the source lacks it. This is a bounded static snapshot,
not per-selection scraping or a new tracking feed. N2YO is a passive reference.

The two NASA photographs are immutable same-origin byte copies with exact
source, policy, dimensions, bytes, hashes, credit, and no-endorsement context.
Selection is the only event allowed to start an image fetch. A session loader
validates exact response status, media type, byte count, and SHA-256 before
creating one shared Blob URL. Tooltips can consume that fulfilled URL but
cannot fetch. Failure remains terminal for the tab, and unreviewed payloads,
rocket bodies, and debris receive an explicit unavailable result rather than a
generic picture.

This enrichment remains display-only selected-object context. It does not
modify the orbital snapshot, SGP4 output, current points, crossings, track,
selection identity, provider health, traffic freshness, camera, history, or
PWA shell.

### Starlink is a separate bounded child, not a full-catalog expansion

The curated catalog contract remains unchanged. The bounded STARLINK channel
follows the default-off ORBITS preference; #386 removes its independent
visibility switch without coupling source failure or clocks. It validates one
complete official GP/SATCAT `starlink` pair,
derives the retained 150-record inclination/RAAN representation and the current
512-record shell/RAAN/common-time-phase representation, and publishes both in
one aligned bundle. Schema 2 has exact 128-record quotas in four reviewed
inclination bands. Both use owner-qualified IDs plus separate sources/layers
while sharing one physical orbital worker. The child has an independent
12-hour coordinator row but no second Cron, browser provider request,
viewport-driven acquisition, fallback group, partial publication, or claim of
whole-constellation coverage.

The In view surface is a collapsed desktop peer below Settings and a mobile
Settings entry, not a seventh dock slot or permanent attribution-covering card.
It reuses local search, 20-row paging, ordinary selection and one outer scroll
owner. Aircraft counts individuals; orbital counts exact current-footprint
NORAD identities with whole-source ownership and shown/total qualifications.
Future passes stay separate. Opening/filtering/paging adds no request or camera
movement. Legacy independent opt-outs are ignored on hydration/valid share
parse and omitted on ordinary saves/new links without resetting other state.

Ships reuses the existing 20-vessel bound for the entire shortlist, with
separate Longest and Deepest draught rankings rather than an invented combined
size score or threshold. The controls occupy the existing search-row space;
More / Find remains the ship search/filter surface, avoiding another control
row on the smallest screens. Full filtered, rankable and listed counts stay
distinct. Missing measurements remain unknown, and a selected ship outside
the shortlist does not force an extra row or change the map population.

### Private relay preserves the Cloudflare failure boundary

Shared Cloudflare Worker egress was not a reliable ADSB.lol transport and
successful provider responses did not expose usable browser CORS. Production
therefore keeps Cloudflare as the public application host and routes only the
validated same-origin aircraft point request through one fixed Workers VPC
Service, private Tunnel, and isolated OCI loopback relay.

The relay has no public hostname or inbound listener, cache, provider
fallback, or address rotation. It enforces one in-flight upstream request and
one start per 20 seconds globally. Missing private configuration, admission
pressure, Tunnel/OCI failure, and provider failure remain explicit
aircraft-only states.

### Airport boards are bounded explicit context

Public Cloudflare deployment, aircraft photos, plausible routes, and the
eight-file exact-IMO vessel-photo slice are proven. Reliable ADSB.lol delivery
through the private relay is also proven. The former airport-board access
dependency #46 was resolved on 2026-10-08 and the on-demand feature is released.

Reuse the existing airport inspector and Worker, with one independent
demand-driven coordinator. Globally reserve the actual free unit/request
allowances and billing countdown before forwarding; canceled/uncertain spend
is not refunded. Complete short-lived results remain in memory and only
quota/reset/retry state persists. Do not add periodic refresh, a flight
archive, general proxy or map-aircraft association.

Source-update time is unavailable, not substituted by retrieval/event time.
Cached window wording must retain the original request anchor. Real bounded
Tallinn aggregates and synthetic exceptional-state fixtures are different
evidence. The airport-only mobile height correction leaves other inspectors
and the existing map/provider lifecycles unchanged.

### Strict edge boundary and rollback

Cloudflare Worker routes are fixed, input validated, response bounded, and not
general forwarders. Deployment requires exact current `main`, protected
credentials, serialized production execution, and post-deploy smoke. Rollback
uses the same protected production lock, exact version/source inputs, and a
required restoration operation. Current smoke feature-detects the checked-out
target: dual schema1/schema2, schema2-only, schema1-only, and orbital-disabled
targets are validated against their own exports and contract without weakening
exact-SHA protection or imposing current negotiation on older releases.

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

- Live trains cover only Finland, Norway, Greater Boston commuter rail and
  the Long Island Rail Road; other regions show a no-coverage note. Entur
  includes participating operators only, and freight appears only when
  reported. Positions are last reports, not predictions, schedules or
  track-snapped geometry. MTA reports can lag. Trains have no trails,
  history, Saved items or share links.
- Public providers offer no application SLA.
- Production is live on Workers Free at
  `https://livetrafficstan.syntal.workers.dev`.
- Aircraft production depends on one no-SLA OCI Always Free relay and private
  Cloudflare Tunnel. Local admission, Tunnel, VPC, OCI, and provider failures
  remain explicit and affect aircraft only; there is no shared-egress fallback.
- Digitraffic is regionally focused and sends one global MQTT stream.
- A view needing more than a 100 km enclosing query pauses live context.
- ORBITS is modeled from the bounded five-group CelesTrak curated snapshot,
  not live telemetry or an optical-visibility, launch, reentry, impact,
  conjunction, or hazard service. The layer starts off and is not a full
  active/debris catalog. Nine exact descriptions include Hubble/ISS; only
  those two have reviewed photographs. Unreviewed records remain explicit.
  Broader purpose/image expansion remains separately reviewed and
  cannot infer from group, name, or orbit.
- STARLINK is a separate bounded sample of a validated official population:
  the current browser representation has 512 shell-balanced records and the
  retained compatibility representation has 150 systematic records. Neither
  is complete constellation coverage, live telemetry, operational status, or
  optical visibility.
- The map now uses native automatic globe interpolation, with Flat available
  separately in Appearance. Limb/pole/sky footprints remain unsafe, the traffic
  100 km limit is unchanged, and unavailable orbital crossing geometry is not
  replaced with a guessed world count. No terrain or 3-D orbital altitude is added.
- Photon sees explicitly submitted search text and normal network metadata.
- Static aircraft metadata may be missing, ambiguous, or older than live data.
- Airports and ports are contextual subsets, not operational truth.
- AWC coverage depends on reporting stations and the pinned airport projection.
- Plausible standing-data routes are production-enabled but are not filed
  plans, schedules, diversions, or operational status.
- Aircraft photos are production-enabled. Vessel photos cover eight reviewed
  exact-IMO hulls in selected details and stable fine-pointer hover only;
  broad vessel and yacht photo coverage is not claimed.
- Airport boards depend on coverage and one shared free allowance, not a
  per-user budget. Missing source-update time, optional clocks and coverage
  remain explicit; there is no automatic refresh or board-to-aircraft match.
- Private history is device/origin-local only; there is no export, account,
  cloud backup, synchronization, or shared history.
- Offline startup has no external basemap and never presents cached live
  provider output as current.
- Share links are explicit snapshots, not continuously synchronized sessions.
- The main MapLibre bundle is intentionally substantial; MQTT is split.
- Production acceptance used real Chrome 154 with DPR, touch,
  visual-viewport, and CPU emulation. Physical iOS Safari and Android Chrome
  were unavailable and are not claimed as passed.

## Change policy

Provider, deployment, map, and enrichment changes must preserve:

- full-canvas truthfulness and provider-safe cadence;
- legal access, immutable source decisions, and visible attribution;
- honest unknown values and timestamps;
- independent optional/live-provider failures;
- one-shot location privacy and explicit search disclosure;
- one persistent MapLibre lifecycle;
- complete property retention across incremental source updates;
- truthful shape/altitude/motion separation and request-bounded, exact-identity
  photo hover;
- request-free country allocation and presentation-only dual vessel speed;
- exact-first input handling and transient cluster identity;
- compact task ownership, deterministic focus return, and reachable urgent/
  HISTORY actions;
- a genuinely touchable map at supported mobile sizes;
- fixed five-group orbital acquisition that receives no browser camera, Home,
  geolocation, selection, search, filter, or theme state;
- literal same-route schema compatibility, one atomic dual-representation
  publication write, retained rollback candidates, and target-aware smoke;
- complete local discovery, raw settled zoom tiers, truthful same-revision
  counts, selected-exception wording, and one persistent orbital source;
- orbital models, selection, track, status, and time kept outside traffic
  observations, trails, freshness, clusters, history, metadata, and photos;
- exact-NORAD orbital enrichment kept request-free until selection, bounded to
  reviewed immutable same-origin bytes, and unavailable rather than inferred
  whenever identity, rights, or validation does not match;
- bounded resource use and no exposed secrets.

Canonical detail:
[docs/decisions.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md).
