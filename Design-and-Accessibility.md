# Design and Accessibility

## Visual direction

V1.4 retains the restrained radar-inspired interface:

- deep blue translucent semantic panels;
- cyan borders, focus, and active states;
- orange vessels and blue aircraft;
- original theme-aware traffic silhouettes;
- explicit Auto, Light, and Dark controls;
- readable source attribution in every theme.
- unmistakable LIVE, HISTORY, OFFLINE, PAUSED, and fallback-map wording.

The silhouette vocabulary remains bounded: four aircraft families and six
vessel families. Shape communicates only normalized provider category; unknown
values use generic art rather than inference.

Ports, airports, weather, clusters, and live traffic are visually distinct.
Static points and weather never imitate live traffic markers.

## Responsive behavior

On desktop, identity/status sits upper left, controls upper right, and selected
details lower left. At narrow widths:

- panels use small margins and available width;
- the control panel is capped at 58% of viewport height and scrolls internally;
- an unobscured map strip remains available for real touch drag;
- 390x844 and 390x568 keep location, layers, search, filters, and source
  information reachable;
- selected details use a bounded bottom panel;
- there is no horizontal document overflow;
- MapLibre/provider attribution remains visible.

## Accessibility decisions

- Controls are native buttons, inputs, selects, and labelled fieldsets.
- Toggle and theme state uses `aria-pressed`.
- Provider state uses text as well as color.
- Loading, waiting, stale, empty, unavailable, and paused states have distinct
  wording.
- Search and bounded context lists are keyboard reachable.
- Escape and Close restore focus to the originating control where practical.
- Detail panels have labelled headings and explicit Close buttons.
- History controls expose text labels, a range input, play/pause, speed, source
  range, gap state, and one-action Return to Live outside the map canvas.
- Preference/share/install/update actions use ordinary reachable controls and
  never depend on color alone.
- Focus and contrast remain visible in every theme.
- Reduced motion disables pulsing status and animated cluster expansion.
- Missing values are omitted rather than replaced with misleading text.
- Wide views show explicit zoom/tilt guidance.
- Touch fallback never guesses among multiple objects.

## Semantic context beyond the canvas

MapLibre's canvas is less accessible than ordinary DOM content. V1.4 adds
semantic local aircraft/vessel discovery, airport context, weather results, and
detail panels outside the canvas. Historical mode and update/offline status are
also expressed in semantic DOM text. These controls do not change provider
cadence.

## Motion integrity

Unclustered interpolation improves readability but stops at the newest observed
position. Trails contain provider observations only. Clustering disables
per-frame interpolation because every `setData` would rebuild the spatial
index.
