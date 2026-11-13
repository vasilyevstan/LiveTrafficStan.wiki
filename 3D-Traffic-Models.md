# 3D Traffic Models

LiveTrafficStan's aircraft, vessel and orbital markers use 18 original
low-poly models in one 60,680-byte GLB. The production release is application
SHA `a18de9709d773a884551c03ee093c2387c06e836`, published through
[deployment 43401077903](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43401077903).
Publication succeeded; the initial workflow smoke failed an aircraft release-SHA
comparison. Subsequent unchanged strict smoke passed on both the Worker and
public origins without redeployment. The failed workflow remains recorded.

## Model coverage

- **Aircraft:** generic aircraft, light aircraft, heavy aircraft and helicopter.
- **Vessels:** generic, cargo, tanker, passenger, fishing, tug, sailing,
  pleasure craft and high-speed craft.
- **Orbital:** payload, rocket body, debris, unknown and Starlink spacecraft.

These are symbolic category silhouettes, not specific aircraft airframes or
vessel identities. They preserve the existing application taxonomy and color
meaning. They add no provider classification or inference.

## Placement and interaction

One persistent MapLibre WebGL2 custom layer renders the models; it does not add
DOM markers or a second map. Aircraft with positive finite reported altitude
are placed above the sea-level map sphere. Negative, zero or unavailable
altitude stays at ground level. Satellite positions use their modeled altitude;
vessels remain at sea level. Model-only minimum screen extents are 40 CSS px
for aircraft, 42 for vessels, 28 for ordinary orbital objects, 40 for featured
orbital objects and 30 for Starlink. Aircraft/vessels retain their existing
marker-scale treatment. Uniform scaling preserves proportions, and natural
physical size takes over when larger at close zoom. Flat fallback artwork,
flags and stopped badges are unchanged.

A camera-relative globe matrix and a bounded four-depth-buffer-unit offset
keep near-surface hulls complete against the quantized globe surface. This
changes neither geometry nor altitude; depth testing, back-face culling and
map occlusion remain enabled. The offset has no slope term and is applied
identically in both rendering passes, then disabled.

Aircraft and selected or featured orbital objects have ground drop lines. As an
object approaches camera altitude, its 3D model fades into a ground footprint
so it remains visible and selectable. Selection uses projected mesh bounds,
including asymmetric model geometry. Ground trails, selection context and
orbital tracks remain ground-anchored.

The GLB loads from the same origin and is included in the offline shell. There
is no external model service, new traffic provider, provider cadence or
dependency. Flat symbols are restored automatically when the model asset is
unavailable, WebGL2 cannot render, the context is lost, traffic is clustered,
or a captured aircraft/orbital view is active.

## Geometry rights and limits

The geometry is repository-original Apache-2.0 work. Its bundled, reproducible
source is
[`scripts/blender/build-traffic-models.py`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/scripts/blender/build-traffic-models.py);
the committed asset and complete contract are documented in
[canonical architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#3d-traffic-models-682)
and
[source and licensing guidance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#3d-traffic-models-682).

Aircraft altitude is reported pressure altitude above the sea-level sphere,
not terrain- or geoid-corrected altitude. Vessels are not terrain-following.
Models have no textures or animated rotors and do not claim exact real-world
shape. Orbital objects remain modeled context, not live observations or optical
visibility predictions.

## Acceptance

The final heavy-load browser scenario used 405 aircraft and 306 vessels at DPR
2. Frame intervals measured p50/p95/max of 16.6/18.9/22.1 ms; model-layer
render CPU measured p50/p95/max of 0.1/0.2/0.7 ms. Browser acceptance also
covered desktop, narrow mobile touch, both themes, flat/globe views, context
restoration, Starlink/orbital scenarios and selection of the sailing vessel's
asymmetric sail overhang.

The readability follow-up was reviewed by the same map/UI expert in Light
and Dark. Measured painted cargo beam grew from 6.51 to 10.75 CSS px,
passenger from 7.42 to 12.24 and pleasure craft from 6.69 to 10.97. These
are DPR-normalized framebuffer silhouettes, not padded hit boxes. Both
previously fragmented tanker hulls remain complete across Auto zooms
10.5-11.9 and Flat. A native map extrusion hides the neighboring tanker
completely; removing it restores the full hull in both themes. The expert
closed both visual findings and retained the chosen sizes.

See the
[canonical readability acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#3d-model-readability-follow-up)
and
[production release receipt](Release-Operations#readable-3d-models-and-complete-hulls-2026-11-13).
