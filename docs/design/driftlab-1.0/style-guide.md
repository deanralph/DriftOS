# Visual style guide · v1.0

The palette and dimensions below are implementation defaults, not immutable charter decisions. Use the supplied CSS tokens as the source of truth.

| Token | Value | Purpose |
|---|---|---|
| workspace | #EEE4D4 | warm cream background |
| surface | #F8F1E6 | cards |
| surface inset | #E2D6C4 | recessed controls |
| border | #CBBDA9 | subtle surface edge |
| ink | #243D39 | primary text |
| muted | #655D50 | secondary text |
| accent | #194B49 | petroleum teal |
| accent ink | #FFF8ED | text on accent |
| copper | #9A5638 | restrained branding detail |
| normal | #365F49 | healthy |
| advisory | #385C70 | information |
| warning | #805018 | degraded |
| critical | #963D30 | failure/destructive |

Alternate accent candidates: instrument blue #385C70, Bakelite brown #624938, field olive #59634B, oxide copper #9A5638. Validate all text/control contrast when changing themes. Semantic colours do not change with accent.

Typography: Space Grotesk for UI, IBM Plex Mono for measurements, IDs and technical data. Use locally hosted WOFF2 files when available; this kit deliberately does not redistribute fonts. System fallbacks work offline. Body 16px, secondary 14px, technical labels 12px, headings 20–32px, prominent readings 32–48px. Sentence case for functional language; uppercase only for technical markings and brand details. Use tabular numerals and explicit units.

Spacing: 4, 8, 12, 16, 24, 32, 48px. Default card padding 16–24px, compact 12px. Radius 8px cards, 5px controls. Use subtle warm gradients, fine edges and restrained shadows; avoid glassmorphism, neon, excessive pill shapes and flat lifeless white surfaces.

Layout: full-width instrument banner; workspace grid of 12 columns, six at medium widths, one at narrow widths in the supplied implementation. Cards span according to priority. Simple utilities may use a centred constrained workspace. No duplicate titles. Navigation is optional; use the shared navigation class when needed.

Components: cards, metric readings, gauges, bars, buttons, inputs, select, checkbox, status, feedback, navigation and grid are Core. Dialogs, tables, chart surfaces, upload areas and model viewer shells are Extended. Extended shells are not rendering engines. Use a labelled native dialog and a maintained renderer where needed. Lucide icons should be locally bundled when required; sample uses inline outline SVG. Do not use colour alone for status. Controls have visible focus and minimum 44px height where practical. Text contrast target 4.5:1, large text and meaningful non-text controls 3:1. Test keyboard, zoom, screen readers and custom themes; this starter is not a compliance certification.

Data: choose a visual encoding for importance and meaning; label units, time ranges and freshness. Use gauges for bounded values; charts for trends; numbers for precision. Avoid fake readings. Never make stale data look live.
