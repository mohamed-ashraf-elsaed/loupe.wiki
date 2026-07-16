# Changelog

All notable changes are documented here and in
[`CHANGELOG.md`](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md).
Loupe follows [Semantic Versioning](https://semver.org) and ships via
[GitHub Releases](https://github.com/mohamed-ashraf-elsaed/loupe/releases). See
[Releases & Versioning](Releases) for the process. The complete per-version list lives in the
repo's [`CHANGELOG.md`](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md);
below are the headline releases.

## [0.6.0] — 2026-07-17

The widget becomes a dockable, DevTools-style control.

### Added
- **Dockable control** — one panel (header + tools + comment list) that docks to the **left**,
  **right**, or **bottom** edge (docked edges push the host page over so it's never covered) or
  **floats** as a movable, resizable window. Position, theme, and open state persist.
- **Light / dark theme** toggle in the header (dark by default).
- **Mobile bottom sheet** — on viewports ≤ 640px the panel is a bottom sheet, shrinking to a
  header+tools bar while a tool is active so the page stays tappable.
- `label` config for the brand name shown in the header.

### Changed
- The floating pill toolbar and separate comment panel are unified into the single dockable
  panel; closing collapses it to a small `◎` launcher. **UI-only** — no DB migration, and no
  change to the SDK `init` config (additive `label`), HTTP API, or MCP tools.

## [0.1.0] — 2026-07-09

The first release: the full loop, end to end.

### Added
- **SDK** (`@loupekit/sdk`) — Shadow-DOM widget, element inspector, screenshot capture, and
  redeploy-surviving [re-anchoring](Re-anchoring).
- **Backend** (`@loupekit/server`) — `node:http` API, Postgres (PGlite / `pg`), object storage
  for screenshots, HMAC [authentication](Authentication), and static hosting.
- **Dashboard** (`@loupekit/dashboard`) — Kanban triage board.
- **MCP server** (`@loupekit/mcp`) — exposes comments to Claude Code ([MCP Integration](MCP-Integration)).
- **Browser extension** (`@loupekit/extension`) — MV3, pixel-perfect capture reusing the SDK core.
- **Shared** (`@loupekit/shared`) — canonical types + `normalizeUrl`.
- Tests (Vitest, ~91% line coverage), docs, and an SEO/GEO landing page.
