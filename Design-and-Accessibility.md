# Design and Accessibility

## Visual direction

V1.2 keeps the restrained radar-inspired interface with explicit Light and Dark
map/application themes:

- deep blue translucent semantic panels;
- cyan borders, focus, and active states;
- compact uppercase control labels;
- orange vessels and blue aircraft;
- original programmatically drawn, theme-aware marker silhouettes;
- readable provider attribution in both themes.

Light preserves the original Positron presentation. Dark uses OpenFreeMap Dark
with brighter trail/selection paint and higher-contrast attribution.

The released silhouette vocabulary is intentionally small: four aircraft
families and six vessel families. Shape communicates a provider-reported
category while cyan/amber retains traffic-kind identity. Unknown categories
use generic artwork rather than visual inference.

## Responsive behavior

On desktop, identity/status sits upper left, controls upper right, and selected
details lower left. At narrow widths:

- panels use eight-pixel margins and available width;
- controls remain in a readable button grid;
- 390 x 844 and 390 x 568 layouts keep all theme, view, layer, and filter
  actions accessible;
- selected details become a bottom-width panel;
- secondary provider labels may compact while the main text status remains;
- the document has no horizontal overflow;
- attribution remains visible.

## Accessibility decisions

- Controls are native buttons grouped by labelled fieldsets.
- Toggle, theme, and preset state uses `aria-pressed`.
- Provider state uses text (`LIVE`, `PARTIAL`, `OFFLINE`, `PAUSED`) as well as
  color.
- Status changes use polite live regions.
- Location messages explain privacy and fallback without blocking the map.
- Detail panels have labelled headings and an explicit Close button.
- Focus and contrast remain visible in Light and Dark.
- Reduced-motion preference disables the pulsing status indicator.
- Missing values are omitted instead of replaced with misleading placeholders.
- Wide or unsafe views use explicit zoom/tilt text rather than silently empty
  traffic.
- Touch tolerance is limited to one unique isolated marker and does not alter
  exact mouse behavior.

## Map-specific constraint

MapLibre's canvas is less accessible than ordinary semantic content. V1.2 keeps
configuration controls, provider state, and selected-object details in semantic
DOM overlays. A searchable semantic traffic list remains roadmap work.

## Motion integrity

Interpolation improves readability but never predicts a future location. It
stops at the latest observation. Trails show provider reports, not animation
frames.
