# Features

This page summarizes what Loupe 0.14.0 does and why each part exists. It describes features; it does not teach you to use them. For step-by-step tasks, read [Use the Loupe widget](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/use-the-widget.md).

Terms used on this page:

- **Host**: the web page or app that loads Loupe and calls `init()` to start the widget. The developer who writes that call chooses the host's options.
- **Widget**: the Loupe panel and launcher that a page shows after a developer adds the SDK (`@loupekit/sdk`) or the browser extension.
- **Comment** (or **thread**): one piece of feedback, with its replies.
- **Pin**: the numbered marker that shows where a comment sits on the page.
- **Launcher**: the round button that opens the panel when it is closed.
- **Agent**: an AI coding agent, such as Claude Code, that reads comments and proposes changes.
- **MCP** (Model Context Protocol): the standard way an agent connects to outside tools. Loupe ships an MCP server, `@loupekit/mcp`. See [MCP Integration](MCP-Integration).
- **Dashboard**: the Kanban board that the local Loupe server serves at `/dashboard/`. See [Run the local server and dashboard](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/run-local-server.md).

## Contents

- [The panel](#the-panel)
- [Tools for leaving feedback](#tools-for-leaving-feedback)
- [Conversations](#conversations)
- [Staying in sync](#staying-in-sync)
- [Durability and privacy](#durability-and-privacy)
- [Agent features](#agent-features)
- [The triage board](#the-triage-board)
- [Routing between projects](#routing-between-projects)
- [Where to get it](#where-to-get-it)
- [Next steps](#next-steps)

## The panel

The panel has four built-in tabs: **Home**, **Comments**, **Activity** and **Chat**. Chat is experimental and off by default. Until the host turns on the [`chat` option](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/sdk.md#init-options), its tab is dimmed with the title "Chat — coming soon". The host can add its own tabs with the [`tabs` option](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/sdk.md#loupetab). To add a **Connect** tab that shows the MCP setup for Claude Code, the host passes `connectTab()` in that list, as in `init({ projectKey, user, tabs: [connectTab()] })`. See [MCP Integration](MCP-Integration).

**Home** answers "what needs me?" at a glance:

- Four stat tiles: **Open**, **Needs you**, **Resolved** and **Stale**. **Needs you** counts the comments waiting in review (the In Review stage). Stale means open for more than seven days. Clicking a tile filters the Comments list to that bucket.
- Scope chips, **This page** and **All**, each with a count.
- A **✛ Pin feedback on this page** button.
- A block of unread notifications, when you have any. Notifications are mentions, and replies on comments you reported.
- A feed of the eight most recent comments, each with Resolve or Reopen, Open and Delete.

**Comments** lists every comment in scope. It has a search box, a status filter, and a sort order (Newest first, Oldest first or Page order). The date sorts group comments by day ("Today", "Yesterday", and so on), and each group collapses. Each item carries chips for its device class, its lifecycle stage, a pull request link, and a forwarding state when the comment went to another project.

**Activity** shows a live feed of events: comments created, resolved and deleted, navigation requests, and anything your app or an agent reports through `trackActivity()`. A status dot reads Idle, Working or Error.

**Dock modes.** The panel docks to the **Left**, **Right** or **Bottom** edge, or it **Floats** as a window you drag by the header and resize. When it docks to an edge, it pushes the page over so it never covers content. On screens 640 px wide or less, it becomes a bottom sheet instead.

**Settings** holds five accent colors, switches for **Hover hints**, **Markers**, **Page paths** and **Launcher**, **Reset launcher position** (shown after you move the launcher), **Restart tour**, and a version line. The theme toggle in the header switches between dark (the default) and light. The panel remembers its position, theme, tab, scope and filters in the browser.

![The Settings menu with accent dots, the Hover hints, Markers, Page paths and Launcher switches, Reset launcher position, Restart tour, and the version line](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/sdk-settings.png)

**Guided tour.** On first load, when the panel starts open on a screen wider than 640 px, a five-step spotlight tour walks through the Home tiles, the scope switch, the tools, the Activity tab and Settings. Opening the panel later does not start it. You can replay it from Settings → Restart tour.

**Launcher.** When the panel is closed, the launcher stays on the page. Tap it to open the panel, or drag it anywhere; the position is remembered, and Settings → Reset launcher position puts it back. The chevron next to it opens quick actions: **Pin comment**, **Note**, **Markers** and **Hide launcher**, and **Connect Claude** when the Connect tab is registered. Press `Alt+Shift+L` to hide or show the launcher, or call `Loupe.hideLauncher()` and `Loupe.showLauncher()`.

![The launcher's quick-actions menu open, showing Pin comment, Note, Markers and Hide launcher](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/sdk-launcher-menu.png)

**Project popover.** Clicking the project chip on Home shows which organization the project belongs to and where its tickets go, a list of environment URLs, and a local AI endpoint and model. The organization details come from Loupe Hub and are read-only; without Hub, the popover says the project is not connected to an organization. The environment URLs and the local AI settings are stored per browser.

## Tools for leaving feedback

| Tool | What it captures |
|---|---|
| **Inspect** (✛) | One element. Hover highlights it with a `tag#id` tip; click to comment. |
| **Note** | A page-level note at a point, with no element and no screenshot. |
| **Region** | A rectangle you drag. Loupe walks up from the element under the rectangle's center and anchors to the nearest enclosing element that covers at least 60% of it, never `body` or `html`. When none qualifies, the region is page-level. |
| **Record** | A screen video of a region you drag, up to 20 seconds. Record appears only where the browser supports screen capture. On touch devices without screen capture, a **Video** button lets you attach a video file instead. On other browsers without screen capture, neither appears. |

The composer asks for a title and a description, both required. It also sets a priority (Critical, High, Medium or Low; default Medium) and a change type (Frontend, Backend, API or Other; default Other). You can attach up to 10 files. An **Attach screenshot** checkbox is on by default for element and region comments.

![The Loupe composer open after clicking an element, with Title and Description filled in, Priority and Change type selects, the Attach screenshot box checked, and Cancel and Comment buttons](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/sdk-composer.png)

Element and region comments store the target element's HTML (up to 6,000 characters) and a set of its computed styles, so an agent can see exactly what you pointed at. Notes store neither, and a page-level region stores only a description of the rectangle.

## Conversations

Every comment is a thread:

- **Replies.** Type in the reply box; Enter sends and Shift+Enter adds a new line. To attach files, click the attach (📎) button.
- **Mentions.** Type `@` to pick a person. Loupe ignores email addresses and code when it looks for mentions. A mentioned person gets a notification, unless they wrote the message. The person who reported the comment gets a notification for each reply they did not write.
- **Reactions.** React to any message with 👍 🎉 👀 🙏 ❤️ or 🚀. Choosing the same emoji again removes your reaction.
- **Lifecycle chips.** A thread shows where an agent's work stands: Sent to agent, In PR, Review preview, or Reviewed.
- **Needs you.** A thread needs you when it waits in review, or when the agent's last message asks a question. Resolved threads never count. When the agent asks a question, the open thread shows the line "The agent asked you something".
- **Copy.** **Copy thread text** copies the whole conversation as text.

## Staying in sync

Every 10 seconds the panel reloads comments, open threads and notifications, so you see your teammates' changes without reloading the page. It pauses while the browser tab is hidden and catches up when you return. It also skips a refresh while you type in the panel, so your reply is never interrupted.

## Durability and privacy

- **Re-anchoring.** A pin records several signals about its element, so it finds the element again after the markup changes. A pin that cannot be matched shows a "moved" badge. See [Re-anchoring](Re-anchoring).
- **Isolation.** The widget lives in a shadow root, an isolated DOM subtree with its own styles, so its styles and the page's styles never affect each other.
- **Redaction.** An element with the `data-loupe-redact` attribute is left out of screenshots.
- **URL normalization.** Tracking parameters such as `utm_*` and click ids are dropped, so one page does not split into many.

## Agent features

- **MCP server.** An agent such as Claude Code reads comments, the element context and the screenshot, then writes a proposed change back. See [MCP Integration](MCP-Integration).
- **Generate.** When the host sets the [`generate` option](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/sdk.md#generaterequest), the panel can generate a change, preview it in a sandboxed frame over the screenshot, compare it with an opacity slider, refine it, and undo it. Without that option, the comment shows "Generating needs access" and a **Request access to generate** button. The local AI endpoint and model from the project popover are passed to the host's generator as the default `localAi` value; the host decides whether to use them.
- **Consent-gated navigation.** An agent can ask to move you to another page with `Loupe.requestNavigation()`. The page moves only after you choose **Go there**.

## The triage board

The dashboard is a Kanban board with five stages: **Queue**, **To Do**, **In Progress**, **In Review** and **Resolved**. An agent may move a card to In Review; a person resolves it. The board refreshes every 4 seconds. To open it, see [Run the local server and dashboard](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/run-local-server.md).

![The local dashboard Kanban board with five columns, Queue, To Do, In Progress, In Review and Resolved, holding feedback cards](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/dashboard-board.png)

- **Saved views:** All feedback, Needs you (In Review), Critical only, and Not linked to a repo. The current view is kept in the URL as `?view=`, so you can share it.
- **Filters:** search, page, kind (element, region or note), device, priority, change type, and sort (newest, oldest or priority). Repo and branch filters remain for older comments that carry those fields.
- **Cards** show the screenshot or recording, priority and type, a **Copy for agent** brief, and move buttons. When an agent proposes a change, the card shows a before and after preview and the HTML and CSS.

## Routing between projects

Loupe Hub groups projects into organizations and routes a ticket from one project to another, with status changes and replies flowing both ways. A forwarded comment shows a chip such as "→ Tracker", and a received one shows "from Shop". See [Loupe Hub](Loupe-Hub).

## Where to get it

- The SDK from npm (`@loupekit/sdk`). See [Install Loupe with npm in a bundled app](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/install-npm.md), or [Add Loupe to a page with a script tag](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/embed-script-tag.md) to load it as a `<script>` tag.
- The Laravel package from [Packagist](https://packagist.org/packages/loupekit/laravel) (`loupekit/laravel`). See [Laravel](Laravel) and [Install Loupe in a Laravel app](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md).
- The Manifest V3 (MV3) browser extension, for any site. See [Browser Extension](Browser-Extension).

To choose between them, see [Getting Started](Getting-Started).

## Next steps

- [Pin your first comment and hand it to Claude Code](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/first-comment-local.md), a tutorial.
- [Route a ticket between two projects with a local Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/hub-two-projects-local.md), a tutorial.
- [Use the Loupe widget](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/use-the-widget.md), for every control and its exact behavior.
- [SDK reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/sdk.md), for every `init()` option.
