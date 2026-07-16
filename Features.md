# Features

Everything Loupe does, at a glance.

## Capture
- **Element inspector** — hover-highlight and click to select any element; comments anchor to the DOM, not to pixels.
- **Screenshots** — DOM-based capture in the SDK; pixel-perfect `captureVisibleTab` in the [browser extension](Browser-Extension).
- **Element context** — every comment stores the target's `outerHTML` and a curated slice of computed styles.
- **Privacy** — mark elements `data-loupe-redact` to blur/exclude them from screenshots.

## Control
- **Dockable, DevTools-style panel** — one control (header + tools + comment list) that docks to the **left**, **right**, or **bottom** edge, or **floats** as a movable, resizable window. Docked edges push the host page over so the panel never covers content.
- **Light / dark theme** — toggle in the header; dark by default. Position, theme, and open state persist.
- **Mobile bottom sheet** — on viewports ≤ 640px the panel becomes a bottom sheet, shrinking to a header+tools bar while a tool is active so the page stays tappable.
- **Free-region + free notes** — drag a free-size box to screenshot an area, or drop a page-level note anywhere (no element, no screenshot).

## Durability
- **Re-anchoring across redeploys** — a multi-signal fingerprint re-resolves the element even after the markup changes. See [Re-anchoring](Re-anchoring).
- **Shadow-DOM isolation** — the widget's CSS never leaks into the host page and the host CSS can't break the widget.
- **URL normalization** — `utm_*`, click ids, and dev params are stripped so comments don't fragment across query-string variants.

## Storage & triage
- **Postgres-backed** — PGlite locally, hosted Postgres via `DATABASE_URL`.
- **Object storage** — screenshots stored as URLs (S3-ready), not base64.
- **Kanban dashboard** — open / in progress / done, page filter, screenshot thumbnails, live refresh.

## Security
- **Per-project secrets + HMAC identity** — writes require a server-signed user HMAC; the dashboard/MCP use an admin key. See [Authentication](Authentication).

## AI-native
- **MCP server** — comments become a task backlog for Claude Code, complete with element HTML, styles, and screenshot. See [MCP Integration](MCP-Integration).
- **`llms.txt`** — machine-readable project facts for AI agents.

## Delivery
- **npm package** and **`<script>` tag** for the SDK.
- **MV3 browser extension** for any site.
- **Monorepo** (npm workspaces), TypeScript throughout.
