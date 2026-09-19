# Map Navigation, Location, and Themes

## Viewport traffic model

The settled visible MapLibre canvas is the V1.2 traffic footprint:

- **Pan, zoom, rotation, pitch, and resize:** update the footprint after a
  350 ms settled-view delay.
- **Full canvas:** includes map area under floating controls.
- **Provider query:** uses a conservative enclosing circle around that
  footprint.
- **Display:** filters normalized results to the actual unwrapped viewport
  polygon.
- **Eligibility:** a safe footprint requiring at most 100 km is eligible.
- **Wide or unsafe view:** hides traffic and trails, clears invalid selection,
  pauses providers, and asks the user to zoom in or reduce tilt.
- **Center:** restores the session Home using local framing comparable to the
  earlier 20 km view. That framing is not a selectable traffic radius.

The app never clamps a wide view, divides it into partial requests, or presents
an empty successful result as proof of coverage. At exactly 100 km,
ADSB.lol's integer transport unit requires 54 NM (100.008 km); eligibility and
display remain bounded to 100 km and the exact viewport polygon.

Aircraft query changes use the existing non-overlapping 20-second scheduler.
Marine data refilters immediately from the global MQTT cache without opening a
new connection; location REST starts remain gated to five minutes. Page
visibility and viewport eligibility compose, so satisfying one pause reason
cannot accidentally resume the other.

## Session home and location privacy

The session home starts at configured Tallinn unless a rounded one-shot browser
location succeeds.

- Permission is checked without opening an automatic prompt.
- Already-granted permission is used on startup.
- If permission changes to granted while the page is open, one new lookup runs
  automatically.
- Other states keep Tallinn and expose **Use location**.
- `getCurrentPosition` is used; `watchPosition` is never used.
- A lookup may take up to 20 seconds so a cold operating-system position is not
  treated as an immediate permission failure.
- Timeout keeps the current Home and leaves **Use location** available for an
  explicit retry.
- One logical request is allowed at a time; obsolete late callbacks cannot move
  a newer view.
- Latitude/longitude are rounded to three decimals before state/provider use.
- Coordinates are not stored, reverse-geocoded, or shown precisely.

If a browser does not emit a permission-change event after settings change,
choose **Use location** or reload once.

## Light and Dark themes

Light is the default. Light and Dark are explicit controls; there is no
automatic/system mode in V1.2.

Only `livetrafficstan.theme=light|dark` is persisted. A theme change preserves:

- the MapLibre instance and camera;
- Home and current viewport;
- aircraft/ship visibility and vessel threshold;
- selected object and trail when still in scope;
- aircraft scheduler and marine MQTT connection.

OpenFreeMap Positron and Dark are the defaults. MapLibre style changes remove
custom state, so the app restores all traffic images, sources, layers, data,
visibility, and trail after every accepted style load.

## Traffic silhouettes

The map uses original Light/Dark canvas artwork while retaining cyan for
aircraft and amber for vessels:

- light/small fixed-wing, generic fixed-wing, heavy fixed-wing, helicopter;
- cargo, tanker, passenger, fishing, tug, generic vessel.

Only normalized provider categories choose the shape. Unknown or unsupported
values use a generic fallback; speed, altitude, name, callsign, operator,
route, destination, position, and movement are never used to infer a category.

## Touch selection

Every selection first queries the exact rendered point. Only a completed
single-touch tap that misses exactly may query an 8 CSS-pixel box. Duplicate
world copies collapse by application ID, and the fallback selects only one
unique currently eligible object.

Mouse, unknown input, drag, pinch, cancellation, hidden/expired traffic, and
multiple nearby IDs retain exact or empty behavior.

## Expected status during movement

Marine traffic can update immediately from cached MQTT records. Aircraft may
briefly show **updating area** until the next allowed request. This is expected
and prevents camera interaction from increasing provider load. Wide or unsafe
views show a zoom/tilt prompt instead of an empty live state.
