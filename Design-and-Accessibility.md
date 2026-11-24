# Design and Accessibility

## Map credits in Sources (#743)

Native basemap attribution starts collapsed at every viewport size, including
when source metadata arrives late. Theme changes and resize preserve that
closed state; explicit user open/closed choices are retained. Opening it shows
one naturally sized line of OpenFreeMap, OpenMapTiles and OpenStreetMap credit,
not a duplicate provider banner. Full provider and basemap credits remain in
Sources and existing detail/status disclosures.

Production Chrome checks at 320x640 and 390x844 measured an unclipped
280x17.6875 px line; 853x640 and 1280x840 measured 237.171875x11.6875 px.
Both themes, native touch/mouse/keyboard interaction and one persistent map
canvas passed. See the [production receipt](Release-Operations#compact-map-credits-2026-11-24).

## Compact, viewport-scoped map credits (#705)

Historical, superseded by #743 above. This earlier release capped expanded
credits at 40% of the visual viewport and used 0.72rem mobile text. One
`Trains:` item named feeds covering the settled view while TRAINS was on
outside HISTORY and captured views. The current release instead keeps those
credits in Sources/details and only native basemap credit in the map control.

Production Tallinn measurements at 390x844 went from 222 px (26%) to 82 px
(10%); at 844x390, from 180 px (46%) to 82 px (21%). The
[release evidence](Release-Operations#train-credits-and-orbital-reference-v3-2026-11-14)
records the remaining sizes and overflow cases.

## Content-sized traffic panels (#641/#649)

In view and selected live-traffic panels spend space on current content rather
than a generic large menu rectangle. Normal counts live in the tabs; search is
absent for five or fewer results unless a query is active; ordinary healthy
count narration is omitted; exceptional provider/coverage state remains
explicit. Explore orbits appears only in the Orbits context. Settings keeps its
independent reading size and behavior.

Ordinary live phone selection opens expanded on the first click. Captured views
start compact with Details/X because their retained snapshot actions and
disabled reasons must not become active over hidden content. Expanded mobile
traffic details put icon-only Show path and View from here in the same utility
row as Save, Share and the accessible 44px Close. The body remains the only
reading scroller. Desktop uses the same compact identity/action vocabulary.

Widths and reading heights are bounded from the actual visual workspace.
Short landscape and Tesla-like wide layouts therefore keep 44x44 targets and
useful map space without relying on pointer-capability reporting or inheriting
blank mouse-desktop height. Production at 739x1047 measured a 400x306
inspector, 15.8% of the viewport, with all five utility controls, no second
click, one body scroller, no horizontal overflow and one MapLibre canvas. The
568x320 In view surface measured 272x132 with 44px tabs. These Chrome
measurements validate responsive geometry and interaction, not every physical
vehicle browser.

The later physical Tesla report showed that vehicle browsers do not reliably
advertise a coarse pointer. #649 therefore keeps the phone contract unchanged
and gives every nonmobile traffic inspector above the 760 px cutoff an adaptive
340-380 px width and 320-420 px height. Show path, View from here, Save, Share
and Close share the heading's top-right area instead of consuming a second row.
Primary aircraft/vessel facts precede optional route/photo enrichment in the
same body scroller. Production measures 364.8x420 (7.39% viewport area) at
1920x1080 with either fine- or coarse-pointer reporting, 340x331.2 (12.22%) at
1280x720 and 340x320 (17.71%) at 1024x600, with five 44x44 actions, no
horizontal overflow and one MapLibre canvas.

## Concise operation and captured sharing (#585/#587)

Menus remove redundant explanations rather than moving them into another
wall of hidden prose. Keep short instructions, errors, privacy/source/time
qualifiers and required attribution available; actual object facts and
mission descriptions remain. Default helpers fit at most two measured lines,
without shrinking text or clipping content.

Captured View from here reuses the Share arrow beside X and the existing body
feedback/Copy fallback, not another toolbar or scroller. Header layout reserves
44px actions without overlap and keeps useful short-phone reading space.
Theme/resize temporarily disable the same mounted Share owner instead of
losing its cached URL.

Geometry includes visible absolute children: the phone brand title can extend
beyond its parent's short rectangle. Include it in overlay union and drag
exclusion; a nominal free rectangle crossing that title is not accepted.
The bounded captured layouts pass separately from the ordinary wide-notice/
task/inspector gaps still tracked in #540/#554.

## Visual direction

The current minimal interface retains the familiar radar-inspired buttons:

- white Light and slate Dark semantic panels with restrained borders/shadows;
- cyan borders, focus, and active states;
- maritime-blue vessel hulls and four winged aircraft silhouettes;
- five theme-aware aircraft altitude colors instead of altitude rings;
- small red dots only for valid below-one-knot stopped/slow reports;
- a neutral selected-object halo that does not imply motion or altitude;
- explicit Auto, Light, and Dark controls;
- separate Auto globe/Flat controls inside Appearance, not another dock button;
- a compact floating status card, incumbent right desktop rail and a
  five-action phone dock: Center, Layers, Find, In view, Settings;
- desktop keeps its direct layer switches; mobile Layers groups those
  switches without changing defaults or network semantics;
- readable source attribution in every theme;
- unmistakable LIVE, HISTORY, OFFLINE, PAUSED, and fallback-map wording.

The silhouette vocabulary remains bounded. Shape communicates only normalized
provider category; altitude color uses explicit bands; motion uses the shared
one-knot threshold. Unknown values use generic or neutral presentation rather
than inference.

The nine vessel classes use pointed bows and nautical decks, containers,
tanks, wheelhouses, sails, outriggers and twin hulls. Actual Light/Dark
MapLibre galleries at roughly 20/28/39 CSS-pixel longitudinal spans prove
recognition; structural tests preserve the geometry contract. Arbitrary
pairwise outline thresholds no longer force unnatural silhouettes.
These remain source-truthful category symbols rather than exact hull
drawings. The duplicate Traffic legend
remains intentionally absent because shape, filters, tooltips, details, and
status already carry the semantics.

Ports, airports, weather, clusters, and live traffic are visually distinct.
Static points and weather never imitate live traffic markers.

Impeccable's installed context/distill/craft-floor guidance and detector
informed #300. Merely reducing the full-width bar in #291 did not meet the
user's preference, so this refinement restores a small floating card while
preserving the buttons. The later #578 refinement keeps search, mixed results
and source/privacy caveats together in one desktop/mobile Find model;
Settings opens that same retained input. It removes class/scope selectors,
uses plain identity rows with inline actions and one short source/age label,
and keeps registry-country hints distinct from physical locality. Per-row
disclosures, metadata paragraphs and duplicate country lines are removed
after the user's explicit rejection of the verbose result. Precise clocks
remain in native titles/time attributes; Sources retains full credits and a
limits link. Busy, errors and disabled reasons remain explicit. No application
dependency or new design framework was added.

The historical TrackStan rename retained the neutral radar symbol and 280x88 px
header. The subsequent primary Center action occupied one slot in the
existing dock rather than adding another toolbar: 62x52.8 px on desktop and
at least 51.8x56 px at the measured narrow widths. The mobile dock remains
70 px high at that milestone. #449 now uses a normally 58px five-action dock;
native Center activation still reuses session Home.

## Temporary local-tool ownership

Map-focused F/C reuse Find/Center instead of adding a permanent command rail.
The passive scale stays subordinate, noninteractive and themed, with an
explicit center-only meaning. It hides rather than covering an inspector,
task, ruler strip, HISTORY or required credits.

Measure distance is in existing Settings/View. Its temporary placement strip
has 44px actions, concise status, actual-center reticle and reachable Cancel,
not another dock slot or modal. The selected identity and same mounted body/
scroll survive temporary compaction; hidden content is inert. Done restores
only a still-valid owning Settings/focus origin, while a newer task wins.
Keyboard users can pan and Set at center; owned focus transfers to Done after
the second point. Normal picking and the exact previous double-click state
return after exit; native fullscreen Escape wins.

Deployed Light/Dark 1280x900 and 315x517 checks measured every action 44px
high and at least 75.14px wide, all 81 samples of a 120x120 free center square,
no horizontal overflow and a retained vector canvas. The local 844x390 and
actual 2x-page-scale cases deliberately report an obscured center and disable
placement while leaving Cancel usable; they do not claim clear space.
These are qualified Chrome/CDP checks, not physical-phone, OS-keyboard or
full accessibility certification.
See [usage](Map-Navigation-Location-and-Themes#local-map-tools) and
[complete limits/evidence](Local-Development-and-Testing#local-map-tools-and-squawk-acceptance-470-473).

## Native fullscreen with a reachable exit

The incumbent Operate interface stays intact. Entry is in Settings / View;
while native app-shell ownership is active, a four-corner Exit companion sits
beside North/Center rather than occupying another dock slot or inspector X.
Both actions have targets at least 44x44px and the existing themed stroke/
surface/focus treatment. The exit is outside disclosures and remains
reachable with More, Settings, In view, captured paths and HISTORY.

The current compact workspace shares its surface/dock geometry with North,
Exit and local error feedback; HISTORY keeps those companions reachable
without exposing other hidden actions or allocating a row per action.
A fullscreen-only short-desktop/landscape rule keeps rail
targets at least 44px; ordinary nonfullscreen layout is unchanged.
Browser-owned credits/exit overlays retain normal precedence.

Pending operations stay focusable but cannot duplicate a native command.
Focus is restored after React's ownership commit, not before Exit exists.
Failure feedback is local and concise; unsupported entry is genuinely
unavailable, never a CSS fullscreen substitute. Browser Escape is not
globally intercepted. See [navigation](Map-Navigation-Location-and-Themes#native-workspace-fullscreen)
and [measured evidence and qualifications](Local-Development-and-Testing#native-workspace-fullscreen-434).

## Contextual orientation

The contextual Reset north companion retains the incumbent N/needle,
themed surface/stroke and focus treatment, with a 44x44px target. It appears
beside Center on desktop, above its existing mobile slot and in the hidden
historical dock row. The inspector reserves that row while North OR native
Exit is present, once for both. The original #428 four-view receipt measured
17px clearance and 70px recovery under its then-current dock; those historical
measurements are not the new #449 geometry. No new dock slot, help paragraph or toolbar.
Native 250ms reset is immediate for reduced motion. Focus transfers to the
canvas only if the activated compass still owns it, before disappearance.
See [orientation behavior](Map-Navigation-Location-and-Themes#reset-north-without-returning-home).

## Atlas basemap

#304/#307 make the map itself more expressive without adding interface chrome.
Light uses warm paper, blue water, forest/park greens and warm streets/building
footprints. Dark uses deep-blue water, forest land and bronze urban detail.
Source geometry, labels/placement, road widths, boundary dashes, traffic
artwork and attribution remain unchanged. There is no new imagery, terrain,
geometric 3D building layer, or automatic tilt.

The same style installer rehydrates these roles only for the active theme's
exact default URL. Custom/fallback styles are preserved, including a full
same-URL reset when a stock URL is deliberately shared with the other theme.
The first water color failed the actual blue-vessel 3:1 contrast test and was
corrected, not waived. Paired real-vector screenshots and actual production
evidence supplement the paint tests. Installed Impeccable colorize/craft
guidance and its detector were used directly, without adding a framework.

## Globe interaction

Automatic projection uses native zoom interpolation rather than an abrupt
renderer swap. Existing camera actions retain reduced-motion behavior; no
custom animation loop is added. **AUTO GLOBE / FLAT** has its own accessible
group and pressed states, independently of theme.

At the historical #163 release, both projection buttons measured 40 px high at 390x568 and 315x517, with
147.5 px and 110 px widths respectively in the local accepted layouts.
Native keyboard/touch reached them in the existing single-scroll Settings
panel without horizontal overflow. The main dock and enlarged browser text
are unchanged. Production evidence is separate in
[Release Operations](Release-Operations).

## Responsive behavior

The #449 compact workspace applies at visible width <=760px or coarse-pointer
landscape <=1024x480. Normal five-action dock height is 58px with a 4px surface
gap; very narrow magnified layouts wrap without counter-scaling text.
One task or full inspector expands. A selected identity/X/Details strip stays
compact while a task is open; the same mounted hidden/inert body retains its
scroll and identity-bound enrichment. Details replaces the task, Back restores
it, and genuine X clears selection. Opening a task is not navigation.

| Real production, both themes | Selected/task union | Useful task body | Full details |
| --- | --- | --- | --- |
| 315x517 | 61.24% | 160px | 61.42% /162px |
| 390x568 | 57.23% | 175px | 57.40% /177px |

All measured tasks retain a hit-tested 120x120 map region, 44x44 primary targets,
one vertical body scroller, visible focus and no horizontal overflow. Native
attribution starts compact once, with full rights/caveats behind a 44px toggle;
user expansion survives themes. Normal selected/task union targets <=65%.
Keyboard-visible or intentionally expanded-credit states prioritize readable
content, focused input and reachable first/final results rather than forcing
that area bound. No silent truncation of facts, names or errors.
See [full local and production qualifications](Local-Development-and-Testing#mobile-workspace-and-scoped-search-449).
Emulation is not physical-phone, actual OS-keyboard or complete WCAG proof.

### Historical pre-#449 geometry

The following records the earlier #300 layout and measurements, not the
current selected/task geometry or five-action navigation:

Responsive measurements use the visible viewport, including page-pinch pan
offsets, rather than only the layout viewport. Header, dock, panels and native
credits stay anchored to it while the canvas and enlarged text retain their
normal scale. Compact gesture protection is limited to closed header/dock
surfaces; open readable panels and browser keyboard/menu zoom remain usable.

The card is 280x88 px at wide, intermediate and mobile sizes, with 16 px
desktop and 12 px mobile insets. Desktop has a 76 px right rail starting at
y=16, inward-opening panels and an opposite left inspector. Mobile keeps its
70 px bottom dock. At narrow widths:

- panels use small margins and available width;
- Find keeps one 44 px location input usable at intermediate and short
  mobile sizes; counts and Provider details stay visible in the floating card;
- the collapsed rail or dock requires no internal scrolling;
- only one native More disclosure opens at a time;
- the combined expanded stack is capped at 58% of the current visual viewport,
  including browser-chrome and keyboard changes that differ from the layout
  viewport;
- each open More body is its single vertical scroll owner, with a visible thin
  scrollbar, stable gutter, touch panning, and no nested result-list scroll;
- Operations More separates Layers, Find, Context, Orbits, and Sources into
  session-only views; Orbits has separate Nearby and Catalog views without a
  nested disclosure, and the selector scrolls away instead of covering the
  final result;
- an unobscured map strip remains available for real touch drag;
- 390x844 and 390x568 keep location, layers, search, filters, and source
  information reachable;
- selected live details use a reserved area below the floating card,
  separate from the bottom dock and playback area;
- selected-aircraft details put the compact plausible-route action directly
  below the heading, and a selection change resets that panel to the top;
- a matched selected-vessel photo sits directly below the ship heading and
  fits completely after native scrolling without horizontal overflow:
  240x160 inside a 200 px inspector at 390x844, and 150x100 inside 128 px at
  390x568. Credits and Close remain reachable without panning the map;
- a reviewed selected-orbital photo stays inside the same bounded details
  panel, with source and rights text reachable below it;
- there is no horizontal document overflow;
- MapLibre/provider attribution remains visible.

[Actual production evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/300#issuecomment-5974937301)
includes both themes, retained-cache navigation, a selected final orbital row
at 315x517, and a shortened visual viewport. Browser emulation is not physical
Safari/iOS/Android testing. Font-glyph PBF responses must not be counted as
vector-tile proof; verify actual rendered vector features and basemap content.

## Accessibility decisions

- Controls are native buttons, inputs, selects, and labelled fieldsets.
- Toggle and theme state uses `aria-pressed`.
- Provider state uses text as well as color.
- Loading, waiting, stale, empty, unavailable, and paused states have distinct
  wording.
- Search and context lists are keyboard reachable. Complete orbital Catalog
  results use truthful 20-row pages with Previous/Next and restored focus.
- Open More bodies are labelled focusable scroll regions; touch, wheel, Page
  Down, and Tab can reach every orbital result on the current page.
- Native More summaries support keyboard activation and remove closed
  descendants from the tab order.
- Search input and request state remain mounted while feedback/results are
  disclosed.
- Escape and Close restore focus to the originating control where practical.
- If a closing panel hides the origin, focus returns to its visible More
  summary.
- Detail panels have labelled headings and a top-right, icon-only X with an
  object-specific accessible label and a 44px target. It is corner-attached
  to the compact fixed identity/action header and remains visible throughout
  scrolling. Only the header reserves clearance; the body retains its full
  width and one scroller. Show path shares the identity row. Focused,
  unhandled Escape uses the same close callback and existing focus return.
- Menu text must earn its place through an action, decision, actual fact,
  meaningful condition or source/privacy/safety requirement. Omit toggle
  echoes, routine success narration and ordinary-behavior tutorials rather
  than shortening or relocating them. Necessary guidance stays short,
  including layer-off and ungranted-location states; names, current failures
  and required notices remain reachable without clipping. Verify computed AX
  descriptions with disclosures closed, not merely existing IDREFs.
- Vessel-photo images have descriptive alt text, and their source and license
  links remain ordinary keyboard-reachable links beside the image.
- Reviewed orbital images have object-specific alt text; purpose, source,
  **Photo: NASA**, policy, and no-endorsement wording remain semantic text and
  keyboard-reachable links. Unreviewed and failed states use explicit text
  rather than an empty or generic image.
- Route cooldown is conveyed with disabled-button state plus text and an
  absolute retry time; it never relies on color or starts an automatic retry.
- History controls expose text labels, a range input, play/pause, speed, source
  range, gap state, and one-action Return to Live outside the map canvas.
- Active HISTORY controls and one urgent actionable recovery notice remain
  reachable while both More disclosures are closed.
- Preference/share/install/update actions use ordinary reachable controls and
  never depend on color alone.
- Focus and contrast remain visible in every theme.
- The duplicate traffic legend is intentionally omitted; filters, status,
  tooltips, selected details, silhouettes, and non-color text retain the
  necessary semantics.
- Reduced motion disables pulsing status and animated cluster expansion.
- Missing values are omitted rather than replaced with misleading text.
- Positionless catalog objects say **Position unavailable** and empty source
  designators say **Designator unavailable**.
- Zoom-hidden, exact-filtered, selected-exception, and map-unavailable orbital
  state is expressed in text, not color. Without a settled raw zoom, details
  say map display is unavailable before any subset/exception claim.
- Wide views show explicit zoom/tilt guidance.
- Touch fallback never guesses among multiple objects.
- Fine-pointer hover is only a concise enhancement; click/touch details remain
  the complete accessible path.
- Immediate hover summaries are request-free and use safe text insertion for
  provider values; aircraft and exact-IMO vessel photos may appear only after
  the 500 ms fine-pointer dwell.
- Interactive photo popups do not steal focus when they open. Pointer and focus
  are tracked across the complete popup, and Escape dismisses the popup and
  returns focus to the map canvas.

## Semantic context beyond the canvas

MapLibre's canvas is less accessible than ordinary DOM content. V1.6.0 adds
semantic local aircraft/vessel discovery, airport context, weather results, and
detail panels outside the canvas. Country allocation, dual vessel-speed units,
exact-IMO vessel-photo identity/rights text, historical mode, and
update/offline status are also expressed in semantic DOM text. These controls
do not change provider cadence.

Small vessel country flags are decorative companions to that existing
accessible country text, not its replacement. They stay 14x11 CSS px,
screen-aligned and separate from the hull, stopped dot and selected halo.
Unknown or special-use MMSIs remain unflagged rather than displaying a guess.
Country artwork does not add another legend, control, focus target or request.

The production ORBITS layer follows the same rule. Nearby results, complete
Catalog search/filter/paging, and selected details expose name, NORAD ID,
international designator, exact catalog type, source groups, modeled
time/coordinates, element epoch, snapshot identity, crossing time, map
eligibility, and limitations outside the canvas. One-second modeled position
changes are not announced through an ARIA live region.

When enabled, a compact summary remains visible below its primary toggle
outside the closed More disclosure. It distinguishes catalog, accepted,
modeled, matching, in-footprint, shown-in-footprint, future-crossing, listed,
zoom-hidden, unavailable, and selected-exception state without impossible
phrases such as more SHOWN than MODELED or SHOWN with no settled map. The
user-activated **VIEW** button opens the disclosure and moves focus to the
first relevant row or the already-visible ORBITS toggle; no automatic focus
movement occurs as positions update. Details Close restores the originating
Catalog/Nearby row, Escape/collapse restores a visible owner, and selection
never moves the camera.

Deterministic responsive acceptance covers 1280x900, 390x844, 390x568,
315x517, and an 844 px layout with `visualViewport.height=517`. The orbital
list has no private height cap or overflow; the single outer Operations region
reaches an unobscured final page/row and attribution by touch, wheel,
Page Down, or sequential keyboard focus while retaining one canvas, one
worker, and one contiguous draggable map area. Production Chrome 154 repeated
the 390x844 and 390x568 checks with trusted touch and no horizontal overflow.
Physical iOS Safari and Android Chrome were unavailable, so Chrome
DPR/touch/visual-viewport emulation is not described as a physical-device
pass.

Selected Hubble and ISS details add compact purpose and image context without
creating a second disclosure or nested scroll owner. The image is bounded
inside the existing details panel: production measurements kept it near
159.98 px high at 390x844 and 87.98 px at 390x568 while the panel reached its
exact scroll maximum. A later fine-pointer tooltip can reuse only an
already-validated session Blob URL, so orbital hover remains request-free.
One-second modeled movement never re-announces or reloads the purpose/image
surface.

## Motion integrity

Unclustered interpolation improves readability but stops at the newest observed
position. Trails contain provider observations only. Clustering disables
per-frame interpolation because every `setData` would rebuild the spatial
index.
