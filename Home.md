# Loupe

Loupe is an open-source visual feedback tool. You pin a comment to an element on a live page (attach it to that element, so it stays on it), sort the comments on a triage board, and hand them to an AI coding agent such as Claude Code over MCP (Model Context Protocol). This wiki covers version 0.14.0.

![The Loupe panel open on its Home tab, showing the Open, Needs you, Resolved and Stale tiles, the This page and All scope chips, the Pin feedback on this page button, and a feed of recent comments](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/sdk-home-tab.png)

The canonical documentation lives in the repository. Start at the [documentation index (docs/README.md)](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/README.md). Wiki pages summarize and link to it.

## Before you start

- Node.js 24 or later. The local server, Loupe Hub and the MCP server run TypeScript files directly, which needs Node 24.
- For the Laravel package only: PHP 8.2 or later and Composer.
- To hand comments to an agent: an MCP client, such as Claude Code.

## Start here

**New here? Do this first:** follow the [tutorial: pin your first comment and hand it to Claude Code](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/first-comment-local.md). It runs the local server and demo, pins a comment, and lets Claude Code read it.

Then, as you need them:

1. [Getting Started](Getting-Started): install Loupe in your own app.
2. [Tutorial: route a ticket between two projects with a local Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/hub-two-projects-local.md): run Hub on your machine and send a ticket from one project to another.
3. If something fails, see [Troubleshooting](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/troubleshooting.md) and the [FAQ](FAQ).

## Packages

> [!NOTE]
> On npm, the `latest` tag of `@loupekit/sdk`, `@loupekit/shared` and `@loupekit/mcp` points at 0.13.1, so a bare `npm i` installs 0.13.1. To install the version this wiki covers, add `@0.14.0`, as the commands below do.

| Package | What it is | How to get it |
|---|---|---|
| `@loupekit/sdk` | The embeddable browser widget | `npm i @loupekit/sdk@0.14.0`. See [Install the SDK from npm](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/install-npm.md). |
| `@loupekit/shared` | Shared TypeScript types and helpers | `npm i @loupekit/shared@0.14.0` |
| `@loupekit/mcp` | MCP server that gives an AI agent access to comments | Your MCP client starts it with `npx`. See [Connect MCP clients](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/connect-mcp-clients.md). The published package fails at start with `ERR_MODULE_NOT_FOUND`; that guide shows how to run it from a clone instead. |
| `loupekit/laravel` | Laravel package: comments in your own database, access gates, dashboard, MCP | `composer require loupekit/laravel`. See [Laravel](Laravel). |
| `@loupekit/server` | Comment API on Postgres (embedded PGlite by default, or your own Postgres) that also serves the dashboard and demo | Repository only (not on npm). See [Run the local server and dashboard](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/run-local-server.md). |
| `@loupekit/dashboard` | Triage board with one column per stage of a comment | Repository only (private package). The server serves it at `/dashboard/`. |
| `@loupekit/extension` | Browser extension in Manifest V3 (MV3), Chrome's current extension format: comment on any site | Repository only (private package). You load it from your clone with **Load unpacked**. See [Use the browser extension](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/browser-extension.md). |
| Loupe Hub (`@loupekit/hub`) | Organizations, projects and ticket routing between apps | Repository only (private package, not on npm). You run it on your own server. See [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md). |

For every install path, see the [how-to guides in the documentation index](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/README.md#how-to-guides).

## Wiki pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install and run Loupe for the first time |
| [Features](Features) | What the widget, board and agent tools do |
| [Architecture](Architecture) | How the packages fit together |
| [Re-anchoring](Re-anchoring) | How a pin finds its element again after a redeploy |
| [Authentication](Authentication) | Project secrets and signed user identity |
| [Laravel](Laravel) | Install the Laravel package, authorize users, and connect Hub and Claude Code |
| [MCP Integration](MCP-Integration) | How an AI agent reads and updates feedback |
| [Browser Extension](Browser-Extension) | Using Loupe on any site without installing the SDK |
| [Loupe Hub](Loupe-Hub) | Organizations, projects and routing tickets between apps |
| [Testing](Testing) | Test suites and how to run them |
| [Releases & Versioning](Releases) | How versions are tagged and published |
| [Changelog](Changelog) | What changed in each version |
| [FAQ](FAQ) | Short answers to common questions |

Packages are MIT licensed ([license](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/packages/laravel/LICENSE)) · [Source on GitHub](https://github.com/mohamed-ashraf-elsaed/loupe) · [Documentation index](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/README.md)
