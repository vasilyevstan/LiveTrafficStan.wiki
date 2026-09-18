# Design and Accessibility

## Visual direction

V1 uses a restrained radar-inspired interface over OpenFreeMap's muted Positron
style:

- deep blue translucent panels;
- cyan borders and active states;
- compact uppercase control labels;
- orange vessels and blue aircraft;
- a subtle dashed radius ring;
- original programmatically drawn marker silhouettes.

The map remains the primary surface. There is no large navigation header or
multi-page application chrome.

## Responsive behavior

On desktop, identity/status sits in the upper left, controls in the upper right,
and selected details near the lower left. At narrow widths:

- panels use the available width with eight-pixel margins;
- controls remain in a readable button grid;
- details become a bottom-width panel;
- very narrow screens hide secondary provider labels while retaining the main
  non-color status;
- the document has no horizontal overflow;
- attribution remains visible.

## Accessibility decisions

- Controls are native buttons grouped by labelled fieldsets.
- Toggle and preset state is exposed with `aria-pressed`.
- Provider status uses text (`LIVE`, `PARTIAL`, `OFFLINE`, `PAUSED`) as well as
  color.
- Status changes use a polite live region.
- Detail panels have a labelled heading and an explicit Close button.
- Visible focus styling and readable contrast are part of the responsive theme.
- Reduced-motion preference disables the pulsing status indicator.
- Missing values are omitted instead of replaced with misleading placeholders.

## Map-specific constraints

MapLibre's canvas is inherently less accessible than ordinary semantic content.
V1 keeps all configuration controls and selected-object details in semantic DOM
overlays. A future searchable list of visible traffic would improve non-pointer
access and belongs with richer traffic search/filter work.

## Motion integrity

Interpolation improves readability but never predicts a future location. It
stops at the latest observation and respects reduced interface-motion choices
where applicable. Trails show provider reports, not animation frames.

## Future design work

Themes, day/night behavior, clustering, more filters, traffic search, PWA
preferences, and richer overlays are tracked in the
[Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index). Each must
retain attribution, failure isolation, mobile usability, and non-color status
cues.
