# DriftLab design philosophy
Version 1.0 · Mid-century scientific instrumentation

DriftLab is a family of independent, lightweight applications. Its identity combines the tactile warmth of a 1970s laboratory with the clarity and responsiveness of contemporary software. Aim for 75% information efficiency and 25% character, as a qualitative balance rather than a literal screen-area quota.

## 001 — Consistency without conformity
Standardise experience, not layouts. Reuse universal components and behaviour; include navigation only when useful. Never duplicate information without a functional reason.
## 002 — Instrument header
Every application has a recognisable top banner: DriftLab identity, application name, technical identifier and version. Include operational status or actions only when relevant. The wordmark links to the central home page. Do not repeat the application title in the workspace.
## 003 — Consistent instrumentation
Present information in cards, compact or expansive as needed. Prioritise useful information over filler. Do not add arbitrary serial numbers to individual cards; meaningful identifiers may appear when needed. (Card marking convention is a proposed implementation default.)
## 004 — Responsiveness over spectacle
Immediate feedback and snappy interactions are the default. Motion is brief, purposeful and respects reduced-motion preferences. Never delay a task for decoration.
## 005 — Consistent surfaces, flexible interiors
Use shared card surfaces, borders, depth, spacing and typography. Internal layouts are flexible; dividers, headings and footers are not mandatory.
## 006 — Colour communicates hierarchy
Cream is the foundation; petroleum teal is the default accent. Accent may be configured through settings or deployment configuration. Semantic colours remain independent and accessible. Use colour to communicate hierarchy, not indiscriminate decoration.
## 007 — Independent instruments, shared identity
Applications are independently deployable and operable. A central home page provides a directory; no shared navigation service is required at runtime. Share design assets, not architectural coupling.
## 008 — Contextual intelligence
Show controls and actions relevant to the current task. Reveal additional options when relevant, retain input and preserve predictable layout. Choose sensible defaults.
## 009 — Clarity of language
Use natural, concise language. Laboratory vocabulary belongs to branding, not functional labels. No filler; occasional low-stakes humour is welcome. Errors explain what happened, why if known, and how to recover. Never expose secrets in diagnostics.
## 010 — Operational transparency
Normal operation is quiet; abnormal operation is visible. Distinguish current, stale, cached, missing and loading data when meaningful. Never substitute zero for missing readings. Make deeper diagnostics available on demand. Use normal, advisory, warning and critical states proportionately.
## 011 — Proportionate safeguards
Trust the operator. Routine actions need no confirmation; consequential irreversible actions do. Prefer undo when safe. Confirmations identify the resource and consequences; destructive actions are not the default keyboard action. Prefer local feedback over interruptions.
## 012 — Purpose-driven adaptability
Choose target devices at inception: desktop-first, mobile-first, device-neutral or dedicated display. Reflow layouts intelligently. Mobile optimisation is required where meaningful, not at the expense of a desktop-specific workflow.
## 013 — Information-led visual hierarchy
Visual prominence follows importance to the task, not metric type. A storage server may emphasise disk capacity; an AI server may emphasise VRAM. Choose gauges, numbers and graphs according to what needs attention and what the representation communicates.
## 014 — Purposeful iconography
Use a common icon library (Lucide recommended) for headers, collapsed navigation, actions and meaningful status. Avoid icons on every data row. Icon-only controls require accessible names.
## 015 — Structured, purpose-driven workspaces
Favour grids; choose density and width by application. Allow cards to span columns and rows. Use shared spacing and alignment. Empty space is better than filler or artificially enlarged cards.
## 016 — Standardise and evolve
Reuse Core first, then Extended. Develop new components when necessary and contribute reusable parts back to the appropriate library. Specialist business logic remains local. Bundle versioned assets independently.
## 017 — In-house first, dependencies by necessity
Prefer maintainable native HTML, CSS, SVG and JavaScript. Use external libraries when in-house implementation is impractical or unsafe, especially cryptography and complex rendering. Pin dependencies; serve assets locally; avoid unnecessary network requirements.
## 018 — Accessibility as standard
Target WCAG 2.2 AA. Use semantic HTML, keyboard support, visible focus, meaningful labels, sufficient contrast, non-colour cues, reduced motion and zoom support. Assess new components and themes before release.
## 019 — Purposeful configuration
Provide sensible defaults and meaningful settings. Separate preferences, application settings and deployment configuration. Keep secrets out of the UI and source control. No settings page without a purpose; preserve identity when customising.
## 020 — Completeness of experience
Proposed final principle, pending explicit approval: design applicable populated, empty, loading, stale, partial, unavailable, error, disabled and success states. Prefer self-explanatory interfaces with contextual guidance and optional documentation over compulsory tours.
