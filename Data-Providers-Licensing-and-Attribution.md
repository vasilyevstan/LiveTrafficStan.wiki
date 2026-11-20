# Data Providers, Licensing, and Attribution

TrackStan separates application source licensing from provider and
dataset rights. Apache-2.0 covers application source; runtime and distributed
data retain their own terms and attribution.

## Current aircraft provider: ADSB.fi (2026-11-20)

Live aircraft and explicit aircraft identity lookups use ADSB.fi through the
existing private OCI relay. The fixed upstream is
`https://opendata.adsb.fi/api`, with canonical v3 point and v2 exact
hex/registration/callsign paths. The browser's app-owned route and normalized
model stay unchanged. There is no direct Worker/browser fallback.

[Official API and terms](https://github.com/adsbfi/opendata) allow personal,
non-commercial use only, require linked [adsb.fi](https://adsb.fi/) credit,
prohibit licensing/selling/renting/leasing the data/service, and provide it
as-is with possible suspension. It is not ODbL. Public rate is one request per
second; the relay retains stricter 20-second aggregate starts, one in flight,
persisted backoff and unchanged deadline/body/status/Retry-After guards.

The existing personal, explicit-opt-in, origin-local playback uses an
ADSB.fi-specific rights decision. No export, account, operator-side history
archive, new sharing field or commercial use is added. Legacy ADSB.lol rows
retain their ODbL decision and credit; selected-aircraft ADSB.lol/VRS plausible
routes remain a distinct source. Existing public object links keep their
actual original provider, not a relabeled source. Database reader version 3
preserves rows, consent and epoch while fencing destructive older readers.

This supersedes old live-aircraft ADSB.lol wording elsewhere in the Wiki,
not historical release evidence or separate route credits.
[Canonical source and rights](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#live-aircraft-adsbfi-2026-11-19-decision)
and [provider decision](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/aircraft-provider-evaluation.md)
retain evidence limits. The documented ADSB.lol quota/cadence mismatch is
plausible, not proof of its observed 429 cause; migration is mitigation,
not a diagnosis of historical 504s.

## Public object links (#553)

Share object is explicit public publication through the existing Worker and
one bounded D1 database, distinct from fragment-only Share view or private
local history. Anyone holding the link may open it for 24 hours. A random token
is not authentication, encryption or a secrecy promise.

Store only exact public kind/identity, bounded label/corroboration/source,
optional three-decimal object position and its actual observation/model time,
optional concrete visible Light/Dark mode, and server creation/expiry.
Orbital provenance retains exact type/owner and
snapshot digest/retrieval/epoch, never elements. No sender Home, camera,
other preferences, search text/message, photo/enrichment, raw response, trail or
private history is included. Validation does not certify sender-supplied
information as current/provider-verified.

The captured viewer's Share adds an optional orbital `from-here`
intent to that same version-1 context and can retain the visible theme.
It publishes no look offsets or replay
clock. The recipient uses its own valid current exact-owner model; 24-hour
link validity does not extend element/clock/hard-expiry rules. Storage,
retention, quotas, aggregate dimensions and source rights are unchanged.

Share view remains a fragment-only camera link with effective Light/Dark.
Received themes are visit-only. Pale-blue default-Light sky and category-specific
Find framing introduce no provider, lookup, persistence or rights expansion;
existing basemap/provider attribution remains visible.

Source credits and rights stay with ADSB.lol, Fintraffic Digitraffic and
applicable AISStream/Open Waters contributors, or the actual Space-Track.org /
USSPACECOM or CelesTrak source. Modeled-not-live/not-optical remains explicit.
No outside identifier lookup is added. A validated satellite link enables
the existing ORBITS channels for that session unless explicit layer choice
wins, without changing ordinary startup or saved preferences. Normal cache-only
curated/bounded-Starlink reads are not direct GP acquisition or arbitrary
satellite discovery.

The quiet Earth day/night overlay is locally calculated from displayed time.
Its soft transition is a 512x512 shade image generated in memory, not a
download from an imagery service. It adds no solar-data provider, request or
persistence and is not physical twilight, satellite
lighting, eclipse or optical-visibility prediction. Existing basemap and
orbital attribution remain required.

Root handoff strips the token before analytics; fixed same-origin POSTs omit
credentials/referrer and remain outside HTTP/shell caches. Application logs
omit tokens/identities/positions; hosting infrastructure still necessarily
processes the requests and may retain operational metadata.

Validity is 24 hours regardless of deletion timing. Bounded cleanup removes
expired active links; 30 UTC days of kind/identifier aggregate counters exclude
tokens/positions/visitor metadata. Vendor backups are separate: D1 Free
Time Travel is 7 days, not the 30-day Paid limit or instantaneous erasure.
Private fixed queries use the existing authenticated D1 console. Public
Actions publishes setup checks/synthetic measurements only, not account
usage/sharing statistics. Native Web Analytics cannot count custom sharing
events. Created is not sent; resolved is not a person or rendered selection.
[Canonical publication/retention](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#public-object-links)
and [private query instructions](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#exact-object-sharing-operations)
include provider/identifier-reassignment and cost caveats.

## Ordinary vector city detail (#522)

Real land-use areas, rail corridors, earlier street names and ranked named
station/ferry/civic context reuse existing OpenFreeMap/OpenMapTiles/
OpenStreetMap vectors and attribution. These are static map labels, not
live observations, application search results or independently selectable
objects. Actual tile content/rank and native collisions limit availability.

No provider, API key, lookup, imagery or persisted location is added.
Existing hosted fonts may fetch another glyph range: about 24 kB in two
matched Light cases, with no new geographic tile URLs. Ordinary map
requests are not zero-network or an offline-coverage guarantee.
[Measured bounds](Local-Development-and-Testing#ordinary-top-down-detail-522)
and [canonical rights](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#existing-vector-map-detail)
retain the source/privacy distinction.

## Optional land relief (#518)

Five land-cover distinctions and approximate close-zoom building heights
reuse OpenFreeMap/OpenMapTiles/OpenStreetMap vectors and their attribution.
Height can derive from reported levels; it is not surveyed building geometry.
Unknown/default heights and invalid/hidden parts are omitted, not invented.

Default-on **RELIEF** uses the public keyless Mapzen Terrain Tiles
[Terrarium dataset](https://registry.opendata.aws/terrain-tiles/), using
`https://s3.amazonaws.com/elevation-tiles-prod/terrarium/{z}/{x}/{y}.png`.
Only coarse source zooms through 7 are used for native hillshade at zoom 4
to below 14. The underlying merge was built in 2016/2017, with mixed source
age, resolution, interpolation and known issues; no current-survey guarantee.
It is shading, not physical terrain, bathymetry, clearance or navigation.

Mapzen and the [full contributor/license notices](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)
remain linked. The composite is not blanket CC0, public domain or
Apache-2.0; constituent rights retain their own terms. The
[source/resolution record](https://github.com/tilezen/joerd/blob/master/docs/data-sources.md)
and [canonical detailed rights](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#optional-land-relief-mapzen-terrain-tiles)
are part of the disclosure.

Relief starts on, including reload/Reset, and has no persistent preference;
off lasts this session. This default intentionally reveals supported requested
tile areas to that service under ordinary browser
network metadata; there is no provider-retention assurance. No account,
credential, personal header, extra geolocation, backend proxy or shell-SW
tile archive is added. CSP allows exactly the dataset-scoped connect path,
not wildcard AWS. Source errors stay local; existing operational providers,
their timing and attribution remain independent.

## Captured orbital illustration (#508)

View from here copies one exactly owner-qualified
accepted snapshot; its selected eye advances at normal modeled speed with
no GP/SATCAT/catalog/image/mission/terrain
or optical lookup. Exact reported type, element/retrieval/model time, source
digest, Space-Track.org /USSPACECOM or legacy CelesTrak credit and applicable
membership-reference credit remain. OpenFreeMap/OpenMapTiles/OpenStreetMap
attribution stays visible. No source right or accuracy guarantee is added.

SGP4 geodetic height on the native spherical Earth is approximate, not
spacecraft attitude, live telemetry, imagery, optical visibility or clearance.
Starlink remains the existing bounded sample. Captures never enter traffic,
freshness, trails, metadata/photos or recorded history.
Only the selected object propagates at the existing 1Hz cadence in the
existing worker. Interpolation does not create observations or extrapolate;
Pause shows the actual held model time, and Play uses the current valid model.
Source clocks and hard expiry keep running. Geostationary near-stillness is
not a missing feed. Reduced motion starts paused.
There is no persistence, share representation or custom analytics event.
Ordinary incumbent map tiles can still disclose the displayed area; existing
page analytics retain their documented trust boundary.

The #529 framing refinement uses the same native map/atlas, not imagery or
spacecraft optics. It adds no source right, physical-height exaggeration
or peer-satellite rendering. In an already eligible pre-entry local area,
normal aircraft attempts may continue at 20-second cadence (up to three per
minute before backoff), alongside the existing Digitraffic MQTT and enabled
supplemental reception. Existing source attribution, independent failure,
quota/retry/deadline and privacy rules remain; there is no extra connection,
forced poll, wider/global request or spacecraft-visible coverage claim.

Low-view symbols are bounded read-only observed ground annotations; even
aircraft are not true-altitude space objects. High views omit these glyphs.
Previous-area reports retain their real clocks and ordinary expiry, separate
from modeled eye time. Ineligible entry cannot revive older coverage.
Only genuine received observations can follow existing recording consent;
captured/interpolated model poses never enter traffic/history. In View and
optional selection/hover lookups stay suppressed without changing saved layers.
No account, credentials, acquisition cadence, backend publication or licensing
changes. [Canonical source/privacy contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#captured-orbital-map-illustrations-508),
[usage](Orbital-Tracking#captured-orbital-view-508) and the separate
[production receipt](Release-Operations#orbital-view-refinements-529)
retain those boundaries.

## Explicit outside-view lookup

Aircraft lookup uses ADSB.lol's exact hex, registration or callsign routes,
not an arbitrary name directory or broader live viewport. Point and identifier
work share the established stable private egress/authentication, one global
in-flight/start-per-20s admission and persistent Retry-After. Qualified
positions use original `now - seen_pos*1000`; ordinary receipt/seen time
cannot substitute for missing position age.

Ships use anonymous Open Waters REST name/MMSI-prefix search (at least two
characters, at most 50 matches) or exact MMSI. This is a separate free/public
use, not another connection using the protected live token. Exact IMO is not
available anonymously. Full upstream/root contributor credits remain visible;
neither service access nor its code license is a blanket CC0/Apache data grant.
REST `seen` can advance on static messages, so identity geometry is discarded.
The separate explicit **Locate** operation uses the fixed exact-MMSI track
route with `interval=0&limit=1`, over a bounded 24-hour window, to obtain at
most one aligned original-clock report. A dated report is not live reception.
No position polling, pagination, imported history or remote-result cache is
added. Complete root/contributor credits accompany the report; missing
coverage and malformed/HTTP failures remain distinct.

The browser explicitly POSTs only bounded `{by,q}` to fixed same-origin
`/api/find/aircraft` or `/api/find/ships`. Search text/identity is absent from
browser resource URLs and observed analytics URL attribution, not hidden from
the chosen provider: the server makes the documented fixed upstream GET.
No credentials/referrer, forwarded personal headers, query-bearing logs,
typing requests, automatic fallback, persistent queries, remote-result cache
or location bias. Existing Photon place search separately discloses text in
its URL. Lookup errors do not change live-provider freshness or health.

Remote identities/coordinates never become traffic, counts, trails or private
history. Ship Locate and qualified aircraft Go to last report commit explicit navigation;
ordinary reception independently establishes any live selection. Static
catalog and modeled orbital context retain their own clocks/rights.
See [canonical source contracts](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md)
and [scopes](Map-Navigation-Location-and-Themes#scoped-find-not-a-single-global-search).

## Visitor analytics

The official Cloudflare Web Analytics module is installed on trackstan.xyz
only, globally including EU visitors; the backup remains unmeasured.
`spa:false` counts document loads/performance, not map/menu/search actions.
Cloudflare describes cookie-free, non-fingerprint measurement; the transmitted
data are **per-page RUM**, including a page ID, timings/vitals, browser/device
context and normal network metadata, not only aggregate counters.
Opaque React result/heading IDs prevent selected-object identities appearing
in observed INP selectors; models and selection retain exact IDs.

The mutable hosted script has normal page-script privilege. There is no
immutable SRI claim, vendor copy, collector patch/proxy, persistent visitor
ID, custom event or session replay. Script-load failures receive a sanitized
app warning; collector failures may produce native/vendor diagnostics and
are not retried or suppressed. Analytics is independent from map/providers.

Use account Web Analytics -> trackstan.xyz for page views/visits, referrers,
countries, browsers/devices and performance. Visits are not unique people.
Dashboard history is six months; unsampled received data seven days, older
aggregation around 10%, with adaptive sampling and blockers undercounting.
The public token does not authorize account/dashboard access.

After authorized manual setup on 2026-10-13, the same-token native official
POST returned 204; a complete zero result was followed by **one view / one
visit, sample interval 1**, in the documented exact-host window. The account
now reports `autoInstall:false`.
[#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448) preserves
the resolved rejection and received-data evidence, not a unique-person count.
Full vendor-trust,
collection, source and retention references are in
[canonical privacy guidance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#visitor-analytics).

## Runtime providers

| Purpose | Source | Boundary and attribution |
| --- | --- | --- |
| Basemap | OpenFreeMap / OpenMapTiles / OpenStreetMap | Direct browser access; MapLibre attribution control remains visible |
| Aircraft | ADSB.lol | ODbL 1.0; fixed same-origin Worker through private OCI relay; source attribution in UI |
| Explicit aircraft lookup | ADSB.lol | Fixed POST boundary, exact identifiers, shared private admission, original position clock; separate discovery result |
| Explicit ship lookup | Open Waters AIS | Anonymous name/MMSI prefix or exact MMSI identities; separate explicit newest original-clock report, full credits, no free exact IMO or untimed REST navigation |
| Marine | Fintraffic Digitraffic | CC BY 4.0; direct REST and MQTT; source attribution in UI |
| Supplemental marine | AISStream | Private server-side API key; documented service use, not a blanket MIT data license; source attribution in UI |
| Supplemental marine | Open Waters AIS | Private server-side personal token; normalized native stream and REST metadata; original-source licenses and credits retained |
| Trains | Fintraffic, Entur, MBTA, MTA LIRR | Direct Fintraffic, Entur and MBTA browser requests and a fixed same-origin LIRR Worker route; CC BY 4.0, NLOD 2.0, MassDOT license and MTA feed terms; credits in the map, Settings and details |
| Captured ship history / coded voyage | Open Waters AIS / Digitraffic Portnet | Explicit anonymous bounded browser GETs; original root credits and Digitraffic CC BY 4.0; session-only |
| Shipping-network illustration | Searoute / Eurostat / ORNL; Natural Earth land exclusion | On-demand pinned source-form graph; MPL/provenance notices remain separate from Apache application code |
| Modeled water depths | EMODnet World Base Layer / EMODnet DTM / GEBCO | Default-on direct anonymous tile/value requests; source/vintage/metres/datum and non-navigation caveats |
| Place search | Photon / OpenStreetMap | Only explicit submitted text; result/source attribution shown |
| Aviation observations | NOAA/NWS Aviation Weather Center | Fixed same-origin route; observation source/time/age shown |
| Modeled orbital objects | Space-Track GP primary; explicit legacy CelesTrak GP/SATCAT | Single protected scheduled owner; visible source/type attribution; dated curated reference and bounded Starlink sample; locally modeled, not live |
| Orbital context and images | NASA/JAXA mission pages, NASA images, Wikidata CC0 | Nine official descriptions, one separate community record and two photographs; source/revision/review dates and rights remain explicit |
| Starlink service context | Official Starlink site | Separately labeled general internet-service description, not an individual mission/status inference |
| Selected-aircraft plausible route | ADSB.lol / VRS Standing Data | One direct browser request on committed live selection; ADSB.lol ODbL 1.0 and standing data CC0 1.0 |
| Selected-aircraft photos | Planespotters Photo API | Direct browser request and unchanged provider-hosted image; enabled in production |
| Dynamic vessel photos | Open Waters / Wikimedia Commons | Fixed same-origin metadata route; direct anonymous Commons image; reported IMO/MMSI match and per-image artist/file/license |
| Traffic model geometry | Repository-original Blender-built GLB | Apache-2.0 application asset; same-origin and included in the offline shell; no external model provider |

## Repository-original traffic models (#682)

Aircraft, vessel, train and orbital geometry is original application artwork under
the repository's Apache-2.0 source license. It is not downloaded from a model
provider and does not alter provider data, classification, source attribution
or observation clocks. The single GLB is delivered from the application's
same origin and included in the offline shell. Its Blender builder, model
contract and acceptance evidence are linked from
[3D Traffic Models](3D-Traffic-Models) and the
[canonical licensing record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#3d-traffic-models-682).

V1.6 retains ADSB.lol after dated comparison with Airplanes.live and OpenSky.
The current marine decision combines Digitraffic, AISStream and Open Waters.
It supersedes the earlier Digitraffic-only evaluation: regional reception is
retained while complementary networks broaden eligible local views. Empty
output is not a statement that no vessels exist or that all networks cover
the region.

ADSB.lol returned HTTP `429` to Cloudflare's shared Worker egress even when the
same bounded request succeeded from a stable OCI IPv6 identity. Production now
keeps the public Worker boundary but routes only validated aircraft point
and exact identifier requests through a fixed Workers VPC Service, private Tunnel, and isolated OCI
relay. No spoofed client identity, public relay, shared live cache, or
unlicensed provider swap is used.

The relay keeps one global in-flight request and one upstream start per 20
seconds, preserves provider `Retry-After`, and stores only admission state.
A relay-local `503 Retry-After` means the request did not reach ADSB.lol; the
existing aircraft scheduler waits without reporting an empty sky.

Digitraffic publishes Class A AIS only. LiveTrafficStan recognizes exact
`Sailing vessel` and `Pleasure craft` types as yachts and gives them distinct
silhouettes when known length is at least 8 m and the existing filters allow
them. Any reported speed includes stopped and unknown-speed yachts. Finite
non-future positions become stale after two minutes and expire after ten;
invalid reports stay excluded. Class B supplementation does not itself
establish yacht type, length or reception of a particular boat.

## Live trains

No reliable free worldwide train-position feed exists. Trains therefore use
four free regional feeds that publish real-time positions under reusable
terms, plus Elron's own public train map, which publishes no open-data
licence and is disclosed as unofficial. Other regions show a no-coverage note instead
of inferred positions.

| Source | Terms | Credit and handling |
| --- | --- | --- |
| [Fintraffic / Digitraffic](https://www.digitraffic.fi/en/railway-traffic/) | CC BY 4.0 | `Source: Fintraffic / digitraffic.fi, license CC 4.0 BY`; `Digitraffic-User` identifies the application |
| [Entur](https://developer.entur.org/pages-real-time-vehicle/) | NLOD 2.0 | `Contains data from Entur, made available under NLOD 2.0`; `ET-Client-Name` identifies the application; participating operators only |
| [MBTA](https://www.mbta.com/developers/v3-api) | MassDOT Developers License Agreement | `Data provided by MassDOT/MBTA; not endorsed by MassDOT or MBTA`; keyless |
| [MTA Long Island Rail Road](https://api.mta.info/#/lirrFeeds) | MTA data feed terms | `Data from the MTA, redistributed by LiveTrafficStan; not endorsed by the MTA. Reports may lag and may be incomplete.` |
| [Elron (AS Eesti Liinirongid) public train map](https://elron.ee/) | [Elron terms of use](https://elron.ee/en/kasutustingimused); no published open-data licence | `Train positions and schedules from the public Elron (AS Eesti Liinirongid) train map; not an official API and not endorsed by Elron.` |

The map's compact credits carry one `Trains:` item with the exact credit of
only the feeds whose rail-network rectangles overlap the settled view. It
appears only while TRAINS is on and HISTORY and captured views are inactive,
so a view with no train coverage shows no train credit. Each
selected train's details show its own source's exact credit, and **Settings →
Data credits** names and links all five feeds. Application identifiers are
`livetrafficstan-trackstan` and Elron's versioned TrackStan User-Agent: no
API key, account, coordinates, location or search text.

Fintraffic, Entur and MBTA are direct browser requests with credentials,
referrer and cache omitted, so those providers see the visitor's IP address
and user agent. A source is contacted only while TRAINS is on and the view
overlaps its rail-network rectangles, at most every 15 seconds (Elron 60 s). The MTA
protobuf is fetched by the Worker at `GET /api/trains/lirr`, decoded with
bounded limits and returned as JSON. Each edge reuses a successful result
for 15 seconds; the Worker forwards no browser headers and stores nothing
else.

Since #713 the Worker reads `https://elron.ee/map_data.json`, the JSON behind
Elron's own public train map, at the fixed same-origin `GET /api/trains/elron`
route. Elron's `robots.txt` does not disallow that path, and its terms of use
are passenger and ticketing terms with no prohibition on reading the map. No
licence grant is presumed: the disclosure keeps "no published open-data
licence", "not an official API" and "not endorsed by Elron". The Worker sends
one identified request per edge per minute at most, forwards no browser
headers, coordinates or credentials, and returns only bounded, validated fields:
train number, route, rounded position, heading, speed, delay, last stop and
Tallinn departure/arrival times converted to UTC. Origin and destination are
split only from an unambiguous `A - B` route. No photo, timetable, rider GPS
or other Elron page is fetched. Per-edge reuse is not a global
one-request-per-minute guarantee. The earlier Transitous community conversion
(#710) is retained only as
[historical provenance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#elron-provenance-and-exact-policy-scope-710).

Positions are last reports, not predictions, schedules or track-snapped
geometry. Freight appears only when a source reports it. Trains are not
written to history, Saved activity or share links. See the
[canonical licensing record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#trains-fintraffic-entur-mbta-mta-lirr-and-elron).

## Modeled water-depth sources

The matching `tiles.emodnet-bathymetry.eu/2020/baselayer` and
`baselayer_land` Web Mercator products form World Base Layer v1. Actual land
alpha is subtracted from the matching color tile. Its European data are
EMODnet 2018 (about 100m), elsewhere GEBCO 2019 (about 500m); `2020` is the
product release, not survey freshness. Opaque relief WMS images and an
unmatched newer GEBCO/older mask were rejected.

Numbers come from real single-value GetFeatureInfo queries, not shading colors.
`ows.emodnet-bathymetry.eu/wms`, `emodnet:mean`, supplies the documented
DTM2024 regional model in metres relative to LAT. Global
`wms.gebco.net/mapserv`, `GEBCO_LATEST_2`, uses nominal MSL with coastal-source
datum exceptions (`MSL*`); LATEST is mutable, observed as 2026 during source
research. The numeric and image vintages are deliberately different.
Missing, empty, land, null or NaN values are not zero-metre soundings.

EMODnet retains a one-pixel virtual image. GEBCO uses its 3x3 virtual image's
center pixel at the same one-cell geographic bounds, returning one feature.
Actual western-ocean acceptance exposed empty results from GEBCO's 1x1
request despite a valid cell; the center-pixel control returned -854. Its
exact complete `Search returned no results.` text is valid no-data, while
extra/truncated text remains invalid. No longitude workaround, extra request,
larger cell extent or changed lifecycle bound was introduced.

EMODnet harmonized-DTM documentation provides unrestricted availability;
the actual EU catalogue records carry public access and the EC reuse notice.
That is distinct from rights/access to original contributing surveys.
GEBCO's primary grid page states public domain, not CC BY 4.0. Preserve
requested attribution, source notices, no-warranty and non-navigation terms;
Apache-2.0 applies to application code, not every source dataset.

Default-on requests reveal the requested map area, which can coincide with
Home. Fixed origins, omitted credentials/referrer, rejected redirects and
bounded tab-only caches do not imply provider-retention guarantees. No
sample coordinates, grids or model values enter application history or
shell/backend caches. These models establish no tide, under-keel clearance,
safe route or navigable channel.

The [canonical source/rights record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md)
links the primary EMODnet catalogue/DTM/World Base Layer records and GEBCO
product terms, including the exact source-proof qualifications.

## Captured journey sources

History uses `https://ais.openwaters.io/v1/vessels/{mmsi}/track`, ending at
the captured report clock, with aligned RFC3339 observation times, documented
gap indexes, truncation and root attribution validated. It is a bounded
on-demand history view, not a second live stream or a device-history import.
Portnet uses exact MMSI/compatible IMO and actual unambiguous recent event
clocks; current coded coordinates can come only from the exact referenced
port/area. Regional absence does not mean no voyage, and old or future port
calls do not establish a current departure.

The graph is pinned to `johnx25bd/searoute`
`4fc696c55c4c31bdc4c8286ba76e3261d7bc5a0e`. Original and modified source-form
GeoJSON, full MPL-2.0 and Eurostat/EUPL/ORNL provenance notices are co-located.
GeoCommons public download/view access was verified, but no separate formal
data-license instrument was found; no blanket public-domain claim is made.
Pinned public-domain Natural Earth 1:10m land v5.1.2 excludes 821 known
land-crossing/inland edges, retaining 6,825 in the 467,117-byte runtime graph.
The deterministic offline filter adds no bridges or moved nodes. Small islands
and detailed shorelines may be missing; canals may be conservatively excluded.
Bounded snapping leaves explicit unconnected endpoint gaps. Nothing here
establishes a safe or actual voyage, canal access or draught clearance.

The [canonical source contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md)
and [co-located NOTICE](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/public/marine-routes/searoute-4fc696c5/NOTICE)
retain full revisions, hashes, notices and reproduction inputs.

## Complementary global marine sources

One shared server-side connection per supplemental provider supplies only
normalized, view-filtered records through same-origin `/api/marine/stream`.
Browsers never receive provider keys. Connections stop and server vessel/
metadata caches clear after the last eligible viewer leaves; only operational
budget reservations and retry deadlines persist.

[AISStream's documentation](https://aisstream.io/documentation) describes
server-side proxying of information clients need. The implementation follows
its connection, subscription and compression rules. An individual unanswered
permission inquiry is not a provider-imposed approval gate; the code's MIT
license is also not an unrestricted data license. No raw feed, bulk archive
or feed resale service is offered.

[Open Waters AIS](https://openwaters.io/ais/) supplies source-specific
attribution and terms. Its data is not uniformly CC0 and may overlap
Digitraffic or AISStream. Exact MMSIs are deduplicated; metadata enrichment
retains contributing-source attribution and rejects incompatible identities.
The free personal token's documented limits are two streams, 50 messages per
second and 400 square degrees. The account identity private key stays in
protected GitHub storage and is not deployed to the Worker.

**Position freshness comes from native position events.** Open Waters REST
`seen` can advance for static updates, so REST supplies metadata only. A
static update never makes an old position live. Missing IMO, voyage fields,
class, type or dimensions stay unavailable rather than inferred.

The relay respects a finite Workers Free budget and explicit admission bounds.
It does not move global ingestion onto the low-memory aircraft host or buy
capacity on exhaustion. The actual source/use decisions and bounded comparison
receipts are in the
[canonical marine evaluation](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/marine-provider-evaluation.md).

The 2026-10-08 Tallinn follow-up used one documented anonymous native stream
for seven minutes, without private-key access, REST or a direct-provider
comparison. It ended with 92 unexpired regional positions, but all 1,479
accepted events were marked synthesized. Original Class A/B therefore remains
unknown; generated message IDs and source attribution cannot establish it.
No same-MMSI Class B/yacht type/dimensions conjunction was proved, so
[#296](https://github.com/vasilyevstan/LiveTrafficStan/issues/296) remains open.
This is missing evidence, not a claim of no reception or a missing production
credential. No provider/filter change, retry loop or application deployment
was made. The [dated receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/marine-provider-evaluation.md#tallinn-follow-up-2026-10-08)
retains the exact window, counts, limits and caveats.

## Bundled immutable datasets

### Aircraft metadata

- Source: Mictronics aircraft database at pinned commit
  `2473c04e7d9e34c33c65e1fdc60395de7bcfbf4c`, published
  `2026-11-15T08:55:47Z` (internal database version 531). The pinned archive
  SHA-256 is
  `1b4b27b58a189c37710d424525cfba9889aa4566d493e350f795a9262ce61291`;
  the pinned license SHA-256 is
  `11a6d83734845ad09d809667aa219857a5b985b28c258a2eebf5677668a6bd3b`.
- Snapshot: immutable `/aircraft-metadata/2026-11-15-v1`, valid through
  `2026-12-30T08:55:47Z`. Prior immutable versions remain available for
  predecessor clients and rollback; the 45-day age limit is unchanged.
- Rights: ODC-By 1.0 derivative database; individual contents remain under
  DbCL 1.0. The full dataset license is co-located at
  `/aircraft-metadata/2026-11-15-v1/LICENSE`.
- Use: lazily loaded ICAO24 shards for exact registration/type consistency,
  model, configuration and wake context; country allocation is separate.
- Guard: registration conflicts, missing records, reassignment risk, and
  malformed data remain unavailable rather than being guessed.
- Footprint: 7,014,761 raw bytes, 2,611,790 deterministic gzip-9 bytes, and
  1,770,384 Brotli-quality-11 bytes for the immutable version, including the
  index, license, and all shards. The projection contains 408,414 available
  aircraft records and 428 explicit ambiguous records.

### Airports

- Source: pinned OurAirports snapshot.
- Rights: public domain.
- Use: 5,280 large/medium airports for optional map/search/weather context.
- Footprint: 1,329,838 raw bytes and 225,625 deterministic gzip-9 bytes.
- Non-goal: not an operational status, arrivals, departures, or route source.

### Ports

- Source: pinned Natural Earth populated-places projection filtered to
  generalized port context.
- Rights: public domain.
- Use: optional zoom-aware static map context.
- Footprint: 154,218 raw bytes and 22,482 deterministic gzip-9 bytes.
- Non-goal: not port calls, berth status, destination truth, or comprehensive
  port operations.

### Country allocation

- Sources: pinned open-licensed MMSI MID and ICAO24 allocation projections with
  deterministic cross-checks.
- Rights: Apache-2.0 and CC0 1.0 source data as identified in repository
  notices and generated metadata.
- Use: request-free selected-detail aircraft registration allocation or vessel
  flag state from the already-loaded identifier, also used by aircraft and
  vessel map badges.
- Guard: invalid, special-purpose, conflicting, ambiguous, or excluded rows
  produce no country label rather than a guess.

### Shared aircraft and vessel country flag artwork

- Source: `lipis/flag-icons`, pinned at
  `086f7e97d657358203916dbe84f61c2bccaa81eb`, `flags/4x3`.
- Rights: MIT, with the complete notice shipped at
  `/licenses/vessel-flags-MIT.txt`; the source allocations retain their own licenses.
- Coverage: exactly the 226 countries referenced by the existing 282 accepted
  MID allocations, already covering all 192 accepted aircraft countries.
  No additional artwork or country authority/registry service.
- Presentation: 14x11 CSS px upright badges backed by 28x22 RGBA pixels,
  installed synchronously beside existing aircraft and ship silhouettes.
  No emoji dependency, flag CDN, startup flag request or per-entity image request.
- Generated size: 745,409 raw bytes / 53,550 gzip-9 bytes. The existing country
  allocation integrity command checks complete coverage, dimensions, canonical
  bytes, digest, full license and the 1 MiB raw / 64 KiB gzip bounds.
- Meaning: ICAO24/MMSI allocation country, not airline/operator nationality,
  independently verified current registration or a vessel-specific ensign.
  Invalid, special-use,
  unassigned, conflicting and excluded identifiers remain unflagged.

The bounded offline generator and pinned checksums are documented in the
[canonical source/licensing record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#offline-aircraft-and-vessel-country-allocations).

### Vessel reference photos

- Source: eight manually reviewed Wikimedia Commons files linked through
  exact-IMO Wikidata evidence and fixed Commons page revisions.
- Rights: file-specific CC BY-SA 3.0/4.0 or CC0 1.0, recorded with all eight
  exact identities and authors in [Vessel Reference Photos](Vessel-Reference-Photos).
- Use: one historical reference image in selected live-vessel details or after
  a stable fine-pointer hover, only after a checksum-valid exact AIS IMO match.
- Bundled guard: no alternate lookup key; no image in HISTORY, search results, or
  before the 500 ms hover dwell.
- Delivery: eight bundled 640-pixel-maximum derivatives under immutable
  `/vessel-photos/2026-10-02-v1/` paths, totaling 951,872 bytes.
- Attribution: visible author, fixed Commons source, license, change notice,
  and historical/not-live caveat; file-specific records remain in the
  repository `LICENSES.md`.
- Bundled matches remain same-origin and make no external lookup.

Other vessels use Open Waters' public media route through the fixed Worker
boundary, preferring valid reported IMO and otherwise ordinary MMSI. This is
a provider-number/category match, not a reviewed hull claim; MMSI reassignment
and historical-image caveats remain visible. No name, location, class or sister
ship is substituted. AISStream supplies traffic, not a photo API.

The client validates exact Commons image/file hosts, dimensions, artist and
supported license before direct anonymous/no-referrer loading. Only fulfilled
metadata is cached in the tab for one hour; images and metadata never enter
history or PWA storage. Genuine empty differs from failure, including Open
Waters' incomplete `max-age=900` result. No blanket Commons/CC0 license is
assigned to all imagery.

## Selected-aircraft plausible routes: ADSB.lol standing data

V1.6.0 can show callsign-based plausible origin/destination context for one
selected live aircraft. A newly selected eligible identity sends one direct
credential-free GET to the fixed `https://vrs-standing-data.adsb.lol` origin.
Hover, HISTORY, and same-flight position updates send none. The request omits
credentials, rejects redirects, disables browser caching, enforces a
ten-second deadline, and caps the response at 32 KiB.

ADSB.lol public data is identified as ODbL 1.0. The underlying
[VRS Standing Data](https://github.com/vradarserver/standing-data) repository
applies CC0 1.0. The UI visibly attributes both sources.

The application requires exact normalized callsign identity and validates
airport fields, coordinates, and route length. It accepts a route only when
the aircraft's current position is compatible with at least one consecutive
great-circle airport segment within the larger of 50 NM or 20 percent of
segment length. Successful routes may remain only in a 32-entry, six-hour
current-tab cache; manual **Refresh** deliberately makes one new request.
Failed, incomplete, implausible, throttled, malformed, aborted, and expired
results are not cached or persisted.

The compact status or result appears immediately below the selected-aircraft
heading. Results use **Plausible origin**, **Plausible destination**, and
optional **Standing data age**. A readable provider `Retry-After` is honored
up to five minutes; other failures apply a 60-second local cooldown. Manual
retry or refresh is disabled during that interval and no retry is automatic.

This is standing-data context that may be stale or wrong, not a filed flight
plan, date-specific schedule, diversion state, arrival/departure status, or
operational intent. The removed aviationstack key, Worker route, rolling
quota, and Durable Object are not part of V1.6.0.
[#44](https://github.com/vasilyevstan/LiveTrafficStan/issues/44) is superseded
by this narrower, truthfully labeled scope.

## Selected-aircraft photos: enabled direct Planespotters path

The checked-in feature default is false, while the protected production build
enables the exact-ICAO24 Planespotters path. HISTORY makes no photo request.
One automatic selected-details attempt or a 500 ms
fine-pointer hover dwell calls the provider directly. The browser accepts only
the exact API, `cdn.planespotters.net`, `t.plnspttrs.net`, and photo-page
origins, keeps returned URLs unchanged, loads the image from the provider CDN,
and shows visible photographer credit with a plain source-page link.

The application does not proxy, rehost, transform, or persist image bytes.
Successful/no-photo JSON may remain in a 32-entry, one-hour current-tab cache;
it is never written to Web Storage, IndexedDB, the Service Worker, Worker
Cache, KV, or R2.

Official policy review confirmed that keyless public/free browser use does not
require membership, email, provider contact, or prior written approval. Fresh
exact-production-origin acceptance returned HTTP 200 and rendered the unchanged
provider thumbnail directly. A Worker proxy remains unnecessary and
prohibited. Vessel photos use the separate bundled/Open Waters boundary above;
they do not call Planespotters or extend the aircraft-photo contract.

## Aviation weather

The AWC route requests only current METAR/SPECI data for explicit qualifying
ICAO station IDs. The UI shows observation time, age, station, source, and
attribution. Reports stale after 75 minutes and expire after 120 minutes.

The application does not claim:

- forecast or route weather;
- radar, chart, or global station coverage;
- that an airport without an observation has no weather;
- that a weather station result is an airport operations status.

## Native Space-Track GP primary

Production and the checked deployment default use native GP schema 3 following
complete ordinary curated/Starlink publication and rendered acceptance on
2026-10-17. [Scope and limits](Orbital-Tracking) distinguish the dated 461-ID
membership reference from fresh GP elements/types and the dynamic declared
Starlink population from full-constellation coverage.

The official [basic SSA redistribution authorization](https://www.space-track.org/documentation#/odr),
section `odr_redistBasicSSAInfoDetails`, verified October 17, grants express
blanket basic TLE/OMM/SATCAT and analysis transfer with citation. #489 is
resolved; advanced services and credential sharing are excluded. Current
website access has no charge, not an indefinite pricing guarantee.
Space-Track.org / USSPACECOM credit and GP/type source timestamps remain visible.

Only protected bounded login and one fixed nineteen-field GP query are used
per admitted operation. Sessions are scoped and memory-only; no native SATCAT
read, browser credential, raw-response archive, type inference or arbitrary
endpoint is introduced. Every row validates before publication/sampling;
overflow, missing pinned IDs or partial responses fail closed. Browsers
contact only the literal same-origin catalog routes and never Space-Track.

Current curated membership is the 458-ID
`curated-reference-2026-10-17-v3`. Its original membership provenance remains
the validated CelesTrak snapshot retrieved `2026-10-17T12:17:07.523Z`, digest
`d062e417f365701d3ef2951e400a9196700c514ced47960305f010681d0da5c0`.
Reviewed v2 retired decayed 67686; v3 retires SWIFT 28485 (decay 2026-11-04)
and LEOPARD 67687 (decay 2026-11-03). A one-off offline SATCAT audit found
exactly those two decayed members among v2's 460 IDs. It adds no runtime
SATCAT request, automatic pruning, partial publication or fresh timestamp
on retained elements. The [canonical provenance record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md)
preserves retrieval times, response sizes, checksums and independent sources.

The [runtime receipt](Release-Operations#native-orbital-primary-2026-10-17)
records actual source digests, schedule, real-browser evidence and the
independent aircraft outage. Legacy source data/rights below remain retained
compatibility and historical evidence, not the current primary acquisition.

<a id="modeled-orbital-objects-celestrak"></a>

## Retained legacy modeled orbital objects: CelesTrak

Production uses only the fixed ordered CelesTrak `visual`, `stations`,
`weather`, `gnss`, and `science` GP/OMM and SATCAT JSON pairs. GP/OMM supplies
propagation elements; SATCAT supplies exact public catalog type.
TrackStan never infers payload, rocket body, debris, unknown, mission,
operator, purpose, or imagery from a name, orbit, launch family, source group,
or neighboring record.

The immutable schema-2 bootstrap contains 462 unique records (`369 PAY`,
`91 R/B`, `2 DEB`) in 239,460 normalized bytes. Its canonical digest is
`5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`;
file SHA-256 is
`9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`.
Every group must validate and join completely before the strict NORAD-ID union
is published. Identity/type conflict or equal-epoch propagation conflict
rejects the complete refresh.

Browsers do not contact or trigger CelesTrak. One protected two-hour scheduler
builds the public schema-2 curated snapshot and an exact public schema-1 visual
snapshot from the already-fetched validated visual pair, then writes both in
one private atomic publication bundle. The literal same-origin
`GET /api/orbits/catalog` defaults to schema 1 for predecessor clients; only
the fixed
`Accept: application/vnd.livetrafficstan.orbital-catalog+json;version=2`
receives schema 2. Public bodies remain their own schemas, carry distinct
ETags/conditional `304`s and `Vary: Accept`, and never expose the internal
bundle. The browser uses pinned `satellite.js` 7.1.0 SGP4 to model positions.
No viewport, Home, geolocation, selection, cookie, or browser credential is
sent to the provider.

The bounded Starlink sample follows default-off ORBITS and uses the official fixed
`GROUP=starlink` GP and SATCAT JSON pair. Each admitted refresh must validate
the complete same-window population before deriving both public
representations. Schema 1 remains the 150-record
`inclination-raan-systematic-v1` predecessor. Schema 2 contains exactly 512
records, 128 from each fixed inclination band `<48`, `48-<60`, `60-<85`, and
`>=85` degrees, selected by a deterministic 16 RAAN by 8 common-time phase
grid per band. The immutable source joined 11,125 GP rows to 11,125 SATCAT
rows. Schema 2 is 254,275 bytes with digest
`56db2f4d7ea342fa8b1e74f4e2f6567d1f6d416caedeefc021eed3d8a04b71c2`;
the retained schema-1 bytes have digest
`16233efe565c8f07f079ae4ad321219ae756931679d167fb2a3f2f52bf5a81d4`.
Both share one protected Cron/coordinator/KV infrastructure, one complete
normalization, and one final bundle write. The browser route remains literal
same-origin `GET /api/orbits/starlink`. Camera, search, paging, selection,
theme, and layer enable state never become provider input. The In view panel
adds no acquisition; independent source clocks/failures and all attribution
remain intact. Ship rankings use only current filtered marine observations
and positive finite reported length/draught, with no new data source or
inference. Counts are received observations, not complete coverage; reported
draught is not charted depth or navigation advice. Neither orbital sample is
represented as the whole constellation or as optical/live telemetry.

CelesTrak publishes a public nonprofit orbital-data service but does not
publish a conventional formal license covering every downstream caching and
redistribution question. The selected basis is fixed, noncommercial,
minimum-necessary, attributed, value-added use with exact provenance. A
provider-policy change that prohibits this model stops acquisition rather than
adding a fallback.

The October 14 [source review](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-data-source-evaluation.md#reviewed-recovery-of-the-october-12-stop)
retained CelesTrak after checking current primary policy and alternatives.
One HTTP403 is not proof of a permanent firewall entry. The exact completed
stop received one same-producer amendment consumed by the normal scheduler;
fresh complete publications and native selection then passed. No identity
rotation, acquisition proxy, format switch, expiry extension or unqualified
alternative source was added. Attribution, modeled-not-live caveats and
the original noncommercial/minimum-necessary use boundary remain unchanged.

Visible wording must distinguish modeled orbital elements from live telemetry,
observations, optical visibility, powered ascent, reentry, impact,
conjunction, and hazard claims.

The five source groups define bounded catalog membership, not purpose or
operational status. Broader purpose/image expansion remains a separate
exact-identity reviewed workstream.

## Selected orbital context: official sources and Wikidata

Manifest `2026-10-07-v1` retains nine official descriptions. The two retained
photographs match:

- Hubble, NORAD `20580`, current identity `HST` / `1990-037B` / `PAY`;
- International Space Station, NORAD `25544`, current identity
  `ISS (ZARYA)` / `1998-067A` / `PAY`.

Description-only records add Terra, Aqua, Midori II, ALOS-2, Hitomi, XRISM and
ACS3 from pinned official NASA/JAXA pages. Starlink's separately sourced
general service context is not an individual mission/status inference.

The additional COSMOS 1953 / NORAD `19210` record uses
[Wikidata revision 1609633724](https://www.wikidata.org/w/index.php?title=Q12753536&oldid=1609633724)
under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
Both NORAD and COSPAR match. Its launch date, Tselina-D class and Tsyklon-3
vehicle are community-maintained historical facts, not a verified individual
mission or current operational status. There is no English individual
description or reviewed photograph. Related entity labels and source digests
are recorded in the canonical source review and versioned rights notice.
CC0 does not apply to Wikipedia prose, linked photographs or N2YO paragraphs.

N2YO's documented API does not expose the website descriptions; no API key or
scrape is introduced. Details have an explicit external reference only.
Wikidata/N2YO are not contacted by startup, selection or hover. The bounded
reviewed snapshot is not automatic complete satellite-description coverage.

The original two purpose summaries paraphrase NASA Science's **About Hubble**
and NASA's **Space Station Research and Technology** pages. The photographs
are exact byte copies of reviewed NASA Image and Video Library small JPEG
alternates `s125e011615` and `s132e012212`; no crop, resize, retouching,
recompression, or metadata change was made.

NASA's Images and Media Usage Guidelines state that NASA content generally is
not subject to copyright in the United States and may be used for educational
or informational web pages. Credit is requested. Use must not imply NASA
endorsement, and NASA insignia and logotypes remain protected. The images are
therefore outside LiveTrafficStan's Apache-2.0 source grant, use visible
**Photo: NASA** credit, link to the exact source and policy, and include a
co-located notice.

Purpose and image matching is exact and fail-closed. Current NORAD ID, object
name, international designator, and SATCAT type must all match the reviewed
record. The application does not infer mission, operator, payload purpose, or
rocket-stage purpose from name, launch family, orbit, group, or neighboring
records. Rocket bodies, debris, and every unreviewed payload remain explicitly
unavailable; no generic image is substituted.

Purpose is request-free. Images are immutable same-origin assets requested
only on exact selection, outside the PWA shell. Before display, the browser
requires exact `200`, media type, byte count, and SHA-256, then creates a
session Blob URL shared by details and later tooltips. No startup, hover,
camera, propagation, or NASA runtime request exists. Failed validation remains
terminal for the running tab and does not create an automatic retry loop.

## Data handling and retention

- Live traffic remains in bounded memory for current display.
- Location is rounded to three decimals and remains session-only.
- Explicit opt-in private history stores only allowlisted normalized ADSB.lol,
  Digitraffic and attributed supplemental marine observations with identity,
  provenance and source time in origin-local IndexedDB.
- The existing ADSB.lol/Fintraffic decisions and
  `marine-per-source-local-playback-2026-10-04` cover the bounded personal local
  playback path. No export, sharing, synchronization, backend history, public
  retained-history output or Service Worker live cache is offered.
- Database version 2 preserves the record schema, stores, existing rows,
  consent and epoch. It fences older readers that would otherwise delete
  unfamiliar providers. Primary rollback uses the updated reader with the
  supplement disabled, never history deletion.
- Durable retention is bounded to 1/6/24 hours, 100,000 records, and 32 MiB
  logical size; the first reached limit prunes oldest receipt-time rows.
- METAR, static metadata/context, country allocation, routes, traffic photos,
  orbital enrichment,
  destination/ETA enrichment, interpolation frames, browser location, and
  search results are excluded from history.
- No service worker caches live provider, search, tile, weather, route, or
  photo responses.
- Static datasets are pinned and regenerated through checked scripts.

## Redistribution and attribution

Distributed derivatives must preserve:

- application Apache-2.0 notices;
- ADSB.lol ODbL attribution;
- VRS Standing Data CC0 attribution when plausible routes are displayed;
- Fintraffic CC BY 4.0 attribution;
- AISStream and Open Waters contributing-source attribution and terms;
- OpenStreetMap/OpenMapTiles/OpenFreeMap attribution;
- Photon/OSM search attribution;
- Mictronics/ODC-By/DbCL notices;
- country-allocation source notices;
- file-specific Wikimedia Commons author, source, license, and modification
  notices for bundled vessel photographs;
- applicable NOAA/NWS/AWC attribution and source identification;
- CelesTrak GP/OMM and SATCAT attribution with retrieval identity;
- the bundled `satellite.js` 7.1.0 MIT software notice.

See the repository
[`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
and canonical
[provider documentation](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md).

## Airport-board source and acceptance (#46)

The released noncommercial on-demand board uses **AeroDataBox Basic via
RapidAPI**, not the similarly named seven-day API.Market trial.
Its 400 monthly API units allow at most **200 uncached
combined arrivals/departures loads across the entire app**, before other
charged work. This is an integrated end-user feature, not a public API
substitute or redistributed database. Published Basic is ongoing free with no
paid-overage entry; actual gateway free-plan/hard-limit headers and allowance
were verified on 2026-10-08. The gateway also reported 1,600 requests per
billing cycle. Both limits and their provider countdowns are enforced.

The fixed source is
`GET https://aerodatabox.p.rapidapi.com/flights/airports/icao/<ICAO>` with
offset -60 minutes, duration 360 minutes, both directions,
legs/cancellations/codeshares/cargo/private flights included and locations
omitted. The server-held key is not exposed to the browser, URLs or logs.
Published applicable terms permit the selected use alongside the separate
ADSB.lol map; no invented bespoke-permission or paid-plan gate remains.

Keep visible linked AeroDataBox attribution. The link uses an origin-only
referrer, while the browser API request omits credentials/referrer. Standard
retention is at most seven days and shorter when the purpose ends; the app
uses five-minute populated/one-minute empty-or-unknown memory caching and
discards active display by 30 minutes or on close/pause. No flight records
enter SQL, persistent browser storage, fixtures or routine logs.

The bounded 17:21 UTC EETN access proof returned 17 arrivals/eight departures,
including a delayed arrival, consuming two units and leaving 398/400. The
documented free health request cost zero units and reported schedules/live
updates OK; its separate ADS-B feed Down is not ADSB.lol map health.
Actual deployed loads at 22:14 and 22:18 UTC returned 10/8 and 10/9 rows.
These are time-qualified aggregates, not a coverage promise. Raw flights and
real-flight screenshots were not archived.

Rows lack a general source-update timestamp and unique occurrence ID.
Retrieval and original request times remain distinct from event clocks.
UTC/local time agreement, offsets, midnight/DST, operator/codeshare/unknown
labels and exact-projection deduplication are validated; marketing/conflicting
rows remain. Empty, unavailable, canceled/diverted, missing fields, quota and
provider-failure semantics use explicitly invented deterministic fixtures,
not a claim that every state appeared in live Tallinn. No callsign/proximity
matching to map aircraft, scraping, automatic refresh or paid fallback exists.

The [canonical evaluation](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/airport-board-evaluation.md)
pins published sources and the full contract. [Release Operations](Release-Operations)
records activation, real compatible rollback and restoration. Earlier
ADSB.lol authorization/recovery evidence remains in
[#11](https://github.com/vasilyevstan/LiveTrafficStan/issues/11).
