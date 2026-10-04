# Features

Everything Loupe does, at a glance.

## Capture
- **Element inspector** — hover-highlight and click to select any element; comments anchor to the DOM, not to pixels.
- **Screenshots** — DOM-based capture in the SDK; pixel-perfect `captureVisibleTab` in the [browser extension](Browser-Extension).
- **Screen recording** — the **Record** tool captures a screen video of a drag-selected region (same UX as Region) via `getDisplayMedia` + canvas crop, saved as `.webm` (duration-capped, Stop button). Plays back inline in the widget and dashboard; overridable via the `captureRecording` seam.
- **Element context** — every comment stores the target's `outerHTML` and a curated slice of computed styles.
- **Privacy** — mark elements `data-loupe-redact` to blur/exclude them from screenshots.

## Control
- **Dockable, DevTools-style panel** — one control (header + tools + comment list) that docks to the **left**, **right**, or **bottom** edge, or **floats** as a movable, resizable window. Docked edges push the host page over so the panel never covers content.
- **Draggable launcher with quick actions** — when the panel is closed it collapses to the `◎` button, which carries the live comment count. One tap reopens the panel; the chevron beside it expands the quick actions: **Pin comment**, **Note**, **Markers** (hide or show every pin on the page, remembered) and **Hide launcher**. Drag it anywhere (the spot persists; reset from Settings), and hide or restore it with `Alt+Shift+L` or `hideLauncher()` / `showLauncher()`.
- **Who and when** — every thread shows its author and an absolute timestamp rendered in `init({ timeZone, locale })`, so one team reads one clock. The Home footer shows the bundle version and flags it when the host's `packageVersion` differs (the Laravel package passes Composer's record automatically).
- **Sidebar** (Home · Comments · Activity by default, plus host tabs registered via `init({ tabs })`; `connectTab()` ships the Claude/MCP page as an opt-in tab)
- **Thread lifecycle & review** — lifecycle chips (Sent → In PR → Review preview → Reviewed), PR links, a checks meter, a review banner with Approve/Add comment, and an origin compare of the request against Claude's proposal
- **Generate + iterate** — a sandboxed preview plane, opacity comparison, undo and iteration history behind `init({ generate })`, with local-AI endpoint/model configuration
- **Consent-gated agent navigation** — `requestNavigation()` asks; nothing navigates without an explicit grant
- **Local bridge** — the MCP server hosts a loopback bridge so the browser and the agent can see each other: selection ingest/latest/history, an agent registry with heartbeat, and SSE thread updates
- **Activity Monitor** — status dot, session summary, tool chips and a live feed fed by `trackActivity()`
- **Project manager** — link the page to a repo from a searchable host list, manage environment URLs; scope chips carry counts (Home · Comments · Connect Claude; Home carries the stat tiles, scope switch and recent feedback)
- **Panel shell** — position menu (left/bottom/right/float), five accent colours, a settings dropdown (hover hints / markers / page paths), and a minimize bar
- **Guided tour + contextual hint cards** — a four-step spotlight tour shown once and replayable, plus one dismissible hint per view — a **Comments** page (tools + list + "Integrates with" row) and a **Connect Claude** page (MCP setup steps + config), on both the widget dock and the dashboard.
- **Light / dark theme** — toggle in the header; dark by default. Position, theme, marker visibility, and open state persist.
- **Mobile bottom sheet** — on viewports ≤ 640px the panel becomes a bottom sheet, shrinking to a header+tools bar while a tool is active so the page stays tappable.
- **Free-region + free notes** — drag a free-size box to screenshot an area, or drop a page-level note anywhere (no element, no screenshot).

## Durability
- **Re-anchoring across redeploys** — a multi-signal fingerprint re-resolves the element even after the markup changes. See [Re-anchoring](Re-anchoring).
- **Shadow-DOM isolation** — the widget's CSS never leaks into the host page and the host CSS can't break the widget.
- **URL normalization** — `utm_*`, click ids, and dev params are stripped so comments don't fragment across query-string variants.

## Storage & triage
- **Postgres-backed** — PGlite locally, hosted Postgres via `DATABASE_URL`.
- **Object storage** — screenshots stored as URLs (S3-ready), not base64.
- **Five-stage board** — Queue → To Do → In Progress → In Review → Resolved, cards that lead with the captured screenshot and carry a **Copy for agent** brief, with a **priority** (Critical → Low) and a **change type** (Frontend / Backend / API / Other) on every card, Priority + Type filters, a "most urgent first" sort, Repo + Branch filters, **saved views** (All feedback · Needs you · Critical only · Not linked to a repo, shareable via `?view=`), page filter, screenshot/video thumbnails, live refresh, and **Claude's proposed fix** (modified HTML/CSS as code + a live before/after preview).

## Security
- **Per-project secrets + HMAC identity** — writes require a server-signed user HMAC; the dashboard/MCP use an admin key. See [Authentication](Authentication).

## AI-native
- **MCP server** — comments become a task backlog for Claude Code, complete with element HTML, styles, and the **screenshot as an image**. Claude sends its **modified HTML/CSS back** via `propose_change`, closing the loop to the dev team's dashboard. See [MCP Integration](MCP-Integration).
- **`llms.txt`** — machine-readable project facts for AI agents.

## Team routing (Loupe Hub)
- **Organizations & allowed members** — Google sign-in; owners add members by email or allow one email domain. See [Loupe Hub](Loupe-Hub).
- **Verified forwarding** — signed issues are accepted only from organization members and forwarded to a signed per-project webhook, with retries and a delivery log.
- **Laravel integration** — three env keys (`LOUPE_HUB_URL`, `LOUPE_PROJECT_ID`, `LOUPE_PROJECT_SECRET`) send every new comment to Hub.

## Delivery
- **npm package** and **`<script>` tag** for the SDK.
- **MV3 browser extension** for any site.
- **Monorepo** (npm workspaces), TypeScript throughout.
