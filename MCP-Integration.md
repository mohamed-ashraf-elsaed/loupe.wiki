# MCP Integration

Because comments live in a database, an **MCP server** turns them into something Claude
Code can act on directly — with the full context needed to make the change.

## Configure Claude Code

```json
{
  "mcpServers": {
    "loupe": {
      "command": "node",
      "args": ["/absolute/path/to/loupe/packages/mcp/index.ts"],
      "env": {
        "LOUPE_API": "http://localhost:8787",
        "LOUPE_PROJECT_KEY": "pk_demo_acme",
        "LOUPE_ADMIN_KEY": "<admin key from npm run seed>"
      }
    }
  }
}
```

## Tools

| Tool | Purpose |
|---|---|
| `list_comments(status?, url?)` | The backlog — open feedback as tasks |
| `get_comment(id)` | Full context: request, page, target element HTML, computed styles, the **screenshot as an image**, and any screen-recording URL |
| `propose_change(id, html, css?, notes?)` | Write the **modified HTML/CSS** back onto the comment — the dashboard renders it as code + a live before/after preview for the dev team |
| `update_status(id, status)` | Move along the board: `queue` → `todo` → `in_progress` → `in_review` → `resolved`. Move to `in_review` when a change is ready — only a person resolves. |

## The workflow

Open the repo in Claude Code and say:

> "List the open Loupe comments and work through them."

Claude calls `list_comments`, then `get_comment` for each — receiving the exact element,
its HTML and styles, and the **screenshot as an image** — rewrites the UI, calls
`propose_change` to send the modified HTML/CSS back to the dashboard, and calls
`update_status`. The
PM sees it move to **Done** on the [dashboard](Getting-Started).

## Sequence

```mermaid
sequenceDiagram
  actor Dev as Developer
  participant Claude as Claude Code
  participant MCP as @loupekit/mcp
  participant API as @loupekit/server
  Dev->>Claude: "work through Loupe comments"
  Claude->>MCP: list_comments
  MCP->>API: GET /v1/comments (admin)
  API-->>Claude: backlog
  Claude->>MCP: get_comment(id)
  MCP-->>Claude: request + HTML + styles + screenshot image + recording
  Claude->>Claude: rewrite the UI
  Claude->>MCP: propose_change(id, html, css?, notes?)
  MCP->>API: PATCH /v1/comments/:id (proposal)
  Claude->>MCP: update_status(done)
```
