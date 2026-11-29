# Local Development and Testing

## Application-review regressions (#746)

The twenty accepted fixes in #747–#764 retain pinned cross-family challenges
and exact-SHA CI evidence. Final source validation passed lint, typecheck,
269 files / 3,271 tests, all four required metadata/country/vessel/orbital
checks, and build. Targeted deterministic coverage exercises provider
eligibility/cadence, denied marine readmission, stale orbital successes,
metadata-hook disposal, strict local timestamps, and release/rollback identity.

Opt-in real-Chrome fixtures prove the specific browser claims without live
provider requests. The controlled offline document at `/` was literally
reloaded offline with shell content and service-worker control intact;
legacy `/index.html` redirect handling remains separate evidence. Style
replacement restored selection, camera and custom sources/layers with one
map and one unchanged MQTT connection. Deferred geolocation lost camera
ownership to newer explicit navigation while retaining rounded session Home.

The native Find fixture measured 20 results at 390x568 and 390x517 visual
viewports on a 390x568 emulated screen. The local panel scrolled 0 to 1768px,
scrollHeight/clientHeight 1946/178; the document stayed at scrollTop 0.
Last result FIND20 was hit-testable; trusted mouse and Enter each selected
exact `aircraft:f00013`. Escape restored visible, hit-tested Layers-owner
focus, and inspector Escape cleared selection. This is emulated Chrome
mouse/keyboard evidence, not physical phone touch or full keyboard traversal.

[Canonical development evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/dev/docs/development-and-testing.md)
preserves measured limits and historical evidence.
[Production receipt](Release-Operations#application-review-remediations-746-2026-11-29)
separately records exact-main deployment and bounded live smoke; fixture
browser passes do not substitute for those checks.

## Elron and train visibility (#710)

All 3,082 tests in 251 files passed with bounded local concurrency, plus lint,
typecheck, the four required data validators and the build. No timeouts were
raised after two unchanged Earth-shading tests timed out under the first
unbounded run. Regressions cover stable service-date/trip identity, complete
protobuf headers, source clock preservation, separate cadence/back-off,
Estonia coverage, privacy and no invented train number.

Chrome 157 compared identical fixture reports/cameras in light/dark,
1280x900 DPR1 and 390x844 DPR3, zooms 9/11/13. Actual mesh pixels span
28.9-29.3 by 9.8-10.9 CSS px versus 23.4-24.3 by 6.0-6.7 before. Selection,
theme restoration, one map and off/on behavior passed. A targeted phone
rerun corrected a harness assertion about a nonexistent layer; blocked
analytics/marine warnings were not claimed as app defects.

The Tallinn phone fixture retained selection from first-report dot to
second-report derived course at exactly 60,000 ms. Only Elron was requested,
without visitor coordinates/credentials. Provenance and licence uncertainty
were visible; no runtime errors occurred. The saved real protobuf sample
decoded 15 positions with 15 stable service-day/trip identities.
[Full measured evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#elron-and-train-visibility-acceptance-710)
separates fixtures from the live production receipt in Release Operations.

## Compact aircraft details and wider aircraft views (#636)

All mandatory repository commands passed on the feature source, followed by
checked feature, ancestry, promotion and exact-main validation. Deterministic
coverage includes 100km/250km eligibility edges, 250km-to-135-NM outward
rounding, Worker/OCI acceptance of 135 and rejection of 136, marine pause
lifecycle preservation, transport fringe filtering, antimeridian and rotated
geometry, traffic action variants, accessible disabled reasons and generic
inspector regressions.

Real Chrome acceptance covered 390x844, 390x568, 568x320, 844x390,
coarse-pointer 1024x600/1280x720 and Tesla-like 1920x1080/1920x1200. Every
exposed action measured at least 44x44 CSS px. Captures retained one MapLibre
canvas, one overflowing details-body scroller, no panel/document horizontal
overflow and a hit-tested unobstructed 120x120 map region. At 568x320, the
In view surface measured 272x176 including its heading; tabs exceeded 48px
height and search measured 254x44. Settings remained on its prior shared 52%
landscape sizing contract.

This is emulated/coarse-pointer browser evidence, not a physical Tesla display,
OS magnification or keyboard proof. One short-landscape run remained in the
truthful traffic-paused state rather than selecting a live aircraft; selected
aircraft were measured at the other phone, landscape, coarse and Tesla-like
sizes. Production HTTP and 135 NM smoke passed, but a post-deployment
Browser-canvas DOM read timed out and is not claimed as rendered acceptance.

## Correctness regression acceptance (#603)

The six isolated corrections pass all eight mandatory commands and
214 files / 2,604 tests. Actual React/Chrome IndexedDB checks retain durable
observations during Enable/Clear overlapping retention. Deterministic
marine tests cover shared Retry-After, future clocks and native unavailable
static metadata through relay/browser reconnect.

Actual-App Chrome 156 fixtures in Light/Dark at 1280x900, 315x517 and 390x568
retain native selection, one map/canvas, source data and visibility across
themes without extra aircraft requests or MQTT connections. Delayed-style
desktop drag and emulated touch retain camera intent; untouched startup and
newer explicit destinations still frame. Modified keys retain target/pending
search ownership, plain zoom keys work, and real resize reports a viewport.
These are local fixtures, not physical-device, OS-magnification or new public
provider qualification. Existing #540/#554 phone-space limitations remain.

The combined enabled release passes 214 files / 2,614 tests. Exact-SHA CI is
retained through ancestry/promotion; unchanged-source browser evidence is
reused. Complete strict backup/primary production smoke passes but is not
rendered-interaction proof.
[Canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#correctness-regression-acceptance-603)
and [actual deployment](Release-Operations#reviewed-correctness-corrections-603)
distinguish the isolated measurements from the combined release.

## Shared themes, light sky and contextual Find

All eight required local gates pass, including 213 suites/2,576 tests.
Native Chrome 156 desktop and 390x568 emulated-phone acceptance verifies
effective Light/Dark sharing, visit-only storage isolation, legacy no-theme
links, explicit theme/Reset winning over delayed resolution, cached Copy
invalidation without cooldown reset, and captured Light/Dark/Light plus Return.
Actual pale-blue sky/background is visible, not merely asserted in style JSON.

Find-first desktop reopening and all six contextual categories pass.
The selected phone ISS is visible and unobscured near (195.165, 147.968) at
zoom 1.319645 on 390x568, accounting for the pre-fit traffic-pause notice.
Desktop ISS/Starlink zooms are about 3.49/3.46. One retained canvas and no
observed runtime exceptions pass. Controlled provider fixtures and synthetic
fresh-clock orbital catalogs are not evidence of fresh authentic elements.
Emulation is not a physical-device/OS/GPU qualification.

Exact-source GitHub CI remains required through promotion and ancestry-only
syncs; a new commit identity does not invalidate unchanged-source acceptance.
[Canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#shared-themes-light-sky-and-contextual-find)
and [public delivery](Release-Operations#shared-themes-light-sky-and-contextual-find)
separate the local contract from the deployed result.

After publication on 2026-10-27, six actual unmocked public cases pass in
native headless Chrome 156 at 1280x900: desktop Find-first reopening, current
ISS framing at zoom 2.511761, one real Dark public object creation, its one
resolution against saved Light with an unrelated units update, effective-Dark
Share view, and visibly pale-blue globe/background. Actual native vectors,
one retained canvas and zero observed runtime exceptions pass. The final
globe zoom is observer-staged; this is not physical-device/OS/GPU or another
mobile/captured-view qualification. No provider, orbital epoch or response was
fabricated, and no direct GP acquisition was forced.

The built-in Browser attempt was hidden/timed out and was not counted as
rendered evidence. Native observer startup/DOM-selector assumptions were
corrected, retaining completed cases rather than rerunning the whole matrix.
The deployment's initial METAR identity mismatch leaves its Actions run failed;
the unchanged complete strict smoke later passes both live origins against
the identical production-input build. The release receipt preserves that
distinction and the separate operational follow-up.

## Necessary menu copy (#594)

Two independent critics and one defender challenged default, expanded and
conditional copy for task value and actual source obligations, not merely
line length. Regressions forbid toggle/ready/tutorial echoes while retaining
facts, specific actions, meaningful errors, accessible descriptions and
required source/privacy/safety information. Native source-App Chrome156
inspection retains111 copy/action scenes; one67-scene corrective confirmation
passes six Light/Dark desktop/short-phone layouts at2026-10-26 00:30:24 UTC.
Ordinary menus measure60.87%/56.89% overlays and160/175px useful scrolling
bodies at315x517/390x568, with120x120 hit-tested map space. Final missing
in-scroller checks at00:34:18 retain the real blocked-location response and
all three corrected273x44 checkbox/history-select targets at315x517.

Use `checkVisibility` before choosing overlays/scrollers: closed native
details descendants can retain client rectangles. Earlier phantom-provider
geometry and three mis-sized tail labels are withdrawn, not product defects.
Actual Center AX description passes with Settings closed. One retained map/
canvas, unchanged final camera/preferences and zero observed exceptions pass.
Controlled object protocols, native vectors/relief/worker/clock, focus/device
emulation and DOM-staged intermediate scroll positions remain qualified;
native end scrolling is separately proved. This is not physical-device/GPU/
OS-popup or persistent permission-state proof, or resolution of #540/#554.

All eight local gates pass213 suites/2,566 tests and the production-input
build with existing warnings. Reuse unchanged provider/PWA/sharing evidence.
[Canonical criteria](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#necessary-menu-copy-594)
and [public release](Release-Operations#necessary-menu-copy-594) keep local
inspection separate from actual deployment.

Actual unmocked public acceptance finishes nine menu cases at2026-10-26
00:58:51.723 UTC on application`e26e233877a53fe4332930e1e06ca47b1226260f`.
Light1280x900 and Dark315x517 retain the same native map/canvas, exact new
assets,813/285 rendered vectors and zero observed runtime exceptions.
Phone tasks measure60.87% overlays,178px bodies minus18px padding for160px
useful content,44px primary actions and120x120 hit-tested map space.
Provider details is51.67%; closed-Settings native Center AX passes.

Two observer failures assumed desktop tab IDs were phone controls. Preserve
them and all six completed cases, then finish only three missing cases using
the visible phone actions on the same document. Final network counting covers
only that resumed window: one ordinary aircraft GET, no lookup/share/board.
Do not infer zero traffic during interrupted/disconnected periods. Non-theme
preferences match the actual00:58:48 Dark baseline, not a fabricated absent
startup record. Public top scrolling is staged; native mouse/emulated touch,
transport/worker/clock and explicit focus/device emulation remain qualified.
No new PWA/update, sharing, forced GP, board Load or physical-device/GPU/
OS-popup qualification is claimed; reuse the accepted unchanged evidence.

## Default Relief and direct view links (#585/#587)

The source-App Chrome 156 menu batch retains 54 scoped observations across
Light/Dark at 1280x900, 315x517 and 390x568, including hidden layers and denied
location permission. Actual default-on, session-off, reload-on and Reset-on
paths pass; bounded source-zoom-7 DEM and no geometric terrain remain.
Ordinary fixture menus retain one scroller, at least 160px useful phone body,
two-line default helpers and corrected map-space measurements.

Direct-view acceptance adds 14 bounded functional/layout cases, independently
qualified curated/Starlink, newer current positions, ordinary-link regression,
Copy/fallback, Return, saved preferences, Flat and cancellation. Local
Worker-handler/SQLite fulfillment is not Cloudflare D1 transport or billing.
The corrected six-layout receipt includes the absolute visible brand title:
captured Light/Dark overlays are 59.35% at315x517 and56.69% at390x568, bodies
160/175px, 44px actions and a hit-tested120x120 map region. Cached Copy survives
theme/size placement. Earlier incorrect map-space observations remain
withdrawn, not silently passed.

All eight final gates pass213 suites/2,543 tests plus the all-feature native
Worker dry run with synthetic storage IDs. Two default-parallel runs time out
in different unchanged tests; the final existing runner uses `--maxWorkers=2`
without weakening assertions/timeouts. Initial JS596,851 Node-default-gzip
bytes is +306/0.0513% against the accepted menu/Relief base; CSS21,987 is +80.

Actual unmocked public acceptance completes at2026-10-25 21:30:55 UTC:
STARLINK-1500/45744 creates one native201 in265.2ms, cached Copy creates none,
actual root302 and one native resolve200 in179.7ms automatically enter the
same exact Starlink owner's newer current model. Saved ORBITS-off preference
bytes remain unchanged; native Returns retain valid selection, and sender
Return restores its prior camera. Dark315x517 capture retains59.35% overlay,
160px body, hit-tested44px actions and120x120 map space. Native vectors/DEM
confirm default Relief and concise Layers; four ordinary cache-only catalog
reads span sender/recipient, with zero observed runtime exceptions.

The ordinary wide-view selected-satellite-plus-Layers observation is69.75%
with no qualifying120x120 region, not a pass for #540/#554's independent
composition criteria. Initial exact selection/camera are App-callback staged;
subsequent controls/transport/clock/worker are native. No provider fixture,
forced GP, board Load or new account qualification is used. Reuse unchanged
curated, full-menu, provider, camera and PWA evidence; desktop/emulated touch
does not prove physical-device/GPU, OS clipboard or native-hidden behavior.
[Canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#direct-view-from-here-links-587)
and [actual release](Release-Operations#default-relief-and-direct-view-links-585587)
keep the running application separate from later documentation.

## Soft Earth night shading (#570)

The focused client refinement passes required local gates, 212 suites /
2,431 tests, retained lint warnings, four data checks and a production-input
build. Initial JS is 595,822 Node-default-gzip bytes, 248 fewer than the
596,070-byte predecessor. The 11-URL /3,757,126-byte shell stays below 4MiB.
No dependency, provider, renderer, timer or production input changes.

The first native polygon candidate visibly banded; preserve it and its
obsolete observer Return-selector failure. One coherent decoded-image
correction passes eight actual source-App/native Chrome 156 cases:
1280x900 and 315x517, DPR 1, Light/Dark wide Earth and captured Pause/style/
resize. The wide images prove the soft edge; fully night-facing captures do
not claim a visible transition. The alpha field is 256KiB and RGBA image
1MiB, with no image download. Thirty generation samples give median 1.8ms,
p95 2.0ms; paused rAF intervals are not an active-render/GPU benchmark.
Validated synthetic catalogs avoid GP, sharing and board work.
Only the pending high-eye crossing resumes on the same document: two
Light/Dark images visibly span day/night, with actual-App staged selection
and native capture/Pause/theme/Return. The premature pick failure remains.
An entry-inclusive 2.4s moving sample has 120 native renders, median 16.7ms,
p95 30.7ms and maximum 287.4ms intervals, not a controlled steady-state/GPU
comparison or an attributed shading regression. No catalog reads are added.

The deployed application `c5bfdac6098e15161e5e2b71eb06ef9c30b269e2` passes the
bounded unmocked public check at 14:20:28-14:20:36 UTC on 2026-10-24. Four
inspected wide/captured images use actual Light 1280x900 and emulated-touch
Dark 315x517 at DPR 1. IRNSS 1B /39635 is the current high-eye model, about
35,830km, with selection staged through the actual App callback. Native
capture/Pause/theme/resize/Return retain one image/raster and canvas, visible
vectors, held modeled time/image, native transport/clock/worker and zero
exceptions. The two ordinary cache-only curated/Starlink GETs return 200;
controls add none. No sharing operation, board Load or forced GP work occurs.
This is changed-rendering acceptance, not another marker-pick or installed-
update matrix, physical-device/GPU benchmark or optical-lighting proof.

Reuse unchanged #563 selection/provider/preference/installed-update evidence,
not another matrix. Independent #554 remains unaccepted; desktop emulation
is not physical-phone/OS/GPU or optical proof.
[Canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#soft-earth-night-shading-570)
and the [actual public delivery](Release-Operations#soft-earth-night-shading-570)
retain the distinction from local fixture work.

## Shared orbital entry, inspector actions and Earth context (#563)

Required local gates pass212 suites /2,429 tests, typecheck, lint with retained
warnings, four data checks and the production-input build. Initial JS is
596,070 Node-default-gzip bytes, +2,241 /0.37738% against593,829; the
11-URL /3,757,959-byte shell remains below4MiB. No new dependency, provider,
physical worker, D1 schema/cap or production flag is added.

The21-case local Chrome156 coverage combines nine final receipt/session
confirmations with twelve accepted unchanged cases. Light/Dark desktop/
315x517/390x568 cover header Share/Copy/fallback, one scroller,44px actions,
exact satellite session activation without saved-preference change, manual
off/re-enable, native style rehydration, quiet day/night, Pause, curated
Return/Escape, Starlink X and exact raw Return, plus newer-Center fencing.
The actual1280/1920 desktop cases are distinct from phone emulation.

Aged-fixture tracing catches an older effect clearing a new ref before the
receipt/layers commit; exact displayed-receipt ownership fixes it without
renewing deadlines. Native positive and settled opposite-side controls exclude
the target while70 other symbols remain queryable. Preserve pre-paint and
earlier observer failures; do not weaken guards or repeat completed cases.

Independent#554 remains: expanded wide orbital details occupy69.75% at315x517
and64.97% at390x568, with180/195px bodies and no120x120 contiguous map region.
These qualify changed selection/actions, not the full normal map-space gate.
Device/focus/clipboard fixtures are not physical-phone/GPU/OS or public
acceptance. Local REFRESH already has the new asset before/after; it does not
prove a production installed upgrade.
[Canonical measured evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#shared-orbital-entry-inspector-actions-and-earth-context-563)
retains reports and limitations; actual public delivery is recorded separately.

Actual public acceptance completes at13:14:36 UTC on application74f67dd /
Worker9d982778 after successful deployment40096826810. Real SL-14 R/B /
NORAD16882 proves one201 creation/cached Copy/selectable URL, one200 resolve,
saved-off session activation without preference change, desktop Return and
phone X with exact retained selection and raw camera restoration. Four
ordinary cache-only catalog200s span sender/recipient; controls add none.
Wide Earth visibly shows the quiet boundary; captured sources/time agree
with Pause, without a claimed visible terminator crossing in those poses.
Light desktop's actual PNG/window is1200x1216 at DPR1, not nominal1280
filenames; Dark315x517 is emulated touch. Phone reads identify only two
controller refs;#554 remains qualified.

A genuine retained controlled predecessor consumes trusted REFRESH APP,
changing actual asset/time origin while retaining byte-equal preference/
history settings, root control, IndexedDB identity and history epoch1.
Native writer revisions3-to7 are not preference loss or historical-content
proof. Public transport/clock/worker are native, without catalog/fetch/
clipboard/MQTT fixtures or site-data clearing.
[Actual release](Release-Operations#shared-orbital-entry-and-earth-context-563)
retains exact checks, inputs, rollback and evidence limits.

## Exact object sharing (#553)

Historical initial-release evidence follows; #563 changes incoming satellite
activation, not the facts recorded in this receipt.

Actual protected setup40081713255 and enabled deployment40082635395 passed
on2026-10-24. Public native acceptance completes at10:11:03 UTC: three normal
desktop senders create201 links; cached Copy adds no creation; root GET/HEAD
handoffs return uncached302; each recipient document resolves once. Aircraft
Light1280x900 and vessel Dark390x844 open exact current details. Orbital
Light315x517 keeps ORBITS off, dated context and zero catalog requests.
All saved points are hit-tested uncovered, with one canvas, unchanged actual
preferences, cleared token fragments and no uncaught runtime exception.
Native resolution times394.6 /174.4 /258.5ms are public observations, not the
local timings below or a future guarantee. Three additional explicit receipt
probes are also resolved counters, not people.

The genuine controlled461b56a tab uses native REFRESH APP to load479a03b and
changed assets/time origin, preserving preference/history-setting bytes, root
scope/control and IndexedDB identity. Compare history invalidation metadata
separately: a native writer/revision/write change with retained epoch is not
preference loss. Resume the already consumed update after an observer-only
correction; do not restage a false old tab. Initial observer failures remain.
Native Analytics POST204 payloads contain no relevant short-link token; no
new statistics-ingestion or custom-event claim is made. Software WebGL/device
emulation is not physical-device/GPU/OS clipboard/keyboard proof.

Accepted local source passes all eight required checks, 209 suites / 2,380
tests, enabled exact-production-topology Worker dry run and 29 native Chrome 156
cases. Shared production SQL runs on real SQLite for atomic admission/counters,
collisions, TTL, retention and failures. Protected-operation metering is
simulated locally, not actual D1 cost/headroom evidence. Public setup output
is regression-tested to exclude existing object statistics/account usage.
The exact private-console queries also execute with 30-day/top-10 bounds.

Native production-built App/local workerd-D1, actual vectors and SGP4 cover
all three recipient kinds in Light/Dark desktop, 315x517 and 390x568; Copy/reuse/
fallback, exact current-owner selection, dated ORBITS-off context, hidden/
filtered/missing targets, navigation/Home races and sender A-to-B-to-A.
Same-batch layer off/on and 30-second pending-intent expiry cannot cause late
selection. The latter retains ordinary 20-second aircraft attempts.

One canvas/map, unchanged preferences, no forced lookup/catalog load, 44px
actions, 16px URL input, one scroller, reachable credits and a hit-tested
120x120 map region pass in accepted recipient layouts. The existing390x568
expanded orbital-sender/wide-view-notice limitation is separately #554,
related to #540: 64.97% union and 195px body still leave no 120px-tall map region.
Its sender geometry is accepted at 390x844, not falsely on that short phone.

Initial JS is 593,829 Node-default-gzip bytes versus 587,954 at base 0bad8d1:
+5,875 / 0.99923%, below the exact 593,833-byte 1% boundary. Final privacy-only
operations changes retain accepted browser bytes. Eighteen local resolution
timings are 31.4-482.8ms, median 43.5ms, not a production latency promise.
The default-concurrency full rerun hit the unchanged Starlink replay's 5s
timeout; all 2,380 pass at `--maxWorkers=2` without changing tests/timeouts.

Preserve original observer failures and reuse accepted cases. Local waiting-
worker housekeeping is not public installed-update proof; the clipboard port,
focus/touch/device emulation are not host clipboard/physical-phone/GPU/
OS-keyboard acceptance. Real protected qualification and public link/update
acceptance are separate [delivery evidence](Release-Operations#exact-object-sharing-553).
[Canonical full evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#exact-object-sharing-553)
retains these limits.

## Travel-aligned Earth-facing view (#549)

All eight mandatory local gates pass204 suites /2,323 tests. Adjacent worker,
domain, native-camera and captured-details regressions cover Earth rotation,
cardinal/stationary/radial/wrapped/high-latitude velocity, exactly one SGP4
call per modeled position, unchanged pinned position/inertial speed, circular
interpolation, missing/invalid headings, manual offset, accepted-basis fencing
and same-azimuth initial nadir fallback. Matched production-input initial JS
is587,941 Node-default-gzip bytes, +268 /0.0456%; CSS remains21,629 bytes.
Do not compare Vite's gzip estimate with the Node-default baseline.

Eight accepted native Chrome156/MapLibre6.10 cases complete at19:57:10 UTC
on October22: six actual-App/SGP4 fixture cases in Light/Dark1280x900,
315x517 and390x568, plus explicitly synthetic wrapped359/1-degree and
latitude-limit/unknown-direction corners. The real-model fixtures include
OAO3 /6153, STARLINK-4334 /53665 and high BEIDOU-3 M10 /43246 and
M15 /43648; do not relabel the actual phone M15 hit as M10.

Prove forward with actual native eye-to-surface-target azimuth, or projected
forward screen-up at nadir, not `getBearing() === travelBearingDegrees`.
Native map bearing is at the target rather than the orbital eye. Exact pose
reads must Pause, await acknowledged readiness and two animation frames,
then use the currently displayed component position; playing React reporting
is slower than native interpolation. Maximum logged eye/height errors are
0.000002915m /0.000000008m and heading error is below0.001 degrees.
Manual offsets survive modeled movement, Pause/Play, actual style replacement
and resize. Full raw Return errors are zero, with exact handlers/FOV/max pitch.

The batch retains one canvas/scroller,44px actions, readable two-line default
intro, no overflow and a hit-tested120x120 map region. Compact phone overlay
union is at most38.82%. Frame p95 is17.8-18.7ms and the largest interval34.4ms;
each2.4-second playback sample makes exactly three selected-only position
requests. Controls add no catalog reads beyond the observed startup baseline.
Six cases use re-signed bundled element fixtures; two inject synthetic corner
poses. This is not public-source, physical-phone/GPU or optical-accuracy proof.

Keep the original observer startup-count and overlapping-object-hit failures.
Use an observed request baseline rather than guessing the startup total.
Set up a sufficiently isolated native pick without changing product selection;
retain completed cases and finish only missing evidence. Device emulation
ends when its CDP socket disconnects, so a later probe's layout is not proof
of the earlier case's dimensions. Reuse unchanged accepted lifecycle evidence.

Actual public release/update/source evidence is recorded separately in
[Release Operations](Release-Operations#travel-aligned-earth-facing-view-549)
and [the #549 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/549).
The [canonical test contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#travel-aligned-earth-facing-view-549)
also records accepted local evidence, not a fabricated production result.

Actual native public acceptance completes at20:23:14 UTC on October22,
without fixtures or transport/clock/worker overrides. High BEIDOU5 /36828
passes Light1280x900 projected travel-as-screen-up; low STARLINK-5605 /55411
passes Dark315x517 actual eye-to-target forward azimuth. Both retain a6-degree
manual offset through2.5seconds of modeled movement and Pause/Play. Actual
heading error stays below0.001degrees, native eye/height residuals below
0.000001m, and all raw Return errors are zero. Four identifiable controller
references and the existing navigation revision remain. One canvas/scroller,
44px actions, no overflow and120x120 map space pass; phone overlay is38.82%.

The genuine controlled predecessor remains in its original tab from stage
through trusted **REFRESH APP**. Script changes from`index-8zXhQkZc.js`
to`index-Dp-0UGNh.js`; document time origin changes and actual saved preferences,
root scope/control and history DB name/version remain byte-equal. This clean
profile does not prove historical row contents. Exactly one ordinary200 per
catalog occurs; controls/theme/layout add none. No forced GP acquisition,
airport-board Load or repeat deployment is needed. Emulation/read-only
observers are not physical-device/GPU/OS-keyboard or optical-accuracy proof.
Reuse the accepted local mouse/touch/style/resize/lifecycle evidence.

## Unified compact Find (#578)

The initial unified build passes **213 files /2,529 tests** and has
598,372 Node-default-gzip JS bytes, +1,061 /0.1776% against #574's597,311.
The user's screenshot rejected its paragraph-heavy expanded results.
The plain-row correction passes all eight mandatory local gates, **213 files /
2,530 tests**, and has **597,388 Node-default-gzip JavaScript bytes**:
984 fewer than that initial build; CSS is **21,907**, 205 fewer.
The11-URL shell is3,762,196 raw bytes.
No new dependency, provider, Worker route, binding, persistence or scheduler
is added. Compare the same compression settings, not Vite's display estimate.

Deterministic regressions cover one input without class/scope/method pickers,
compatible one-per-class routing, textual identifier hints, exact deduplication,
stable mixed ranking, 20-row pages, registry flags versus physical locality,
raw received arrays and unchanged map-filter eligibility. Coordinates stay
local. Immediate duplicate-submit, synchronous-error recovery, Clear and
independent aborts retain existing deadlines. The place model checks
hidden/offline/paused state before Photon; offline coordinates remain usable.

Native Chrome156 actual-App fixtures use Light/Dark1280x900,315x517 and
390x568, real vectors and mouse/emulated touch. Accepted evidence includes
local-only typing; explicit fixed POST/static demand; mixed paging and caps;
flags/full IDs/source clocks; one44px Clear,44px row actions and16px phone input;
one body scroller; retained canvas; native ship Locate and aircraft last report;
static/orbital details and Back; local/offline coordinates; pending object/place
edit/Clear aborts; and immediate-error recovery. Search never enables ORBITS.

The focused correction's six native Light/Dark desktop/315x517/390x568
layouts have zero row paragraphs/disclosures,85.36-99.11px first mixed rows,
44px actions,16px phone input, one scroller/canvas and no horizontal overflow.
Native Locate retains row/query/action focus and one original-clock age label;
full credits and normal details/phone Back remain available. A linked DOM
assignment blocked the observer before Locate; returning `void` resolves only
the pending Locate/dependent-credit observations on the retained App.
No product edit or repeat of the six accepted layouts was needed.

Original observer failures remain: padded coordinate fit is not raw-center
equality; ranking does not put every ship first; long identity text may scroll;
and an initially usable/hit-tested action is not a whole-row first-fold promise.
Qualified Photon locality is checked before existing committed-navigation
cancellation. The missing locality/page observation was completed separately
on the retained App; already-accepted ship/aircraft navigation was not repeated.
No third polish cycle or product change followed those observer corrections.

These fixtures do not prove public providers, physical-device/GPU, OS keyboard,
actual hidden-page behavior or the complete independent #540/#554 map budget.
The [canonical contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#unified-compact-find-578)
and [#578 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/578)
separate source/local evidence from actual released acceptance and publication.

Actual corrected applicationcc3a438 /Worker8f35ac8c passes a bounded
unmocked public LOKI367772280 identity/Locate milestone at11:07:57 UTC on
2026-10-25. Dark315x517 and Light1280x900 retain a single85.36px plain row,
44px action, original22:07:41 report versus11:07:56.069 retrieval, full credit,
query/row, one canvas, native transport/clock/worker and zero exceptions.
Phone keeps action focus/preferences and the report's uncovered projection;
desktop retains the raw camera through resize/theme and has a347.75px
content body. One identity POST and one explicit position POST return200;
no orbital request occurs. Reuse initial #578's genuine update/provider
evidence. This is not physical-device/GPU/OS-keyboard, complete #540/#554,
continuous provider-health or new analytics-ingestion acceptance.
[Actual delivery](Release-Operations#unified-compact-find-578)
distinguishes the initial user-rejected presentation from this correction.

## Explicit outside-view ship Locate (#574)

This dated receipt preserves the former class/scope UI as historical evidence.
The unified Find above replaces its pickers, not its qualified position
transport, original clocks or navigation ownership.

All eight mandatory local gates pass **212 files /2,506 tests**. The matched
initial JS grows **1,489 Node-default-gzip bytes /0.2499%** to597,311 bytes,
below1%; CSS is unchanged. Strict Worker/provider/controller/intent/component
tests cover exact identity/window/original clock, zero/one point, full credits,
byte/deadline bounds, missing versus errors, cancellation and shared backoff.
All-feature native-source Worker dry run passes without deploying or
qualifying its synthetic KV namespace as a real production resource.

**26 actual-App native Chrome156 fixture cases complete at
2026-10-24 21:52:51 UTC.** Light/Dark1280x900,315x517 and390x568 Locate
retains list/query/button/focus/preferences, issues one fit and projects the
report onto uncovered canvas. Phone overlay unions are60.87%/56.89%, useful
content160/175px, one scroller/canvas,44px Find actions,16px input and a
hit-tested120x120 map region, without horizontal overflow. Native final-row
scrolling and disclosure add no position requests.

Empty/errors/unsupported latitude keep context. A delayed result after a
controlled180px visual-height reduction keeps selection/trail/stable label
with zero camera commands: framing preflight precedes destructive commit.
Newer-intent cancellation, exact A-B-A owners, actual pending repeat Enter,
older one-shot geolocation, ignored-abort timeout and shared observed8s
Retry-After beyond5s cooldown pass. Received stays identity-only, aircraft
last-report and explicit-only orbital Load remain. Final native rendered
vector count is1,474, with zero observed runtime exceptions.

Retain observer failures. HISTORY cleanup initially left controls disabled;
two vacuous offline/hidden claims were withdrawn and confirmed only after
actual request-start guards. Complete CDP Enter events include carriage-return
text. A race must prove each operation really started before invalidation.
Selection/HISTORY/Use Location are callback-staged, visibility is controlled,
and device/focus/network are emulated. This is not physical-device/GPU/
OS-keyboard/geolocation or physical-hide proof. No new provider probe is
needed for fixtures; the existing three anonymous feasibility reads remain.

Actual unmocked public acceptance completes at22:11:45 UTC on2026-10-24,
applicationd91f5a4 / Workerb05501e6, after successful deployment40137357306.
One exact-MMSI search and one position POST both return200 for LOKI367772280;
there is no query-bearing browser resource URL. The427-byte position response
has original observation22:07:41 UTC, retrieval22:11:38.229 and full Open
Waters attribution; retrieval does not manufacture freshness. Dark315x517
native emulated-touch Locate preserves the same row/list/query, button focus,
saved-preference bytes and one canvas. The273x44px action produces zoom9.788
and an uncovered projected report at157.5x138.48px, with129 rendered vector
features and no overflow/runtime exceptions. Source disclosure exposes the
exact original/retrieval clocks and not-live caveat without another lookup.
Light1280x900 resize/theme retains raw camera, canvas and mounted result DOM;
Find is normally closed by Settings, not claimed as visible desktop Locate
acceptance. There are zero orbital catalog requests; ordinary eligible
traffic reception remains permitted. Transport, clock and workers are native,
not fixtures. Reuse accepted local desktop/Light-Dark and unchanged #563
installed-update evidence; emulation is not physical-device/GPU/OS proof.

The [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#explicit-outside-view-ship-locate-574)
and [actual delivery](Release-Operations#explicit-outside-view-ship-locate-574)
separate these results from released public acceptance and publication.

## Focused Find and actionable satellite navigation (#544)

All eight mandatory local gates pass204 files /2,301 tests. The focused
ObjectFind/TrafficControls regressions cover one selected class/scope,
exact identity/origin forwarding, disabled age/pause reasons and loaded-off
Enable. App revalidates the authoritative owner/current snapshot at activation,
commits navigation before selecting and reuses existing phone inspector/Back
ownership. No map, provider, clock, cadence, storage or dependency changes.
Matched production-input initial JS grows359 default-gzip bytes /0.0611%;
CSS grows55. Do not compare Vite's gzip output with a Node-default baseline.

Ten accepted native Chrome156 source-App cases at20:23:57 UTC on October21
include Light/Dark1280x900,315x517 and390x568 Go/details/Back, cold Enable,
fulfilled loaded-off reuse, explicit old-element disable and current
traffic/qualified aircraft last-report/identity-only ship regressions.
Phone fixture overlay union60.87% /56.89%, useful body160/175px, a hit-tested
120x120 map region, one canvas/scroller,44px actions,16px inputs and no
horizontal overflow pass. Actual rendered OpenMapTiles features number32.
These controlled fixtures are not public-production or physical-device proof;
the independent wide-view phone issue #540 remains open.

Ordinary coordinate navigation uses padded `fitBounds`: verify the committed
target or rendered point, not equality with the raw padded map center. Retain
original observer failures; a resumed network counter missing earlier vector
responses is not proof that native tiles stopped rendering.

Actual public native acceptance at20:51:55-20:51:59 UTC, without fixtures,
passes ISS25544 in Light1280x900 and unique-owner STARLINK-1090 /44968 in
Dark315x517. Both Go actions move the actual map and open exact-owner existing
details; phone Back restores query and close restores visible result focus.
The actual COSMOS100460 epoch is551.09hours old: its complete22-day/14-day
reason and disabled273x44px Go are visible/hit-tested. The unchanged14-day
rule is not weakened; newer source elements remain independently #545.
Native transport/clock/workers, vectors, one canvas/scroller,44px controls,
16px input and no overflow/runtime exceptions pass. Class selects are
DOM-staged; pointer/text/touch use native input with explicit focus/device
emulation. No physical-device/GPU/OS-keyboard/native-select-popup claim.

Only two ordinary cache-only public catalog reads occur, one per route,
both200; theme/layout/Go/Back/query changes add none. Retain the failed gated
counter assertion: recover the actual same-document native Resource Timing
entries and observe subsequent requests, rather than repeating Enable/reads.
The DOM-serialization and compile-splice failures are observer-only and retained.
The original controlled predecessor tab is lost before acceptance. Same-profile
ordinary reopen already loads current assets, then a real waiting-worker
REFRESH changes time origin and retains byte-equal saved preferences/settings,
root ownership and history DB name/version. This is not an uninterrupted-tab
asset transition within REFRESH or historical-row-content proof; reuse #535's
unchanged update evidence. See
[Release Operations](Release-Operations#focused-find-and-actionable-navigation-544)
and [the #544 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/544).

## Discoverable satellite search (#539)

The small existing-interface correction passes all eight mandatory local
gates,204 files /2,290 tests and the matched production-input build. Initial
JS is587,314 Node-default-gzip bytes, +23 /0.0039%; CSS is byte-unchanged.
Only ObjectFind/TrafficControls, adjacent tests and four directly related
documents change. No App, map, provider, controller, endpoint, dependency,
dataset, preference or persistence change is made.

Native Chrome156/App/MapLibre evidence covers1280x900,315x517 and390x568 in
Light/Dark: promoted initially closed desktop entry, explicit satellite
class, readable pre-load query, unchanged input/draft through cold loading,
ISS/name/NORAD25544, truthful zero/Clear, draft retention across class/theme/
layout,44px controls,16px inputs, keyboard focus, one scroller/canvas and no
horizontal overflow. Cold typing makes zero requests; the final loaded
filter/class/theme/layout batch adds zero API calls. Result text in the DOM
does not by itself prove a phone row/action is visible: scroll the existing
body and hit-test before making that claim.

**This is scoped search acceptance, not a full phone map-budget pass.**
The actual315px predecessor and candidate retain identical44px wide-view
notice,44px heading and180px body rectangles. Including the notice gives
69.38% overlay at315x517 and64.64% at390x568; neither leaves120x120 free
map space. The390px body is195.36px; no separate390px predecessor comparison
is claimed. [#540](https://github.com/vasilyevstan/LiveTrafficStan/issues/540)
records the independent pre-existing layout issue, not a new regression
or a repair folded into #539. Desktop120x120 hit testing passes; its earlier
ratio omitted the notice and is not complete-union evidence.

Preserve observer-only placeholder/text, fixture negotiation, independent
Starlink retry and modifier failures. Fixtures must negotiate the actual
configured media type and retain Vary/HTTP-clock/source headers; default
legacy JSON is not schema-3 evidence. Use the existing independent retries,
not a product edit or forced provider acquisition. Reuse completed cases
and recover only missing observations. Class changes here use controlled
DOM changes; focus/touch emulation is not physical-device/GPU/OS-keyboard
or native select-popup proof. Actual public update/search and runtime are
recorded separately in
[Release Operations](Release-Operations#discoverable-satellite-search-539)
and [the #539 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/539).

Actual public Chrome156 at17:28:25-17:28:31 UTC on October21 passes Light
1280x900 and Dark315x517 with native sources/clocks/workers and no fixtures.
The real ISS identity and enabled44px Go action are separately scrolled
and hit-tested. Only two ordinary browser catalog GETs occur; matching,
Clear, class/theme/layout changes add zero requests. Camera is unchanged
and no navigation/board Load is invoked. Complete desktop overlay is24.97%
with120x120 map space; the315px #540 exception remains69.38%/no free region.

The genuine first-install predecessor is uncontrolled: activated worker,
no waiting/installing worker and no REFRESH APP action. The unchanged
`useAppShell` requires both a controller and waiting worker for that action.
The initial observer's contrary deadline assumption is preserved, not fixed
by changing product code or restaging a controlled predecessor. One ordinary
browser reload with cache retained changes asset/time origin and controller
false -> true; byte-equal saved preferences, root scope and history database
name/version remain, not historical contents. Reuse #535's unchanged
controlled waiting-worker update acceptance instead of falsely claiming it
was repeated here. Future checks must record live controller/waiting state.

## Orbital view refinements (#529)

Accepted local gates pass 203 suites /2,277 tests, lint/typecheck, the four
required data checks and matched production-input build. Initial JS is
586,647 Node-default-gzip bytes: cumulative +1,355 /0.2315% against the
585,292-byte whole-task baseline, below 1%. No dependency, renderer, worker,
provider protocol, persistence or static-import chunk was added.

Native Chrome 156 proof has 28 completed cases: useful aspect-aware high-Earth
framing, mouse-only inversion and low read-only ground context qualify;
true-height peers do not. High/raised-limb peers disappear and a low glyph
collapses to nine colored pixels, so no peer source/worker or subpoint
substitute shipped. A 100m building projects to approximately 0.19-0.34 CSS px
at the 400km prototype; physical heights are not exaggerated.

Actual App fixtures pass high/low curated and Starlink captures, inverted
mouse crossing nadir, unchanged touch/arrows, current-theme/style/portrait
handoff, native tile readiness and exact raw/FOV/pitch/sky/handler Return.
The available high BeiDou fixture is M10 /43246, not the unobserved M21;
the focused Starlink is STARLINK-31733 /59486. Five captures retain horizontal
eye error below 0.117m and height below 1m, with zero raw Return error.
One canvas/four existing controllers remain; same-query aircraft attempts
are 20,003/20,002ms apart. Compact overlays measure 16.05% desktop /38.82%
phone, with 44px actions, no overflow and a hit-tested 120x120 map region.
In View is unavailable during capture and its ordinary controls return.
Ineligible entry starts neither aircraft nor MQTT acquisition.

These are deterministic-fixture/native-renderer receipts, not production
supplemental-provider parity, physical-device/GPU or optical accuracy proof.
Fully settled native layout/tile acknowledgements matter: an early phone
region read failed before actual resize handoff and was corrected only in
the observer. Original failures remain archived. Tile encoded-length zero
is unobserved transfer, not zero network. No new p95 claim is made.
Unchanged #514 clock/expiry/worker evidence is reused, not repeated for
branch synchronization. [Actual public delivery](Release-Operations#orbital-view-refinements-529)
is recorded separately.

Actual public Chrome156 acceptance at03:26:44-03:32:03 UTC on October21 uses
BEIDOU 5 /36828 and STARLINK-34695 /64916 from the native Space-Track owners,
with native transport/clock/workers and no fixtures. Inverted mouse/nadir,
unchanged phone touch/arrows, high Light desktop/Dark315x517 framing,
Pause/Play and both exact raw Returns pass. Eye error stays below0.081m
horizontally and1m vertically; original FOV/pitch/handlers/current base sky
restore. One canvas and two identifiable traffic-controller references
remain. Unchanged local four-controller/cadence evidence is reused, not
mistaken for complete public supplemental-provider parity.

Public phone overlays are38.82-41.51%, with44px actions and120x120 map space.
A genuine old tab updates from index-Bfz6FefH.js to index-TlqYvlfC.js with a
new time origin and byte-equal preferences/root scope/database identity.
There is no historical-row-content, physical-device/GPU or optical proof.
The first immediate after-Pause sample fails before the observer waits for
the native/React handoff; continuation confirms the existing held pose after
actual readiness/two frames, then finishes only Return and Starlink.
The accepted update/look/aspect evidence and original failure remain;
no product change or repeated whole acceptance occurred.

## Static Find without markers (#526)

Required gates pass 203 suites / 2,264 tests and the unchanged
production-input build. Main JS is 585,635 Node-default-gzip bytes versus
585,292: +343 / 0.0586%, below 1%. CSS, workers, dependencies and persisted
schemas are unchanged. Focused regressions cover independent shared Load,
off-layer state, exact typed ID/opaque-origin actions and unavailable versus
successful-empty catalogs.

Actual App/MapLibre in Chrome 156 covers both themes at 1280x900, 315x517
and 390x568 with real static assets/vector tiles, empty aircraft and
unavailable marine fixtures. Native Load/text/result/repeated-result,
airport Back/X and focus preserve hidden/unpickable marker layers and
byte-equal preferences. Explicit failure/retry and pending-load class
switches do not create another loader. Full phone bodies are 180px/195.36px,
with <=61.24% overlay union and a hit-tested 120x120 map region.
Supplemental settled-target/style/viewport checks preserve the raw camera,
one canvas and four controllers.

Class-picker change and the out-of-view `jumpTo` are explicit fixture setup,
not claimed OS-popup keyboard/manual-pan evidence. Emulation is not a
physical-phone performance claim. Preserve observer failures; await a fresh
document, actual session metrics/native paint and the current settled view
request. The real early airport expiry was fixed by request matching, not a
longer global grace period. See [canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#static-find-without-markers-526)
and the [delivery receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/526).

## Ordinary top-down detail (#522)

Required local gates pass 203 suites /2,258 tests, lint/typecheck, the four
required data checks and the matched production-input build. Main JS is
585,292 Node-default-gzip bytes versus 584,609: +683 /0.1168%, below 1%.
CSS, controls, dependencies, source/renderer and saved-data schemas are
unchanged. Twenty-three cartography tests cover old behavior and the new
zoom gates, exact native classes/rank/fonts and idempotent themed layers.

Eight native before/after cases at zoom 11.5/13, pitch 0, both themes and
1280x900/315x517 produce 16 inspected real-scale images. They show rail
corridors, actual land use, earlier Light street names and Dark urban
shading without relief or tilt. Frame p95 is approximately 17.8-18.8 ms.
One existing Noto Sans glyph range adds about 24 kB in two Light cases;
matched geographic tile URLs do not increase. PBF counts include fonts
and queried feature names are not exact visible-glyph totals.

The single source correction includes actual ferry terminals. Four actual
App/production-CSP cases confirm real terminal names, native mouse/touch
picking/X, desktop selection through native style replacement, one canvas,
raw camera/four-controller ownership, 120x120 map space and no overflow/
CSP/unhandled runtime errors. Aircraft are synthetic, marine intentionally
unavailable, vectors/fonts real. Preserve initial resize/disclosure/pick
timeouts and the premature Dark phone capture. Wait for actual resized
geometry, rendered selectable symbols and native themed map paint, not just
the React theme attribute or an old style's loaded state. Only the remaining
Dark paint case is reconfirmed; accepted cases and unchanged #518 evidence
are reused. No product layout/control patch is made for observer assumptions.

Desktop Chrome/emulated touch is not physical-device/GPU evidence.
Public capture also waits for native label fading/placement to settle;
source readiness alone is not a settled screenshot. Preserve premature
captures and confirm only the unfinished visual cases, not the accepted
update or unchanged source behavior.
[Canonical detail](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#ordinary-top-down-map-detail-522)
and [public delivery](Release-Operations#ordinary-top-down-detail-522)
keep local fixtures, native visual proof and production acceptance separate.

## Lightweight map detail (#518)

Required local gates pass 203 suites /2,255 tests, lint/typecheck, all four
required data checks and matched production-input build. Initial JS is
584,609 Node-default-gzip bytes against 582,743 (+1,866 /0.3202%, below 1%).
No dependency, renderer, backend, worker or provider scheduler is added.

The expensive fine-relief candidate was rejected at approximately 5.75MB.
Coarse source-zoom-7 native Alpine relief observes 731,207 desktop /199,444
phone completed encoded bytes; captured-view movement/Return observes
2,852,807 /996,005. Native standalone frame p95 is approximately 17-19ms.
View/cache conditions vary and partial cancellations are not fully counted;
these are measured samples, not universal network or physical-phone caps.

Eight actual App/native-map scenes across Light/Dark at 1280x900 and 315x517
show real vectors/DEM tiles and 119/41 rendered building features. Native
aircraft selection survives toggles/themes. Two native DEM failure cases
keep captured view usable and isolate relief; explicit retry/rehydration
passes and all full raw Return deltas are zero, including eight handlers
and maximum pitch.

Four corrected UI cases measure 158.5x44 desktop /134x44 phone targets for
both DEPTHS and RELIEF, one outer scroller, 93px native touch scroll and
one-line status. Complete visible-overlay union is 20.13% /60.87%, below 65%,
with a 120x120 hit-tested map region, one canvas and no horizontal overflow.
Native credited reading and 44px phone close work; expanded credits may cover
a layer action and should be closed before changing it. Native DEM transport
works under exact production CSP; startup/reload adds zero DEM requests and
there are no CSP/unhandled page runtime errors.

Preserve observer failures rather than turning them into product patches.
Initial desktop credits, first eligible-view controller creation, millisecond
fixture clocks, canceled interception IDs and owned-navigation context races
have distinct qualifications. **Reapply device metrics and touch after CDP
reconnect, then verify actual innerWidth and the mobile workspace class**;
the disconnected session's old phone setting is not evidence. Count all
absolute task bodies in overlay unions. Reuse accepted unchanged source/
Return cases for a UI correction.

Chrome 155 desktop/emulated touch is not physical-phone/GPU acceptance.
Local fixtures clear only their owned test origin and do not prove a real
installed-user update; actual predecessor/update and public source evidence
are recorded separately in [Release Operations](Release-Operations#lightweight-map-detail-518).
[Canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#lightweight-map-detail-518)
keeps renderer samples, integrated fixtures and public availability distinct.

## Moving 3D orbital view (#514)

Final local gates pass 202 files /2,235 tests, lint/typecheck, required data
checks and the production-input build. Six native App/MapLibre/bundled-SGP4
Light/Dark desktop and 315x517/390x568 phone cases exercise both exact owners with
re-signed public catalog fixtures and real incumbent tiles.
Four-second projected ground movement is 10.28-25.63px; virtual-eye errors
are below 0.000001m and all measured full raw Return errors are zero, with
exact eight-handler/native-maximum restoration and one canvas.

Native pointer/emulated-touch/arrows, Pause/Play, style/resize, native
hide/show, reduced-motion entry/change/explicit Play and clock/stall Return
pass. A separate near-24h fixture moves while stale/offline then Returns at
hard expiry without offline acquisition. Settled Pause records zero extra
paint/camera/acquisition/model work. Only the selected canonical identity
is modeled, no more frequently than the existing 1Hz cadence.

Compact overlay union peaks at 31.25%, expanded at 60.81%; phones retain
44px actions, a hit-tested 120x120 map region and 180/195px reading bodies,
full caveats/credits and no horizontal overflow. Observed active frame
interval p95 is 19.6ms; 635.8ms maximum across transitions remains recorded,
not an invented continuous-frame guarantee. The numerical upper-look
finding was fixed with 79-degree look/80-degree native headroom; original
observer failures and the native-hidden interruption remain preserved.

Matched Node-default-gzip initial JS is 582,743 bytes against 581,146:
**+1,597 /0.2748%**, below the 1% /586,957-byte ceiling. No static imports,
new dependency, renderer, physical worker, provider, backend or persistence.
These are desktop-emulated native renderer/input measurements, not
physical-phone/GPU, OS-keyboard, public-source or optical-accuracy proof.
Actual public acceptance is distinct; the
[release receipt](Release-Operations#moving-3d-orbital-view-2026-10-19)
records the exact runtime and ordinary installed update.

Actual native public COSMOS 1743 /16719 (Light 1280x900) and
STARLINK-2428 /48099 (Dark 315x517) pass motion, trusted look, Pause/Play,
exact raw/eight-handler/max-pitch Return, 44px actions and 120x120 map space.
Four-second projected ground movement is 29.88px /16.21px. The genuine
predecessor REFRESH APP changes document time origin/asset while retaining
byte-equal saved preferences, history DB identity and root control/scope.
The original tab/profile are reused; this does not prove historical row
contents. Preserve the two observer failures separately: DOM-value
serialization and choosing the hidden desktop Settings summary on mobile.
Reuse the accepted update/desktop case, not another whole acceptance matrix.
Page-session network capture does not cover dedicated-worker tile bytes;
an empty tile array is not a zero-cost claim.

## Captured orbital view (#508)

Historical captured-only acceptance follows; it is not the current moving
mode's weight, behavior or runtime receipt.

Production #510 /application `c4fb12b84cdc63091343ff936aaf5262ece8fc8c`
passes the unchanged strict smokes on both origins. Actual Chrome 155,
without fixtures, selected ATLAS CENTAUR 2 R/B /694 at Light 1280x900 and
STARLINK-1274 /45387 at Dark 315x517 from native Space-Track owners.
Trusted mouse/emulated touch/arrows, fixed-eye entry/look, exact raw
camera/eight-handler Return, 44px Return, 120x120 map clearance and one canvas
pass with no runtime exceptions or captured catalog read. This is bounded
production evidence, not physical-phone/GPU, OS-keyboard or source-accuracy proof.

The original owned tab disappeared during the GitHub platform wait. Reopening
its original profile retained byte-equal native-saved preferences, history
database identity and root SW scope. Trusted REFRESH APP then activated the
waiting shell and changed native document time origin. No storage clearing
or SW unregistration occurred; uninterrupted-original-tab and historical
content proof are not claimed. Preserve the vanished-target, cyclic-value
and wrong-channel observer failures; reuse accepted update/curated evidence
and finish only the remaining Starlink case.
[Actual release identities](Release-Operations#captured-orbital-view-2026-10-19)
remain separate from the local fixture evidence below.

Local acceptance passes **201 files /2,197 tests** and the mandatory lint,
typecheck, data checks and matched-input build. Deterministic coverage includes
atomic owner/snapshot/model-time capture, keyed pause/late-output fencing,
distinct 2h/12h deadlines, hidden/offline/clock/expiry composition, unsafe
geometry and exact raw camera/handler cleanup, including double native failure.
Existing exact-SHA CI remains mandatory; local fixtures alone are not
production acceptance.

The actual App, MapLibre 6.10.0, bundled SGP4 worker and incumbent vector tiles
ran in isolated Chrome 155 with complete re-signed bundled catalog fixtures,
empty traffic and unavailable MQTT fixtures. Six Light/Dark desktop 1280x900,
315x517 and 390x568 cases cover curated low/high orbit and bounded Starlink.
Native mouse/emulated-touch/arrows retain one map/canvas, virtual eye within
0.083m horizontal/0.000001m height across accepted rounds, zero measured raw
Return errors and exact prior handler states. These are renderer-eye
measurements, not source-position accuracy or physical-device/GPU evidence.

Final compact overlay union is 12.95% desktop, 28.56% at 315x517 and 25.98%
at 390x568; each retains a hit-tested 120x120 map region, 44px Return/X and no
horizontal overflow. Phone expanded reading remains 180/195px and scrolls to
full identity/caveats/credits; expanded union is 58.12%/55.75%, also below 65%.
Browser magnification and OS keyboard are not
newly qualified by this batch.

Lifecycle receipts cover style/resize/hide-show, Find, older geolocation,
native fullscreen Escape, newer C/Center navigation and clock-jump Return.
A separate near-24h fixture retains valid capture offline then Returns at hard
expiry with explanation, zero raw errors and no new source acquisition.
The 16-second captured hold has zero source calls; its initial 35 settling
frames are preserved. A later settled 2.5-second sample has zero frames,
camera jumps or worker messages, not a claim that basemap work never renders.

Using the same Node default `gzipSync` and five existing public production
inputs, initial JS grows 576,653 -> 581,146 bytes: **+4,493 /0.7792%**, below
the 1% /582,419-byte gate. CSS is 146,243 raw /21,466 gzip bytes; no static JS
import is added, and worker/lazy-MQTT chunks remain unchanged. No speculative
code splitting or new dependency is needed.

Preserve the first-round defects and one coherent correction: capture
selection reset reopened phone details; controls missed incumbent styling;
double placement/restoration failure stranded mode. The bounded confirmation
now starts compact and ends double-fault capture with explicit **could not
be restored** recovery, never a false Return. Fixture/header/epoch/CDP/HMR
observer failures remain separate from app defects. Reuse accepted unchanged
renderer/lifecycle/model-review evidence.
[Canonical measured receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#captured-orbital-view-508-development-acceptance)
preserves scope, actual local build identities and evidence limits.

## Independent reported vessel directions (#505)

The existing details component renders reported **Heading (bow)** and
**Course over ground** independently. Deterministic cases cover different/equal
values, either field absent, both absent, valid zero, stopped vessels, live/
historical rendering, and unchanged aircraft Direction and marker orientation.
The required local gates pass 199 suites /2,166 tests, data checks, the current
production-feature build and Worker dry run. No CSS, provider or storage change
is needed.

Eight native Chrome fixture cases are accepted: distinct 45/80-degree values at
1280x900 and 315x517 in Light/Dark, then heading-only, course-only, zero and
unavailable directions. The same map/canvas, no horizontal overflow, 431/180px
scrollable body and hit-tested 44x44 X remain; native wheel input moves the
body in the remaining six cases. This is emulated touch/device evidence, not
physical-phone or fresh live-provider acceptance.

The failed row-padding visibility proxy and later aggregate mocked-MQTT
constructor comparison remain preserved. The session's four constructors
versus one initial constructor, across observer detach/resize/camera staging,
do not prove invariant connections or a provider regression. Reuse unchanged
deterministic lifecycle coverage rather than repeating accepted UI cases or
changing app code to satisfy that over-broad assertion. See the
[canonical contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#independent-reported-vessel-directions-505).

Checked [#506](https://github.com/vasilyevstan/LiveTrafficStan/pull/506) and
[#507](https://github.com/vasilyevstan/LiveTrafficStan/pull/507) deliver running
application `e61968999d8021ee1790700d32f68bcda17e12b9`, Worker
`5bfa1ae5-6e09-4272-8ac1-3025e924a0df`; exact-main Validation
`39068210555` passed. Actual production Chrome selection at
**2026-10-17 20:55-20:59 UTC**, without fetch/socket interception or synthetic
traffic, selected VIKING XPRS / MMSI 230705000 in Light 1280x900 and Dark
315x517. Reported heading 232 and course 19.3 rendered as `232 deg` and
`19 deg`; the later Open Waters observation's heading 232/course 62.7
rendered as `232 deg` and `63 deg`. Each case matches its own current
normalized entity, not a promise of unchanged values or source ownership.
Both retain the same vector-map canvas, readable independent rows, 431/180px
bodies, no horizontal overflow, hit-tested 44x44 X and zero runtime exceptions.

Preserve the initial production phone-pick timeout. Reuse the accepted desktop
case and complete only the remaining phone case after allowing the staged
viewport to settle; no application change follows from that observer failure.
This is native mouse/emulated-touch evidence with explicit focus/device
emulation, not physical-phone, OS-keyboard, installed-upgrade or full-app
health proof.

Deployment [39068399087](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39068399087)
actually published the version above, then failed its backup-origin aircraft
relay smoke with HTTP 504. The one strict primary-origin follow-up failed with
HTTP 502. The Action remains failed and independent
[#500](https://github.com/vasilyevstan/LiveTrafficStan/issues/500) remains open;
the failing hop/cause is unproved. All prior production inputs, including
native Space-Track primary, remain enabled. No redeployment, weakened smoke,
provider repair or full-app success claim is part of this display refinement.

## Native orbital production-source acceptance

The native implementation passed 199 suites /2,143 tests and required local
data/build/dry-run gates before promotion. The subsequent workflow-default
regression passes 199 suites /2,144 tests and all required merge gates, without
repeating the accepted source review.
Ordinary production generations and both-origin complete schema-3/digest/clock
checks passed on October 17; see the [runtime receipt](Release-Operations#native-orbital-primary-2026-10-17).

Chrome 155 used actual production bodies, no fixture interception or direct
GP request. Mouse at 1280x900 and emulated touch at 320x568 selected exact
EGS (AJISAI) /16908 and STARLINK-5535 /56356 with correct native catalog and
GP/type attribution, modeled/not-optical caveats, one canvas, no document
horizontal overflow and zero runtime exceptions. Each context loaded both
topics once; resizing/selection added no request.

Reuse the accepted curated cases. Preserve the initial dense-world wrong-
owner hit and the overrestricted Starlink target failure; complete only the
remaining Starlink cases in a clear zoom-3 regional view, not another UI/source
rewrite or forced GP read. This is not physical-device/OS-keyboard or a new
exhaustive theme/accessibility proof. Aircraft 504 in #500 keeps full-app smoke
failed even though the focused orbital restoration passes.

## Local map tools and squawk acceptance (#470-#473)

Required local gates pass **197 suites /2,022 tests**, lint/typecheck, all four
mandatory data checks and build. Deterministic coverage includes string-only
four-ASCII-octal squawk and unchanged legacy raw repair/storage; eligible
canvas shortcuts; scale math/control cleanup; ruler transitions/geometry/
input, stale cluster success/error, exact double-click restoration, style
rehydration and same-mounted inspector/focus ownership. No live malformed
squawk specimen is needed.

Accepted local native batches cover the broader desktop/short-phone
Light/Dark, units/geometry, keyboard/touch/drag, selection, captured Return,
HISTORY/fullscreen and obscured-center contracts. Preserve their initial
startup/observer failures and qualifications. Corrected #478 head
`d4961e7c5b033684656b163c28006c0d130c6b67` passed exact CI `38870889256`;
the first head omitted the already-tested map integration from staging and
TypeScript caught it. No accepted UI batch was repeated for that correction.

The actual production **REFRESH APP** at **2026-10-16 08:14:57-08:15:00Z**
retains exact native-saved preferences, root SW scope/controller and history
database identity/version 2, not historical observation contents.
Seven deployed native checkpoints at **08:15:00-08:15:10Z** pass F's actual
input focus/unchanged camera; scale math; and ruler place/Done/retention/Clear
in Light/Dark at 1280x900 and 315x517. The 5km/63.234px bar measured
4,999.693m at center (0.307m error within its existing allowance).
The 3.953303km pair displayed 3.95km using four bounded coordinates;
NM retained geometry. All 81 center hit tests pass, actions are 44px high
and at least 75.14px wide, with no horizontal overflow.

A narrow **08:17:21-08:17:23Z** continuation moves the public setup away from
Home and proves native C equals the actual Center-button pose within 1e-8
degrees and 1e-6 zoom/bearing/pitch. One canvas renders 87 vector features;
no ruler storage, runtime exception or lookup/Photon/orbital request was
observed in the seven-case window. Transport/clocks are real, not intercepted.
The final synchronous navigation snapshot was Updating/Paused with zero
traffic and an aircraft503 message; this does not prove continuously healthy
providers or fresh rendered traffic. Explicit device/focus emulation is not
physical iOS/Android, an actual OS keyboard, physical browser Escape or full
WCAG proof. Reuse unchanged accepted lifecycle/gesture evidence.
The later genuine background-pause read retained 4 aircraft and 55 ships;
counts alone are not freshness proof.

Deployment `38871737916` published but failed its immediate orbital release
header assertion. Both later unchanged full strict-origin smokes passed;
the failed Action remains, with no redeploy or weakened check.
See [runtime/update/rollback](Release-Operations#current-production-local-map-tools)
and [full canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#local-map-tools-shared-production-acceptance-470-473).

## Mobile workspace and scoped search (#449)

Required local gates pass **190 suites /1,863 tests**, lint/typecheck,
mandatory/affected metadata, country, photo, orbital/Starlink, airport/port
checks, production-input build and all-feature Worker dry run. Deterministic
coverage includes native peer races, presentation versus selection,
same-body/hidden focus/scroll, layout transitions, owned Escape, credits,
loaded catalogs, bounded read-only metadata, original clocks, fixed POST/body/
stream bounds, cancellation A-B-A, cooldown/Retry-After and persistent private
admission. No fixture initiates a provider request.

Qualified local native Chrome covers Light/Dark 315x517, 390x568, 390x844 and
844x390, actual 2x page scale/short visual height, catalog opt-in/final rows,
same-body Details/Back, Clear/owned Escape, captured north-up path/Return,
HISTORY/fullscreen, unchanged desktop defaults and collapsed extra discovery.
Earlier implementation defects were corrected; observer-only failures and
accepted aircraft/airport assertions before a later failure are preserved.
The real local anonymous ship-handler milestone returned 50 credited
identity-only records with truncation, one upstream GET and no raw archive.

Production seven-case acceptance uses native input, real transport/clocks,
no interception/fixtures, and the exact deployed app. Four selected ship/
task/full-details layouts in both themes measured:

| Size | Max selected/task union | Minimum task body | Full inspector |
| --- | --- | --- | --- |
| 315x517 | 61.24% | 160px | 61.42% /162px |
| 390x568 | 57.23% | 175px | 57.40% /177px |

Sixteen task checks retain a hit-tested 120x120 map region, 44px primary
targets, one scroller/canvas, visible focus, no horizontal overflow and
70-98 actually rendered vector-source features. Native real-ship selection/
scroll/Details/Back passes. One intended ship submit returns HTTP200, two
credited positionless matches and no navigation. The sole actual aircraft
POST returns one credited AD3C78 match with original position clock
01:23:09.256Z versus retrieval 01:23:09.880Z on October 15, followed by
native Go to last report without fake live selection or map replacement.
A real wide view pauses point reception; shared admission is honored.

Native ordinary **REFRESH APP** at 01:03:33-01:03:37Z upgrades the genuine
predecessor JavaScript and retains byte-exact native-saved preferences, root
SW scope/controller and history database name/version 2. This clean profile
does not prove retained historical observation contents.

Preserved observer failures: DOM-reference serialization, anonymous peer ID,
Enter without native form submission, an invented zoom-5 cutoff (the actual
100km rule paused at zoom 7.27), and native select intermediate peer changes.
The last error sent one public aircraft identifier to the ship-name route;
there are **two ship POSTs and one aircraft POST**, not one total ship
request. Corrected option commitment precedes the sole aircraft submit;
the six passed cases were reused. No application fix/redeployment followed.
Between cases known peers are closed programmatically; measured actions are
native. The continuation recorded zero new XYZ tile responses, not zero
rendered basemap. Emulation is not physical iOS/Android, actual OS keyboard,
native-hidden-state or full WCAG acceptance. Unchanged local/desktop/lifecycle
evidence is reused. See [release/update/rollback](Release-Operations#current-production-mobile-workspace-and-search-449)
and [complete canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#mobile-workspace-and-scoped-discovery-449).

## Orbital recovery and fresh production acceptance (#454/#457)

Required gates passed **181 suites /1,713 tests**, lint/typecheck, required
data checks, Starlink bootstrap, enrichment, production-flags build and Worker
dry run. Recovery regressions cover the exact completed-stop predicate,
preserved deadlines, atomic reservation/receipt rollback, duplicate events/
redeployments, another denial, held inconclusive work, outcome-write failure
and older-reader physical fencing. Client tests cover complete 200/matching
304 blocked hints, hard expiry and unavailable counts without false zero or
perpetual Updating. Fixtures make no provider requests.

The normal October 14 06:17Z event produced genuinely fresh 461-record
curated and 512-record Starlink publications, validated completely at
06:19:46Z. Native production input selected STARLINK-4109 /53268 and
CZ-2D R/B /28738 against those current snapshots. Six Light/Dark device-metric
layouts at 1280x900, 390x568 and 315x517 retain one canvas through themes/
resize, no horizontal overflow and no runtime exceptions. One cache read
per catalog in the initial batch; no catalog read in the curated follow-up.
No intercepted responses, fixtures, clock modification or browser CelesTrak
work. Queried feature totals are not whole/visible constellation counts;
unsafe-globe UI footprint counts remain unavailable.

The first curated observer did not establish an actual front-surface hit;
its failure is retained. Genuine REFRESH APP then created a new document,
invalidating the old observer reference. The narrow final check read that
new map and selected an exact unobscured current hit without an app edit.
Ordinary reload had already loaded new JavaScript; do not claim a controlled
old-JavaScript upgrade. REFRESH APP retained exact current raw preferences,
root scope and database names, not demonstrated historical observation
contents in this clean profile. Device/focus emulation is not a physical
phone, OS-keyboard or complete mobile-usability check; #449's later mobile
acceptance is recorded separately above.
See [the runtime receipt](Release-Operations#current-production-orbital-recovery-454).

## Visitor analytics (#440)

The accepted unchanged-source gates passed **181 suites /1,672 tests** plus
lint/typecheck, required data checks and production-flags build. Actual hosted
beacon capture blocked transmission and proved one document/map/script,
opaque selected-aircraft INP attribution, absent private sentinels, native
close-focus return, a 1.998-line mobile Sources row and zero backup beacon.
Unit/static assertions alone are not vendor-payload or focus acceptance.

Ordinary production REFRESH APP loaded `index-BHPYO_IB.js` and retained root
service-worker/database identity, enabled history consent/epoch and readable
real prior observations. 193 of 201 original full-row hashes still matched
while active recording revised rows and counts; contents were not exported.
A stale pre-mobile preference baseline was invalidated by another same-origin
observer deliberately changing DEPTHS. That failed comparison is not exact
update preference proof; a subsequent isolated current reload retained raw
preferences. Do not freeze legitimate coordination/write revisions.

The initial native normal headed/headless samples returned POST 404 behind
CORS diagnostics. After authorized setup on 2026-10-13, one same-token
official POST returned **204** at `05:37:38Z`, with correct allow-origin,
one map/script, `spa:false` and no collector error. OPTIONS success is not
POST acceptance, and duplicate CDP events are not extra reports.
Read 38352457075 verified `autoInstall:false` with complete zero totals;
delayed read 38352961950 showed **one view / one visit, sample interval 1**.
[#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448) preserves
both receipts. No app/token/credential change, physical-phone or
dashboard-UI-login claim; unchanged accepted evidence is reused.

## Historical measured mobile/search baseline (#449)

The requested UI expert supplied source analysis; parent native touch/swipe
measurements cover 390x568/315x517 in both themes. Full default-DEPTHS credits
are 62px/82px tall, combined default UI occludes 33.25%/43.16%, selected menu
has 158px/131px and inspector body 105px/81px. X is already 44px; tasks,
search/select and attribution are 36px/38px/24px.

Eligible received ship-name matching worked in all four layouts without
Photon. Escape genuinely closes the enclosing Settings; touch Clear remains
unresolved activation evidence. Completed default-credit geometry is retained
even though that run's later Clear assertion failed. Actual OS keyboard and
physical-device behavior were not measured.
The approved [#449](https://github.com/vasilyevstan/LiveTrafficStan/issues/449) plan required one
expanded mobile task/outer scroller, retained selection/scroll/focus, complete
credits, 44px primary targets, truthful search scopes, prior matching/filter
tests and unchanged desktop/provider behavior. See
[the delivered design decision](Decisions-and-Known-Limitations#mobile-workspace-and-qualified-outside-view-lookup).

## Native workspace fullscreen (#434)

Required local gates passed **178 suites /1,624 tests**. Actual native-operation
logic is tested with minimal browser ports: absent/disabled flags/APIs,
synchronous invocation/receivers, one pending lock, event/promise ordering,
throw/rejection/retry, foreign owners, failed exit, late events and disposed/
remounted lifetimes. Existing control/Escape/interface regressions preserve
ordinary behavior outside workspace fullscreen.

Qualified Chrome 155 acceptance asserts the actual app-shell fullscreenElement.
Ten Light/Dark sizes cover 1280x900, 390x844, 390x568, 315x517 and 844x390,
with 30 More/Settings/In view checks and at least 44x44px entry/exit targets.
Four short historical inspectors, captured path/immutable Return, two
pitched/rotated dateline globe views, real map drag, native API exit, actual
entry rejection and synthetic exit-failure recovery retain one canvas and
raw camera within 1e-8 degrees center /1e-6 zoom/pitch/bearing.
Focus loss and short-landscape obstruction were corrected together.

Accepted layouts are reused after an observer-only Escape timeout.
CDP renderer Escape did not invoke Chrome's browser accelerator; macOS
denied scoped OS keystrokes (1002), without any permission change/bypass.
Unwrapped standard `document.exitFullscreen()` is proved, **not physical
Escape**. Actual page scale was 2 before entry and 1 inside native fullscreen;
further emulated scale changes stayed at 1. The nominal 2x screenshot is not
2x-inside-fullscreen proof. Local traffic/route/MQTT and HISTORY/selection
fixtures, device/focus emulation and lack of physical-device/OS-hidden proof
remain explicit.

Production **REFRESH APP** at 2026-10-11 13:40:36-13:40:46 UTC replaced
`index-2lX6Irkf.js` with final `index-CNbqw4Sm.js`, preserving raw preferences,
history settings/database and root scope/controller. Actual Light 390x568
touch and Dark 1280x900 Space native entry/exit retained raw camera and one
vector canvas, measured reachable 44x44px Exit and returned focus to the
visible Settings summary. Fetch/WebSocket/clock were native with no response
fixtures, runtime exceptions or orbital reads. The header's independent
PARTIAL state is retained, not an uninterrupted availability claim.

See [canonical testing](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#native-workspace-fullscreen-434)
and [Release Operations](Release-Operations#current-production-native-workspace-fullscreen-434).

## Contextual compass / reset north (#428)

Required gates passed **177 suites /1,601 tests**. Deterministic checks cover
wrapped/nonfinite bearing, exact bearing-only native arguments, one-time
consumption, stale/missing maps, reduced motion, surfaced failure and the
visibility-only historical row. Existing intent/HISTORY/Return tests remain.

Native local evidence includes six Light/Dark sizes, panels, keyboard/Space,
reduced motion, 2x and three pitched globe/dateline/high-latitude cases.
Raw center deltas remain below 2.51e-12 degrees longitude /9.4e-13 latitude;
zoom/pitch and final bearing are zero. HISTORY/path/Return, map drag and
newer-navigation fencing pass. Four final historical layouts measure 44px
targets, 17px clearance, 152/101px body scrollers, usable X and full 70px
height recovery. Rejected overlaps and observer-only recording/numeric/resume
failures are retained, not called successful.

Actual production touch at 390x568 and Enter at 1280x900 finished at
20:50:31 UTC with exactly unchanged center/zoom/pitch, Auto globe, canvas
focus and zero exceptions/catalog reads. The genuine REFRESH APP preserved
raw saved state/install identity before observer setup. Its completed update
was reused after credits obstruction; only the explicitly owned Flat setup
was restored through trusted normal input before strict current-state checks.
No storage edits, second update, source fix or redeploy.

Local protocols/mode selection are qualified fixtures; production transport,
clocks and reset input are native. Focus/device emulation does not prove a
physical device or OS-hidden transition. Reuse unchanged provider/path proof
instead of inventing another acceptance round. See
[canonical testing](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#contextual-compass--reset-north-428)
and [Release Operations](Release-Operations).

## Compact inspectors and concise menus (#420)

The accepted core passed 36 six-kind/size/theme inspector layouts, 104
default-copy views, whole-photo scrolling, persistent 44px X, focused Escape,
2x and actual disclosure/map-drag acceptance. The header alone reserves X
clearance; mobile body heights are 105px at 390x568 and 81px at 315x517.
Aircraft **38 -> 0 -> 38** and ship **-27 -> 0 -> -27** restore the original
center/zoom on Return. These are qualified local protocol fixtures with a
real renderer/vector tiles, clocks and trusted input, not live coverage.

Initial production at 10:25:56 UTC accepted six real MEGASTAR
inspector/whole-photo views plus 2x and **38 -> 0 -> 38**. One history GET,
three bounded Portnet reads and one graph asset returned 200 on explicit
capture; six resize/theme views reused it. The retained 72-copy-view report
then found three-line ORBITS-off and ungranted-location help. Enabled or
other-permission fixtures had not exercised those states.

The focused two-string correction passed all required gates, **176 suites /
1,573 tests**, and twelve native local copy views at 10:34:40 UTC. Final
production at **10:46:20-10:46:36 UTC** performed a genuinely new REFRESH APP
from `index-aG8-cFcZ.js` to `index-BGCLjay2.js`, preserving raw preferences,
history settings/database and install identity. Twelve desktop/mobile
Light/Dark copy views use one line at 298/300px and exactly two at 223/225px.
Full sample limits remain accessible, with zero catalog/journey requests or
application/browser exceptions. An aircraft 503 remained visible; both
later strict origin smokes passed.

GPT-5.5 resolved the layout/camera findings and only the newly invalidated
copy delta. Reuse unchanged provider/core evidence instead of repeating live
capture. Native prompt permission, transport/clocks and trusted input are
qualified by callback selection/local fixtures and explicit focus emulation,
not physical-device or fresh native-hidden proof. Keep release-header
evidence scoped to the updated document and retain predecessor responses.
See the [canonical acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#compact-inspectors-and-concise-menus-420)
and [Release Operations](Release-Operations).

## Modeled water depths (#412)

This is historical source/renderer acceptance for the earlier depth release;
the current compact refinement above preserves it.

The final source passed 176 suites /1,567 tests, lint/typecheck, required
data checks, production-input build and a secret-free deployment dry run.
Tests cover strict actual grid/empty parsing, GEBCO center-pixel requests,
unchanged EMODnet parameters, cap2/12, cell identity/spacing, cancellation,
deadlines/backoff, fulfilled caches, ocean gating, legacy preferences/share
semantics and optional-error/style isolation.

Local native six-layout/2x evidence used real MapLibre/vector tiles and
georeferenced replay imagery with synthetic numbers. Its 49 late
`Invalid InterceptionId` fixture cleanup errors are retained as observer
qualification, not application failures or fresh source coverage. GPT-5.5
accepted UI/map and Opus 4.8 provider/lifecycle evidence.

Actual 03:19 UTC production EMODnet/matched-image acceptance rendered 6
desktop, 3-4 390x568 and 1-2 315x517 labels in Light/Dark, with 44px targets/
map strip and one map. Twelve real regional responses yielded roughly
58-92m. The normal installed update kept raw preferences/history/install
identity. The same pass exposed a real global 1x1 query defect; a same-cell
3x3-center control yielded -854, and the focused regression/fix retained
one feature and all existing bounds. Opus accepted that delta; unchanged
regional/UI evidence was reused rather than repeated.

Corrected application `7e0b4954740cee10875e617ba206af5c6ecbe791` at 03:45 UTC
passed another genuinely new normal update. Six real GEBCO center-pixel
requests rendered depths 57, 67, 611, 711, 995 and 2,037m near Monterey.
Both original production windows recorded zero application exceptions,
cap2 and no board/geocoder work. Center/global/Center camera equality passed.

The final observer wrongly included six predecessor-document 1x1 requests
in its pixel assertion. Preserve that raw failed report and accepted
new-document values. Do not assume CDP viewport overrides survive detach,
freeze collision-placed label counts, or demand zero reads when a viewport
is re-established: completion needed one ordinary additional cell read.
No application change, repeated update/deploy or full layout rerun followed
these observer assumptions. Native renderer/fetch/WebSocket/clocks and
trusted input are qualified by explicit focus emulation, not new
physical-device/native-hidden evidence.

See [Release Operations](Release-Operations) and the
[canonical acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#modeled-water-depths-412).

## Captured journeys (#406)

The original rotated-fit acceptance below is historical; current Show path
uses the north-up/Return behavior measured for #420 above.

The accepted source passed 171 suites /1,535 tests and required data/build
gates. Twelve native Light/Dark desktop/mobile aircraft/ship fixtures covered
actual one-shot geometry rotation, received gaps, explicit endpoint gaps,
globe/dateline/polar, active-fit Hide/X, Return/Home, theme, HISTORY and
orbital ownership. One graph load was reused; error/empty/pending-close and
no-auto-retry behavior were measured. Attached-window aircraft spacing was at
least 20,000.631 ms, without claiming unobserved resume intervals. GPT-5.5's
button/rotation findings and Opus 4.8's notice finding were resolved.

Production normal REFRESH APP at 2026-10-10 01:37:17-01:37:31 UTC retained raw
preferences/history/install identity. One real AURELIE capture used one
history GET and one Portnet GET, both 200; 53 received points formed ten
separate observed segments. Missing/currently unsupported endpoints stayed
unknown, with no graph request or invented ship connector. Six theme/size
captures reused that snapshot and retained one map, 44 px X, source-tail
scrolling and Return. Resize/theme did not refetch or refit. Aircraft 200
yielded one object without an eligible airline callsign; this window is not
a real-aircraft journey claim. No board or geocoder request occurred.

Native renderer, transport/clocks and trusted controls are distinguished from
callback selection, synthetic local fixtures and explicit focus emulation,
not physical-device/native-visibility/marker-picking proof. The
[canonical acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#captured-journeys-406)
includes offline shoreline-filter reproduction; [Release Operations](Release-Operations)
records exact source, Worker and rollback.

## Persistent inspector close (#400)

The original all-body gutter below is historical and superseded by #420's
header-only clearance and full-width body, not a current layout requirement.

The source passed 158 suites /1,484 tests and all existing data/build gates.
The local Chrome confirmation at 2026-10-09 23:30:08-23:31:49 UTC covered six
object kinds, three sizes and both themes (36 layouts), plus 2x magnification.
Top/middle/bottom checks measured a 44 px X, no body-text/link intersection,
one scroll owner/canvas, no overflow and preserved camera/focus. The all-body
gutter resolves GPT-5.5's initial obstruction finding; Claude Opus 4.8 found
no high-confidence lifecycle regression. Fixtures/callback selection and
focus emulation are explicitly distinguished from live transport/marker proof.

Production REFRESH APP and actual received-ship acceptance at 23:51:01-
23:51:23 UTC retained raw preferences, history/database and install identity.
Six Light/Dark layouts at 1280x900, 390x568 and 315x517 plus 2x magnification
passed the same scroll/target/content/camera/focus invariants with native
fetch/WebSocket/clocks. Trusted wheel, pointer/touch and Escape were used;
selection setup remained callback-based and focus emulation explicit.
No airport-board request occurred. The ordinary vessel-photo lookup returned
200; independent aircraft 503 was not hidden or attributed to this UI change.
Both origins passed strict-SHA smoke. See [Release Operations](Release-Operations)
for the exact application/Worker and compatible predecessor.

## Requirements

- Node.js 24+ as required by `package.json`; repository CI uses Node 24.
- npm 10+.
- A browser with ES modules, WebSocket, and WebGL support.

## Run the application

```bash
git clone https://github.com/vasilyevstan/LiveTrafficStan.git
cd LiveTrafficStan
npm install
npm run dev
```

Open <http://localhost:5173>. Vite supplies fixed local aircraft and METAR proxy
middleware, so no browser-exposed provider credential is required.

## Ranked ships in In view (#393)

The accepted candidate passed 1,478 tests in 157 suites, required lint/type/
data/build gates and the Worker dry run. Its first native batch passed at
2026-10-09 13:21:50-13:22:27 UTC: both rankings at 1280x900, 390x568 and 315x517
in Light/Dark, twelve captures in `issue393-local-browser`.

Forty-eight synthetic ships yield 48 length-qualified and 36
draught-qualified observations, with 20 correctly ordered/formatted results.
Local MQTT metadata proves retained-row focus and ranking-control fallback
when a row leaves the shortlist. More / Find preserves the same candidate
pool; unknown draught, empty filters, hidden/offline/HISTORY and zoom-out
pause are distinct. Keyboard/touch selection preserves the ordinary
inspector/halo/photo request and camera (local photo 404, not live-photo proof).
Startup catalog requests remain zero and enabling ORBITS reads each once.

All targets measure at least 44 px in both dimensions, with one canvas/
outer scroll owner, six mobile slots and a 44 px map-drag strip. Close/Escape
and magnification passed. The first row is partly visible at 315x517 and
continues in the existing scroll owner. The scoped finish reviewer inspected
all twelve captures and returned ship; one detector pass returned no findings.
Styles and visual-system files were preserved, not redesigned.

Explicit browser focus emulation and synthetic protocol fixtures qualify
this evidence; it is not a physical-device, native OS-visibility or real
provider-coverage receipt. Deployed acceptance is recorded separately.
The application candidate is `index-CzqaQytu.js`, with unchanged
`index-Dcf5hrs3.css`.

**Production:** application `28235e72acd9cc9c8b9ac47765dbf45160d59592` /
Worker `f61304d4-f235-4f73-bfbc-5aa7a62944b7` passed both-origin strict smoke.
Normal REFRESH APP at 14:09:59-14:10:03 UTC preserved raw preferences, history/
database and install identity. Its retained receipt ends in a later observer
failure: clustering was already disabled, so a blind toggle enabled it.
Reading/restoring actual state corrected the observer, not the application;
the successful update was not repeated or reset.

The same owned installation/profile then passed real-provider acceptance at
14:12:54.576-14:13:21.367 UTC in
`issue393-production-browser/in-view-report.json`. Its twelve layouts are
under `inView.layouts`; the unrelated generic matrix is intentionally skipped.
The initial view had 38 length-qualified /34 draught-qualified ships, 20
listed and maxima 333 m /10.3 m. The narrower footprint had only 19 usable
draughts and listed 19 correctly. Counts vary with time and reception.
Ordering, formatted measurements, ordinary inspector/halo/photo lookup
(`200`), keyboard/touch, Close/Escape, magnification and one-map continuity
passed without camera movement. Targets/map strip remain 44 px, with six
mobile slots and one outer scroll owner. Each catalog was read once after
ORBITS enable, no board request occurred, and aircraft starts were at least
20,000.2 ms apart. Aircraft `200` then `503` remained independent.
Fetch/WebSocket/clocks were native; focus emulation is explicit, not new
physical-device or native hidden-state proof. No application edit, rebuild
or redeploy followed local acceptance.

## In view and automatic Starlink (#386)

The accepted implementation passed 1,458 tests in 157 suites plus all required
lint/type/data/build gates. Deterministic coverage includes exact-NORAD
ownership/clock preservation, viewport/filter/expiry states, 20-row paging,
stable focus/removal, truthful partial/offline/HISTORY states and legacy
preference/share migration. Opening/search/paging must not acquire data or move
the camera; ordinary selected-object lookups remain permitted.

Local Chrome used real MapLibre/vector tiles/controllers/SGP4 with synthetic
inputs: 48 aircraft represented by 12 clusters, and 48 curated + 512 Starlink
objects with 40 overlaps, yielding 520 unique objects/200 shown and 26 pages.
Twelve category/theme/size captures cover 1280x900, 390x568 and 315x517.
They retain one canvas/outer scroll owner, six dock slots, 44 px targets in
both dimensions and a 44 px mobile drag strip. At the narrowest size categories
are 85x44 px and the footer 225x44 px. Current paired HISTORY/off/on checks
stop/resume one physical worker, without another catalog read.

Production normal REFRESH APP at 07:47 UTC on 2026-10-09 retained unrelated
preferences, history settings/database identity and root install identity.
The 07:57:24-07:58:03 UTC receipt reuses that transition/eight general layouts
and measures twelve In view layouts using real network data: 951 unique
modeled positions, 384 shown and 48 pages, with one `200` per catalog after
ORBITS enable and zero startup reads. Aircraft independently returned `503`
then `200`; successful empty and unavailable states were not conflated.
Time-dependent real counts are not fixture expectations.

Browser focus was explicitly emulated after native activation left the
retained production tab hidden. Renderer, trusted mouse/touch input, fetch,
WebSocket and clocks remained real, but this is not a fresh native-visibility
or physical-device pass. Accepted prior hidden-worker evidence is reused for
unchanged lifecycle code, supplemented by current deterministic/local paired
pause tests. The retained receipts record every reuse and observer failure.

Existing v1 preference hydration intentionally does not rewrite storage.
Verify that the inert old Starlink opt-out cannot suppress the sample and is
removed on the next ordinary save; do not invent a startup-write requirement.
Restore desktop dimensions before desktop-only focus/whole-world checks:
correct focus to the mobile Settings entry is not a desktop-focus defect.
These observer corrections required no application change or redeployment.
See [the canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#in-view-and-automatic-starlink-inclusion-386)
and [Release Operations](Release-Operations).

## On-demand airport-board acceptance (#46)

Accepted implementation `f2da4c5bca616bc19f40a3f9ab501cb127c0737e` passed
155 suites/1,406 tests, lint/typecheck, required data checks, production-input
build and normal/all-enabled Worker dry runs. Deterministic cases cover
normalization and UTC/local agreement, empty versus unavailable, status/
codeshare/duplicate semantics, input/body/row limits, global quota/reset/retry
reservations across recreation, cancellation, A-to-B-to-A and failure
isolation. The cached-window copy regression requires the original request
time rather than pretending a cached board was freshly requested.

Native local Chrome 155 at 20:48:48-20:49:05 UTC on 2026-10-08 used invented
rows and a local-only MQTT fixture, with the real MapLibre/vector renderer,
native fetch/clock and trusted keyboard/pointer/touch. Six Light/Dark layouts
at 1280x900, 390x568 and 315x517 retained one canvas, 44 px controls, reachable
credits, one inspector scroll owner and a 72 px mobile map gap. A quota error
left the camera and 48 aircraft/48 vessels unchanged; empty/unknown, no
automatic retry and actual close cancellation passed.

Production used native fetch, WebSocket and clocks without provider fixtures.
Normal **REFRESH APP** at 22:14:11-22:14:23 UTC retained preferences,
history settings/database identity and root scope/controller while installing
`/assets/index-xoDcN1BD.js`, shell `bb6eaa63cc2390ecd8a1`.
One explicit EETN load returned ten arrivals/eight departures.
After actual compatible rollback/restoration, 22:18:05-22:18:13 UTC acceptance
returned ten arrivals/nine departures through one more explicit load.
Both passes covered Light/Dark desktop and 390x568 mobile layouts; direction,
theme, resize and scrolling added no board request.

The final board returned `200` while aircraft independently returned `503`,
also seen in the predecessor baseline; 22 vessels remained by the end.
No continuous provider availability or physical iOS/Android pass is claimed.
Reports retain aggregate evidence, not raw flights or real-flight screenshots.
Rare/error states are the synthetic contract tests, not invented live
Tallinn observations. Routine production smoke uses an invalid ICAO and
cannot consume a board unit.

See [Release Operations](Release-Operations) for the four exact Actions and
Worker versions and the [canonical acceptance record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#on-demand-airport-boards-46)
for fixture boundaries and observer-only corrections.

## Local search within a loaded board (#535)

The local projection matches reported flight numbers and the other airport's
name/IATA/ICAO, ignoring case and whitespace. Frozen500-row tests retain
original references/order/indices; component coverage preserves unavailable,
successful-empty and filtered-no-match meanings, loaded direction totals,
codeshares/statuses and direction-aware disclosure keys. Required gates pass
204 files /2,287 tests; the focused matching/component/controller/provider
batch passes79 tests. No controller/provider/request or persistence changes.

The final native Chrome156 fixture batch covers Light/Dark1280x900,
315x517 and390x568, actual typing/Clear/directions, no-match, disclosure
identity, held Reload/error, airport A-B-A, offline and compact mounting.
Both new controls are44px high; phone input is16px. The full19.25px first
flight heading and label remain visible, with one body scroller/canvas and
120x120 hit-tested map space. Phone overlay unions are61.24% /57.23%.
All local rows are invented; iteration consumes zero live board quota.

Preserve the original native findings: returning from a search Escape
handler does not cancel Chrome's search-clear default; owned fullscreen
prevents that default without stopping propagation. Actual fullscreen query
retention/Exit and subsequent empty-query inspector dismissal pass, not
physical OS-reserved Escape. Input-only scroll-margin correction was
insufficient because Clear still inherited76px; both new controls use scoped
`2rem 4px` clearance. Measure readable heading content, not row padding.
Original failures remain distinct from the accepted confirmation.

Matched initial JS is587,291 Node-default-gzip bytes (+644 /0.110%), with no
new dependency/startup or periodic work. Desktop/emulated-phone evidence is
not physical-device/GPU or physical return-airport picking proof. See the
[canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#local-search-within-a-loaded-board-535)
and [#535 delivery receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/535)
for actual release/update and bounded public-board acceptance. One existing
explicit real Load may consume provider quota; filtering must add none.

Public normal-update and loaded-board desktop search are accepted on the
actual released assets: one200 GET,17 arrivals/15 departures and zero added
requests for typing/Clear/directions. The phone search case is not claimed
complete: EETN projects to x317.495 beyond the315px canvas and the existing
selection rule clears it. Preserve that checker finding, reuse the accepted
local phone proof, and do not repeat a real Load to rescue the test camera.
Both-origin static/release checks make no additional live-provider probe.

## Malformed-coordinate acceptance (#297)

Nineteen new malformed-token cases first reproduced the old named-query
fall-through. The correction passes all 44 parser cases and the 1,280-test,
149-file source suite, required data checks, lint/typecheck and production
build. The valid decimal grammar, named queries, search controller and
provider lifecycles remain unchanged.

Native Chrome 155 local acceptance at 2026-10-08 `15:47:41Z-15:47:54Z` used
1280x900 Light and 390x568 Dark. Repeated dots, doubled minus and doubled plus
produced visible accessible errors at both sizes with zero Photon attempts,
unchanged camera/view/navigation revision and one retained vector canvas.
Native Enter, mouse and emulated touch worked. Corrected coordinates navigated
locally; one explicit `Paris, 75000` fixture returned a selectable result,
while typing alone made no request. Center preserved session Home.

Production `15:59:30Z-15:59:42Z` separately exercised the real installed
**REFRESH APP** path and the same six errors/corrected-navigation cases.
Preferences, history settings, database identity and install scope/controller
survived the update. Production traffic was native; Photon alone had a
fail-closed guard so a regression could not send malformed test text outside
the browser. No Photon request occurred. This is Chrome desktop/touch
emulation, not physical iOS/Android certification.

The [release receipt](Release-Operations) records exact application and Worker
identities. Earlier observer attempts required native select-all and closing
an expanded attribution disclosure, not production-code workarounds.

## Tallinn Class B evidence follow-up (#296)

One anonymous Open Waters native-stream observation ran on 2026-10-08 at
`16:16:58.760Z-16:23:58.768Z`, within 35 km of the public Tallinn center.
It reused the application normalizer, dimension and freshness helpers with
bounded frames, bytes and in-memory records, then closed without reconnecting.
No REST, direct-provider comparison or protected-key access was needed.

The 1,484 messages / 1,159,453 decoded bytes yielded 1,479 accepted
observations and four validation/freshness rejections. All accepted events
were synthesized. The final 92 unexpired positions, including 53 fresh within
two minutes, therefore had unknown original AIS class. No provider error or
recognized warning occurred, but no qualifying Class B yacht specimen existed
for rendered correlation. A completed observation is not a completed criterion.

Require nonsynthesized type 18/19 and compatible transmitted type 36/37 plus
length at least 8 m for the same exact MMSI; then correlate actual rendering
and native selection while the position remains valid. Generated message IDs,
source labels, a visible yacht or REST `seen` cannot supply missing class
evidence. [#296](https://github.com/vasilyevstan/LiveTrafficStan/issues/296)
stays open without automatic retries, changed filters or a coverage-failure
claim. Only aggregates/schema names were retained; no live records were
archived. The [canonical method and receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#tallinn-class-b-evidence-follow-up-296)
pin the observer hash and distinguish this documentation-only result from the
unchanged #378 application/Worker.

## Reviewed satellite context acceptance (#369, predecessor)

Required local gates passed with 1,252 tests in 149 files. The real
network-free enrichment checker rejects missing/unknown context kind,
community metadata mislabeled as mission purpose, wrong/missing CC0,
floating/mismatched revisions, missing evidence/digests, identity conflicts
and the unchanged sixteen-record cap. Official context and NASA image bytes
were compared against the accepted predecessor; only the explicit schema
and immutable asset generation changed.

Chrome 155 local production-build acceptance at
2026-10-07 21:37:26-21:37:42 UTC used one real cached catalog response and the
native orbital worker. Eight Light/Dark layouts at 1280x900, 390x844,
390x568 and 315x517 retained one canvas, no horizontal overflow, reachable
source/CC0/N2YO links, native touch close/reselection and the existing
More focus fallback. Actual map hover displayed Community context. Offline
text remained available. COSMOS requested no image; Hubble loaded its exact
reviewed photograph once, and switching through an unreviewed rocket body
and back did not leak/reload it.

There were zero startup catalog requests, one opt-in cached catalog request,
zero Wikidata/N2YO/license requests and no runtime exceptions. The
[production receipt](Release-Operations) separately records actual deployed
application, installed-shell update and public-origin acceptance.

## Sampled zoom-out context acceptance (#370, predecessor)

Required local gates passed with 1,237 tests in 148 files. Deterministic
regressions cover eligible-footprint/navigation gates, age and expiry,
sampling limits, stable identities, spacing, wrapping/clipping, observed-only
features, nonselection, unchanged ordinary opacity and the actual native
fractional zoom expression.

Chrome 155 rendered 48 fixture aircraft and 48 ships through the native
controllers. Their 24 ordinary clusters became four representatives per
kind at zoom 7.7, one per kind at 3.3 and none at 3. The initial hand-off
recorded 99 frames with no blank traffic frame; a subsequent 129-frame window
measured about 16.6 ms median / 20.2 ms p95. These are instrumented observations,
not physical-device or universal performance guarantees.

Auto/Flat, observed coordinates, no sample selection/trail, compact 315 x 517
labels and native touch Center recovery passed. The final production-input
build also checked actual rendered History/Return to Live, layer toggles,
150 m ship filtering, Dark rehydration and native offline/online behavior.
Observation times were unchanged across History, and a 21-second paused
dwell added no traffic REST, WebSocket or catalog work. Initial wide startup
made zero traffic or catalog requests.

Wait boundedly for actual native source **and rendered** state: a committed
React prop or completed `getData()` is not proof that the worker/rendered
frame has caught up. Failed fixture/observer attempts are not product defects
or accepted evidence. A real cached orbital-catalog read exercised unchanged
worker behavior locally, but fixture screenshots are not receiver coverage.
See [canonical evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#zoom-out-local-sample-regression-370),
[#371](https://github.com/vasilyevstan/LiveTrafficStan/pull/371) and the separate
[real-production receipt](Release-Operations).

## Smooth globe acceptance (#163)

The production-input candidate passed the required local gates with 1,219
tests in 147 files. Regressions cover projection idempotence, nonmutating
styles, 32-point sampling, outward guards, finite limb snaps, poles, legacy
preferences/shares, negative camera zoom and accessible controls.

Normal Chrome 155 covered twelve integrated geometry states, native styles/
fallback/startup cancellation, newer manual-camera ownership, actual front/
back picking, keyboard/touch Settings, reset and reduced motion. A moving-only
window recorded 108 frames / 42 intermediate projection states, median
16.6 ms, p95 18.5 ms and maximum 19 ms; these are local run measurements,
not universal performance guarantees.

The dedicated worker used a bounded current public cached production catalog
routed into the local origin through CDP, with native clocks. Traffic was
blocked for that focused run. One worker survived projection/theme/navigation;
hidden/off terminated it and resume/re-enable created a fenced worker without
another catalog request. Default/off startup made zero orbital requests;
explicit restored/shared opt-in keeps its existing behavior.

The existing native location, eight Light/Dark responsive layouts and browser
magnification regressions also passed. These local/fixture results are not
production or physical-phone acceptance. The canonical
[full evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#smooth-globe-acceptance-163),
[#363 visuals](https://github.com/vasilyevstan/LiveTrafficStan/pull/363#issuecomment-6027597006)
and [actual release receipt](Release-Operations) keep those distinctions.
Failed observer attempts remain separate; wait boundedly for an actual native
API response rather than assuming a completed screenshot implies network
completion.

## Native browser magnification acceptance (#359)

The controls repair passed required local gates, including 1,206 tests in
146 files. Normal Chrome 155 covered both themes at 1280x900, 390x844,
390x568 and 315x517, then native page pinch, offset panning, reload, keyboard/
touch Center and panel scrolling. The 2x page view was approximately
640x450 over an unchanged 1280x900 canvas; left/top offsets included
500/139 px. Closed-control pinch stayed at scale 1, open-panel pinch remained
available, and normal map pinch changed only map zoom. Supplemental acceptance
verified actual keyboard Home restoration and a natively selected real-vessel
inspector with Settings open, including native inspector scrolling.

These are normal-browser/native-input and emulated-size checks, not claims
about every browser or physical phone. Local photo-route 404s remain explicit
unavailable states; Vite-only layout acceptance is not production photo proof.
The [#359 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/359)
and [Release Operations](Release-Operations) record actual deployment and the
same-installation **Refresh app** result separately, including the reopened
tab qualification.

For Chrome CDP input, subtract visual offsets from layout rectangles; do not
multiply by page scale. Wait for applied viewport variables/layout and verify
the trusted event's actual target. Return plain values, not DOM nodes or a
MapLibre instance, through `Runtime.evaluate`. Retain failed harness attempts
separately rather than relabeling them application faults or accepted runs.
Use an owned idle tab for genuine visibility/pause transitions, rather than
artificially freezing a retained installation tab. The frozen production
predecessor stayed hidden; a visible reopened tab preserved the installation
and completed the real waiting-worker action. Do not fake visibility or
claim that the original tab successfully updated.

## TrackStan naming and primary Center acceptance

The naming/Center change passed the required local gates: 1,187 tests in
145 files, lint/typecheck, required static-data integrity and production build.
Normal Chrome 154.0.8037.98 measured both themes at 1280x900, 390x844,
390x568 and 315x517. The header remains 280x88 px; mobile dock height remains
70 px, with Center at least 51.8x56 px. Center is outside menus, actual vector
tiles remain visible, no horizontal overflow occurs and one canvas survives
the theme/resize scenarios.

Separate public-coordinate browser fixtures cover granted-at-startup,
prompt/denied fallback, later permission grants, rounded Home, no continuous
tracking, manual-camera intent and native keyboard/touch Center. These are
not physical-device or actual user-location claims. Foreground the target tab
before native keyboard input; a key sent to a hidden page is not evidence
that its button callback failed. The configured Tallinn fallback retains its
configured precision; three-decimal rounding applies to acquired positions.

The [#354 delivery receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/354)
and [Release Operations](Release-Operations) distinguish production rendering
and the normal pre-rename **REFRESH APP** transition from these local fixtures.
Retained preference values/database identity do not prove historical-row
retention when the baseline contains no saved rows.

## Preceding imagery and context acceptance

#332/#333 passed all required gates: 1,128 tests in 144 files, lint/typecheck,
static-data integrity, build and Worker dry-run. `npm run preview:worker`
exercises the actual `/api/vessel-photos/{number}` boundary; Vite alone does
not implement that route. Use fixtures for repeated error, cancellation,
identity, cooldown, CSP and history cases.

[Actual production evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/333#issuecomment-6001037124)
records BALTIC WHALE's non-bundled 960x640 Commons image and normal Chrome's
real 200x134 aircraft photo for CS-TJN / `49514E`. An earlier headless CORS
failure was not reproduced in the normal browser; no fake headers/proxy or
photo rehosting was used.

Final native production orbital acceptance displayed Terra purpose, Hubble's
verified image, unreviewed ATLAS CENTAUR 2 and separate Starlink context.
Touch at 390x844/568 displayed complete 240x160 / 150x100 vessel images inside
the unchanged 200/128 px inspectors, with reachable credits and Close, no
horizontal overflow and no camera pan from inspector scrolling. Named-source
disclosure is bounded and touch-scrollable. Both orbital channels deduplicate
their corner credit; one canvas and one socket per marine path remained.

The both-theme nine-class map-scale gallery is explicitly fixture artwork
evidence, separate from real provider observations. Keep CDP metrics active
for the whole action, respect `aria-disabled`, and wait for committed selected
identity rather than treating a button's presence or stale observation
coordinates as successful selection. Do not repeat accepted unchanged-source
checks just for a new PR; exact-SHA CI still runs.

## Supplemental marine acceptance (preceding release)

The default Vite build remains Digitraffic-only. A real supplement check needs
the enabled browser build and the actual Worker/Durable Object path, with
provider credentials held only in server memory or protected deployment
secrets. Setting a client flag alone does not create a local relay.

The #325 implementation passed all mandatory gates: 141 test files / 1,077
tests, lint, typecheck, required static-data checks, normal/enabled builds and
both Worker configurations. Deterministic cases cover message types and
sentinels, clocks, identity conflicts, multi-viewer admission, backpressure,
quota/retry restart fences, old/new history and cold-relay recovery.

Actual native Worker acceptance received 80 southern-Baltic vessels with both
supplemental sources live. Actual Chrome/MapLibre rendered 30 Tallinn,
12 southern-Baltic and 785 Rotterdam vessels in bounded observation windows;
Rotterdam included 141 reported sailing/pleasure craft at least 8 m. Real
selection, source credits, theme rehydration, reconnect retention, native
filter Clear, 390x568/315x517 layouts and touch panning were checked.
These counts are observations, not fixed test expectations or promised
coverage of ANTARES.

The local Miniflare 5-alpha harness required converted options and the
unchanged compiled Worker as inline `script`. A local `ASSETS` service binding
served built files because converted native assets lacked the user-worker
binding. This is local harness evidence, not proof of production asset routing.
The actual Cloudflare deployment must separately pass real-browser source,
rendering and recovery acceptance.

The existing HTTP/Digitraffic deployment smoke does not prove the new feed.
Retain aggregate receipts and attributed screenshots, not raw AIS archives.
Use the exact vessel Clear selector `#vessel-search + button` in this interface;
aircraft and vessel discovery deliberately share CSS classes.

Final production Chrome acceptance at 2026-10-05 `00:33:02Z-00:35:12Z`
used native traffic and clock, not response fixtures. It rendered 30 Tallinn,
13 southern-Baltic and 792 Rotterdam vessels; the Rotterdam view contained
143 eligible reported yachts. Both supplemental sources were live in all
regional snapshots. It retained selected stopped 10 m TALISMAN, original-source
credits and the exact camera through both themes and cold reconnect.
Search/Clear, 390x568 and 315x517 layouts, and native touch pan passed with one
map and no uncaught exception. Mobile emulation is not physical-device
certification. [Release Operations](Release-Operations) links the actual
screenshots, exact source, all four rollout stages and compatible rollback.

## Validation matrix

Run the same core checks used by protected pull requests:

```bash
npm run lint
npm run typecheck
npm test -- --run
npm run check:aircraft-metadata
npm run check:country-allocations
npm run check:vessel-photos
npm run check:orbital-catalog
npm run check:orbital-enrichment
npm run check:airports
npm run check:ports
npm run build
npm run check:deploy
npm run build:pwa-retire
npm run check:deploy
git diff --check
```

Ship release evidence (#313-#316), retained for unchanged application code:

- Application `e2b2afaa04466116719310d6286441f8e6ba60ca`, Worker
  `816506f7-2cb1-4e6c-8626-ae990eb62b8a`; all required local gates passed
  1,011 tests in 131 files and exact-main Validation `37202642661` passed.
  Deployment `37203064394` installed the source but failed private-aircraft
  smoke with `502`. That failed run is not retrospectively relabeled.
- Controlled before/after yacht fixtures prove two old versus four corrected
  rendered vessels, stopped/unknown speed, stale selection, normal expiry,
  history/filter compatibility, real wheel reachability and narrow/touch UX.
- The built flag candidate retains nine synthetic hulls and six flags, with
  special/unassigned/excluded MMSIs unflagged. It proves native selection,
  country text, both themes, bearing/pitch, clustering, visibility, expiry,
  390x568/315x517 and DPR 1/2 touch behavior, one canvas/three sources and no
  extra provider/flag requests. [Actual-size screenshots](https://github.com/vasilyevstan/LiveTrafficStan/pull/314#issuecomment-5979883735)
  accompany the evidence.
- [Real production proof](https://github.com/vasilyevstan/LiveTrafficStan/pull/316#issuecomment-5980143455)
  at `2026-10-04T12:51:36.993Z-12:51:41.713Z` used a fresh native-clock/
  fetch/WebSocket Chrome context, not response fixtures. It observed 35 ships
  and 33 correct rendered flags, then selected SINILIND (`276014100`), 16 m
  at 0 kn with Estonia (EE) text. One canvas, 226 images, zero flag requests
  and zero browser errors remained.
- The prior production receipt observed that same craft stopped/stale but
  timed out after clicking stored observation coordinates without verifying
  the rendered hit target. It remains failed evidence. The accepted helper
  waits for the actual hull hit target before its native click. Physical
  Safari/iOS/Android and Class B/ANTARES coverage are not claimed.

Later canonical activation `37214110439` passed full smoke for source
`1afa175d8bb6b3f0636c2a02576cc82a35ced373` / Worker
`cb5b199b-5fc9-46f4-b7d8-f816928eae5f` at `2026-10-04T15:45:14.901Z`.
The #174 host fix disabled only optional DNF metadata prefetch. One controlled
relay-service restart preserved the admission deadline and same boot. Source
comparison confirms the application, Worker, relay, asset and workflow code
matches the accepted ship evidence; no duplicate browser experiment is claimed.
See [Release Operations](Release-Operations) for the recurrence-window result.

Historical atlas release evidence (#307):

- Application `0972ba8d24ba96e18627b13b252e6ac7c5473f10`, Worker
  `a22bfa09-03fa-40cd-ac76-3915e0e52eea`; exact-main Validation `37187440710`
  and canonical deployment `37187599808` attempt 2 passed. Final gates cover
  991 tests in 130 files, including eighteen focused cartography cases.
- Controlled before/after Chrome views use actual vector tiles at regional,
  city and world scales plus 390x844 and 315x517. They preserve marker artwork,
  selection/full camera, one canvas and trusted touch. Blue-vessel/water
  contrast is at least 3:1; opaque label/halo paint pairs meet 4.5:1.
- A separate shared-stock-URL case proves original custom-theme paint is
  restored via the existing `diff: false` reset without leaking atlas colors
  or recreating the map/provider controllers. No parallel loader or paint cache
  was introduced.
- Actual production at `2026-10-04T08:49:10Z-08:49:48Z`, without response
  fixtures, passed eight layouts, both atlas palettes, 87 initial rendered
  vector-source features, real traffic, selection, focus/touch, orbital
  discovery and HISTORY. There were no recorded runtime/console errors.
- Retained-cache navigation changed application JS from `index-KqCAW4Ds.js`
  to `index-BRvLbc4q.js`; `index-B5IN6iN9.css` stayed unchanged intentionally.
  Old/new shell caches and service-worker control were retained, with no
  storage clearing or cache disabling.
- Startup made zero catalog requests; enabled channels made one request each
  and no browser CelesTrak request. A later aircraft `503` remained truthful.
  Physical Safari/iOS/Android and uninterrupted provider availability are not
  claimed. The independent #174 recovery is not a basemap code fix.
- [Actual production screenshots and complete evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/307#issuecomment-5978336335).

Historical floating-header release evidence (#300):

- Application `8117859518155f77e9413fa0d86902a3b371da9e`, Worker
  `79f74a36-f1a6-4e1b-b41a-1314a3e92a76`; exact-main Validation `37163497963`
  and deployment `37163611027` attempt 2 passed 973 tests in 129 files.
  Full smoke passed at `2026-10-04T00:13:26.611Z`.
- Local fixtures covered 14 theme/viewport layouts, a 280x88 px card, native
  Enter, local coordinates with zero Photon requests, supported invalid-input
  rejection, one named-query fixture and unchanged Home/Center behavior.
  Installed Impeccable guidance/executable were used; its detector returned `[]`.
- Actual production Chrome at `00:15:09Z-00:15:49Z` passed eight layouts in both
  themes, the 76x335 px right rail at y=16, one 44 px Settings input and the
  unchanged 70 px dock. Source fixtures and physical Safari/iOS/Android are not
  implied by this evidence.
- Normal navigation from the actual predecessor loaded new hashed JS/CSS while
  retaining service-worker control, old cache and the update notice. No cache
  disabling or storage clearing was used; the observed tab made zero catalog
  requests before enable.
- All 26 Starlink pages, final-row focus, native touch, provider disclosure,
  theme, live/historical selection and Return to Live passed. A selected
  61.16 px row fits a 145 px body / 265 px controls at 315x517; the shortened
  visual viewport uses a 121 px body / 241 px controls. No nested scroller,
  extra catalog request or ordinary-presentation worker restart occurred.
- HISTORY at 315 px uses native two-pixel focus scrolling to keep Return to
  Live within the notice boundary. The same canvas rendered 49 vector-source
  features and real traffic, with zero recorded runtime/console errors.
- The before-deployment baseline already showed the #174 relay recurrence.
  Its recovery is separate from UI acceptance. #296 yacht coverage and the
  pre-existing #297 parser defect remain separate open work.
- [Actual screenshots and complete release evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/300#issuecomment-5974937301).

Historical minimal UI release evidence (#291):

- Application `cd05a38f7c2f130629e961cb4a56fc67d9c42a44`, Worker
  `89313ed1-b31a-467d-86b5-4cf8d558af9c`; exact-main Validation `37152118432`
  and deployment `37152238178` attempt 2 passed 973 tests in 129 files.
  Full smoke passed at `2026-10-03T20:55:36.196Z`.
- Local fixtures measured 56/104/120 px headers, both themes, three
  intermediate widths, preserved 44 px primary targets, explicit-submit
  navigation, and the existing provider/map/input lifecycle.
- Real production Chrome, without response fixtures, measured eight layouts:
  56 px desktop / 120 px mobile headers, right 76 px rail, inward panels,
  opposite inspector, and unchanged 70 px dock. Cached navigation loaded the
  new assets without clearing storage; remembered layers and the pending app
  update remained visible.
- All 26 Starlink pages, selected final-row focus, visual-viewport mismatch,
  Provider details/Escape, live/historical selection and Return to Live worked.
  The selected row was 61.16 px inside a 125 px body at 315x517, or a 101 px
  body / 221 px control area under the 844-layout/517-visual mismatch.
- The map contained 49 rendered vector-source features. Main-target PBF
  responses were font glyphs, not vector-tile proof. A stale terminal
  assertion was corrected against the preserved report in a separate
  verification receipt at `21:00:21.143Z`; no accepted interactions were
  repeated. Zero browser errors were recorded.
- Impeccable's installed distill/craft guidance and detector were used for the
  final refinement. No application dependency, design framework or provider
  change was added. The existing map-review agent now warns against glyph
  counts masquerading as vector evidence.
- [Actual screenshots and complete release evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/291#issuecomment-5973461428).
  Chrome emulation is not physical iOS/Android or Safari.

The structural predecessor #288 is application `2d11e3e...` / Worker
`ce0dffd2-a22a-48d9-95a8-695e814c4c5e`, accepted by deployment `37144136921`
attempt 2 at `19:54:45.336Z`. Its [production evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/288#issuecomment-5973032236)
is retained, not overwritten by the later refinement.

Historical first-refresh evidence (#282):

- #280/#281/#282 delivered application
  `9f5ee37d9ad2bbeedb20a89ea08e7cd5629e36e8`.
- Exact-main Validation `37134495129` and deployment `37134585858` attempt 2
  passed 970 tests in 129 files and required integrity/build checks. Complete
  production smoke passed at `2026-10-03T15:59:57.387Z`.
- The original local design evidence used deterministic provider fixtures,
  one real MapLibre render, both themes, keyboard/touch, history/playback,
  and the 844-layout/517-visual-height mismatch. Main/secondary text and focus
  contrast are covered by deterministic tests.
- Real production Chrome 154.0.8037.95, without response fixtures, completed
  at `16:07:15.828Z`. Desktop header width was 420 px; visible collapsed
  panels ended at 232 px on desktop and 265.375 px on mobile. Measure actual
  panels, not their transparent 58% stack budget.
- All 26 Starlink pages and final rows were reachable at 1280x900, 390x844,
  390x568, and 315x517. A trusted-touch-selected narrow row was 74.453 px
  inside a 91.625 px scroll owner; the selected visual-viewport mismatch
  retained a reachable result inside a 239 px stack.
- Keyboard Tab focus, Provider details/Escape, attribution touch disclosure,
  one map, one physical orbital worker, and one request per catalog passed.
  Seven glyph-PBF responses succeeded; no runtime/console error was
  observed. A transient aircraft `503` remained PARTIAL with independent
  marine operation; other captures showed LIVE aircraft.
- Harness-only Enter/toggle assumptions were corrected without application
  changes; attribution resumed on the same page without repeating accepted
  stages. Chrome emulation is not physical iOS/Android or Safari evidence.
- [Actual screenshots and complete release evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/282).

Retained Starlink validation evidence (unchanged provider/worker contracts):

- The exact #273 feature tree passed 128 files / 962 tests.
- Oxlint and strict TypeScript passed.
- Aircraft metadata, country allocation, eight-entry vessel-photo,
  curated-catalog, Starlink-catalog, orbital-enrichment, airport, and port
  integrity checks passed.
- Production/PWA-retirement builds and both Wrangler deployment dry-runs
  passed.
- That milestone's exact production application source
  `d565b56278e81ff2478ab1e476c269084f2297d4` deployed and passed smoke in
  [run 37121314015](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37121314015)
  as version `e9e473d1-fac5-4594-b62b-7ba68573efeb`.
- The final 4x-CPU ten-minute combined-worker soak accepted 462 curated plus
  512 Starlink records in one physical worker: position p95 `8.2 ms`,
  prediction p95 `501.2 ms`, acknowledgement `8.5 ms`, and `6,696` bytes
  post-warmup post-GC growth.
- Documentation-only `main` validation:
  [run 36188840228](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188840228).
- Exact ancestry-synchronized `dev` validation:
  [run 36188896285](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188896285).

## Production preview

```bash
npm run build
npm run preview -- --host 127.0.0.1
```

Use the production preview for browser acceptance so emitted chunks, worker
asset, CSS, and lazy datasets match the release build.

## V1.6.0 browser acceptance

Check at minimum:

- one MapLibre canvas and emitted MapLibre worker;
- constructor failure containment;
- eligible, empty, wide, pitched, rotated, wrapped/dateline, and resized views;
- aircraft 20-second cadence and independent marine behavior;
- one direct MQTT connection and preserved reconnect/REST/metadata gates;
- coordinate entry with zero Photon request;
- explicit Photon result, cancellation, keyboard/focus, and cache reuse;
- late geolocation unable to override explicit navigation;
- local aircraft/vessel search and vessel filters;
- request-free selected-detail ICAO24/MMSI country allocation and dual vessel
  speed units;
- aircraft/vessel mouse and touch selection through repeated source updates,
  with complete marker properties, stable details/trails, exact camera, and no
  provider delta;
- lazy metadata, airport, and port load/failure/retry isolation;
- Auto, Light, Dark, storage fallback, and system changes;
- separate AIR/SEA clusters, expansion, filtering, selection, and touch rules;
- METAR first-enable, waiting, station-set changes, stale/expiry, retry,
  visibility, and A-to-B-to-A recovery;
- configurable 5/15/30/60-minute selected trails and deterministic pruning;
- explicit private-history consent, reload persistence, quota/corruption,
  Clear/Disable, two-tab invalidation, frozen playback, gaps, scrub, speed, and
  Return to Live;
- clean preference defaults, storage migration, reset isolation, explicit
  share-fragment precision/precedence/privacy, and presentation-only units;
- installability, first-install truthfulness, exact ten-entry shell allowlist,
  cold-offline HISTORY rendering, source-free fallback, same-map recovery,
  two-tab A-to-B-to-A updates, predecessor assets, excluded navigation, failed/
  interrupted install, unrelated caches, and retirement preservation;
- pointer, wheel, double-click, keyboard, and real touch map movement;
- compact mutually exclusive Operations / Location & Settings disclosures,
  primary Center/Aircraft/Ships/Orbits controls, retained search state, active
  HISTORY/urgent-action promotion, and focus return;
- white Light/slate Dark surfaces, Provider details on both desktop/mobile,
  Appearance under View & settings, and historical detail sheets restoring
  the mobile tool rail while playback stays reachable;
- one vertical scroll owner per open More body, no nested orbital-list
  overflow, complete 20-row Catalog pages reachable by
  touch/wheel/Page Down/Tab, focus restoration, and no duplicate traffic
  legend;
- schema-2 raw zoom boundaries at 1.999/2/3.999/4, stable `displayOrder`,
  rank-hidden picking exclusion, matching and exact-filter-selected exceptions,
  and unavailable map display before a settled raw zoom;
- complete local name/NORAD/designator discovery, exact type/group filters,
  deterministic ranking, all pages/ranges, unavailable positions, empty
  designator wording, and zero request/camera movement from discovery;
- same-revision catalog/modeled/matching/footprint/shown counts with stale
  prediction unable to suppress current counts;
- default schema 1, fixed-Accept schema 2, distinct ETags/`304`s,
  cross-representation `200`, `Vary: Accept`, one atomic publication write,
  and target-aware rollback smoke for schema1-only/schema2-only/dual/disabled
  fixtures;
- exact Hubble/ISS enrichment identity, purpose, source, credit, rights,
  descriptive alt text, and explicit unreviewed fallback;
- zero orbital image request before selection, exactly one validated
  same-origin request per reviewed asset, shared details/tooltip Blob URL, no
  hover/theme/re-selection request, A-to-B-to-A fencing, terminal failure
  without retry, and no NASA runtime request;
- matching Operations/status ORBITS summaries without duplicate ARIA live
  announcements, plus 16 px brand/control separation at 1024, 900, and 761
  CSS pixels;
- four aircraft silhouettes across five altitude colors, distinct vessel
  hulls, stopped-only red dots, neutral selected halos, and no ordinary
  altitude/state circles;
- fine-pointer aircraft/vessel hover summaries, safe provider text, popup
  focus/pointer persistence, Escape dismissal, exact rendered-marker
  revalidation, cleanup, and no traffic/provider scheduler change;
- production-enabled photo acceptance: explicit selected-detail request or
  500 ms aircraft hover dwell, exact unchanged URL/credit/source-link behavior,
  bounded tab cache, race and failure isolation, HISTORY exclusion, exact
  thumbnail-origin allowlisting, and no persisted provider data;
- exact-IMO vessel-photo acceptance: five matched hulls, valid-unmatched and
  invalid omission, author/source/license/change caveats, A-to-B-to-A identity
  safety, selected-details and 500 ms stable-hover behavior, sub-dwell/
  unmatched/HISTORY/touch omission, exact static response headers, and no
  Wikimedia/Wikidata/tracker request;
- exact plausible-route E2E: a new eligible selection made one fixed-origin
  request, same-flight position updates made no additional request, cache reuse
  made no request, and manual **Refresh** made one deliberate fresh request;
- route-selection acceptance: compact status/result before telemetry,
  selection scroll reset, numeric/HTTP-date `Retry-After`, provider-wide
  cooldown, cached result during cooldown, and no automatic retry;
- desktop, 390x844, 390x568, and 315x517-class collapsed/expanded layout
  bounds, plus an 844 px layout / 517 px visual viewport mismatch;
- a real unobscured touch point below the bounded panel stack;
- readable attribution and no application diagnostics.

Measured release examples:

- The curated-catalog base source
  `538edd25afa49f62c13e93745b322099f662791d` passed exact deployment run
  `36788698617` as initial Cloudflare version
  `83b98933-a609-405e-b07c-3e4f4ded46e8`. Chrome
  `154.0.8037.59` acceptance passed 27/27 checks: zero startup catalog
  requests, exactly one fixed negotiated same-origin request after enable,
  zero browser CelesTrak requests, public schema/source contract 2 with no
  exposed private envelope, one canvas, and one active orbital worker.
  The live safe modeled population was 450: raw zoom 1.5 showed 192, zoom 3
  showed 384, and zoom 4.5 showed all 450. All 24 Catalog pages, exact
  query/filters, selected-exception NORAD `23802` without camera movement,
  unavailable NORAD `69123`, origin-row focus restoration, style restoration,
  trusted mobile touch, and aircraft/marine independence passed with no
  release-caused runtime, console, critical HTTP, or network failure.
- The unchanged-tree 512-record / 501-safe-position benchmark measured
  preparation `19.4 ms`, search p95 `1.9 ms` desktop / `5.6 ms` at 4x CPU,
  filter p95 `1.5 / 6.8 ms`, position tick p95 `3.1 ms`, complete prediction
  p95 `478.7 ms`, latest-request acknowledgement `15.7 ms`, and zero tasks
  over 50 ms. A 602.74-second soak retained one canvas, one active worker, one
  request, and bounded heap/listener/timer counts.
- The vessel fixture covered all nine source-truthful classes at
  26/29/36/45 CSS px, DPR 1/2, both themes, multiple headings/states,
  desktop/mobile layouts, picking, and style rehydration. At 26 CSS px /
  DPR 1, maximum pairwise IoU was `0.74813`, minimum normalized symmetric
  difference `0.25187`, and minimum identity-feature thickness 5 CSS px.
- That release's production Chrome `154.0.8037.59` repeated all eight vessel
  desktop/mobile theme/DPR scenarios against the deployed bundle, picked every
  fixture marker, restored exact Light -> Dark -> Light image bytes, retained
  one map/canvas/source/layer set, and added zero provider/search/catalog
  requests. The world orbital view reported
  `ORBITS · 192 SHOWN · 0 PASSES ≤90M`, exposed exactly the reviewed
  `HUBBLE`/`ISS` labels, retained 454 safe current positions, and produced no
  long task over 50 ms. Initial desktop, desktop Center, and mobile Center
  matched the exact 30 km fit with zero zoom delta; one deterministic `34 NM`
  request served all states and six aircraft rendered.
- The smaller-marker production pass repeated the vessel fixture at
  22/24/30/37 CSS px on exact source `9e1d8c23...`. Every fixture marker
  remained pickable, selected/stopped overlays remained independent, exact
  Light -> Dark -> Light restoration retained one map/canvas/source/layer set,
  attribution remained visible at 1280x900, 390x844, and 390x568, and the
  fixture added zero protected requests or browser errors.
- The predecessor #267 pass exercised the changed behavior on exact source
  `bba0bf4f...`: Resume Live rendered four aircraft and 28 ships from one
  `34 NM` request; 27 exact production vessel features retained monotonic
  60-213 m visible-size ordering; all eight exact-IMO assets and both
  unavailable states passed; and STARLINK made one same-origin request, zero
  browser CelesTrak requests, exposed all eight pages, retained one
  canvas/one active physical orbital worker, restored theme state, and passed
  trusted mobile touch without diagnostics.
- Ordinary publication verification passed at
  `2026-10-01T02:25:11.854Z`: retrieval
  `2026-10-01T02:17:32.034Z`; schema 2 from `kv`, 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), digest
  `ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`;
  same-refresh schema 1 from `kv`, 156 records, digest
  `018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`;
  own `304`s, distinct ETags, cross-conditional `200`, visual-population
  match, `Vary: Accept`, and hidden envelope all passed;
  the `00:17` invocation correctly returned `not-due` before the prior gate
  opened at `00:17:35.578`, and no manual refresh or browser/on-demand
  provider request was used;
- Operational values:
  rollback `36807920596` / `2891a8b4-8111-4d7c-be93-1d355ebdf289`, and
  restoration `36808295755` / `83b98933-a609-405e-b07c-3e4f4ded46e8`.
- Current map follow-up rollback target:
  source `538edd25afa49f62c13e93745b322099f662791d`, version
  `83b98933-a609-405e-b07c-3e4f4ded46e8`.
- Physical iOS Safari and Android Chrome were unavailable. Chrome DPR, touch,
  visual-viewport, and CPU evidence is not a physical-device pass.
- The earlier source `18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8`
  established the nine-symbol/orbital-type baseline and remains the current
  aircraft relay release, not the current application release. Its application
  acceptance found one MapLibre canvas, all nine vessel image IDs, all four
  orbital image IDs, one same-origin catalog request, zero browser CelesTrak
  requests, theme restoration, touch movement, and no horizontal overflow.
- The matching relay returned real aircraft JSON, then exact-release
  `503 Retry-After: 20` with
  `X-LiveTrafficStan-Relay-Status: admission`, then real JSON after the
  advised wait. The canonical smoke therefore preserves eventual real
  `200 application/json` while avoiding starvation by an ordinary polling
  client.
- Orbital-enrichment production source
  `96d67b6da3e395be79acff27b47ad6dee34de309` used real current Hubble,
  ISS, and NORAD `733` map features with browser HTTP caching disabled. It made
  zero image requests before selection, exactly one uncached same-origin
  `Fetch` for each reviewed JPEG, decoded 437x640 and 640x425 dimensions, and
  reused the identical ISS Blob URL in details and tooltip. Hover, theme,
  re-selection, and the unreviewed rocket-body fallback made no image request;
  a forced terminal failure did not retry. One MapLibre canvas persisted with
  zero NASA requests, same-origin failures, runtime exceptions, or console
  errors. At 390x844 the details panel/image measured 303.83/159.98 px and
  reached 931 px exact maximum scroll; at 390x568 they measured 115/87.98 px
  and reached 1,048 px.
- Orbital production source
  `46cb2007bc0cc27d1905fab32db6149a91d17576` made zero catalog requests before
  enable, exactly one same-origin request after enable, and zero browser
  CelesTrak requests. It retained one canvas through selection, Dark style,
  hide/show, whole-world view, and real CDP touch movement; listed 156
  whole-world modeled objects while aircraft and ships paused; and recorded no
  runtime exception or main-thread task over 50 ms.
- Primary ORBITS/status source
  `cea3a1f553266a0c4d21e90506904aed6f484887` kept exactly one ORBITS toggle
  beside Aircraft and Ships, made zero catalog requests before enable and one
  same-origin request afterward, contacted no browser CelesTrak endpoint,
  matched the compact Operations and upper-left summaries, and retained one
  canvas through **VIEW** and responsive resizes. Production visibly showed
  `LIVE / 4 aircraft / 33 ships shown` with four aircraft markers, a 16 px
  brand/control gap at 1024/900/761, and bounded 390x844/390x568 layouts.
  Protected deployment run `36589814477` and the post-restart exact smoke
  passed; the recurrent guest/network recovery is closed in #174.
- Real-mobile Operations source
  `bb9829bd0bb59c819b936777fe4e2cdfe32239a3` used a deterministic 24-object
  crossing fixture to render all 20 bounded results at 390x844, 390x568, and a
  315x517-class view. Operations More was the sole scroll owner; touch, wheel,
  Page Down, and 25 Tab steps reached the topmost final result. The stacks
  measured 489.515625 px against 489.52 px and 329.4375 px against 329.44 px.
  A separate 844 px layout / 517 px visual viewport run measured 299.859375 px
  against 299.86 px. The deployed bundle retained one canvas, one catalog
  request, zero browser CelesTrak requests, no horizontal overflow, and no
  console/runtime error.
- The earlier automatic-route release source
  `3370dfe3f1cc2614feff894643ed865978ec7edc`
  selected live `BTI877`, fetched only
  `https://vrs-standing-data.adsb.lol/routes/BT/BTI877.json`, rendered TLL to
  BCN, and made no second route request after an aircraft polling refresh.
  Selecting live `FIN7DE` rendered HEL to TLL. Desktop and 390x844 retained
  one MapLibre canvas, zero horizontal overflow, the short caveat, and both
  attributions.
- The prior explicit-action release selected `FIN949`, fetched
  `https://vrs-standing-data.adsb.lol/routes/FI/FIN949.json` after the action,
  rendered HEL to TRD, and made exactly one additional request on refresh.
- Release `816c6e128a2a17f9430720784d8298eb45d0970f` repeated the deterministic
  route check against deployed production assets at desktop 1280x900,
  390x844, and 390x568. It observed zero requests on selection, one on
  activation, a second throttled request, cached-route retention, reachable
  attribution/action controls, one MapLibre canvas, and no browser diagnostic.
- Release `86d8395c61c1348d3de8e11a9d7b36ad4f6271cc` rendered all five
  exact-IMO vessel photos from production bytes, omitted valid-unmatched IMO
  `8917601` and invalid IMO `8917602`, preserved correct A-to-B-to-A hull
  identity, made no external photo-provider request, retained one MapLibre
  canvas, and kept Close/source/license/map attribution reachable at 1280x900,
  390x844, and 390x568.
- Release `d56f8900d25bd57338c459487df6b992edab62f4` added exact-IMO vessel
  photos to stable fine-pointer tooltips. Production acceptance observed zero
  image request before 500 ms, then the exact Finlandia 640x472 JPEG with fixed
  Commons revision and rights text; preserved keyboard focus and popup
  pointer/focus traversal; dismissed with Escape back to the map; removed a
  stale moved-marker popup; omitted unmatched Gabriella; retained one MapLibre
  canvas; and made no external photo-provider request or browser diagnostic.
- Final production deployment, rollback, and restoration smoke all accepted
  the truthful ADSB.lol `429` aircraft degradation while verifying exact
  assets, release headers, weather, Digitraffic REST/MQTT, CSP, and Worker
  rejection paths.
- Release `1f9a2fd322f141fe761d3bf00113e1ab60526e6c` activated the private
  aircraft path. Automated smoke returned real aircraft JSON through the VPC
  Service/Tunnel/OCI relay. Rendered acceptance observed a bounded local
  `503 Retry-After: 19` followed by exact-release `200` responses, four real
  aircraft in one MapLibre canvas, and no horizontal overflow at 1280x900 or
  390x844. A 70-second host canary measured 0.2374% combined relay/connector
  CPU, zero restarts, zero swap, no OOM, and approximately 65 MB combined
  service memory.
- The same release verified select-first/hover-second aircraft photos:
  selection made zero photo requests, stable hover made exactly one, and the
  same exact image/source appeared in the already-open details panel without a
  second request. HISTORY and other identities remained photo-free.
- Light and Dark styles returned HTTP 200; theme change added no aircraft
  request or MQTT reconnect.
- Desktop, 390x844, and 390x568 retained one map and no map error.
- Actual released V1.4.1-to-V1.5.0 PWA update, rollback, failed install, and
  retirement passed; retirement preserved exact preferences, history settings,
  full IndexedDB records, and unrelated caches before the normal application was
  restored.
- The V1.5.3 baseline production acceptance rendered one 1280x900 MapLibre canvas,
  loaded OpenFreeMap and Digitraffic, showed 32 ships with the marine stream
  connected, observed the exact current release header, and reported no page
  exception.
- Exact-origin Planespotters acceptance returned HTTP 200, preserved the source
  page, and rendered the unchanged 200x137 provider thumbnail.

Existing external OpenFreeMap font-range 404 responses may appear; they are not
application diagnostics.

## Provider-test discipline

The shell-balanced release passed real production Chrome `154.0.8037.95`
acceptance with response interception disabled and startup request/error
evidence retained. It observed zero Starlink startup requests, one actual
schema-2/KV request, 512 modeled records, 26 pages, exact 192/384/512 tiers,
a 193-ID selected exception, one map/physical worker, theme restoration, and
parent off/on without refetch. The 390x844/390x568 profiles kept the final
result topmost in the one outer scroll owner, attribution reachable, the
58vh bound intact, and trusted map touch working without runtime/log/HTTP
errors. These are Chrome-emulation results, not physical-device evidence.

The ordinary `2026-10-03T14:17Z` publication passed complete production
record/digest and negotiation checks. Protected rollback `37129586003` and
restoration `37129687283` retained both fresh representations byte-identically.
Settled Estonia/Finland views at `14:30Z` showed six/two Starlinks and 86/63
next-90-minute map passes. A smaller earlier view correctly contained zero
sample points, independently confirmed from the exact records with SGP4;
do not assert fixed positive counts for a time-dependent production view.
[Screenshots and measured evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/275#issuecomment-5970127249)
are retained on the release PR.

- Prefer fake clocks, deterministic fixtures, mocked fetch/MQTT, and local
  middleware.
- Use one rate-conscious live provider smoke per milestone.
- Do not repeatedly probe public providers.
- Preserve provider timing and backoff through theme, map, visibility,
  eligibility, filtering, clustering, and optional-layer tests.
- Keep raw provider fixtures at adapter boundaries and normalized fixtures in
  domain/map tests.

## Dataset verification

Generated static data must be reproducible from pinned sources:

```bash
npm run check:aircraft-metadata
npm run check:country-allocations
npm run check:vessel-photos
npm run check:orbital-catalog
npm run check:orbital-enrichment
npm run check:airports
npm run check:ports
```

Do not manually edit generated projections to make a test pass. Update the
pinned source/transform with license, version, hash, size, and attribution
evidence.

For the same-origin orbital bootstrap:

```bash
npm run build
npx wrangler dev --local --var ORBITAL_CATALOG_ENABLED:true
```

Verify zero request before explicit enable, one fixed route request after
enable, no CelesTrak browser request, one module worker, one MapLibre canvas,
truthful whole-world/invalid/local crossing behavior, exact SATCAT type, and
style/HISTORY/cancellation safety. For enrichment, select exact current Hubble
and ISS identities and one unreviewed rocket body; require one validated
same-origin image request per reviewed asset, no hover or NASA request,
shared Blob reuse, explicit fallback, and terminal-failure no-retry. Physical
iOS/Android and supported-device drag-FPS evidence cannot be replaced by
emulation.

## Canonical references

- [docs/development-and-testing.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md)
- [docs/hosting-and-deployment.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md)
- [docs/orbital-tracking.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/orbital-tracking.md)
- [GitHub Actions](https://github.com/vasilyevstan/LiveTrafficStan/actions)
