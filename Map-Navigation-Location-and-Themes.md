# Map Navigation, Location, and Themes

## Viewport traffic model

The settled visible MapLibre canvas is the traffic footprint:

- pan, zoom, rotation, pitch, and resize settle after 350 ms;
- the full canvas, including the area under floating controls, is assessed;
- providers receive a conservative enclosing circle;
- normalized results are filtered to the actual unwrapped viewport polygon;
- safe views requiring at most 100 km are eligible;
- wider or unsafe views hide traffic/trails and pause providers;
- **Center** returns to session Home without restoring a selectable radius.

At exactly 100 km, ADSB.lol's integer transport unit requires 54 NM
(100.008 km). Eligibility and display remain bounded to 100 km and the exact
polygon.

## Home, coordinates, and named search

Session Home begins at configured Tallinn unless one rounded browser-location
lookup succeeds.

- Permission is checked without prompting.
- Granted permission uses `getCurrentPosition`; `watchPosition` is never used.
- Acquisition is bounded to 20 seconds with explicit retry.
- Coordinates are rounded to three decimals and remain session-only.
- Explicit coordinate or search navigation wins over late location callbacks.

The location field accepts decimal `latitude, longitude` values or an
explicitly submitted place query:

- coordinate entry is validated locally and does not call Photon;
- named search sends the submitted text to Photon;
- obsolete requests are canceled and late results cannot move the map;
- results are keyboard reachable and Escape restores focus;
- search failure leaves the current map and coordinate entry usable;
- selecting a result does not replace session Home.

## Auto, Light, and Dark

Theme preference and resolved rendering theme are separate:

- **Auto** follows `prefers-color-scheme`;
- **Light** and **Dark** are explicit overrides;
- missing, invalid, inaccessible, or unsupported storage resolves to Light;
- only Auto subscribes to later system changes;
- pre-paint and React resolution use the same rules.

The value is stored in `livetrafficstan.preferences.v1`; the legacy
`livetrafficstan.theme` key is migrated/mirrored for rollback. Theme changes
retain one MapLibre instance, camera, Home, viewport, data, selection, trails,
provider timing, and connections.

## Traffic visual grammar

V1.6.0 separates identity, altitude, motion, and selection without surrounding
ordinary traffic in large state circles:

- four aircraft silhouettes communicate bounded provider-reported aircraft
  families;
- five theme-aware aircraft colors communicate low, medium, high, cruise, or
  unknown altitude;
- nine existing vessel render classes use distinct map-scale silhouettes:
  generic, cargo, tanker, passenger, fishing, exact AIS type-52 tug/service,
  sailing, pleasure, and high-speed;
- a small red dot appears only when the provider reports a finite
  non-negative speed below one knot (`1.852 km/h`);
- unknown, invalid, or negative speed is never labelled stopped;
- the selected-object halo is neutral rather than another motion/altitude
  signal.

On fine pointers, hover shows a small summary from normalized data already in
memory. Aircraft use callsign, provider-reported type, and
registration/ICAO24 fallback. Vessels use name, MMSI-derived flag when known,
and **AIS destination** rather than claiming a complete route. Immediate hover
starts no route, metadata, traffic-provider, reconnect, or polling work. The
only request-bounded exceptions after a 500 ms fine-pointer dwell are one
exact-ICAO24 aircraft-photo lookup or one same-origin bundled image for a
reviewed checksum-valid exact-IMO vessel. All provider strings enter the DOM
through text content. Hover and selected aircraft details share only the
bounded provider-result cache: if details are already open for the exact same
ICAO24, a hover result updates them without a second request; other identities,
loading requests, and HISTORY remain isolated.

Orbital hover remains request-free. Its compact tooltip may show reviewed
purpose and a photograph only when exact selected details have already loaded
and validated that immutable image into a session Blob URL. Hover never starts
the orbital catalog, NASA, or image request and never substitutes a generic
satellite or rocket image.

Orbital points are symbol images rather than circles. Exact SATCAT `PAY`,
`R/B`, `DEB`, and `UNK` types select satellite, spent-stage, fragment, and
unknown-object profiles. Shape supplements the existing type colors without
claiming an exact craft silhouette. All four bounded images are reinstalled
idempotently during theme/style restoration on the same MapLibre instance.

Photo popups disable automatic MapLibre focus transfer, remain reachable while
pointer or focus traverses the full popup, close on Escape with focus returned
to the canvas, and revalidate their exact rendered marker. Movement,
clustering, expiry, filtering, or identity change removes a stale popup unless
the user is actively interacting with it.

Exact AIS types `Sailing vessel` and `Pleasure craft` use yacht silhouettes
when known length is at least 8 m, reported speed is at least one knot,
position age is no more than 120 seconds, and the active maximum-length filter
allows them. Digitraffic Class A-only coverage excludes many smaller Class B
yachts.

## Restored and shared camera state

Valid explicit share state wins over saved preferences and startup
geolocation. A shared camera restores latitude, longitude, zoom, bearing, and
pitch directly during map construction, avoiding a corrective fit. A later
valid geolocation result may update session Home for **Center** but cannot move
the shared camera.

Share links are created only after **SHARE VIEW**. Coordinates are rounded to
three decimals, unsupported keys fail safely, and opening a link does not save
it. Browser-derived Home is never serialized automatically.

## Optional map context

- **PORTS:** pinned generalized Natural Earth points, zoom ranked and
  non-operational.
- **AIRPORTS:** pinned OurAirports large/medium context, not boards or current
  airport status.
- **CLUSTERS:** default-off separate AIR and SEA clusters using 42 px radius,
  minimum 3, and maximum cluster zoom 10.
- **METAR:** default-off observed METAR/SPECI reports for qualifying visible
  ICAO airports.

Clusters expand the map but never become application entities, search results,
details, trails, history, or touch-fallback candidates. Clustering suspends
per-frame traffic interpolation to avoid continuous index rebuilding.

METAR has no startup request and no recurring poller. First enable, station-set
changes, refresh, and retry share a session-lived 60-second start gate and
honor longer `Retry-After` deadlines. Wide/ineligible or over-50-station views
make no weather request.

## Selection and mobile interaction

Traffic exact hits come first. A completed single-touch miss may use an 8
CSS-pixel box only when exactly one currently eligible application ID remains.
Clusters are handled separately; weather, airport, and port context follows
traffic in deterministic order.

Selecting an eligible aircraft or vessel preserves its marker icon, scale,
heading, selected halo, stale state, identity, details, and observed trail
through repeated incremental source updates. Selection and ordinary refreshes
do not change latitude, longitude, zoom, bearing, pitch, theme, provider
scheduling, or connections. Explicit Close, committed navigation, mutually
exclusive context selection, layer/filter exclusion, and true removal still
clear selection intentionally.

V1.6.0 uses two task-based surfaces:

- **Operations** keeps Center, Aircraft, Ships, and Orbits visible;
- **Location & Settings** keeps the one mounted location input,
  Auto/Light/Dark, and Trails visible;
- secondary controls live under native **More** disclosures with shared
  ownership, so opening one closes the other;
- Operations More separates Layers, Find, Context, Orbits, and Sources into
  session-only views without remounting controlled content;
- active HISTORY playback and one urgent recovery action remain outside closed
  disclosures;
- typed search state survives disclosure switching.

At desktop, 390x844, 390x568, and a 315x517-class view, each collapsed panel
needs no internal scroll and remains within 112 CSS px. The combined expanded
stack is capped at 58% of the current visual viewport. The open More body is
the only vertical scroll owner; bounded result lists, including ORBITS, expand
inside it instead of creating nested scroll areas. The task selector scrolls
away so the final result remains topmost and actionable. A real map strip
remains unobscured for touch drag while controls and attribution stay
reachable.

Selected details derive country/allocation locally from the existing ICAO24 or
ordinary MMSI. The lookup is bundled and creates no request, cache, loading
state, or history field. Vessel details show reported speed in both km/h and
knots; the underlying normalized value remains metric.

When a selected live vessel reports one of the five reviewed checksum-valid
IMOs, its historical reference photo appears directly below the ship heading.
The image remains inside the bounded details panel, uses responsive dimensions,
and keeps source and license links reachable on 390x844 and 390x568 layouts.
The same image may appear in a compact stable fine-pointer tooltip. Invalid,
missing, unmatched, historical, search-only, touch-only, marker-only, and
sub-dwell states show no real-photo substitute.

## Modeled orbital layer

ORBITS is a default-off primary Operations toggle beside **AIRCRAFT** and
**SHIPS**. Its detailed list and attribution remain under
**Operations -> More**. It keeps its own selected NORAD ID, status, crossing
results, and predicted track outside live traffic.

When enabled, the collapsed Operations panel keeps a compact summary visible.
A local view can report **ORBITS · 0 IN VIEW · 1 PASS ≤90M** even while the
detailed list is closed. **VIEW** opens the existing disclosure and focuses
the first modeled-object result, or the already-visible ORBITS toggle when no
result exists, without fetching again, selecting automatically, or moving the
camera.

The wider upper-left status panel mirrors the compact summary and changes the
eligible enabled subtitle to **Visible traffic and orbital area**. Traffic
health remains aircraft/marine-only. The duplicate visual clause is excluded
from the status panel's ARIA live announcement, and compact mobile layouts
retain the primary toggle/summary while hiding the provider-detail row.

For a safe local view, results distinguish modeled objects currently over the
map from the first predicted sub-satellite ground-track crossing in the next
90 minutes. A selected object receives one bounded 15-minute track. At
whole-world view, all valid current subpoints are already in view, so the UI
does not manufacture a useful future-crossing rank.

Selected Hubble NORAD `20580` and ISS NORAD `25544` details can additionally
show a short reviewed NASA-sourced purpose, one validated same-origin NASA
photograph, exact source, credit, usage policy, and no-endorsement caveat.
Matching requires the current name, international designator, and SATCAT type
as well as NORAD ID. Every other object shows explicit purpose/image
unavailable text. Purpose and imagery never change modeled coordinates,
crossings, selected track, catalog freshness, provider state, or camera.

The explicit whole-world share view is:

<https://livetrafficstan.syntal.workers.dev/?release=18082a1e#v=1&lat=0&lon=0&zoom=0&bearing=0&pitch=0&orbits=1>

Aircraft and ships still obey the unchanged 100 km traffic query limit.
Zooming out can therefore show **Aircraft and ships paused** while orbital
objects remain modeled. Invalid or world-spanning local geometry suppresses
crossing calculation without hiding otherwise valid current orbital points.

Traffic and traffic clusters keep click/touch priority. Orbital selection does
not move the camera. Theme changes, settled camera movement, resize, and
ordinary propagation ticks retain selection; hiding ORBITS, HISTORY, committed
navigation, expiry, or another mutually exclusive selection clears it.

The optional globe remains separate. Current production uses the same single
Mercator MapLibre instance from whole-world to street-level zoom.

Expanded MapLibre attribution keeps the required OpenFreeMap/OpenMapTiles/
OpenStreetMap and provider terms while avoiding duplicate custom OpenFreeMap
or CelesTrak entries. The compact orbital entry remains
**Orbits CelesTrak · SGP4 · not live**.

## Expected status during movement

Marine traffic can refilter immediately from cached MQTT data. Aircraft may
show **updating area** until the next allowed 20-second start. Weather may show
a truthful one-minute wait. These boundaries prevent camera interaction from
increasing provider load.

## Offline fallback

The installed shell does not cache OpenFreeMap tiles, labels, sprites, or
glyphs. If the external style is unavailable, the existing MapLibre instance
uses a source-free Light/Dark background so retained private history and trails
can still render. The interface explicitly says that basemap tiles are not
cached and retries the configured style in the same map after reconnect.
