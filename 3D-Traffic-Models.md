# 3D Traffic Models

LiveTrafficStan's aircraft, vessel and orbital markers use 18 original
low-poly models in one 60,680-byte GLB. The production release is application
SHA `7d163d8f5eea70b7d3803efb0ba739e0f9675607`, published through
[deployment 43386006987](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43386006987);
the exact-source production smoke passed.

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
vessels remain at sea level. The minimum visible size remains the existing
marker size, with reported vessel length used when true scale becomes larger.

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
2. Frame intervals measured p50/p95/max of 16.6/18.7/20.0 ms; model-layer
render CPU measured p50/p95/max of 0.1/0.3/0.9 ms. Browser acceptance also
covered desktop, narrow mobile touch, both themes, flat/globe views, context
restoration, Starlink/orbital scenarios and selection of the sailing vessel's
asymmetric sail overhang.

See the
[canonical acceptance record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#3d-traffic-models-acceptance-682)
and
[production release receipt](Release-Operations#3d-traffic-models-at-real-altitude-2026-11-13).
