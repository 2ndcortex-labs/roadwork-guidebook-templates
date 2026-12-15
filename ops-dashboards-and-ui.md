---
kind: template
atlas: ""
destination: ""
---
# Guidebook: Operational Dashboards & Lightweight Web UIs
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** Operational dashboards, internal admin consoles, real-time monitoring UIs, zero-build SSR web apps

Standards, stack, vendors, and judgements for building fast, dense, operator-friendly web dashboards and internal control planes.
- Prioritizes instant load times, focus preservation across live refreshes, and unified triage surfaces.

## Standards
- **Preserve Operator State Across Live Refreshes:** Every polling or live-updating UI must capture and restore active input focus, cursor selection, and unsent form drafts across DOM re-renders — never wipe out what an Operator is typing.
- **Unified Attention Triage:** Surface all human-actionable signals (blocked tasks, external waits, suggested prompts, incoming inbox items) behind one prioritized **Attention Queue** badge and modal rather than scattering alerts across disconnected views.
- **Explicit Mode & Status Affordances:** High-stakes state (e.g., `SUB` vs. `API` billing, `Chat` vs. `Advised` vs. `Auto` control mode, live vs. paused refresh) must be immediately visible at a glance with clear color/badge contrast.
- **Strict XSS Escaping:** Escape all dynamic data interpolated into HTML (`escapeHtml` / `esc()`) and never render raw untrusted HTML or secrets in the DOM.
- **Pause/Resume Polling Control:** Always provide a visible **Pause Refresh / Resume Refresh** toggle alongside **Refresh Now** so Operators can inspect dense live screens without layout jumps.

## Stack
- **Lightweight / Internal UIs:** Zero-build Worker-rendered HTML + CSS custom properties (dark semantic tokens) + vanilla ESM JS
- **Rich Multi-View Apps (When Needed):** Vite / Astro / React on Cloudflare Workers (only when client state complexity genuinely exceeds vanilla JS)
- **Live Updates:** Adaptive AJAX polling (fast when active/attention-needed, slower when idle) or Server-Sent Events (SSE)

## Vendors
- **Cloudflare Workers:** Instant edge HTML/API serving behind Cloudflare Access with zero separate frontend hosting pipeline required.

## Judgements
- Choose **zero-build Worker-rendered HTML + vanilla JS** for internal admin panels, ops dashboards, and control planes — it deploys in seconds, has zero npm build fragility, and keeps UI + API contracts in lockstep.
- Group related controls into tight pill-pairs (`count pill` + `+ action` button) and move secondary/high-density forms into focused modals so the primary dashboard stays scannable.
- Prefer dark neutral charcoal backgrounds (`#161b22` / `#1c2128` / `#0d1117` surfaces) over pure `#000` black to reduce eye strain during long operational sessions.

## SOPs
- **Visual Verification Gate:** Before closing UI changes, publish a preview or render the live page and verify layout alignment, responsive wrapping, modal open/close behavior, and tooltip clarity.

## Sources
- MDN Web Docs (HTML, CSS Custom Properties, Fetch API)
- 2nd Cortex Labs operational dashboard design conventions

## Changelog
- 2026-12-14: made.
