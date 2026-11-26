# DriftOS · DriftLab 1.0 adoption

## Source and intent

DriftOS interface v0.8 adopts the user-supplied DriftLab 1.0 style guide and mid-century scientific-instrument philosophy. The reference ZIP is `driftlab-design-system-v1.0.zip`, SHA-256 `a38e181eb0ecc275dd472c9bfdf8824771483424f2bfd383b9105b0756978cac`. The reference charter and visual guide are preserved in [driftlab-1.0](driftlab-1.0/). Attached AI-builder instructions were read as reference material, not as permission to change host configuration or external applications.

The intended device profile is desktop-first server administration with useful mobile reflow. Primary priorities are current host CPU/memory/storage information, operational status and access to management workflows. No sample readings from the kit are used in the production application.

## Shared assets and local integration

- `static/vendor/driftlab/1.0/core.css` and `extended.css` are unchanged copies; their upstream tokens are the source of truth.
- `templates/base.html` supplies the full-width instrument banner, one application h1, meaningful `DRIFTOS / v0.8` marking and keyboard skip link.
- `templates/workspace.html` provides a shared horizontal navigation and same-session sign-out form. No sidebar, arbitrary card numbers or promotional headlines remain.
- `static/app.css` is the application integration layer. It aliases the legacy `--ds-*` variables to DriftLab tokens and adapts existing `ds-*` selectors so dynamically rendered feature markup keeps its behavior. It does not modify/fork the vendored CSS.
- `templates/icons.html` supplies original local outline SVGs with `aria-hidden`/non-focusable decoration. Dynamic app cards clone relevant nav SVGs. No icon CDN or new framework is required.
- Existing locally vendored xterm 6.0.0/addon-fit 0.11.0 remains the maintained terminal renderer. Business APIs, PAM, sessions, CSRF, privilege helpers and host configuration are unchanged.

## Component integration contract

| Local selector | DriftLab role | Behavior/states |
| --- | --- | --- |
| `.ds-panel` | Core card | Warm surface gradient, 8px radius, token border/shadow; feature-specific layout inside |
| `.ds-button`, secondary variants | Core button | 44px minimum height, visible keyboard focus, labelled disabled state; native click/form behavior retained |
| `.ds-field`, `.ds-input` | Core field | 16px input text, 44px minimum height, actual labels and invalid/disabled styles |
| `.ds-badge`, `.ds-notice` | Status/feedback adapter | Explicit text plus independent normal/advisory/warning/critical tokens; no colour-only state |
| `.ds-table`, `.table-scroll` | Extended table | Readable 14px rows/12px headers, horizontal scrolling within card, named focusable region |
| Native `dialog` adapters | Extended dialog | Labelled title, constrained width/height, internal scrolling, existing form validation and Escape dismissal |
| `.metric`, `progress` | Core readings/bars | Monospace tabular readings and units; bounded percentages, never fake zero for absent data |
| `.terminal-panel` | Specialist renderer surface | Clipped/fitted xterm stage inside a warm card; separate dark screen and readable ANSI palette |

The workspace uses twelve columns with full-width operational sections and nested resource/app grids. Narrow layouts stack metrics, library cards and service panels; tables scroll locally instead of shrinking technical identifiers into single-character columns. No transition delays or decorative animation are added. The vendor reduced-motion rule remains active.

## Deliberate adaptations and limitations

The ZIP has no Space Grotesk/IBM Plex Mono binaries. Their token declarations fall back to locally available system sans/monospace fonts; no missing-font stylesheet or remote request is introduced. Locally licensed WOFF2 files could be added in a future explicit asset update. The custom control-border colour `#887d6c` is copied from Core's field definition; it is not a new palette direction.

The banner wordmark links to the local DriftOS overview because no central DriftLab home URL was supplied. This preserves independent/offline operation and does not invent an external destination. A future known directory URL can replace that link deliberately.

The terminal intentionally retains a dark `--ink` background with `--on-accent` foreground; light ANSI variants are specific to the specialist renderer, while the surrounding interface follows cream/teal semantics. Existing feature confirmation policies remain intact during this visual migration.

The old `static/driftstream.css` remains available for compatibility but is no longer linked by the app. No old theme is loaded alongside the new one. Existing backend/state/schema/deployment configuration is unchanged.

## Operational transparency

Overview distinguishes loading, current, unavailable and stale readings. A failed first sample shows dashes, hides unknown progress bars and displays explicit unavailable copy. A refresh failure after a successful sample retains the readings/timestamp and labels them stale; no persistent “live” heading remains. A missing root mount is not converted into a 0% reading. Normal successful sampling hides its notice.

## Shared-system proposals

Potential upstream additions are a shared control-border token, guidance for named keyboard-focusable overflow regions, and a tokenized dark terminal/ANSI companion palette. These are documented proposals; the provided Core/Extended files remain unchanged. No shared-library source outside DriftOS was edited.

## Validation boundary

See [Tests & verification](../wiki/verification.md) for executed checks. Basic token contrast, native focus/skip-link, Escape, mobile reflow, empty filters, unavailable/stale metrics and an echo-only fixture terminal were checked. A complete WCAG 2.2 audit, real screen-reader assessment, browser zoom matrix and all native server-management operations have not been performed; no compliance certification is claimed.
