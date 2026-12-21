# 0010 — Grids fit the screen

## Context

On phones, the home page was cut on the right: the hero card, the hire form and their text ran past the edge. A grid track sized by its content (`1fr` or an implicit column) grows to the widest child's minimum width, such as a long word, an input or a button row. The body clips horizontal overflow, so the extra width was hidden instead of scrolling.

## Decision

- Single-column grids on the site use `minmax(0, 1fr)` instead of `1fr` or an implicit column.
- Children of `.container`, `*-grid` and `*-inner` get `min-width: 0` in `base.css`, so no grid or flex child can be wider than its parent.

## Consequences

Long content wraps or shrinks inside the screen. Horizontal strips meant to scroll (tabs, tech marquee, tickers) keep their own overflow rules.
