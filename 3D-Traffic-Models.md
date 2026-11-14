# 3D Traffic Models

LiveTrafficStan's aircraft, vessel, train and orbital markers use 27 original
low-poly models (5,016 triangles) in one 118,720-byte GLB. #713 added five
fleet trainsets. The first train-model release was application
SHA `bf1c2790e6cb74c309311911059a48fcf962d929`, published through successful
[deployment 43604148759](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43604148759).
The previous 20-model, 70,608-byte GLB was released as application
`cb1cdf9ef572bec2e9a1a97b83503a099a96fdba` through
[deployment 43457071246](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43457071246).
Publication and unchanged strict smoke passed on the Worker and public origins.
Earlier release outcomes remain preserved in the release history.

## Model coverage

- **Aircraft:** generic aircraft, light aircraft, heavy aircraft and helicopter.
- **Vessels:** generic, cargo, tanker, passenger, fishing, tug, sailing,
  pleasure craft and high-speed craft.
- **Trains:** `train` (204 triangles) for other passenger trains and
  `train-freight` (192) for reported freight, plus fleet trainsets chosen only
  from source-reported fields: `train-flirt` (320, Elron Stadler FLIRT),
  `train-pendolino` (416, VR S Pendolino), `train-intercity` (392, VR
  InterCity double-deck), `train-us-push-pull` (348, MBTA/LIRR diesel
  push-pull) and `train-us-emu` (224, LIRR M7/M9). Fleet sets are original,
  logo-free geometry tinted in operator liveries for each theme.
- **Orbital:** payload, rocket body, debris, unknown and Starlink spacecraft.
- **Featured spacecraft:** dedicated ISS and Hubble Space Telescope models,
  chosen only through the existing exact reviewed featured identity, never by
  name alone.

Apart from the two featured spacecraft and the fleet trainsets, these are symbolic category
silhouettes, not specific aircraft airframes, vessel identities or rolling
stock. They preserve the existing application taxonomy and color
meaning. They add no provider classification or inference.

## Placement and interaction

One persistent MapLibre WebGL2 custom layer renders the models; it does not add
DOM markers or a second map. Aircraft with positive finite reported altitude
are placed above the sea-level map sphere. Negative, zero or unavailable
altitude stays at ground level. Satellite positions use their modeled altitude;
vessels remain at sea level and trains at ground level. Train models appear
from zoom 9 only for trains with a reported or derived course. Model-only minimum screen extents are 40 CSS px
for aircraft, 34 for vessels, 48 for trains, 28 for ordinary orbital objects, 40 for featured
orbital objects and 30 for Starlink. Aircraft/vessels retain their existing
marker-scale treatment. Uniform scaling preserves proportions, and natural
physical size takes over when larger at close zoom. Flat fallback artwork,
vessel flags and stopped badges are unchanged. The vessel floor was reduced from
42 to 34 after production feedback: about 19% shorter overview silhouettes.
Long hulls then also became wider and shorter: while the floor enlarges a
vessel, an area-preserving overview stretch keeps it at most 3.5 times longer
than wide, without stretching height. Close-up hulls return to true
proportions.

Train overview shapes now use at most a 3:1 ratio while the floor enlarges
them, returning to native geometry at close zoom. Matched light/dark
desktop/phone views show about 29 x 10 CSS px instead of 24 x 6 and roughly
twice the visible model pixels. Labels begin at zoom 9 and no-course dots have
stronger contrast. This changes no bundled mesh or other model class.
[Train readability evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#elron-and-train-visibility-acceptance-710)

An airborne aircraft's country flag is drawn by the model layer beside the
lifted model, at the same 14x11 CSS-px size and bundled artwork, rather than
at its ground position below the drop line. The flat aircraft flag returns
whenever aircraft use the flat fallback.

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

The wide-ship follow-up measured cargo at 33.7 x 11.1 CSS px instead of
43.6 x 8.6, and passenger at 40.5 x 12.7 instead of 52.0 x 10.1; pleasure craft
are unchanged. At zoom 4.5 one ISS and one Hubble model are drawn and
click-select `ISS (ZARYA)` and `HST`. Exactly tied hits between the ISS and its
co-located docked modules prefer the larger projected model.

The aircraft-flag follow-up measured, in Light, Dark DPR 2, after a live theme
switch and on 390x844 mobile, each flag 29-41 px from its model at any
altitude. At 2,743 m (186 px lift, pitch 55) the flag is 40 px from the plane
and 163 px from its ground point. The same check passed against production
after deployment.

The live-trains follow-up rebuilt the GLB byte for byte with headless
Blender 5.2.3 (SHA-256
`8f87035f0f40240f85989a044dad397b7039b5e4fdbb10c004f449e77ef976a0`).
Real-browser acceptance with live train feeds passed all 39 checks across
Helsinki, Oslo, Boston, Long Island and 390x844 mobile. Train models painted
pixels at 33 of 34 on-screen anchors; the remaining one was a Long Island
anchor. A post-deploy check against production passed rendering, source
isolation, selection, theme, layer and HISTORY checks in Helsinki and Long
Island.

See the canonical
[compact-ship](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#compact-vessel-overview-follow-up),
[wide-ship and featured spacecraft](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#wide-ship-overview-and-featured-spacecraft)
[aircraft-flag](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#aircraft-flags-beside-lifted-models)
and
[live-trains](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#live-trains-acceptance)
acceptance, and the production receipts in
[Release Operations](Release-Operations#live-trains-2026-11-14).
