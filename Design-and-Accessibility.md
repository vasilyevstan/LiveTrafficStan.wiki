# Design and Accessibility

## Visual direction

V1.6.0 retains the restrained radar-inspired interface:

- deep blue translucent semantic panels;
- cyan borders, focus, and active states;
- orange vessel hulls and four winged aircraft silhouettes;
- five theme-aware aircraft altitude colors instead of altitude rings;
- small red dots only for valid below-one-knot stopped/slow reports;
- a neutral selected-object halo that does not imply motion or altitude;
- explicit Auto, Light, and Dark controls;
- compact Operations and Location & Settings panels, with Center, Aircraft,
  Ships, and Orbits directly reachable and secondary controls behind More;
- readable source attribution in every theme;
- unmistakable LIVE, HISTORY, OFFLINE, PAUSED, and fallback-map wording.

The silhouette vocabulary remains bounded. Shape communicates only normalized
provider category; altitude color uses explicit bands; motion uses the shared
one-knot threshold. Unknown values use generic or neutral presentation rather
than inference.

Ports, airports, weather, clusters, and live traffic are visually distinct.
Static points and weather never imitate live traffic markers.

## Responsive behavior

On desktop, identity/status sits upper left, controls upper right, and selected
details lower left. At narrow widths:

- panels use small margins and available width;
- the desktop/medium brand panel and fixed controls retain a measured 16 px
  horizontal gap at 1024, 900, and 761 CSS pixels;
- the collapsed Operations and Location & Settings panels require no internal
  scrolling and each remains within 112 CSS px;
- only one native More disclosure opens at a time;
- the combined expanded stack is capped at 58% of the current visual viewport,
  including browser-chrome and keyboard changes that differ from the layout
  viewport;
- each open More body is its single vertical scroll owner, with a visible thin
  scrollbar, stable gutter, touch panning, and no nested result-list scroll;
- Operations More separates Layers, Find, Context, Orbits, and Sources into
  session-only views, and its selector scrolls away instead of covering the
  final result;
- an unobscured map strip remains available for real touch drag;
- 390x844 and 390x568 keep location, layers, search, filters, and source
  information reachable;
- selected details use a bounded bottom panel;
- selected-aircraft details put the compact plausible-route action directly
  below the heading, and a selection change resets that panel to the top;
- a matched selected-vessel photo sits directly below the ship heading and
  scales within the panel without horizontal overflow;
- a reviewed selected-orbital photo stays inside the same bounded details
  panel, with source and rights text reachable below it;
- there is no horizontal document overflow;
- MapLibre/provider attribution remains visible.

## Accessibility decisions

- Controls are native buttons, inputs, selects, and labelled fieldsets.
- Toggle and theme state uses `aria-pressed`.
- Provider state uses text as well as color.
- Loading, waiting, stale, empty, unavailable, and paused states have distinct
  wording.
- Search and bounded context lists are keyboard reachable.
- Open More bodies are labelled focusable scroll regions; touch, wheel, Page
  Down, and Tab can reach every bounded orbital result.
- Native More summaries support keyboard activation and remove closed
  descendants from the tab order.
- Search input and request state remain mounted while feedback/results are
  disclosed.
- Escape and Close restore focus to the originating control where practical.
- If a closing panel hides the origin, focus returns to its visible More
  summary.
- Detail panels have labelled headings and explicit Close buttons.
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

The production ORBITS layer follows the same rule. A bounded keyboard-accessible
result list and selected details expose name, NORAD ID, exact catalog type,
modeled time/coordinates, element epoch, snapshot identity, crossing time, and
limitations outside the canvas. One-second modeled position changes are not
announced through an ARIA live region. When enabled, a compact summary remains
visible below its primary toggle outside the closed More disclosure, including
truthful zero-in-view and next-pass counts. The user-activated **VIEW** button
opens the disclosure and moves focus to the first modeled-object result or the
already-visible ORBITS toggle; no automatic focus movement occurs as positions
update. The upper-left panel mirrors the compact state visually but excludes
that duplicate clause from its ARIA live announcement. The default-off layer,
status text, selected track, and action never remove the remaining mobile drag
area or hide map/source attribution.

Deterministic mobile acceptance renders the full 20-result detail cap at
390x844, 390x568, and a 315x517-class view. A separate 844 px layout / 517 px
visual viewport check proves the live budget follows the visible area. The
orbital list has no private height cap or overflow; the single outer Operations
region reaches a topmost, unobscured final result by touch, wheel, Page Down,
or sequential keyboard focus while retaining one map canvas and attribution.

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
