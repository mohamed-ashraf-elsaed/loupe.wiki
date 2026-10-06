# Architecture

This page explains how the Loupe packages fit together and how a comment moves through them. For the full explanation, read [docs/ARCHITECTURE.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/ARCHITECTURE.md). The wiki also covers two topics in depth: [Re-anchoring](Re-anchoring) and [Authentication](Authentication).

## Terms

| Term | Meaning |
|---|---|
| *Comment* | One piece of feedback pinned to a page. Each comment carries a conversation, called its *thread*. |
| *Project* | The scope comments belong to, identified by a project key such as `pk_demo_acme`. |
| *Project secret* | The server-side secret of a project. The server checks it to authenticate admin requests and to verify a signed user id. |
| *Anchor* | What the widget records about the element you picked, so it can find that element again after the page changes. See [Re-anchoring](Re-anchoring). |
| *Stage* | Where a comment sits on the board: Queue, To Do, In Progress, In Review or Resolved. |
| *MCP* | Model Context Protocol, the protocol an AI agent such as Claude Code uses to call Loupe's tools. See [MCP Integration](MCP-Integration). |
| *Bridge* | A small local HTTP server that the MCP server starts on `127.0.0.1:9800`. A widget uses it only when you set the SDK's `bridge` option to its URL. |
| *SSE* | Server-sent events: a one-way stream from a server to the browser. |
| *Ticket* | A comment while it travels between projects through Loupe Hub. |

## Overview

```mermaid
flowchart LR
  SDK["@loupekit/sdk widget<br/>(or the extension)"] -->|"X-Loupe-User + X-Loupe-Hmac"| API["@loupekit/server<br/>API, Postgres, blobs"]
  SDK -->|"session cookie + CSRF"| LARA["loupekit/laravel<br/>inside your app"]
  DASH["Kanban dashboard"] -->|"X-Loupe-Admin"| API
  MCP["@loupekit/mcp + local bridge"] -->|"X-Loupe-Admin"| API
  AGENT["MCP client, e.g. Claude Code"] <-->|"MCP tools over stdio"| MCP
  SDK -.->|"presence, SSE"| MCP
  LARA <-->|"signed tickets and updates"| HUB["Loupe Hub"]
```

The browser extension injects the same SDK core into a tab, so it talks to the backend the same way the widget does. The Laravel package is the Hub client that ships with Loupe: it sends tickets to Hub and receives them on `POST v1/hub/inbound`. Any other app must sign its requests to Hub itself.

## Components

| Component | What it does | Reference |
|---|---|---|
| `@loupekit/sdk` | The widget. Mounts in a shadow root (an isolated DOM subtree, so page styles do not leak in) on `#loupe-root`, and talks to a backend through a `StorageAdapter`: HTTP when `apiBase` is set, `localStorage` otherwise. | [SDK](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/sdk.md) |
| `@loupekit/shared` | Types and pure helpers every package agrees on: the `Comment` shape, the five stages, `normalizeUrl`, mentions, reactions, presence. | [Shared types](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/shared.md) |
| `@loupekit/server` | A `node:http` API on port 8787 with Postgres, blobs on disk, Slack and Telegram integrations, and static hosting of the dashboard, demo and SDK. Without `DATABASE_URL` it uses PGlite, a Postgres engine embedded in the process. | [Local server](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/server.md) |
| `@loupekit/dashboard` | Kanban board with one column per stage: Queue, To Do, In Progress, In Review, Resolved. | [Local server](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/server.md) |
| `@loupekit/mcp` | 19 MCP tools over stdio, plus the bridge on `127.0.0.1:9800` for presence, live threads and the `/monitor` page. | [MCP Integration](MCP-Integration), [MCP server](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/mcp.md) |
| `@loupekit/extension` | Manifest V3 extension that injects the same SDK core into any tab on request, with screenshots from `captureVisibleTab`. | [Browser Extension](Browser-Extension) |
| `loupekit/laravel` | Replaces the server, dashboard and MCP server inside a Laravel app: Eloquent models, gates, events, 4 MCP tools, and the Hub sender and receiver. | [Laravel](Laravel), [Laravel package](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/LARAVEL.md) |
| `@loupekit/hub` | Optional, self-hosted service that connects the apps of one organization. | [Loupe Hub](Loupe-Hub) |

## Data flow

1. A reviewer picks an element or region. The SDK records an anchor, the element's HTML and styles, and a screenshot.
2. The SDK uploads the screenshot to `POST /v1/blobs`, then posts the comment with status `queue` to `POST /v1/comments`.
3. The API normalizes the URL and stores the comment. The dashboard and the MCP server read it on their next request. Other open widgets see it on their next poll (step 6).
4. An agent reads it with `list_comments` and `get_comment`, then writes back a proposal or opens a pull request.
5. The agent hands the comment back with `mark_thread_addressed`, which moves it to In Review and cannot resolve it. A person resolves it. `update_status` on the Node server refuses `resolved` and the legacy `done` since 0.14.1. The Laravel server's `update_status` still accepts `resolved`.
6. Open widgets re-read comments, open threads and mentions every 10 seconds. With a bridge configured, replies in open threads also arrive at once over SSE.

## Loupe Hub

Hub is not published to npm; you run it from `packages/hub` in the repository. People sign in with Google, and an owner manages members, an allowed email domain and projects.

An app sends a ticket to `POST /v1/issues`. It signs the request with `HMAC-SHA256(timestamp + "." + body)`, a keyed hash, using its project secret. Hub rejects a timestamp more than 300 seconds away from its clock. Hub accepts the ticket only when the author is a member or on the allowed domain. It then routes the ticket in this order:

1. To the destination project's inbound URL, the endpoint where that project's app receives tickets.
2. Otherwise, to the project's webhook, an external URL you configure.
3. Otherwise, nowhere: Hub answers `delivery: "none"`.

Each delivery makes up to 3 attempts.

**Two-way sync.** Since 0.13.0, a ticket delivered from one project to another stays linked. The receiving project owns the status, replies flow both ways through `POST /v1/issues/{id}/updates`, and the sender's widget shows a chip such as "→ Tracker".

See [Loupe Hub](Loupe-Hub) and [How Loupe Hub works](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/explanation/hub.md).

## Seams (extension points)

A *seam* is a place where you swap an implementation without changing the contracts around it. The full table is in [docs/ARCHITECTURE.md#seams](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/ARCHITECTURE.md#seams).

| Seam | Default | What you can plug in |
|---|---|---|
| `StorageAdapter` (SDK) | HTTP with `apiBase`, `localStorage` without | Any backend that implements the full adapter interface |
| `headers`, `credentials` (SDK) | none | Session auth, as the Laravel package does |
| `captureScreenshot`, `captureRegion`, `captureRecording` (SDK) | `modern-screenshot`, `getDisplayMedia` | Pixel-accurate capture, as the extension does |
| `tabs`, `generate`, `onRequestAccess` (SDK) | No extra tabs after the built-in Home, Comments, Activity and Chat (Chat stays dimmed unless `chat: true`); no `generate` or `onRequestAccess` | Your own panel pages and your own model call |
| Integration providers (server) | Slack, Telegram | Another provider that implements the `IntegrationProvider` interface (`id`, `label`, `blurb`, `fields`, `test`, `render`, `send`), registered in `packages/server/providers/index.ts`. This is a source change. |
| Database (server) | embedded PGlite | Postgres through `DATABASE_URL` |
| Laravel events and resolvers | the auth user | Listeners on `CommentCreated`, `TicketReceived` and others; your own `user_resolver` and `people_resolver` |

## Related pages

- [Getting Started](Getting-Started): run Loupe locally and pick an integration.
- [MCP Integration](MCP-Integration): connect an agent to the board.
- [Re-anchoring](Re-anchoring): how a pin finds its element after the page changes.
- [Authentication](Authentication): how each backend decides who you are.
- [Loupe Hub](Loupe-Hub): route tickets between the apps of one organization.
- [Releases & Versioning](Releases): the current version and how releases work.
