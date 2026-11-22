# Map Navigation, Location, and Themes

## Compact aircraft details and wider aircraft views (#636)

Selected aircraft now keep **Show path**, **View from here**, Save, Share and
Close together in one desktop action row, so route, photo and source content
starts higher in the inspector. Phone layouts retain the task-oriented
Details/Back flow and one body scroller. Disabled **View from here** still has
a visible reason.

Overlay geometry follows usable visual-viewport and safe-area bounds. Short
landscape compacts only **In view**; Settings retains its existing landscape
width. Controls remain at least 44px, and required content remains reachable by
native scrolling. This targets phones, coarse-pointer browsers and Tesla-like
landscape screens without scaling text or controls into desktop-sized chrome.

Aircraft remain eligible while the safely representable full-canvas radius is
at most 250km. Ships and local airport/weather context retain the 100km
boundary. Between 100km and 250km, aircraft can stay live while ships report
that the view is too wide; above 250km or for unsafe geometry, both sources
pause. The application does not clamp, subdivide or present partial coverage
as complete. The fixed aircraft transport radius is at most 135 NM and the
ordinary 20-second cadence is unchanged.

## Shared themes, light sky and contextual Find

New object links, captured-view links and **Share view** preserve the sender's
visible Light or Dark mode, including when the sender uses Auto. The received
mode applies only to that visit; unrelated preference changes do not save it.
An explicit recipient theme choice or Reset wins over a late link resolution.
Older object links without a recorded theme retain the recipient's normal mode;
short links learn their theme through the existing asynchronous resolution.

The default Light map has a pale-blue sky and a subtle lighter horizon,
including the background exposed around a zoomed-out globe. Dark, custom and
fallback styles retain their own treatment. View from here and Return restore
the current theme's sky without replacing the map.

Desktop **More** opens on **Find** every time it is reopened. Phones keep
separate Find and Layers controls. Activating a Find result uses one contextual
frame: aircraft 25km, vessels 20km, airports/ports 40km, named places 50km and
satellites 1,500km. This is not tracking. Coordinates, Center/Home, map clicks,
In view and shared-link framing are unchanged. Broad satellite context can
truthfully pause live traffic under the existing full-canvas 100km limit; its
pause notice is included in the useful framing area.

## Share this exact object (#553)

In ordinary aircraft/vessel/orbital details, the **Share arrow beside X** creates a public
12-character link valid for 24 hours. Production is enabled after protected
Free/D1 qualification. Ordinary-detail links are not Share view,
historical replay or a spacecraft camera. Copy reuses the successful link; clipboard
failure leaves its selectable read-only URL. A canceled/lost response can still
follow a committed server creation.

The recipient gets exact identity/source and actual observed/model time.
A positioned snapshot performs one normal fit to its dated point; it does not
promise the object is still there. Identity-only context leaves the ordinary
map. For at most 30 seconds, qualified current recipient data in the accepted
view may open normal exact-object details; names/callsigns alone cannot match.
The snapshot never becomes a synthetic marker/count/trail/history row.

The optional shared theme is visit-only. Saved preferences, filters, projection
and Home stay intact. A validated
satellite link enables ORBITS for that session unless an explicit layer choice
wins during resolution. Ordinary no-token startup is unchanged; an absent
target never triggers an outside lookup. Manual off remains off. Explicit
ORBITS re-enable grants one finite matching opportunity without another link
resolve or camera move, never passive renewal. Other layer/filter changes,
manual navigation, another selection, HISTORY/capture or expiry cancel old
intent. Late geolocation may update Home silently; Center still visits Home.
Share/Copy feedback and selectable URL fallback stay in the existing body
scroller, including compact phone details.

Aircraft/vessels retain the full-canvas 100km eligibility limit. Orbital fit is
ordinary subpoint/world context, not a spacecraft camera. Useful framing
accounts for controls; a genuinely unavailable fit area gets a reason, not
a false success. Expired/unavailable, daily-cap, network and storage failures
have distinct ordinary-map fallbacks. No offline link cache or continuous
following is promised.
[Configuration](Configuration#exact-object-sharing-553),
[privacy](Data-Providers-Licensing-and-Attribution#public-object-links-553)
and [actual delivery status](Release-Operations#exact-object-sharing-553)
separate the accepted contract from activation.

### Share View from here (#587)

In the captured viewer, use the **Share arrow beside X**, then Copy. The
24-hour link automatically opens the same exact satellite's valid **current
modeled view** on the recipient's existing map. It does not replay the sender's
time, Pause or manual look offsets. The existing curated/bounded-Starlink
channels qualify independently; no arbitrary satellite lookup is added.

This explicit initial view intent is not vetoed by the dated footprint or
display filters, which remain unchanged in saved preferences. Later
navigation/selection/layer/filter/HISTORY intent wins. Auto is required;
Flat, unsupported or unavailable models retain the ordinary map with a brief
reason rather than changing projection or inventing a view. One finite
startup opportunity and one resolution remain. Native Return retains the
satellite only while ordinary selection is still valid.

## Quiet Earth day/night context (#563)

The zoomed-out Earth and View from here show a subdued night tint with a soft,
outline-free transition. It follows displayed time in minute buckets; Pause
freezes it with the model. Ordinary-map shading fades between zoom 3.5
and 5 to avoid local clutter. No switch, provider request or saved preference
is added. This is approximate surface sunlight context, not physical twilight,
spacecraft illumination or optical-visibility prediction.
[Bounds](Configuration#earth-daynight-context-563) explain the local calculation.

## Ordinary top-down detail (#522)

The earlier automatic land-cover change was too subtle for an everyday
richer-map claim. Ordinary city/regional views now expose real land-use
areas, visible rail corridors, earlier Light street names and retained Dark
urban shading using existing vectors. Zoom into a city while staying
top-down: ranked named stations and ferry terminals appear where actual
tiles supply them. No RELIEF switch, tilt or extra control is required.

Labels use native collisions below existing place/traffic layers. They
are static geography, not live selectable traffic or a complete landmark
directory; an allowed class does not guarantee its names at every zoom.
[Configuration](Configuration#ordinary-top-down-detail-522),
[source boundaries](Data-Providers-Licensing-and-Attribution#ordinary-vector-city-detail-522)
and [actual release](Release-Operations#ordinary-top-down-detail-522)
record availability, measured costs and the compatible rollback.

## Richer map detail (#518)

Light/Dark automatically use five additional land-cover classes from the
existing vectors. Zoom closely into a city and tilt to see approximate
height/level-backed buildings; missing/ambiguous heights remain ordinary
flat footprints. Buildings are local context, not extra orbital scenery.

Open **Layers** on phones or **More / Layers** on desktop for **RELIEF**,
which starts on for coarse regional mountain shading. It is useful from zoom 4
to below 14. Off lasts this session; reload/Reset restores on. It shares the existing two-column
row with DEPTHS; neither adds a permanent dock task. Relief does not move
the camera, raise physical terrain or change an orbital eye/Return.
Its tiles disclose the requested area to the public Mapzen/AWS source.

Keep credits available. Expanded credits intentionally prioritize reading;
close them using their 44px phone summary before changing a covered layer.
If relief fails, other map/traffic/orbital functions remain usable; switch
it off/on to retry. Custom/fallback styles do not receive this treatment.
[Configuration](Configuration#map-detail-and-optional-relief-518),
[source limitations](Data-Providers-Licensing-and-Attribution#optional-land-relief-518)
and [release evidence](Release-Operations#lightweight-map-detail-518)
retain the distinction between approximation, local proof and public delivery.

## Aircraft View from here (#625)

A live airborne aircraft with a positive reported altitude offers View from
here in Auto projection. The eye rides along observed ADS-B positions at the reported
barometric altitude, about 20 s behind and only between reports, so it never
predicts. It holds when reports stop and Returns after the two-minute expiry.

While the view is active, a temporary vertical-perspective projection keeps
aircraft eye zooms on the globe. Return restores the saved projection and the
previous camera, and focus goes back to the entry button. The view hides
other traffic and adds no provider request or query change.

There is no fixed altitude floor. Low eyes enter when the map can draw them.
MapLibre's vertical-perspective globe draws nothing past a latitude-corrected
zoom of about 16.65, so the floor is roughly 300 m on a desktop and about 180 m
on a phone. Below that, the view Returns with "The map cannot draw a view this
close to the ground". Looking down past the limit shows **Map display limit**
instead of a blank view. During the ride, buildings stand at full height
rather than following the zoom ramp; Return restores the ramp. See #645.

## Captured orbital navigation (#508)

View from here starts at one accepted orbital eye in Auto, then advances
at normal modeled speed. Low views retain the oblique curved-Earth horizon;
high views center Earth with aspect-aware native framing. Mouse drag is
inverted only in this viewer; touch/pen and map-focused arrows retain their
directions and change orientation only, including through nadir.
The #549 initial Earth-facing view points along horizontal modeled
Earth-relative travel, not fixed north. Nadir uses travel as screen-up.
That moving reference retains deliberate manual look offsets; Pause freezes
the displayed pose/reference. Unavailable direction is disclosed and holds
neutral/last accepted orientation, not an inferred spacecraft attitude.
An unsafe initial oblique entry may tilt to nadir without reversing forward.
Ordinary pan/zoom/North/scale/picking yield; Flat is never changed
to enable entry. The same map, Home and saved layer preferences remain.

Pause freezes the actual displayed eye/time/height; Play resumes the valid
current model without replay. Reduced motion starts paused and permits
explicit Play. No accelerated simulation or invented geostationary movement.
Unsafe input retains accepted state; a moving display boundary pauses at the
last displayed pose/time rather than silently re-aiming or moving the eye.

Previous local area means the exact eligible traffic area active before entry,
not objects physically visible from the spacecraft. Ordinary reception may
continue. Low views can show a bounded read-only ground sample; high views
omit tiny glyphs while keeping scoped reports. With no eligible entry area,
traffic remains paused. In View is unavailable until Return, preserving its
filters/page; Find opens without acquiring data or moving the camera.
True-height satellite peers remain omitted after NO-GO. Buildings use their
actual source heights, which can be subpixel at orbital distances.

Return, X and canvas Escape restore the complete previous raw pose, original
FOV/native pitch limit and current theme's base sky, not Home or a rounded
share camera; native fullscreen Escape exits fullscreen first.
Find opens without moving the eye. Center/C, committed navigation, a new
location action, HISTORY or unsupported projection/layer change ends capture.
New navigation wins over old restoration; older geolocation can update Home
silently but cannot steal the camera. Explicit Return/X/owned Escape retain
the originating satellite when its owning generation still qualifies.
Newer navigation and automatic/error exits do not revive obsolete selection;
cancelled ruler/journey commands stay cancelled.
The **Share arrow beside X** creates a 24-hour link to the same exact satellite's
valid current modeled view, as described in [Share View from here](#share-view-from-here-587).
It does not replay the sender's time, Pause or manual look offsets, save the
captured camera, or change ordinary map/PWA links. Unavailable or expired views
retain the ordinary-map fallback.

Phones start compact with visible modeled/paused time/height and 44px
Pause/Play, Return/X; Details
reuses the existing body. Clock invalidity/hard expiry/source-generation loss
automatically Returns with a reason, while offline alone can retain valid
capture. [Full experience](Orbital-Tracking#captured-orbital-view-508),
[canonical ownership](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#captured-orbital-camera-ownership-508)
and the [production receipt](Release-Operations#travel-aligned-earth-facing-view-549)
distinguish the contract from actual release evidence.

## Local map tools

With the **map canvas focused**, unmodified **F** opens the existing Find task
and focuses its current input without submitting or changing the view.
**C** performs the currently available Center action, including its normal
navigation effects. These keys do not override typing fields, browser Find,
modifiers, repeated/composing input or hidden/disabled actions.

Choose **Settings -> Appearance -> Flat** for the bounded local tools.
They require actual Mercator, a top-down camera within 0.5 degrees pitch and
the safe full-canvas local footprint, not Auto globe or a world/wide view.
Neither changes projection, Home or camera to make itself available.
The passive native bar is an **approximate horizontal scale at the canvas
center**, not uniform scale across the whole map, a corner measurement or
the traffic-query radius. It hides for unsupported, moving, invalid or
obscured states and uses the existing Metric/aviation-nautical preference.

**Settings -> Measure distance** starts a fresh session. Settings
temporarily yields to a small strip; the selected inspector stays mounted
but compact. Tap/click two points, or pan with the ordinary map keys and use
**Set at center** at the visible reticle. This is the actual canvas center,
not a padded camera center. Drag/pinch is not placement. **Done** restores
normal picking and the still-valid Settings origin, retaining the line and
distance; **Cancel** discards the draft. **Clear measurement** removes the
retained result. A newer task/full inspector wins over unfinished placement.

The readout is approximate surface distance in m/km or NM with at most three
significant digits; equal valid endpoints can be zero. The 200km pair limit
comes from twice the existing 100km local radius, not a global ruler promise.
Geometry is bounded to 128 total coordinates. Unsupported geometry clears
points; safe recovery never resurrects them. Transient style loading retains
points while unavailable. Theme/safe movement preserves them; navigation,
Show path/Return, HISTORY, map failure and unmount clear them.

An obscured center disables placement with reachable Cancel. Native fullscreen
Escape retains browser ownership. There is no bearing, route, ETA, traveled
path, clearance or navigation-safety claim, and no new provider request,
timer, storage or worker. See [bounds](Configuration#local-map-tool-bounds),
[measured acceptance](Local-Development-and-Testing#local-map-tools-and-squawk-acceptance-470-473)
and [runtime/update/rollback](Release-Operations#current-production-local-map-tools).

## Five-action mobile workspace

Phones use **Center, Layers, Find, In view, Settings**. Aircraft, Ships and
ORBITS switches move into Layers without changing their defaults or network
meaning. Desktop keeps its incumbent rail and default discovery.

Only one nonmodal task or full inspector is expanded. Opening a task retains
the selected identity, X and Details control above it. The same detail body
stays mounted but hidden/inert; it cannot retain hidden keyboard focus.
**Details** replaces the task, **Back** restores its query/scroll, and X
actually deselects rather than just hiding the card. Tasks do not navigate,
enable layers or change Home. The expanded body has one vertical scroller,
including results; primary controls and the credit toggle are at least 44px.

Native attribution starts compact once. Open it for the complete basemap,
data, depth and licensing notices; subsequent user opening is respected
through themes. It is not cookie consent. Default guidance is at most two
rendered lines, not silent clipping of names, errors or source caveats.
See [the measured phone contract](Design-and-Accessibility#responsive-behavior).

<a id="scoped-find-not-a-single-global-search"></a>

## One Find, explicit online Search

Desktop **More -> Find**, phone **Find**, map-focused **F**, **Find ships** and
Settings's **Find objects or places** open one retained input. Enter a name,
identifier, callsign, place or coordinates; there is no object-class,
method or In view/Outside view picker.

Typing searches received objects, cached ship metadata and loaded catalogs
locally. **Search** explicitly uses compatible existing online sources and
demands both pinned static catalogs once. It never enables ORBITS, fetches
every ship's position, reverse-geocodes cities or changes map filters.
Submitted non-coordinate text goes to Photon in its URL, as disclosed beside
the input; object lookup itself uses fixed POST bodies. Strict decimal
coordinates stay local and work offline.

| Source | What Find uses | Important boundary |
| --- | --- | --- |
| Aircraft | Received observations; compatible exact ICAO24, registration or callsign on Search | Partial ADSB.lol receiver coverage, not an aircraft-name directory |
| Ships | Received observations, cached identities and explicit name/MMSI Search | Live filters stay separate; name prefixes need two characters, at most 50 source results; exact nine-digit MMSI supported |
| Satellites / orbits | Complete accepted loaded curated catalog and 512-record Starlink sample | A local draft is available before explicit Enable ORBITS; results require an accepted loaded catalog, not a whole-constellation or direct CelesTrak search |
| Airports/ports | Complete fulfilled catalogs, demanded by explicit Search | Markers stay off; Go opens existing static details, not a live observation |
| Places/coordinates | Strict local coordinates or explicit Photon Search | Photon supplies places, not traffic identities; submitted text appears in its URL |

Mixed exact identities are deduplicated without combining clocks or sources.
At most20 rows render per page, with honest totals, source caps and independent
errors. Exact matches rank before prefixes. Flags/text show bundled **MMSI
flag state** or **ICAO24 allocation**, not physical location or inferred
ownership. Airport/place city/country comes only from its source; ship identity
search supplies neither locality nor a timed position.

Rows show identity, action and a short source/age label, without expandable
metadata paragraphs. The flag's accessible name/native tooltip identifies its
country and allocation basis. Precise original/retrieval clocks remain in
native provenance tooltips and report/model time attributes; **Sources**
retains complete credits and a link to shared coverage, privacy and optional exact-method
text such as `callsign:`, `reg:`, `icao24:` or `mmsi:`. Six hex characters
otherwise mean ICAO24, a hyphen/N-number registration, and another compatible
short identifier callsign. This does not promise perfect automatic inference.
Map display filters remain under **Layers -> Map filters**; a hidden received
result has a disabled View and a reason rather than changing your preferences.

Enter a satellite name, NORAD number or COSPAR identifier; **25544** finds
ISS when its accepted catalog is available. The local input remains present
and keeps the draft during explicit loading. Not loaded, loading and
unavailable are not zero matches. Typing never fetches a catalog or enables a
layer; **Enable ORBITS** is explicit in Layers or **Sources**.
There is no arbitrary-satellite directory,
fuzzy alias lookup or full Starlink-constellation promise.

**Go to satellite** actually moves the map to its qualified current modeled
point and opens exact-owner existing details. On phones, **Back** restores
Find/query/focus; **X** deselects. This is not **View from here**, continuous
follow or optical visibility. Go stays disabled with a reason if elements are
older than14 days, future-dated, modeling is paused or a safe current point is
absent. A fresh catalog retrieval is not a fresh element epoch. Loaded catalog
but ORBITS off still offers explicit **Enable ORBITS**. The demonstrated
[COSMOS2619 source-data dependency](https://github.com/vasilyevstan/LiveTrafficStan/issues/545)
does not justify guessing a position or loosening safeguards.

Received ships/aircraft retain normal **View** selection/details. Remote ship
search first returns identities, never navigable untimed REST geometry.
Choose a row's **Locate** for a separate explicit newest-report request over
the last 24 hours. A qualified report moves the ordinary map once, at useful
local framing, and shows its actual position time and credits. The query,
list and focused action remain; this does not create a live marker or details.
Cached metadata stays identity-only until an explicit Locate succeeds.
Qualified aircraft **Locate** means **Go to last report** in its accessible
name, not guaranteed current reception.

Explicit named **Search** shares the existing pinned airport/port asset/cache
with Layers and, for airports, weather. No marker switch is changed or saved.
Choosing a result navigates and opens its existing facts even with every
catalog marker off; there is no selected-only pin. On phones, **Back**
restores the Find query/task and **X** deselects. Layer-off map selections
still clear normally. Home and provider controllers are not replaced, and
airport boards/weather keep their separate explicit controls.

Editing/Clear cancels pending object/place work immediately; closing, hidden,
offline, HISTORY/captured view and unmount fence late work without resetting
cooldowns/Retry-After. Completed place data survives a simple pause, but existing
committed navigation still cancels transient place results.

To search a board, open an airport's details from its marker or Find, then
explicitly **Load board**. **Search loaded flights** finds reported flight
numbers or airport names/codes: origins in Arrivals, destinations in
Departures. Matching ignores case and whitespace. Clear restores all loaded
rows and returns input focus; direction totals remain the original loaded
totals. Typing, Clear and direction switching make no additional requests or
quota charges. **No matching loaded flights** describes this loaded snapshot,
not cancellation or a nonexistent flight. The query is local to this airport
board; the existing source/window/expiry and explicit Reload rules still apply.

Typing local/remote drafts does not make a lookup request. Explicit
**Outside this view** submission uses a fixed same-origin POST. No automatic
fallback, typeahead, account, paid source, scraping, persistent query or
location bias. A failed lookup leaves coordinate navigation and live sources
usable. In view -> Ships remains a 20-ship ranking; its Find action opens
discovery rather than relaxing filters or pretending the shortlist is global.

Open Waters identity REST geometry is discarded: `seen` is metadata time,
not a verified position clock. **Locate** uses one exact ordinary ship MMSI
and a separate original-clock report. No reports in 24 hours, source errors,
timeouts and rate limits are distinct and leave the camera/context unchanged.
Newer movement, navigation, selection, HISTORY, a changed draft/scope/class,
closing Find, offline or hidden state cancels obsolete work. An older
geolocation callback cannot steal the reserved camera intent.
If the view cannot frame the point safely, enlarge it or close a menu;
selection and trails are kept rather than cleared before discovering that
limit. Absolute latitude above 85 degrees is a local map-framing limit,
not a claim about source coverage. Free exact IMO lookup is unavailable.
Qualified aircraft coordinates retain original `now - seen_pos*1000`;
**Go to last report** is explicit and never creates a live marker, selection,
trail, freshness or history record. Ordinary reception must independently
establish a live object. Static and modeled coordinates remain labelled.
See [source/privacy limits](Data-Providers-Licensing-and-Attribution#explicit-outside-view-lookup)
and [lookup bounds](Configuration#scoped-discovery-and-explicit-lookup).

## Native workspace fullscreen

Choose **Settings -> Enter fullscreen** to give the existing map
workspace to the browser's standard Fullscreen API. Map, controls, inspectors,
HISTORY, captured paths and attribution remain together. While this app-shell
actually owns fullscreen, a 44px **Exit fullscreen** companion appears beside
Reset north, outside the menus. It remains reachable with panels or a
historical inspector open; no seventh mobile dock slot is added.

The browser's own exits remain authoritative. Existing inspector, disclosure,
search and hover Escape handlers defer while this exact workspace owns
fullscreen; outside fullscreen their ordinary dismissal behavior remains.
Entry preserves invocation focus through the committed Exit control; when
Exit disappears while focused, focus returns to a visible Settings summary
or the map without scrolling.

This is native-only and session-only: no CSS substitute, automatic entry/
reentry, install prompt, saved preference, orientation lock or new shortcut.
Unsupported or disallowed capability shows a disabled action and explanation;
rejected entry and failed exit have distinct local feedback. Capability,
not a user-agent rule, decides availability.

Fullscreen is not Home or navigation. It preserves raw camera, current view,
HISTORY and captured Return. Actual canvas resize still changes the normal
full-canvas footprint and may affect counts, eligibility or valid selection;
the 100km rule, provider cadence/backoff and orbital deadlines are unchanged.
See [configuration](Configuration#native-workspace-fullscreen) and
[actual delivery and limitations](Release-Operations#current-production-native-workspace-fullscreen-434).

## Reset north without returning Home

After rotation, the contextual N/needle beside Center is **Reset north**.
Click/tap, Enter or Space returns bearing to 0 without changing location,
zoom, tilt or projection. Center still returns to session Home.

The 44px action appears only more than 1 degree from reported settled north.
It sits above Center's existing mobile slot, not in a seventh dock slot.
With a historical inspector it occupies the otherwise hidden Center row.
North and Exit share companion clearance rather than consuming a row each;
HISTORY playback and Return to Live remain reachable. Keyboard focus returns to the map before
the button disappears; an open native credits popup keeps normal precedence.

HISTORY remains historical, and a captured path/its saved Return camera is
retained. Ordinary rectangular-footprint filtering can change counts or valid
selection after rotation. No location lookup, sensor, saved compass preference,
forced poll or new camera/provider scheduler.
See [the bounds](Configuration#compass--reset-north) and
[historical compass delivery](Release-Operations#current-production-contextual-reset-north-428).

## Modeled water depths

DEPTHS starts on. Use **More -> Layers -> DEPTHS** to hide or restore it;
explicit off is remembered without changing other preferences or adding a
seventh mobile dock slot. Ordinary zoom shows subdued water-only shading,
with sparse approximate metre labels automatically from zoom 10. Labels
depend on actual ocean features, source coverage and resolution; zooming
closer does not create finer survey detail.

The existing Sources/Layers copy identifies EMODnet/GEBCO, different shading
and numeric vintages, LAT or nominal MSL/coastal exceptions, and the
non-navigation limitation. This is model context, not live depth, tides,
soundings, safe routing or clearance. It remains distinct from recorded
observations in HISTORY.

Toggling/theming does not move the camera, mutate Home, select an object or
restart live/orbital providers. Depths has an independent error status.
Anonymous default-on tile/value requests reveal the viewed map area; they
do not carry credentials/referrer or add coordinate/history persistence.
See [source rights and caveats](Data-Providers-Licensing-and-Attribution#modeled-water-depth-sources).

## Closing object details

Aircraft, ship, orbital, port, airport and weather inspectors have a top-right
X rather than a visible Close word. Its labelled 44px target is attached to
the compact fixed header corner and remains visible while the full-width
body's single scroller moves. Clearance belongs only to the header, not a
wasted full-height gutter. Show path sits beside the aircraft/ship identity.
Click/touch closes it without moving the map, using the existing visible
origin-row/More/Settings focus fallback. Unhandled Escape does the same
outside workspace fullscreen; while fullscreen it is left to the browser.
Settings and In view remain separate disclosures.

## Show path and returning locally

Live aircraft and ships offer **Show path**, opening an explicitly captured,
not-live overview with observed versus estimated sections and two phase colors.
It fits once north-up (bearing 0); unsupported geometry is explained and
still turns north-up without forcing center, zoom or projection.
Hide/X clears without moving, Return restores the saved local camera rather
than Home, including its prior bearing, and manual movement never triggers
another fit. Resize can crop
the path: that is not permission for an unsolicited refit. Use Return then a
new explicit capture when a different framing is wanted.
The ordinary 100 km live-traffic cutoff still applies independently of the
snapshot. See [aircraft/ship journeys](Aircraft-Plausible-Routes#captured-aircraft-and-ship-journeys)
for partial coverage, coded ports and the non-navigation limitation.

## Viewport traffic model

The settled visible MapLibre canvas is the traffic footprint:

- pan, zoom, rotation, pitch, and resize settle after 350 ms;
- the full canvas, including the area under floating controls, is assessed;
- providers receive a conservative enclosing circle;
- normalized results are filtered to the actual unwrapped viewport polygon;
- safe views requiring at most 100 km are eligible;
- wider or unsafe views hide live traffic/trails and pause providers;
- initial load and **Center** frame session Home as a 30 km local view without
  changing the provider contract.

At exactly 100 km, ADSB.lol's integer transport unit requires 54 NM
(100.008 km). Eligibility and live display remain bounded to 100 km and the exact
polygon.

When a retained share or local state opens in HISTORY, an over-wide camera, or
excessive tilt, **Resume live** exits HISTORY and fits the existing 30 km Home
bounds through the normal navigation path. It does not clamp an unsafe view,
create a scheduler, reconnect MQTT, or reset aircraft cadence/Retry-After.

## In view

Open **In view** below Settings in the desktop rail or directly in the
five-action phone dock. It starts collapsed and is an exclusive peer of
other tasks/full details, with one outer scroll owner and no
nested result scrolling. Close restores the actual desktop or mobile trigger; Escape does the same
outside workspace fullscreen. Changed targets are at least 44 px in both dimensions; the narrow
315x517 selected/task layout retains a hit-tested 120x120 map region.

Aircraft and Orbits categories use local search and 20-row pages. Aircraft
totals count current filtered individuals, not clusters, HISTORY records or
last-local samples. Orbital totals count exact-NORAD modeled positions in the
safe current footprint, with shown/total, partial-source and unavailable-geometry
qualifications. They do not count future passes or claim the whole constellation.
Selected outside-view/filter context remains separate.

**Ships** is a shortlist, not another complete vessel list. Choose **Longest**
or **Deepest draught** for up to 20 current filtered observations, with both
reported measurements on each row. Full in-view, rankable and listed counts
remain distinct. Unknown measurements are excluded from the ranking requiring
them, not guessed as zero. Reported draught is not water depth. Use
**Find** (desktop More -> Find) for ship search and filters; ranking leaves the map
population unchanged. A selected ship outside the shortlist stays separate.

Opening, search, ranking and paging do not fetch or move the camera. Row selection
uses normal highlights/details and may perform its established selected-object
lookups. Detail close restores the row or an existing visible fallback after
expiry; a focused ship leaving the shortlist returns to the ranking control. The
existing Find action opens the appropriate class. ORBITS remains opt-in and
includes the bounded Starlink sample without a second switch.

## Smoother zoom-out with a last-local sample

Zooming out from a recent eligible view can retain a small **Last local
sample** while live updates remain paused. At most twelve aircraft and twelve
ships are selected deterministically, separated by at least 64 CSS pixels
within each kind, at their real observed positions rather than cluster
centroids. Each source retains its own last eligible area. In the 100–250 km
band, live aircraft coexist with last-reported ships. Dots remain on a
representable map until the observation expires (at most two minutes).

Click or tap a dot to open its timestamped last report without moving the map.
If the existing marine connection delivers a new position in the last area,
the ship moves; paused aircraft are not extrapolated. This is **not wider
live coverage**. It makes no additional requests and does not enter live
counts/search, enrichment, trails or history. Ordinary live markers retain
their saved clustering preference.

An initial wide view has no inherited sample. Committed navigation clears its
footprint; HISTORY and offline mode hide it. Returning from History does not
reset observation age or turn playback records into live context. ORBITS
remains opt-in and only draws actual modeled positions; the app does not
invent a nearby satellite to fill an empty area.

See [Release Operations](Release-Operations) and
[#370](https://github.com/vasilyevstan/LiveTrafficStan/issues/370) for delivery
and the distinction between fixture and real-provider evidence.

## Smooth automatic globe and Flat

Map zoom drives MapLibre's native continuous projection: spherical through
zoom 11, interpolated between 11 and 12, and flat at 12 or above. The same
canvas, camera and provider controllers remain. There is no second renderer,
custom animation loop, terrain/cloud layer or 3-D orbital altitude.

**Settings -> Appearance -> AUTO GLOBE / FLAT** is separate from the
Auto/Light/Dark theme. Auto globe is the default for new and older saved
preferences; Flat remains a persistent alternative. Explicit share links
allow `projection=auto|flat`; older links inherit the saved/default choice.
Coordinates and Home are not saved. Native negative polar globe cameras can
be shared; explicitly choosing Flat may apply Mercator's own constraints.

Public surface round trips and pole bounds reject sky, visible limbs and
included poles. The separate one-pixel safety guard does not enlarge the
actual display polygon or weaken the 100 km traffic contract. Enabled orbital
ground subpoints and tracks can remain visible while unsafe map/crossing
counts are unavailable. A marker behind Earth is not selectable through it.

Theme, custom-style and fallback changes reapply projection before native
camera migration. Initial shared cameras wait for that initialization, but
cannot override newer manual navigation. The release and actual browser
evidence are in [Release Operations](Release-Operations).

## Browser magnification is not map zoom

Native page pinch can shrink the visible viewport and pan its left/top
offsets without resizing the layout viewport or map. The floating interface
and native credits follow all four measurements and use the visible size
for responsive layout. Text stays enlarged; full-canvas traffic eligibility
is unchanged.

Closed compact header/dock surfaces ignore page-pinch/Ctrl-wheel to reduce
accidental magnification. Intentional Ctrl-wheel there is indistinguishable
and is ignored too. Browser keyboard/menu zoom, magnification in open
information/settings panels, ordinary scrolling and normal map gestures
remain available.

If an older shell leaves controls offscreen, use Cmd+0 on macOS or Ctrl+0
on Windows/Linux, then **Refresh app**. Do not clear preferences, permissions
or private history. Reload alone can retain the browser's magnification.

## Home, coordinates, and named search

Session Home begins at configured Tallinn unless one rounded browser-location
lookup succeeds.

- Permission is checked without prompting.
- Granted permission uses `getCurrentPosition`; `watchPosition` is never used.
- Acquisition is bounded to 20 seconds with explicit retry.
- Coordinates are rounded to three decimals and remain session-only.
- Explicit coordinate or search navigation wins over late location callbacks.

**Center** is directly visible in the desktop right rail and mobile bottom
dock, outside menus. It returns to the current session Home without acquiring
another position. Browser permission already granted at startup, or changed
to granted while open, authorizes one lookup; permission is origin-specific.
Prompt/denied keep the configured fallback, with **Settings -> Use location**
for explicit permission/retry. Permission granted does not guarantee that the
operating system can supply a position before timeout.

Manual movement, Center and explicit navigation prevent an older location
result from stealing the view; that result can still update Home silently.
There is no continuous tracking, app-specific permission preference or saved
Home coordinate.

The location field accepts decimal `latitude, longitude` values or an
explicitly submitted place query:

- coordinate entry is validated locally and does not call Photon;
- malformed numeric-only attempts such as `59..450, 24.760` or
  `59.450, ++24.760` show a local error without changing the view or calling
  Photon; correct the input rather than waiting for the geocoder;
- named search sends the submitted text to Photon;
- obsolete requests are canceled and late results cannot move the map;
- results are keyboard reachable and Escape restores focus;
- search failure leaves the current map and coordinate entry usable;
- selecting a result does not replace session Home.

Valid signed decimals and rounding remain supported. Names with commas or
numbers, including `Paris, 75000` and `5th Avenue, New York`, remain named
queries rather than coordinate errors.

## Auto, Light, and Dark

Open **Settings -> Appearance** for Auto/Light/Dark and Trails.
Light uses white panels and Dark uses slate panels, with readable text,
consistent borders/cards, and solid three-pixel keyboard focus rings.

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

The default maps now receive atlas paint: blue water, visible forest/parks,
warm roads and readable building/harbour footprints. This uses existing vector
geometry and leaves marker artwork, labels/placement, attribution, controls,
camera and provider timing intact. Wood is available from zoom 5. Custom and
offline styles keep their original paint; the separate projection still
applies. Deliberately sharing a stock URL between
themes resets its original paint when leaving the atlas-owning theme through
the existing generation-fenced loader. No imagery, terrain, 3D geometry or
globe projection was added by that atlas pass; #163 supplies projection separately.

## Traffic visual grammar

V1.6.0 separates identity, altitude, motion, and selection without surrounding
ordinary traffic in large state circles:

- four aircraft silhouettes communicate bounded provider-reported aircraft
  families;
- five theme-aware aircraft colors communicate low, medium, high, cruise, or
  unknown altitude;
- nine existing vessel render classes use distinct map-scale silhouettes:
  generic, cargo, tanker, passenger, fishing, exact AIS type-52 tug/service,
  sailing, pleasure, and high-speed, all in a maritime-blue palette;
- a small red dot appears only when the provider reports a finite
  non-negative speed below one knot (`1.852 km/h`);
- unknown, invalid, or negative speed is never labelled stopped;
- the selected-object halo is neutral rather than another motion/altitude
  signal.

Pointed bows, recognizable decks, containers/tanks, wheelhouses, sails,
outriggers and twin hulls now distinguish the nine classes. Structural tests
and actual Light/Dark MapLibre evidence at roughly 20/28/39 CSS-pixel lengths
replace artificial outline-difference thresholds. These are source-truthful
category symbols, not exact hull depictions. The duplicate Traffic legend
remains intentionally absent.

Cargo/container, passenger, tanker, and tug add nautical line art while keeping
recognizable pointed hulls.
All nine artwork contours are normalized to a common 56-source-pixel
longitudinal span before marker scale is applied. Valid AIS dimensions use
`clamp(0.8 + (lengthMeters - 20) / 260, 0.8, 1.6)`; missing or invalid length
uses the neutral 40 m fallback. Equal reported lengths therefore retain equal
visible ship length across different silhouettes.

[Current actual-scale ship galleries](https://github.com/vasilyevstan/LiveTrafficStan/pull/332#issuecomment-5999874960)
show both themes. Gallery positions are fixtures, not live reception evidence.

On fine pointers, hover shows a small summary from normalized data already in
memory. Aircraft use callsign, provider-reported type, and
registration/ICAO24 fallback. Vessels use name, MMSI-derived flag when known,
and **AIS destination** rather than claiming a complete route. Immediate hover
starts no route, metadata, traffic-provider, reconnect, or polling work. The
only request-bounded exceptions after a 500 ms fine-pointer dwell are one
exact-ICAO24 aircraft-photo lookup or a vessel's bundled IMO image / bounded
Open Waters IMO/MMSI lookup. Selected details also start one automatic attempt.
All provider strings enter the DOM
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
when known length is at least 8 m and existing filters allow them. Any reported
speed includes stopped and unknown-speed yachts; explicit moving/stopped/
unknown choices remain restrictive. Positions become stale after two minutes
and expire after ten, with invalid/future reports excluded. AISStream and Open
Waters supplement Digitraffic's regional Class A reception with best-effort
Class B coverage. Missing type or dimensions never relax the yacht rule.

Compact country badges reuse the existing ordinary-MMSI allocation and bundled
licensed pixels. Flags stay 14x11 CSS px and screen-aligned through heading,
bearing, pitch and themes, outside the rotating hull; the separate stopped
dot, stale opacity and selected halo remain. Unknown/special/excluded MMSIs
and mixed-country clusters have no flag. Hull picking and the same source,
visibility and theme-restoration paths are unchanged. The flag is allocation
context, not independent current-registry verification.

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

Traffic and traffic-cluster exact hits come first. Orbital points come next;
weather, airport, and port context follows in deterministic order. A completed
single-touch traffic miss may use an 8 CSS-pixel box only when exactly one
currently eligible application ID remains. Rank-hidden orbital objects are
not eligible for picking.

Selecting an eligible aircraft or vessel preserves its marker icon, scale,
heading, selected halo, stale state, identity, details, and observed trail
through repeated incremental source updates. Selection and ordinary refreshes
do not change latitude, longitude, zoom, bearing, pitch, theme, provider
scheduling, or connections. Explicit Close, committed navigation, mutually
exclusive context selection, layer/filter exclusion, and true removal still
clear selection intentionally.

The current layout preserves desktop defaults and uses the phone workspace above:

- a compact floating card keeps provider status visible without a top bar;
- the same Places search/results/privacy model is in desktop Settings or mobile Find;
- the incumbent desktop rail remains; the normal 58px phone dock has five tasks;
- desktop panels open inward to the left, opposite the selected inspector;
- Settings groups Auto/Light/Dark and Trails under **Appearance**;
- secondary controls live under native **More** disclosures with shared
  ownership, so opening one closes the other;
- Operations More separates Layers, Find, Context, Orbits, and Sources into
  session-only views without remounting controlled content; Orbits itself has
  Nearby and Catalog views without another disclosure;
- those five task controls use the application's ordinary button, active,
  hover, disabled, and focus-visible styles rather than browser defaults, stay
  non-sticky, and keep complete labels at desktop and 390 px widths;
- Starlink context is metric-first: modeled, in-map/shown, and next-pass
  values precede compact provider, retrieval, sample, SGP4, not-live, and
  not-optical caveats;
- active HISTORY playback and one urgent recovery action remain outside closed
  disclosures;
- typed search state survives disclosure switching.

The collapsed 76 px desktop rail and mobile dock need no internal scrolling.
The selected/task phone union is accepted at <=65% of the normal visual viewport,
with at least 160px useful body on the two short-phone baselines. The open body is
the only vertical scroll owner; result lists, including unbounded
`.orbital-results` and 20-row Catalog pages, expand inside it instead of
creating nested scroll areas. The task selector scrolls away so the final
result remains topmost and actionable. A real map strip remains unobscured for
touch drag while controls and attribution stay reachable.

Live selected details compact while a task is open; Details/Back restores intent.
HISTORY playback has its own bottom area. A selected historical detail sheet
temporarily replaces the tool rail without resetting its state; closing the
sheet restores the rail, while playback and Return to Live remain reachable.
Provider details in the compact header can be opened on mobile or desktop;
Escape closes it and returns focus to its summary.

#300's [actual production evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/300#issuecomment-5974937301)
includes ordinary retained-cache navigation, both themes, 315x517 selected
rows and the shortened visual viewport. It retains service-worker control,
the predecessor cache and pending app-update notice. That observed tab began
layers-off with zero catalog requests until enable; remembered enabled layers
remain a supported preference. Physical Safari/iOS/Android is not claimed.

Selected details derive country/allocation locally from the existing ICAO24 or
ordinary MMSI. The lookup is bundled and creates no request, cache, loading
state, or history field. Vessel details show reported speed in both km/h and
knots; the underlying normalized value remains metric.

When a selected live vessel reports one of the eight reviewed checksum-valid
IMOs, its historical reference photo appears directly below the ship heading.
The image remains inside the bounded details panel, uses responsive dimensions,
and keeps source and license links reachable on 390x844 and 390x568 layouts.
The same image may appear in a compact stable fine-pointer tooltip. Other
valid reported IMO/MMSI identities may use Open Waters' licensed Commons
lookup, with an explicit provider-match/reassignment caveat. No name or sister
ship is substituted; missing usable identity, HISTORY, search-only, marker-only
and sub-dwell interactions start no lookup. Touch selection is supported.

## Modeled orbital layer

ORBITS is a default-off primary Operations toggle beside **AIRCRAFT** and
**SHIPS**. Its Nearby/Catalog views and attribution remain under
**Operations -> More -> Orbits**. It keeps catalog, modeled positions,
selection, status, crossing results, and predicted track outside live traffic.

When enabled, the collapsed Operations panel keeps a compact summary visible.
A world tier can report **ORBITS · 192 SHOWN · 0 PASSES ≤90M** while a local
state separately reports matching shown, in-map, pass, hidden, unavailable,
and selected-exception counts. A compatible map whose latest prediction is
pending reports **PASSES UPDATING**, not zero. **VIEW** opens the existing
disclosure and focuses the first relevant modeled-object result, or the
already-visible ORBITS toggle when no result exists, without fetching again,
selecting automatically, or moving the camera.

The floating card mirrors the compact summary within Provider details; the
redundant brand subtitle is hidden in the minimal layout. Traffic
health remains aircraft/marine-only. The duplicate visual clause is excluded
from the status panel's ARIA live announcement. Mobile retains both the
primary orbital summary and the accessible Provider details disclosure.
Only the duplicate compact orbital summary is omitted while the detailed
Orbits view is open.

All safe current positions remain in one persistent application-owned GeoJSON
source. Exact type/source-group filters, raw settled zoom, and selection are
local layer-filter/selectable-ID policy:

- raw zoom below 2: at most 192 matching safe positions;
- raw zoom 2 through below 4: at most 384;
- raw zoom 4 and above: every matching safe position through 512;
- one exact safe selection outside the tier or filters: a textual selected
  exception while map display is available.

The rounded camera remains only for sharing/privacy. Before a settled raw zoom
exists, map display and SHOWN counts are unavailable. Stable schema-2
`displayOrder` is the only tier rank.

Nearby distinguishes current matching objects in the valid viewport from the
first predicted sub-satellite ground-track crossing in the next 90 minutes. A
selected object receives one bounded 15-minute track. Current
catalog/modeled/footprint/shown counts come from one position revision and do
not wait for prediction. Only the future-crossing count depends on prediction
readiness.

Catalog searches the complete validated snapshot by normalized name, canonical
NORAD ID, or international designator. Exact type and source-group filters,
deterministic exact/prefix/substring ranking, 20-row paging, truthful ranges,
and Previous/Next remain local. Text query changes only the list; type/group
filters also change local map eligibility and one coalesced prediction.
Positionless records remain searchable as **Position unavailable**; an empty
designator renders **Designator unavailable**. Selection never moves the
camera.

Selected Hubble NORAD `20580` and ISS NORAD `25544` details can additionally
show a short reviewed NASA-sourced purpose, one validated same-origin NASA
photograph, exact source, credit, usage policy, and no-endorsement caveat.
Matching requires the current name, international designator, and SATCAT type
as well as NORAD ID. Terra, Aqua, Midori II, ALOS-2, Hitomi, XRISM and ACS3
also have exact NASA/JAXA-supported descriptions, without substitute images.
COSMOS 1953 / NORAD `19210` has separately labeled Wikidata CC0 community
launch/class/vehicle facts with an exact revision and historical/not-current
operation caveat. Nearby rows and hover preserve that label. Details expose
an explicit N2YO reference without a request or embedded page.
Unreviewed objects stay explicit; Starlink's separately sourced constellation
context is not a verified individual mission/status. Purpose and imagery never change modeled coordinates,
crossings, selected track, catalog freshness, provider state, or camera.
The same exact reviewed identities receive larger `HUBBLE` and `ISS` labels in
the existing orbital symbol layer when the active style exposes a usable font.

![Production orbital map labels and compact counts](https://github.com/user-attachments/assets/7856dd36-aca9-4d25-981f-5d75bdfea302)

The historical pre-globe orbital release used this whole-world share link:

<https://livetrafficstan.syntal.workers.dev/?release=bba0bf4f#v=1&lat=0&lon=0&zoom=0&bearing=0&pitch=0&orbits=1>

On the current application, older links inherit the saved/default projection.
For explicit complete Flat-world behavior, use:

<https://trackstan.xyz/#v=1&lat=0&lon=0&zoom=0&bearing=0&pitch=0&projection=flat&orbits=1>

Aircraft and ships still obey the unchanged 100 km traffic query limit.
Zooming out can therefore show **Aircraft and ships paused** while orbital
objects remain modeled. Invalid or world-spanning local geometry suppresses
crossing calculation without hiding otherwise valid current orbital points.

Traffic and traffic clusters keep click/touch priority. Orbital selection does
not move the camera. Theme changes restore complete orbital source data, shown
filters, four type images, visibility, selection/highlight, and track without
fetching or rebuilding the map. Settled camera movement, resize, and ordinary
propagation ticks retain selection; hiding ORBITS, HISTORY, committed
navigation, expiry, or another mutually exclusive selection clears it.

Smooth globe #163 now uses native interpolation on that same MapLibre
instance. Flat preserves the earlier whole-world behavior; an unsafe globe
footprint is not relabeled as a whole-world crossing query.

The released 30 km fit was measured exactly on desktop and 390x568 mobile:
initial load and Center after manual movement had zero zoom delta from
MapLibre's 30 km `cameraForBounds` result, differed from the former 20 km fit
by `0.5849824063` zoom levels, and kept the full canvas below the unchanged
100 km eligibility boundary.

![Production 30 km Home framing](https://github.com/user-attachments/assets/be5394ed-daa5-4495-b6b4-1030e831f7e2)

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
