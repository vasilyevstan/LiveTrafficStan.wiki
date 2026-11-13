# 3D Traffic Models

LiveTrafficStan's aircraft, vessel and orbital markers use 18 original
low-poly models in one 60,680-byte GLB. The production release is application
SHA `3643b1949cd17b36bbae5beee391eb89acd16ed4`, published through successful
[deployment 43438346962](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43438346962).
Publication and unchanged strict smoke passed on the Worker and public origins.
Earlier release outcomes remain preserved in the release history.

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
for aircraft, 34 for vessels, 28 for ordinary orbital objects, 40 for featured
orbital objects and 30 for Starlink. Aircraft/vessels retain their existing
marker-scale treatment. Uniform scaling preserves proportions, and natural
physical size takes over when larger at close zoom. Flat fallback artwork,
flags and stopped badges are unchanged. The vessel floor was reduced from
42 to 34 after production feedback: about 19% shorter overview silhouettes
without compressing their length axis or changing close-up physical scaling.

A camera-relative globe matrix and bounded depth-buffer offsets keep
near-surface hulls complete against the quantized globe surface. Vessels use
eight units because their smaller uniform scale also reduces symbolic hull
height; all other model groups retain four. This changes neither geometry
nor altitude; depth testing, back-face culling and map occlusion remain enabled.
The offset has no slope term and is applied identically in both rendering
passes, then disabled.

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

The previous readability follow-up was reviewed by the same map/UI expert in Light
and Dark. Measured painted cargo beam grew from 6.51 to 10.75 CSS px,
passenger from 7.42 to 12.24 and pleasure craft from 6.69 to 10.97. These
are DPR-normalized framebuffer silhouettes, not padded hit boxes. Both
previously fragmented tanker hulls remain complete across Auto zooms
10.5-11.9 and Flat. A native map extrusion hides the neighboring tanker
completely; removing it restores the full hull in both themes. The expert
closed both visual findings and retained the sizes chosen for that release.
Those measurements and review describe the prior 42 px ship floor, not the
subsequent compact-ship adjustment.

The compact-ship follow-up retains complete hulls in Light/Dark desktop,
390x844 mobile and 315x517 narrow-touch views, including a dense harbor and
zoom-13/pitch-55 view. Painted cargo length changed 54.24 to 43.63 CSS px,
passenger 64.37 to 51.97, pleasure craft 33.82 to 27.41, and moored mobile
cargo 49.50 to 40.50. Uniform beam reductions preserve hull proportions.
Both isolated hulls pass the same Auto/Flat continuity and native extrusion
occlusion checks with the vessel-only eight-unit offset. Selection, asymmetric
sail/bow/raised picks and theme/context restoration pass; aircraft and orbital
size/depth settings are unchanged. This focused follow-up did not claim a new
expert review or repeat unrelated unchanged orbital acceptance.

See the
[canonical compact-ship acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#compact-vessel-overview-follow-up)
and
[production release receipt](Release-Operations#compact-ship-overview-models-2026-11-13).
