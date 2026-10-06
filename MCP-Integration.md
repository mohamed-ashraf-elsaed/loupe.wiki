# MCP Integration

This how-to shows you how to connect an AI coding agent, such as Claude Code, to your Loupe comments. When you finish, the agent can list feedback, read one comment with its screenshot, send a proposed fix back, and move the comment to **In Review** for a person to check.

The Model Context Protocol (MCP) lets an AI agent call tools that a separate program, the *MCP server*, provides. Loupe ships two MCP servers:

| Server | Use it when | Tools | How it reads comments |
|---|---|---|---|
| `@loupekit/mcp` (Node) | You run the Loupe server (`npm start`, port 8787 by default) | 19 | Calls the Loupe server's HTTP API with your project secret |
| The `loupe` server in `loupekit/laravel` | Your app uses the Laravel package | 4 | Reads your app's database directly |

This page covers the setup steps. The background section and the tools table at the end are short summaries. For every option and error message, see the full guide: [Connect Claude Code and other MCP clients](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/connect-mcp-clients.md).

**Contents**

- [Prerequisites](#prerequisites)
- [Steps: connect the Node server](#steps-connect-the-node-server)
- [Steps: connect the Laravel server](#steps-connect-the-laravel-server)
- [Verify](#verify)
- [Watch the agent work](#watch-the-agent-work)
- [Troubleshooting](#troubleshooting)
- [Background: how a comment moves through the board](#background-how-a-comment-moves-through-the-board)
- [Reference summary: tools](#reference-summary-tools)
- [Next steps](#next-steps)

## Prerequisites

For the Node server:

- Node.js 24 or later.
- Git, to clone the repository.
- A running Loupe server and its base URL, for example `http://localhost:8787`. See [Getting Started](Getting-Started).
- Your project key and project secret. The *project secret* is the admin key that `npm run seed` prints on the `admin key` line. The demo project that `npm run seed` creates uses the key `pk_demo_acme` and the secret `sk_demo_acme_0f3b9c` (unless you set `LOUPE_DEMO_SECRET` before seeding).
- An MCP client. This page uses Claude Code.

For the Laravel server:

- The `loupekit/laravel` package installed and migrated. See [Install the Laravel package](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md).
- The `laravel/mcp` package, version `^0.8` (it supports Laravel 11, 12 and 13). The Loupe MCP server registers only when `laravel/mcp` is installed. Step 1 of [connect the Laravel server](#steps-connect-the-laravel-server) installs it.

## Steps: connect the Node server

> **Known issue in 0.14.0.** The published `@loupekit/mcp` 0.14.0 exits at start with `ERR_MODULE_NOT_FOUND` for `@loupekit/shared`. Its compiled entry imports `@loupekit/shared`, but the package lists it only as a development dependency, so `npx` does not install it. These steps run the server from a clone instead.

1. Clone the repository:

   ```bash
   git clone https://github.com/mohamed-ashraf-elsaed/loupe.git
   ```

   You should see Git create a `loupe` directory.

2. Go to the clone:

   ```bash
   cd loupe
   ```

3. Print the full path of the clone, and note it for step 6:

   ```bash
   pwd
   ```

   You should see an absolute path, for example `/srv/loupe`. This is `<ABSOLUTE_PATH_TO_CLONE>`.

4. Install the dependencies:

   ```bash
   npm install
   ```

   You should see npm finish with an `added <N> packages` line and no `ERR!` lines.

5. Build the shared package that the MCP server imports:

   ```bash
   npm run build:shared
   ```

   You should see the command exit without an error.

6. In the root of the project you work on with Claude Code, create or open `.mcp.json` and add a `loupe` server:

   ```json
   {
     "mcpServers": {
       "loupe": {
         "command": "node",
         "args": ["<ABSOLUTE_PATH_TO_CLONE>/packages/mcp/index.ts"],
         "env": {
           "LOUPE_API": "<API_URL>",
           "LOUPE_PROJECT_KEY": "<PROJECT_KEY>",
           "LOUPE_ADMIN_KEY": "<PROJECT_SECRET>"
         }
       }
     }
   }
   ```

   - `<ABSOLUTE_PATH_TO_CLONE>`: the path you printed in step 3. Node 24 runs the TypeScript entry directly.
   - `<API_URL>`: the base URL of your Loupe server. If you leave `LOUPE_API` out, the server uses `http://localhost:8787`.
   - `<PROJECT_KEY>`: your project key, for example `pk_demo_acme`.
   - `<PROJECT_SECRET>`: your project secret, the admin key that `npm run seed` printed. The server sends it in the `X-Loupe-Admin` header.

   > **Note:** The local dashboard's **Connect Claude** page shows a similar JSON block with a **Copy** button. It fills in your API URL and project key, but it uses `npx -y @loupekit/mcp`, which fails in 0.14.0, and it leaves `LOUPE_ADMIN_KEY` as the literal text `<your project secret>`. If you copy it, replace `command` and `args` with the values above and replace the secret by hand. Once a fixed release is out, `"command": "npx"` with `"args": ["-y", "@loupekit/mcp"]` works without a clone.

7. If `.mcp.json` holds a real secret, keep it out of version control. In the same project root, run:

   ```bash
   echo .mcp.json >> .gitignore
   ```

   You should see `.mcp.json` as the last line of `.gitignore`.

8. Start Claude Code from the same project directory:

   ```bash
   claude
   ```

   You should see Claude Code ask whether to trust the project's MCP servers.

9. Approve the `loupe` server.

10. In Claude Code, run `/mcp`.

    You should see `loupe` listed as connected.

Any other MCP client that can launch a stdio server works the same way: use the same command, arguments and environment.

## Steps: connect the Laravel server

The Laravel package registers a local (stdio) MCP server named `loupe`. It needs no Loupe server and no project secret. It reads comments for the project key in your app's `loupe.project_key` config (env `LOUPE_PROJECT_KEY`, default `app`).

1. In your Laravel app's root directory, install `laravel/mcp`:

   ```bash
   composer require laravel/mcp:^0.8 --dev
   ```

   You should see Composer add `laravel/mcp` to `require-dev` in `composer.json`.

   Drop `--dev` if the machine that runs the agent installs production dependencies only. After `composer install --no-dev`, `laravel/mcp` is missing, the Loupe MCP server does not register, and `mcp:start` does not exist.

2. Add the server to `.mcp.json` in the app's root directory:

   ```json
   {
     "mcpServers": {
       "loupe": {
         "command": "php",
         "args": ["<ABSOLUTE_PATH_TO_APP>/artisan", "mcp:start", "loupe"]
       }
     }
   }
   ```

   `<ABSOLUTE_PATH_TO_APP>` is the full path of your Laravel app, for example `/srv/shop`. To print it, run `pwd` in the app's root directory.

3. Start Claude Code from the app's root directory. If it is already running, quit it first.

   ```bash
   claude
   ```

   You should see Claude Code ask whether to trust the project's MCP servers.

4. Approve the `loupe` server.

5. In Claude Code, run `/mcp`.

   You should see `loupe` listed as connected.

## Verify

1. Ask Claude:

   ```text
   List my Loupe comments.
   ```

   With the Node server, you should see Claude call `list_comments`. The reply starts with a count line, then two lines per comment. The first holds the stage, priority, change type, id, title and body. The second (`↳`) holds the target element, the page URL and the author, plus the repository and branch when the comment has them. The reply ends with a hint line. For example:

   ```text
   1 comment(s):

   - [Queue] High · Frontend · #<COMMENT_ID> — Checkout button: The button is hard to read
       ↳ [data-testid="checkout"] on https://shop.example.com/cart (by Sara)

   Use get_comment(id) for the full element context.
   ```

   If nothing matches, you see `No comments match.`

   With the Laravel server, you should see Claude call `list-comments`. The tool returns JSON with a `count` field and a `comments` array. Each entry has `id`, `status`, `priority`, `changeType`, `title`, `body`, `url`, `target`, `author`, `repo`, `branch`, `attachments` and `createdAt`. Only comments for the app's configured project key are listed.

2. Optional, Node server only: to see the server's start-up line, run it by hand. First quit Claude Code, so its copy of the server does not hold the bridge port. Then run:

   ```bash
   LOUPE_API=<API_URL> LOUPE_PROJECT_KEY=<PROJECT_KEY> LOUPE_ADMIN_KEY=<PROJECT_SECRET> node <ABSOLUTE_PATH_TO_CLONE>/packages/mcp/index.ts
   ```

   You should see this line on standard error:

   ```text
   [loupe-mcp] connected · project=<PROJECT_KEY> · api=<API_URL> · bridge=http://127.0.0.1:9800
   ```

   If another copy of the server is still running, the bridge port is busy. After about 8 seconds of retries you see `[loupe] bridge port 9800 is busy after 6 attempts — continuing without it`, and the start-up line ends with `· bridge=disabled` instead.

   Press `Ctrl+C` to stop it, then start Claude Code again.

## Watch the agent work

The Node server also starts a local *bridge*: a small HTTP server on `127.0.0.1`, port 9800 by default. It serves a read-only activity page.

1. In Claude Code, ask:

   ```text
   Install the Loupe agent hooks.
   ```

   Claude calls `install_agent_hooks`. It adds hooks to `$HOME/.claude/settings.json`, or to the file in the tool's `path` argument or the `LOUPE_CLAUDE_SETTINGS` environment variable. If that file already existed, it first copies it to `<file>.loupe-backup`.

   You should see a reply that starts with `Installed into <file>.` and, when a backup was made, a `Backup: <file>.loupe-backup` line. If the hooks are already current, the reply starts with `Already installed and current — nothing to change` and no file is written.

2. Quit Claude Code and start it again from the same directory:

   ```bash
   claude
   ```

   You should see Claude Code start with the `loupe` server connected. The hooks are active from this session on.

3. Open `http://127.0.0.1:9800/monitor`, or ask Claude for the address. Claude calls `get_dashboard_url`.

   You should see the **Loupe · agent activity** page fill with tool calls, sessions and touched files.

   ![The Loupe agent activity page served by the bridge, listing recent Edit tool events on src/checkout.css](images/mcp-monitor.png)

To turn the bridge off, set `LOUPE_BRIDGE_PORT` to `0`. The comment tools keep working.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The server exits at start with `ERR_MODULE_NOT_FOUND` for `@loupekit/shared`. | The published `@loupekit/mcp` 0.14.0 does not declare `@loupekit/shared` as a runtime dependency. | Run the server from a clone, as in [connect the Node server](#steps-connect-the-node-server). |
| A tool fails with an error ending in `→ 401`. | `LOUPE_ADMIN_KEY` is missing or is not the project secret. | Set `LOUPE_ADMIN_KEY` to the project secret (the admin key from `npm run seed`) and restart the client. |
| `list_comments` fails with an error ending in `→ 404`. | `LOUPE_PROJECT_KEY` names a project the server does not know. | Use a key that exists, for example `pk_demo_acme` after `npm run seed`. |
| `get_comment`, `update_status`, `propose_change` or `mark_thread_addressed` fails with an error ending in `→ 404`. | The comment id does not exist, for example it was mistyped or the comment was deleted. | Run `list_comments` and use an id from its reply. |
| `get_recent_events` always fails. | A known defect in 0.14.0: the handler reads a variable before it is defined. | Use `get_activity_summary` or `get_files_touched`, or open the `/monitor` page. |
| `get_dashboard_url` says the activity dashboard is not running. | The bridge did not start (port 9800 busy) or `LOUPE_BRIDGE_PORT` is `0`. | Free the port or set `LOUPE_BRIDGE_PORT` to a free port, then restart the client. |
| Claude Code does not list `loupe` in `/mcp`. | `.mcp.json` is not in the directory where you started Claude Code, or you declined the trust prompt. | Start Claude Code from the project root and approve the server. |
| `php artisan mcp:start loupe` fails with `Command "mcp:start" is not defined.` | `laravel/mcp` is not installed, for example after `composer install --no-dev`. Without it the package does not register its MCP server. | Run `composer require laravel/mcp:^0.8` in the app's root directory (without `--dev` on a production-only install), then run `php artisan mcp:start loupe` again. |

## Background: how a comment moves through the board

This section explains the workflow. You do not need it to complete the steps above.

Every comment sits in one of five stages: **Queue**, **To Do**, **In Progress**, **In Review** and **Resolved** (`queue`, `todo`, `in_progress`, `in_review`, `resolved`). The legacy names `open` and `done` are still accepted and map to `queue` and `resolved`.

Some Node tools work on a *thread*: a comment and its replies. Their `thread_id` argument is the comment id.

The agent works a comment like this:

1. `list_comments` returns the backlog.
2. `get_comment` returns one comment's request, page, target element HTML, computed styles, and the screenshot as an image.
3. The agent changes the UI and calls `propose_change`. The dashboard shows the proposed HTML and CSS with a before and after preview.
4. The agent calls `update_status` with `in_review`. With the Node server it can call `mark_thread_addressed` instead, which moves the comment to **In Review** and can post a note for the reviewer.
5. A person checks the change and moves the comment to **Resolved**.

An agent never resolves a comment. Both servers tell the agent this in the `update_status` description. `mark_thread_addressed` has no status argument, so it cannot resolve anything. Note that `update_status` itself still accepts `resolved` if an agent sends it, so the rule depends on the agent following the description.

```mermaid
sequenceDiagram
  actor Dev as Developer
  participant Claude as Claude Code
  participant MCP as Loupe MCP server
  participant API as Loupe server
  actor PM as Reviewer
  Dev->>Claude: "Work through the Loupe comments"
  Claude->>MCP: list_comments
  MCP->>API: GET /v1/comments
  API-->>MCP: comments
  MCP-->>Claude: backlog
  Claude->>MCP: get_comment(id)
  MCP-->>Claude: request, HTML, styles, screenshot image
  Claude->>MCP: propose_change(id, html, css?, notes?)
  MCP->>API: PATCH /v1/comments/:id (proposal)
  Claude->>MCP: update_status(id, in_review)
  MCP->>API: PATCH /v1/comments/:id (status)
  PM->>API: review, then move to Resolved
```

The diagram shows the Node server. The Laravel server reads and writes the app's database instead of calling an API. For the full design, see [Architecture](Architecture).

## Reference summary: tools

The Node server has 19 tools. The list is asserted by the package's tests.

| Group | Tools | What they do |
|---|---|---|
| Comments | `list_comments`, `get_comment`, `propose_change`, `update_status` | Read the backlog and one comment, write a proposed fix, move a comment along the board |
| Element context | `get_latest_selection`, `get_selection_history`, `get_element_context`, `find_source_for_selection` | Read elements picked in the browser and find the source files that probably render them |
| Threads | `mark_thread_addressed`, `add_thread_message`, `get_thread_conversation`, `create_pr_for_thread` | Hand a comment back for review, reply on it, read its conversation, open a GitHub pull request |
| Companion chat | `get_companion_messages`, `reply_to_companion` | Read and answer messages sent from the widget's experimental Chat tab |
| Agent activity | `get_activity_summary`, `get_recent_events`, `get_files_touched`, `get_dashboard_url`, `install_agent_hooks` | Summarize what the agent did, install the Claude Code hooks that record it, and give the address of the activity page |

The Laravel server has 4 tools: list comments, get a comment, propose a change and update the status. With `laravel/mcp` 0.8 their names come from the class names, so they appear as `list-comments`, `get-comment`, `propose-change` and `update-status`.

For every argument and environment variable, see the [MCP server reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/mcp.md).

## Next steps

- [Connect Claude Code and other MCP clients](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/connect-mcp-clients.md): the full how-to, including pull requests, page chat and hooks.
- [MCP server reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/mcp.md): every tool, environment variable and bridge route.
- [Tutorial: pin your first comment and hand it to Claude Code](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/first-comment-local.md).
- [Features](Features) and [Architecture](Architecture) on this wiki.
