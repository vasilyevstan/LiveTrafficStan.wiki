# Map Navigation, Location, and Themes

## Coverage model

Map camera and traffic coverage are intentionally different:

- **Pan:** after user movement settles, the map center becomes the active
  provider/query center.
- **Zoom:** visual only; it never expands or shrinks provider scope.
- **Radius:** 10, 20, 50, or 100 km remains the authoritative traffic boundary
  and is always shown as a circle.
- **Center:** restores the session home and fits the selected radius.

Aircraft query changes wait for the existing 20-second scheduler boundary.
Marine data refilters immediately from the global MQTT cache without opening a
new connection.

## Session home and location privacy

The session home starts at configured Tallinn unless a rounded one-shot browser
location succeeds.

- Permission is checked without opening an automatic prompt.
- Already-granted permission is used on startup.
- If permission changes to granted while the page is open, one new lookup runs
  automatically.
- Other states keep Tallinn and expose **Use location**.
- `getCurrentPosition` is used; `watchPosition` is never used.
- Latitude/longitude are rounded to three decimals before state/provider use.
- Coordinates are not stored, reverse-geocoded, or shown precisely.

If a browser does not emit a permission-change event after settings change,
choose **Use location** or reload once.

## Light and Dark themes

Light is the default. Light and Dark are explicit controls; there is no
automatic/system mode in V1.1.

Only `livetrafficstan.theme=light|dark` is persisted. A theme change preserves:

- the MapLibre instance and camera;
- active query center and radius;
- aircraft/ship visibility and vessel threshold;
- selected object and trail when still in scope;
- aircraft scheduler and marine MQTT connection.

OpenFreeMap Positron and Dark are the defaults. MapLibre style changes remove
custom state, so the app restores current images, sources, layers, data,
visibility, radius, and trail after every accepted style load.

## Expected status during movement

Marine traffic can update immediately from cached MQTT records. Aircraft may
briefly show **updating area** until the next allowed request. This is expected
and prevents camera interaction from increasing provider load.
