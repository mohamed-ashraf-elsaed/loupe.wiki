# Changelog

All notable changes are documented here and in
[`CHANGELOG.md`](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md).
Loupe follows [Semantic Versioning](https://semver.org) and ships via
[GitHub Releases](https://github.com/mohamed-ashraf-elsaed/loupe/releases). See
[Releases & Versioning](Releases) for the process.

## [0.1.0] — 2026-07-09

The first release: the full loop, end to end.

### Added
- **SDK** (`@loupe/sdk`) — Shadow-DOM widget, element inspector, screenshot capture, and
  redeploy-surviving [re-anchoring](Re-anchoring).
- **Backend** (`@loupe/server`) — `node:http` API, Postgres (PGlite / `pg`), object storage
  for screenshots, HMAC [authentication](Authentication), and static hosting.
- **Dashboard** (`@loupe/dashboard`) — Kanban triage board.
- **MCP server** (`@loupe/mcp`) — exposes comments to Claude Code ([MCP Integration](MCP-Integration)).
- **Browser extension** (`@loupe/extension`) — MV3, pixel-perfect capture reusing the SDK core.
- **Shared** (`@loupe/shared`) — canonical types + `normalizeUrl`.
- Tests (Vitest, ~91% line coverage), docs, and an SEO/GEO landing page.
