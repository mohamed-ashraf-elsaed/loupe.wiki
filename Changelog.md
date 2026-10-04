# Changelog

All notable changes are documented here and in
[`CHANGELOG.md`](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md).
Loupe follows [Semantic Versioning](https://semver.org) and ships via
[GitHub Releases](https://github.com/mohamed-ashraf-elsaed/loupe/releases). See
[Releases & Versioning](Releases) for the process. The complete per-version list lives in the
repo's [`CHANGELOG.md`](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md);
below are the headline releases.

## [0.11.0] — 2026-10-04

### Added
- **Hide the launcher** — from a quick action, the Settings menu, `Alt+Shift+L`, or
  `hideLauncher()` / `showLauncher()`. Persisted, with a toast that says how to bring it back.
- **Drag the launcher anywhere** — clamped to the viewport, anchored to the nearest edges,
  remembered across reloads, reset from the Settings menu.
- **Who raised it, and when** — every thread shows its author and an absolute timestamp rendered in
  `init({ timeZone, locale })`. Laravel: `LOUPE_TIMEZONE` / `LOUPE_LOCALE`, defaulting to `app.timezone`.
- **Version check** — `Loupe.version` is the bundle's; `init({ packageVersion })` is the host package's.
  A mismatch is flagged in the Home footer and the Settings menu. Laravel passes Composer's record automatically.

### Changed
- **One tap opens the panel.** The quick actions moved behind a small chevron beside the launcher.

## [0.10.28] — 2026-10-02

### Added
- **Integration framework** — one lifecycle for every provider (connect → test → map), AES-256-GCM
  credentials at rest that are never returned by the API, a connection-test contract returning identity
  and targets, and delivery with bounded retries and a full delivery log.
- **Slack and Telegram** — four lifecycle events each (created, agent working, PR created, resolved) plus
  agent replies, posted to mapped channels/chats.
- **The Integrations page** in the dashboard: a card per provider with Connect / Test / Disconnect, field
  hints, and a repo → destination mapping table.

### Fixed
- **The dashboard could not load in a browser at all** — its bundle kept a bare `@loupekit/shared` import
  the browser refuses to resolve. `dist` is gitignored, so every fresh clone hit this.
- Two CSS blocks and a check that had silently not applied because the check tested the string being
  built rather than the file on disk.

## [0.10.27] — 2026-10-02

### Added
- **Companion panel** — a Chat page with a gather tray (several elements/screenshots into one message,
  reorderable, excludable), Web Speech dictation, and an unread badge that only appears when you are
  looking elsewhere.
- **Activity dashboard** at `/monitor`, served by the bridge: live timeline, sessions, tool-usage bars,
  files touched and a failure count. Self-contained and read-only.
- **Desktop notifications**, best-effort per platform, with no shell and AppleScript escaping.

### Fixed
- **Every SSE stream was silently dead.** The bridge names its events (`event: <type>`), so clients on
  `onmessage` — which only receives unnamed events — got nothing. v0.10.25's live thread refresh and
  v0.10.26's companion reply push never worked; the poll masked the second. Fixed in all three clients,
  and the test fakes now behave like a real EventSource.
- The Chat view had no padding, so the composer sat flush against the panel edge.

## [0.10.26] — 2026-10-02

### Added
- **Companion chat** — send a message to the agent mid-task; every pending message is prepended to the
  next tool result, so it cannot be missed and the original result is kept beneath it. Delivery is
  exactly once: `take()`/`ack()`/`requeue()`, and a tool that throws does not consume a message.
- **Agent instrumentation** — an opt-in, idempotent Claude Code hooks installer (backed up, atomic,
  never touching another tool's hooks, refusing an unparseable file), a bounded event store, and sessions
  folded from the events.
- **The hook script cannot get in the way** — 1.2 s timeout, never throws, always exits 0, and writes
  nothing to stdout, because Claude Code interprets hook stdout.

### Notes
- Twelve existing tools now register through one `registerTool` chokepoint, so the companion wrapper is
  applied in one place rather than remembered at each call site.
- The bridge publishes its port in `~/.loupe/bridge.json`, since it binds an ephemeral one and the hook
  runs as a separate process.

## [0.10.25] — 2026-10-02

### Added
- **Per-message attachments** — a reply can carry its own images and video, uploaded through the same
  blob pipeline as the comment and rendered inline beneath it.
- **Soft delete** — retracting a reply marks it rather than erasing it, so the thread's history stays
  auditable while a reader still never sees it. Retracting twice is a no-op, not an error.
- **Thread-update events** — new replies and retractions are relayed over the agent bridge, so an open
  conversation updates itself. Env-gated on `LOUPE_BRIDGE_URL` and best-effort.

### Fixed
- **Reactions never loaded from the server** — the client asked for an endpoint that did not exist, so
  every reaction pill would have been missing against a real backend.
- A 4 s probe timeout was aborted after settling, leaving a stray `AbortError` on the console.

## [0.10.24] — 2026-10-02

### Added
- **Reactions** — emoji on a reply, with counts and per-user state. The database primary key *is* the
  toggle invariant: reacting twice cannot create two rows, so a count can never drift. The toggle is
  idempotent in both directions, because a flaky network resends.
- **Multiplayer presence** — see who else has this page open, as an avatar cluster in the panel header.
  Liveness is a heartbeat, not a flag: a closed tab sends no goodbye, so silence past 20 s means gone.
  Hidden entirely when no bridge is configured.

### Fixed
- **`auth.projectKey` was `undefined` on every route that took its project from the authenticated
  request** — a 500 on write, a silent empty list on read. Present since **v0.10.20**: registering and
  reading back a working branch, listing and deleting repo URL patterns, and the preview lookup all
  failed. Route-level tests now cover these endpoints and a source scan fails on the exact line.
- Deleting a repo URL never matched — the route passed a pattern where the store matches an id.
- Mentions were parsed but never wired to the message endpoint, so `mentions`/`unknownMentions` never
  came back over HTTP.

## [0.10.23] — 2026-10-02

### Added
- **Mentions** — `@name` in a reply is parsed, resolved and acted on. Emails, code spans and trailing
  punctuation are excluded; a handle matching nobody is reported rather than dropped.
- **In-app notifications** — a mention notifies each person once (never the author), with an "N mentions
  waiting" block in Home, a click through to the thread and Mark as read.
- **"Needs you", centralised** — one predicate for a thread in review, an agent's unanswered question and
  a failed run, deliberately excluding threads an agent is still working on.
- **`GET /v1/people`** — who can be mentioned, derived from who has taken part.

### Fixed
- The same person could appear twice in the mention list (duplicate notifications).
- `loadNotifications` trusted the adapter's shape and could leave `notifications` undefined, taking the
  Home render down.

## [0.10.22] — 2026-10-02

### Added
- **The conversation is in the panel.** Expanding a thread shows its replies, a reply box, an activity
  timeline and copy actions. An agent's reply carries a left accent bar and an agent tag.
- **Optimistic replies** that keep a failed message on screen with a Retry — losing what someone typed is
  worse than showing a failed row. Typing never re-renders, so the caret never jumps.
- **An activity timeline** built from the thread's own state (captured → replied → change ready → PR →
  preview → waiting on a human → resolved), so it cannot drift, with skipped steps absent.
- **Copy thread text / images** — the text leads with the element selector.
- **Participants** recorded on write with the thread's author folded in on read.

### Fixed
- The offline adapter's comment-key scan matched `loupe:msgs:*`, so update/remove would have looked for a
  comment id among a thread's replies.

## [0.10.21] — 2026-10-02

### Added
- **One PR per repo, not one per fix.** A repo keeps one working branch; each fix is a commit on it and
  the PR body keeps a table of every fix with its commit. A merged or closed PR means the next fix
  starts a fresh branch. The table grows against a fixed sentinel so a formatting change cannot lose a
  row, and a revision always gets its own `revision-*` branch.
- **Thread handoff tools** — `mark_thread_addressed` (moves to In Review, **no status parameter**, so it
  cannot resolve), `add_thread_message`, `get_thread_conversation`.
- **Threads are conversations** — replies with authors typed user/agent/guest; the comment body is
  message #1 with nothing to migrate. Revised threads show an **Iteration N** chip naming the parent.

### Fixed
- A fix could be committed to the branch of a merged PR (the stale branch set the outcome but not the
  branch decision).
- `GitHubError` used a constructor parameter property, crashing the MCP server at import — the second
  time. Now guarded by a test that scans every source file for the pattern.

## [0.10.20] — 2026-10-02

### Added
- **A GitHub client** — commits a multi-file fix as **one atomic commit** (blob → tree → commit → ref,
  not one commit per file) and opens pull requests. Token from `GITHUB_TOKEN`/`GH_TOKEN` or
  `gh auth token`; placeholders like `<your token>` are detected rather than sent; the token is never
  logged and errors are redacted.
- **Working branches** — which branch accumulates a repo's fixes, with a running fix count, its PR and
  its preview URL; plus **per-repo URL patterns** (`*` in a segment, `**` across). A preview lookup
  probes a reported URL, the registered patterns and the GitHub Pages `pr-preview/pr-N` convention,
  answering **"not ready"** rather than guessing. A **Preview** link appears in the panel only once a
  URL is known.

### Fixed
- A test replaced the whole `window.location` object, blanking `pathname` for every later test.
- Server deletes reported as misses (`rowCount` is not populated by the embedded driver).
- A nullable status written into a NOT NULL column, so a plain update could reset a merged branch.

## [0.10.19] — 2026-10-02

### Added
- **The workspace source mapper** — an element maps to ranked `file:line` candidates instead of raw
  HTML. Weights (id 0.85, aria-label 0.8, text 0.7, class 0.5) with boosts for component filenames,
  view files, `src/` paths, agreeing signals and repeated matches. Utility classes are filtered before
  searching; build output is skipped by directory **and** by shape (a line over 1500 chars means
  generated, wherever it sits).
- **Four element-context MCP tools** — `get_latest_selection`, `get_selection_history`,
  `get_element_context`, `find_source_for_selection` — each taking a live selection or a `thread_id`,
  with a ready-made edit prompt that pins the diff and asks the agent to justify its file choice.

### Fixed
- A flaky SDK test slept 10ms then read localStorage; it now waits for the row to exist.

## [0.10.18] — 2026-10-02

### Fixed
- **A package upgrade can no longer break a host app's writes.** `POST /comments` returned 500 on an
  app whose database had not run the migration adding a column the controller writes — reproduced
  against the package: with `pr` absent, every create raised a QueryException and **zero rows were
  written**. The write path now keeps only the attributes the table actually has, so a pending
  migration degrades (the newest fields stay empty) instead of taking feedback down, and logs one
  warning naming the migration. Run `php artisan migrate` to add the column itself.

## [0.10.17] — 2026-10-02

### Added
- **A local bridge in the MCP server** (`packages/mcp/src/bridge/`), bound to `127.0.0.1` only, so the
  browser and an agent process can finally see each other: `POST /selection` ingests an element's
  context, `/selection/latest` and `/selection/history` read it back, and the store is a bounded ring
  (default 50) with `correlationId` lookup.
- **Strict ingest validation** — a half-formed selection is worse than a rejected one, so required
  fields are required, optional fields are type-checked, and unknown keys are dropped rather than
  passed on as "element context".
- **An agent registry with heartbeat.** Agents register with `(name, type, workspace)`, are evicted
  after 30s of silence (swept every 10s), and their ids are derived from the identity so a restart
  lands on the same row instead of leaving a ghost in the picker.
- **SSE** on `/events`, with `/thread-updates` as the thread-only view and a 15s keep-alive comment.
  `update_status` and `propose_change` publish to it, so the panel updates in place.
- CORS limited to `chrome-extension://` and loopback origins; request bodies capped; a busy port is
  retried five times, then logged and skipped rather than fatal; graceful shutdown on SIGINT/SIGTERM.

### Fixed
- The MCP server could not start from a source checkout at all — two classes used constructor parameter
  properties, which Node's strip-only TypeScript mode rejects.

## [0.10.16] — 2026-10-02

### Added
- **Generate a change and iterate on it.** `init({ generate })` adds a Generate pane: a sandboxed
  preview, an opacity slider comparing it against the original, undo, prev/next iteration history
  and a refine/revise input. `iteration.ts` in `@loupekit/shared` is the pure history behind it.
- **Local-AI configuration** — endpoint + model in the project manager, with a real connection check
  against an OpenAI-compatible `/v1/models`.
- **An access gate** — without a generator the pane offers *Request access to generate* through
  `init({ onRequestAccess })`.
- **Consent-gated agent navigation.** `requestNavigation(url)` shows who wants to go where and why,
  and nothing navigates without an explicit grant; `javascript:`/`file:` are refused; decisions are
  kept.
- **Dictation** in the composer where `SpeechRecognition` exists, and **extension context menus**
  (page / selection / image / video / audio / link / editable) plus show-hide per site.

### Fixed
- The preview plane collapsed to two pixels on threads without a screenshot.
- A generated fragment rendered as a dark box — the plane gives it a white surface now.

### Not in this release
- Notifications (#64) — they need the bridge daemon (#11) to have something to notify about.

## [0.10.15] — 2026-10-02

### Added
- **A thread's change has a lifecycle.** `Comment.pr` records the pull request carrying a fix
  (`number`, `url`, `state`, `checksPassed`, `checksTotal`) and `lifecycle()` turns that plus the
  stage into one chip: **Sent to agent → In PR → Review preview → Reviewed**. A thread with nothing
  attached wears no badge.
- **PR chips and a checks meter** on every card — the number is a monospace chip linking out, and the
  meter's bar reflects the fraction, not just the count.
- **A review banner.** Threads in In Review lead with *Waiting on your review* plus **Approve** and
  **Add comment**. Approving resolves the thread and logs to the Activity feed: an agent moves work to
  In Review, only a human closes it.
- **An origin compare.** *Show original* puts the original request (text + element HTML) beside
  Claude's proposal (notes + HTML + CSS).
- **A review strip** above the list counting what is waiting, with a button to filter to it.
- **`pr` stored end to end** — additive columns on the server and in the Laravel package, accepted on
  create and PATCH. A non-object `pr` is dropped rather than stored.

### Fixed
- A card's header row overflowed once it carried a lifecycle chip and a PR chip; it now wraps, and the
  "element moved/removed" badge is "moved" with the full wording on hover.
- A resolved thread no longer wears two green pills saying the same thing.

### Not in this release
- The Team tab and access requests from #61 — those need the workspaces model (0.17) and auth (0.18).

## [0.10.14] — 2026-10-02

### Added
- **A reusable tab API.** `init({ tabs: [...] })` registers host sidebar pages. Each tab gets a
  `LoupeTabContext` (projectKey, apiBase, user, comments, url, version, plus `track`/`open`/`close`)
  and returns markup or an element. A tab that throws renders an error card instead of taking the
  panel down.
- **The Connect Claude page is now opt-in** — `tabs: [connectTab()]`, which also restores the FAB
  shortcut. It is the worked example of the API.
- **An in-panel Activity Monitor** — status dot (idle/working/error), collapsible session summary,
  micro-stats, tool chips that filter the feed, and a live feed that pauses as you scroll back. With
  nothing connected it explains rather than erroring.
- **A public activity seam** — `trackActivity()`, `setActivityStatus()`, `clearActivity()`.
  Loupe's own operations feed the same stream.
- **The running package version in the UI** — Home footer and settings menu (which also shows
  server/offline mode).
- **A project manager** — link the page to a repository from a host-supplied searchable list, and
  add/validate/remove environment URLs. Scope chips now carry this-page and project counts.

### Changed
- The sidebar is `Home · Comments · Activity` plus whatever the host registers; the guided tour is
  five steps.

### Fixed
- A host tab reporting an event during build hit the Activity view before its markup existed and was
  replaced by an error card; the monitor now keeps early events and paints them when it is built.
- The project popover anchored to the panel instead of its row, rendering below the viewport.

## [0.10.13] — 2026-10-02

### Added
- **A minimize bar.** The header's minimize button collapses the panel to a one-line context strip
  (`3 open on this page`) that restores on click.
- **A dock-position menu.** One button opening a 2x2 grid of the four layouts — left, bottom, right,
  float — with the active layout marked.
- **Accent colours.** Five presets (indigo, violet, teal, amber, rose) applied as an inline
  `--accent` custom property, so they follow dark/light.
- **A settings dropdown** — accents, visibility switches for **hover hints**, **markers** and
  **page paths**, and *Restart tour*.
- **A guided spotlight tour**, four steps, run once on first open, skippable and replayable. The
  spotlight is a `box-shadow` cut-out over a click-through overlay, so it never traps anyone.
- **Contextual hint cards**, one per view, shown once and dismissible, with a *Turn off hints* link
  that silences the whole help layer.

### Fixed
- **A malformed stored anchor no longer takes the panel down.** `resolveAnchor` reads `attrs`,
  `rect` and `viewport` off the anchor; a row written by an older client (or by hand) can be missing
  them, and `Object.keys(undefined)` threw — aborting `start()` entirely (no pins, no list, no tour).
  The scorer now defaults those fields and a failing anchor is isolated to its own comment.

## [0.10.12] — 2026-10-02

### Added
- **The panel opens on a Home overview.** The widget's sidebar is now three pages — **Home · Comments ·
  Connect Claude** — and it leads with Home: four stat tiles (**Open**, **Needs you** (`in_review`),
  **Resolved**, **Stale** = open over a week) that each narrow the list, a this-page ↔ whole-project
  **scope switch**, a one-click **Pin feedback**, and the most recent feedback.
- **The project scope is a timeline.** **All** lists the whole project's feedback, newest first and
  **grouped by day** (`Today`, `Yesterday`, …), with a repo filter once more than one repo is in play.
- **`StorageAdapter.listAll()`** — every comment in a project, across pages (HTTP and offline).

### Fixed
- **Offline mode could not update or delete a comment once the panel had saved state.**
  `LocalStorageAdapter` treated every `loupe:` key as a comment list, but `loupe:dock` holds panel
  state as an object, so `.findIndex` threw. It now skips that key and tolerates non-array values.

## [0.10.11] — 2026-10-02

### Added
- **The card leads with the captured pixels.** A card now opens with its screenshot (or a recording's
  poster frame) above the text. The screenshot is not repeated on expand — expanding reveals the
  recording player and any attachments.
- **Copy for agent.** Every card has a one-click brief — stage, priority, change type, repo/branch,
  page, target selector, the element HTML and its computed styles — the same context MCP's
  `get_comment` returns, as pasteable Markdown.
- **Compact density.** A header toggle trades the media strip and padding for scanability on a long
  board; the choice persists.
- **A loading state.** The board says _Loading feedback…_ on first paint instead of showing an empty
  board.

### Changed
- **A card is a keyboard-reachable disclosure** — focusable, `role="button"`, `aria-expanded`, and
  `Enter` / `Space` to expand. Each card shows its repo/branch as a chip when it has one.

## [0.10.10] — 2026-10-02

### Added
- **Branch-aware threads.** A comment now records the **repo** and **branch** it was filed against.
  The widget takes both from `init({ repo, branch })`, the API and dashboard store and filter them,
  and both MCP servers report them per item and accept them as filters.
- **Filtering moves into SQL.** `GET /v1/comments` (and the matching Laravel route) now accept
  `repo`, `branch`, `status`, `priority`, `changeType`, `kind` and `q` — so a board with thousands of
  rows never ships them all to the client. A stage filter still matches the legacy `open` / `done`
  rows.
- **Saved views.** The board gains Repo and Branch filters plus a view switcher — **All feedback**,
  **Needs you (In Review)**, **Critical only**, **Not linked to a repo** — remembered in
  `localStorage` and reflected in the URL (`?view=…`), so a filtered board is shareable as a link.

## [0.10.9] — 2026-10-02

### Added
- **Priorities and change types on every comment.** A comment now carries a **priority**
  (critical → low, default medium) and a **change type** (frontend / backend / api / other, default
  other). The reporter picks both in the widget composer; the board shows them as chips and
  re-triages straight from the card. `COMMENT_PRIORITIES` / `PRIORITY_RANK` / `CHANGE_TYPES` and the
  `normalize*` helpers in `@loupekit/shared` are the one source of truth, mirrored in Laravel by
  `Loupekit\Loupe\Support\Triage`.
- **Filter and sort by them.** The board gains Priority and Type filters and a "Priority" sort
  (most urgent first), and both MCP servers report both fields per comment and accept them as
  filters — so an agent can start with what actually matters.

### Changed
- **Existing rows need no backfill.** A comment written before this release has no triage
  metadata; every read path defaults it to **Medium · Other**, and an unrecognised value is coerced
  the same way instead of being stored raw.

## [0.10.8] — 2026-10-02

### Added
- **The board is five stages, not three.** A comment now moves through **Queue → To Do → In
  Progress → In Review → Resolved** instead of open / in_progress / done. The extra columns let a
  team tell "not triaged yet" apart from "waiting on me" and "waiting on a preview" — and they give
  the agent handoff somewhere to land: an agent may move a comment to **In Review**, but only a
  person resolves it. `COMMENT_STAGES` / `STAGE_LABELS` / `normalizeStatus()` in
  `@loupekit/shared` are the one source of truth, mirrored in Laravel by
  `Loupekit\Loupe\Support\Stages`.

### Changed
- **`Comment.status` is now one of the five stages**, and the dashboard board is five columns with
  a swatch per stage. Rows written before the board are migrated (`open` → `queue`,
  `done` → `resolved`; `in_progress` unchanged) by the server's `migrate()` and by a new Laravel
  migration, and every read path normalizes as it reads — so a pre-board row still lands on a
  column even if the migration has not run yet.
- **The old names still work.** The HTTP API, the SDK and both MCP servers (`list_comments`
  filtering, `update_status`) normalize `open` / `done` onto the board; anything unrecognised lands
  in **Queue** rather than falling off it.
- **`update_status` guidance for agents changed:** move a comment to **In Review** when a change is
  ready for a human, and never set **Resolved** yourself.

## [0.10.7] — 2026-10-02

### Changed
- **Laravel: the package supports PHP 8.2+ (was 8.4+).** The constraint was `^8.4` with only
  8.4 in CI, which locked out most real apps. Laravel 11/12 need PHP ^8.2 (13 needs ^8.3) and
  there is no 8.4-only syntax in the package, so the floor is now `^8.2` — and the CI matrix
  tests it: 8.2 · Laravel 11/12, 8.3 · 11/12/13, 8.4 · 11/12/13.

### Added
- **`loupe:install` says when the app has nobody to sign in.** Laravel 11+ ships no auth
  scaffolding and Loupe only shows the widget to an authenticated user, so a fresh install
  looked broken with no explanation. The installer warns, and the README states the
  prerequisite up front.
- **A stranger test in CI** (`packages/laravel/bin/stranger-test.sh`): creates a brand-new
  Laravel app, installs the working tree, wires it up per the docs, and asserts the widget
  renders for a signed-in user but not for a guest, the dashboard never 5xxs, the versioned
  SDK downloads, and a comment posts and lists back.

## [0.10.6] — 2026-10-02

### Added
- **The collapsed widget is a quick-action FAB cluster** (`@loupekit/sdk`). The single launcher button is replaced by a primary brand button carrying the live comment count, plus four quick actions — **Pin comment**, **Note**, **Markers** and **Connect Claude** — each with a hover label, a chevron that flips on expand, and a staggered reveal that is switched off under `prefers-reduced-motion`.

### Changed
- **Markers can be hidden without discarding them.** The new quick action hides every pin on the page and remembers the choice in `loupe:dock` beside the rest of the panel state, so a reporter can read the page with the pins out of the way.
- **The primary FAB expands the quick actions** rather than opening the panel directly; opening the panel is a quick action (`Pin comment` or `Note`), or `Connect Claude` to land straight on the MCP setup page. The panel itself is unchanged.

## [0.10.5] — 2026-10-02

### Fixed
- **A fresh Laravel app no longer 500s on `/loupe/dashboard`.** Found by installing the
  package as a stranger would in a brand-new app: Laravel 11+ ships no auth scaffolding, so
  there is no `login` route — and the auth middleware's `AuthenticationException` becomes a
  redirect to it, which threw `Route [login] not defined`. A browser guest now gets a **403
  that says what to do**; apps with a login route are unchanged; JSON still gets 401.

## [0.10.4] — 2026-10-02

### Fixed
- **An iPhone screen recording reaches the ticket as a playable video.** The blob MIME maps
  knew png/jpeg/webp/gif/webm/mp4 but not `video/quicktime` — what iOS hands a file picker
  for a screen recording — and unmapped values fall back to `png`, so the clip arrived as a
  broken image. `video/quicktime`, `image/heic` and `image/heif` are now mapped (Laravel
  package and Node server).

## [0.10.3] — 2026-10-02

### Fixed
- **The Camera tool is gone.** It opened the phone's camera, so the clip filmed the room
  instead of the screen. It was added on the belief that `getDisplayMedia` was an iOS gap;
  it is not — **no mobile browser supports it**, so in-page screen recording is
  desktop-only. Record is now offered only where the API genuinely exists (desktop), and on
  a phone the **Video** tool opens the picker for a clip the phone's own screen recorder
  produced — with no `capture` attribute, which was what forced the camera open.

## [0.10.2] — 2026-10-02

### Fixed
- **A phone in "Request Desktop Site" mode is recognised as touch again.** Detection keyed
  off `(pointer: coarse)` alone and a desktop-mode phone reports a **fine** pointer, so
  those users got the mouse path: a focus-grabbing composer (keyboard over the page) and a
  drag-select that fought the page scroll. It now also accepts `(hover: none)` and a
  touch-capable screen (`maxTouchPoints` / `ontouchstart`).
- **Video on iOS, via the camera.** Every iOS browser is WebKit, which has no
  `getDisplayMedia` — screen recording is impossible there, so the tool was hidden and iOS
  had no video at all. Touch devices without it now get a **Camera** tool: one tap opens
  the phone's recorder and the clip is attached to the composer.

### Added
- Every comment records `viewport.{v, touch, coarse, gdm}` — the SDK build that produced it
  and what the browser could do, so a "still broken" report can be checked against facts.

## [0.10.1] — 2026-10-02

### Fixed
- **Record works on a phone again.** 0.10.0 hid the tool on every coarse pointer: right
  for iOS Safari (no `getDisplayMedia` at all), wrong for **Android Chrome**, which can
  capture the screen. Record is now offered wherever `getDisplayMedia` exists; on touch,
  tapping it records the **whole screen** (no box to drag), the tap-to-**Stop** pill ends
  it, and the composer opens with the video attached.

## [0.10.0] — 2026-10-02

### Added
- **A touch-first capture flow.** On a phone the Region tool captures the **visible
  viewport** in one tap and opens the composer with the screenshot already attached —
  scroll to what you mean first, then tap Region.
- The composer is a **bottom sheet** on small screens (full width, thumb-reachable,
  scrollable when the keyboard is up).

### Fixed
- **The composer no longer steals focus on touch** (no keyboard over the page).
- **Region/Record no longer lock page scrolling** (`touch-action: none` removed).
- **Record is not offered on touch** — no `getDisplayMedia` on iOS Safari, and no pointer
  to drag a selection box.

## [0.9.3] — 2026-10-02

### Fixed
- **Laravel: `config('loupe.user_resolver')` may be a class-string.** A Closure cannot be
  serialized, so `php artisan config:cache` failed ("the value at loupe.user_resolver is
  non-serializable") — and since config:cache boots the providers before serializing, a
  Closure injected at runtime broke it too, leaving the app with no config cache.

## [0.9.2] — 2026-10-02

### Fixed
- **The widget is usable by touch.** Inspect, Region and Record listened for
  `mousemove`/`mousedown`/`mouseup` — which a touch drag never fires — so on a phone a
  region could not be drawn and Inspect gave no highlight to aim with. The selection layer
  now uses **Pointer Events** (mouse, touch and pen); the page cannot scroll mid-drag
  (`touch-action: none` only while a drag-select tool is active); and Inspect highlights on
  **finger-down**, since touch has no hover.
- **Record is hidden where `getDisplayMedia` is unavailable** (e.g. iOS Safari) instead of
  being a button that can never work.

## [0.9.1] — 2026-10-01

### Fixed
- **Laravel: a custom `config('loupe.user_resolver')` is honoured by the identity check.**
  The widget posts the identity it was handed; the check compared it against the raw session
  user instead, so a host app that describes a different identity — e.g. attributing comments
  made while an admin impersonates a user to the admin — was rejected with *"cannot post as
  another user"*. The check and `author_id` now use the described identity.

  This is the seam behind ConvertedOrders' impersonation support: the widget stays available
  while impersonating, and the comment (and its Hub issue) belongs to the administrator, not
  the impersonated account.

## [0.9.0] — 2026-10-01

An issue form in the widget: a title, a description, and multiple attachments.

### Added
- **A real issue form** — the composer takes a **Title** and a **Description**, plus
  **Attachments** (several images and/or videos, with size caps). Free notes get the same form.
- **Search** and **collapsible comment cards** in the widget list and on the dashboard board,
  with kind/device filters and a newest/oldest sort.
- **MCP**: `get_comment` reports the title and every attachment and embeds each image
  attachment as a real image block; `list_comments` reports the title and attachment count.
- **Laravel**: `title` and `attachments` columns on `loupe_comments`.

### Removed
- **"Copy for Claude"** in the widget and the dashboard — the MCP `get_comment` tool carries
  more than the clipboard prompt did.

### Changed
- Tickets filed from a Loupe Hub issue keep the element HTML **out of the description** and in
  a `loupe_context` column (available to the tech team and to Claude); every image **and video**
  attachment is attached to the ticket, and videos play in the ticket drawer.

## [0.8.1] — 2026-10-01

Versioned Laravel asset URLs, so an upgrade can't be served stale from a CDN cache.

### Fixed
- **The Laravel widget and dashboard asset URLs are versioned** (`…/loupe.js?v=…`). A new build
  is a new URL, so a CDN edge (e.g. Cloudflare) or a browser can no longer keep serving the
  previous SDK after an upgrade — the cause of the Record tool going missing behind Cloudflare.
  See [Changelog](Changelog) and the repo's `CHANGELOG.md` for the full entry.

## [0.8.0] — 2026-09-24

Loupe Hub: route feedback to your team's webhook, gated by organization membership.

### Added
- **Loupe Hub** (`packages/hub`, private) — a minimal hosted service with Google sign-in.
  Organization owners add allowed members (Google emails and/or one email domain) and create
  projects with a Project ID (`prj_…`), Project Secret (`psk_…`), webhook URL and webhook
  signing secret (`whs_…`), shown once and rotatable. `POST /v1/issues` verifies the project
  HMAC (±5 min), checks the submitter belongs to the organization (`403` otherwise) and forwards
  the issue to the project webhook, signed, with a 10 s timeout and 3 attempts. The dashboard
  lists the last 20 deliveries. Includes GCP deploy scripts (e2-micro, Node 24, Postgres 16,
  Caddy HTTPS, systemd). See [Loupe Hub](Loupe-Hub).
- **Laravel → Hub forwarding** — new `loupe.hub.*` config (`LOUPE_HUB_URL`,
  `LOUPE_PROJECT_ID`, `LOUPE_PROJECT_SECRET`). When all three are set, each new comment
  dispatches a queued `SendToHub` job signed with the Project Secret and carrying the
  logged-in user's email. Hub failures are logged and never break comment creation.

## [0.7.0] — 2026-07-20

Close the loop with Claude, plus screen recording and a two-page sidebar.

### Added
- **Claude modification loop** — MCP `get_comment` now returns the **actual screenshot as an
  image** (not just a URL) with the element HTML & computed styles, and a new
  `propose_change(id, html, css?, notes?)` tool writes Claude's **modified HTML/CSS back** onto
  the comment. The dashboard shows it as copyable code plus a **live before/after preview**
  (sandboxed iframe). Mirrored in the Laravel MCP server.
- **Screen recording** — a new **Record** tool captures a screen video of a drag-selected
  region (same UX as Region) via `getDisplayMedia` + canvas crop, saved as `.webm`
  (duration-capped, Stop button). Plays back inline in the widget and dashboard. Overridable
  via the `captureRecording` config seam.
- **Two-page sidebar** on both the widget dock and the dashboard — **Comments** and
  **Connect Claude** (MCP setup steps) — plus an "Integrates with" row
  (GitHub / Slack / Telegram / Linear). The widget list no longer shows the author name.

### Changed
- **Data model (additive)** — `Comment` gains `recording` and `proposal`; new nullable columns
  on both the Node and Laravel schemas; blob storage carries a content type (serves
  `video/webm` as well as `image/png`; legacy ext-less ids resolve to png). Back-compat —
  drop-in upgrade.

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
