# Changelog

This page lists the headline changes in recent Loupe releases. The full history, with every entry back to 0.1.0, is in [`CHANGELOG.md`](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md) in the repository. That file is the source of truth; this page summarizes it.

Loupe follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html), and the changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Each release is published as a [GitHub Release](https://github.com/mohamed-ashraf-elsaed/loupe/releases). For how a release is cut, see [Releases & Versioning](Releases).

Terms used on this page:

- **`{path}`**: the route prefix of the Laravel package. Set it with `LOUPE_PATH`; the default is `loupe`. Every Laravel route on this page sits under it, so `{path}/v1/people` is `/loupe/v1/people` by default.
- **Widget**, **panel**, **Home**, **Comments**, **Activity** and **Chat**: the parts of the Loupe UI. See [Features](Features#the-panel).
- **Ingest**: Hub's ingest endpoint, `POST /v1/issues`, which accepts a ticket from the sending app.

| Version | Date | Theme |
|---|---|---|
| [0.17.0](#0170--2026-12-17) | 2026-12-17 | Private screenshots on Laravel (optional) |
| [0.15.2](#0152--2026-12-16) | 2026-12-16 | Laravel MCP moves to `laravel/mcp` ^1.2.1 (security) |
| [0.15.1](#0151--2026-12-15) | 2026-12-15 | Cheaper widget polling on Laravel (conditional GETs) |
| [0.15.0](#0150--2026-11-01) | 2026-11-01 | Laravel 11 dropped; docs move to loupe.mohamedashrafelsaed.com |
| [0.14.2](#0142--2026-10-08) | 2026-10-08 | Recording, top-layer panel and submit fixes in the widget |
| [0.14.1](#0141--2026-10-06) | 2026-10-06 | Hub delivery hardening, MCP server fixes, rewritten docs |
| [0.14.0](#0140--2026-10-05) | 2026-10-05 | Act from Home, Comments filters, collapsible day groups |
| [0.13.1](#0131--2026-10-05) | 2026-10-05 | The widget refreshes every 10 seconds |
| [0.13.0](#0130--2026-10-04) | 2026-10-04 | Two-way sync between projects; replies and mentions on Laravel |
| [0.12.0](#0120--2026-10-04) | 2026-10-04 | Tickets between projects; live Activity on Laravel |

## 0.17.0 — 2026-12-17

**Security**

- **Laravel:** the screenshot read route `GET {path}/v1/blobs/{id}` can be protected. Set `loupe.middleware.blobs` to a stack such as `['web', 'loupe.auth']`; Loupe adds `loupe.authorize:use`, so a guest is sent to log in (401 for JSON), a signed-in user without the `use` ability gets 403, and the file is sent with `Cache-Control: private, no-store, max-age=0`. Pair it with a private `loupe.disk`. The default (`null`) keeps the route public, as before. Every answer now carries `X-Content-Type-Options: nosniff`. See [Keep screenshots private](Laravel#keep-screenshots-private-optional).

## 0.15.2 — 2026-12-16

**Security**

- **Laravel:** the optional `laravel/mcp` dependency is now `^1.2.1`. Composer refuses every 0.8 release because of security advisories (PKSA-5q4v-xk3h-245g, PKSA-88pq-9bwm-q4nh, PKSA-dy2g-9q4m-kp74), and 1.2.1 is the first clean version. The four MCP tools work unchanged: `php artisan mcp:start loupe` answers both the 1.x `server/discover` handshake and older clients that open with `initialize`. Install it with `composer require laravel/mcp:^1.2.1`.

## 0.15.1 — 2026-12-15

**Changed**

- **Laravel:** `GET {path}/v1/comments` and `GET {path}/v1/notifications` answer conditional requests. The response carries an `ETag` built from a cheap marker of the list and `Cache-Control: private, no-cache`, so the browser revalidates every poll and an unchanged list is an empty `304` that loads no rows. A change shows on the next poll; a raw write that leaves the timestamps alone shows within a minute. The SDK needs no change.

## 0.15.0 — 2026-11-01

**Removed**

- **Laravel 11 support in `loupekit/laravel`.** The package now requires the `illuminate/*` components at `^12.0|^13.0`. Composer 2.9 and later refuses every Laravel 11 release, because each one is affected by security advisories that have no fixed 11.x version. To stay on Laravel 11, pin `loupekit/laravel` to `^0.14`. Laravel 10 was never supported.

**Changed**

- **The documentation site moved to [loupe.mohamedashrafelsaed.com](https://loupe.mohamedashrafelsaed.com/).** The paths stay the same.
- **Package metadata points at the author's site.** `@loupekit/sdk`, `@loupekit/mcp`, `@loupekit/shared` and `loupekit/laravel` list `https://mohamedashrafelsaed.com/projects/loupe/` as their homepage, and their author entry links to [mohamedashrafelsaed.com](https://mohamedashrafelsaed.com). No code changed.

## 0.14.2 — 2026-10-08

**Fixed**

- **A recording no longer ends without explanation.** The recording pill shows the elapsed `m:ss`, the duration cap is 60s (`recordMaxMs`), a 16 MiB size guard (`recordMaxBytes`) keeps the clip shippable, and when the recorder stops itself the panel says why.
- **The widget is hidden while recording**, so the panel, launcher and pins are no longer filmed.
- **A host app's `<dialog>` can no longer cover the panel.** The widget joins the browser's top layer as a `popover="manual"`.
- **Submitting no longer hangs on "Saving…"** when a save fails, and submit is faster: the element screenshot is captured in the background, and uploads run in parallel.
- **A region comment no longer carries a container's whole text** in its anchor.

## 0.14.1 — 2026-10-06

**Security**

- **Hub no longer posts to private addresses.** Hub resolves the host of every webhook URL, inbound URL and `reply_url` it delivers to. It refuses loopback, private, link-local, carrier-grade NAT, multicast and reserved addresses. The check runs in the connection's own DNS lookup, so a host that answers with a private address later is still refused. For local development only, set `HUB_ALLOW_PRIVATE_URLS=1` in the environment of the Hub process when you start it:

  ```bash
  HUB_ALLOW_PRIVATE_URLS=1 node packages/hub/index.ts
  ```

  Never set it in production. See [Loupe Hub](Loupe-Hub#security).
- **Hub keeps a `reply_url` only when it points at the package's receiver.** The path must end in `/v1/hub/inbound` and the URL must carry no credentials. When the source project has an inbound URL, the `reply_url` must share its origin. Hub checks again before each update, so stored values are covered too.

**Fixed**

- **`npx -y @loupekit/mcp` starts again.** `@loupekit/mcp` now lists `@loupekit/shared` under `dependencies`. In 0.14.0 it was only a development dependency, so npm did not install it and the server exited with `ERR_MODULE_NOT_FOUND`.
- **`get_recent_events` works.** In 0.14.0 the MCP tool failed on every call, because its handler read a variable before it was defined.
- **`update_status` refuses `resolved`.** Its description always said that only a person resolves a comment. The tool now refuses `resolved` (and the legacy `done`) and changes nothing. An agent sets `in_review` or calls `mark_thread_addressed` instead.

**Documentation**

- The documentation was rewritten as tutorials, how-to guides, reference pages and explanations, with new screenshots, together with the package READMEs, the site and this wiki.

## 0.14.0 — 2026-10-05

**Added**

- **Act from Home.** Each row in the Recent list on [Home](Features#the-panel) has Resolve (or Reopen), Open and Delete buttons. Delete asks once ("Confirm delete") before it acts.
- **Status filter and sort order on Comments.** One menu narrows the list to a single status. The other orders it newest first, oldest first, or in page order. Both are remembered per browser.
- **Collapsible day groups.** Click a day header, such as "Today" or "3 days ago", to fold that day's comments. Each header shows how many comments it holds.

**Fixed**

- Resolving, reopening or deleting a comment updates the "All" list and the Home feed at once.

## 0.13.1 — 2026-10-05

**Fixed**

- **The widget updates without a page reload.** Every 10 seconds the [panel](Features#the-panel) re-reads the page's comments, the All list once it has been loaded, every loaded thread and the mentions inbox. It pauses while the tab is hidden and skips a read while you type in a reply or comment box. A reply that is still sending, or that failed and shows Retry, stays on screen.

## 0.13.0 — 2026-10-04

**Added**

- **Two-way sync between projects.** After Hub delivers a ticket, a status change in the receiving app moves the sender's card. Its chip then shows the receiver's reference and status, for example `→ Tracker · TCK-42 · In Progress`; when the receiver supplies its own label, the chip shows that label instead. A reply on either side appears in the other side's thread with a `from <project>` tag. The receiving project owns the status.
- **Hub relays updates.** Ingest stores the sender's `reply_url`. The new `POST /v1/issues/{id}/updates` takes a status or a reply from either project and sends it to the other. A project that is not part of the delivery gets 403.
- **Replies, reactions, mentions and the inbox on Laravel.** The package serves `{path}/v1/comments/{id}/messages`, `{path}/v1/comments/{id}/reactions`, `{path}/v1/comments/{id}/messages/{messageId}/reactions`, `{path}/v1/people` and `{path}/v1/notifications`. People are the users of the configured guards (`loupe.guards`) whose email is in `loupe.allowed_emails` (`LOUPE_ALLOWED_EMAILS`), plus everyone who has written in this project's threads. Set `loupe.people_resolver` to supply your own list.
- **Events for host apps:** `CommentCreated`, `CommentStatusChanged`, `CommentDeleted`, `MessageAdded` and `HubUpdateReceived`. `CommentCreated`, `CommentStatusChanged`, `CommentDeleted` and `MessageAdded` fire from Eloquent, so direct model saves trigger them too. `HubUpdateReceived` fires when Hub delivers an update.
- **`Loupe::reply()` and `Loupe::describeTicket()`** let a host add a reply from its own tracker and describe its next status change.

**Changed**

- `PATCH {path}/v1/comments/{id}` answers 422 for a status that is not a board stage (`queue`, `todo`, `in_progress`, `in_review`, `resolved`) or a legacy alias (`open`, `done`). It used to move the comment to the queue.
- Only the author or an admin can delete a comment. An admin is a user who passes the dashboard authorization (the `admin` ability; see [Authentication](Authentication#laravel-package-the-session)). Anyone else gets 403.
- Three migrations create `loupe_messages`, `loupe_reactions` and `loupe_notifications`.
- Hub adds the `deliveries.reply_url` column on start. Tickets sent before this release have no reply URL, so the receiver's updates for them answer `delivery: "none"`.

**Upgrading**

1. Follow [Laravel: Upgrade](Laravel#upgrade). Publish the migrations with `php artisan vendor:publish --tag=loupe-migrations` before you run `php artisan migrate`.

   You should see three migrations run: `2024_01_01_000010_create_loupe_messages_table`, `2024_01_01_000011_create_loupe_reactions_table` and `2024_01_01_000012_create_loupe_notifications_table`.
2. If you run your own Hub, redeploy it with the steps in [Upgrade Loupe: Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/upgrade.md#loupe-hub). For how Hub routes updates, see [Loupe Hub](Loupe-Hub#two-way-updates).

## 0.12.0 — 2026-10-04

**Added**

- **Tickets between projects.** In Loupe Hub, give a receiving project an Inbound URL, then choose it under "Send tickets to" on each sending project. Hub signs each delivery with the receiver's own secret. The receiver shows a `from <project>` chip. The sender shows `→ <project>`, and `→ <project> failed`, in red, when delivery failed.
- **A receiver in the Laravel package.** `POST {path}/v1/hub/inbound` verifies the Hub signature over the raw body, rejects other projects, timestamps more than 5 minutes off and bodies over 6 MB, stores each issue id once, and fires `Loupekit\Loupe\Events\TicketReceived`.
- **The organization in the panel.** `GET {path}/v1/org` reads the project and its organization from Hub's new `GET /v1/projects`, cached for 5 minutes. The Home project chip reads "Project · Organization".
- **Live Activity on Laravel.** The package records comment and ticket events in a new `loupe_activity` table and serves them at `GET {path}/v1/activity`. The panel polls it every 15 seconds while [Activity](Features#the-panel) is open. Rows older than `loupe.activity.retention_days` (30) are pruned. `LOUPE_ACTIVITY=false` turns recording off.
- **The `chat` option.** `init({ chat: true })` turns the experimental [Chat page](Features#the-panel) on.
- The Laravel package's [MCP](MCP-Integration) (Model Context Protocol) server: its `list_comments` tool reports `from` and `sentTo` for tickets between projects.

**Changed**

- Chat is off by default.
- Activity shows "Live" or "Offline" when the backend has a feed. Activity shows "Monitor unavailable" only when the backend has no activity feed.
- The Hub webhook URL is optional. Hub sends to the destination project when one is set; otherwise to the webhook; otherwise nowhere. Ingest answers `202 { id, delivery: "ok" | "failed" | "none", destination? }`.
- Two migrations add `source` and `forwarded` to `loupe_comments` and create `loupe_activity`. The package keeps working before you run them, but it skips the new columns and records no activity.

**Removed**

- **Repository linking.** The `repo`, `branch` and `repos` options are gone, with the repo picker and the board's repo filter. Existing comments keep their `repo` and `branch` fields.

**Upgrading**

1. Follow [Laravel: Upgrade](Laravel#upgrade). Publish the migrations with `php artisan vendor:publish --tag=loupe-migrations` before you run `php artisan migrate`.

   You should see two migrations run: `2024_01_01_000008_add_source_and_forwarded_to_loupe_comments` and `2024_01_01_000009_create_loupe_activity_table`.
2. Remove `repo`, `branch` and `repos` from your `init()` call. The SDK no longer reads them, and TypeScript rejects them because `LoupeConfig` no longer declares them.
3. If you forward to your own Hub, redeploy it with the steps in [Upgrade Loupe: Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/upgrade.md#loupe-hub).

## Older releases

For 0.11.1 and earlier, read [`CHANGELOG.md`](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md).

## Related pages

- [Releases & Versioning](Releases): how versions are tagged and published.
- [Loupe Hub](Loupe-Hub): routing tickets between projects.
- [Laravel](Laravel): the `loupekit/laravel` package.
- [Features](Features): what each part of the widget does.
- [MCP Integration](MCP-Integration): connect an AI coding agent.
