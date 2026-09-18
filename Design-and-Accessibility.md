# Design and Accessibility

## Visual direction

V1.1 keeps the restrained radar-inspired interface and adds explicit Light and
Dark map/application themes:

- deep blue translucent semantic panels;
- cyan borders, focus, and active states;
- compact uppercase control labels;
- orange vessels and blue aircraft;
- a visible dashed radius boundary;
- original programmatically drawn marker silhouettes;
- readable provider attribution in both themes.

Light preserves the original Positron presentation. Dark uses OpenFreeMap Dark
with brighter radius/trail paint and higher-contrast attribution.

## Responsive behavior

On desktop, identity/status sits upper left, controls upper right, and selected
details lower left. At narrow widths:

- panels use eight-pixel margins and available width;
- controls remain in a readable button grid;
- 390 x 844 and 390 x 568 layouts keep all theme, view, radius, and filter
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

## Map-specific constraint

MapLibre's canvas is less accessible than ordinary semantic content. V1.1 keeps
configuration controls, provider state, and selected-object details in semantic
DOM overlays. A searchable semantic traffic list remains roadmap work.

## Motion integrity

Interpolation improves readability but never predicts a future location. It
stops at the latest observation. Trails show provider reports, not animation
frames.
