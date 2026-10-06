# FAQ

Short answers about Loupe 0.14.0. Each answer links to the full page in the repository documentation. If something is broken, go straight to [Troubleshoot Loupe](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/troubleshooting.md).

On npm, the `latest` tag of `@loupekit/sdk`, `@loupekit/shared` and `@loupekit/mcp` still points at 0.13.1. A plain `npm install @loupekit/sdk` installs 0.13.1. To get 0.14.0, pin the version, for example `npm install @loupekit/sdk@0.14.0`.

## Is Loupe free?

Yes. The published packages `@loupekit/sdk`, `@loupekit/shared`, `@loupekit/mcp` and `loupekit/laravel` all declare the `MIT` license in their manifests, and the repository [README states the MIT license](https://github.com/mohamed-ashraf-elsaed/loupe#license). [Source on GitHub](https://github.com/mohamed-ashraf-elsaed/loupe).

## Do I need a backend?

No. If you call `init()` without `apiBase`, the widget runs in offline mode. It stores comments in the browser's `localStorage` under the key `loupe:<PROJECT_KEY>:<PAGE_PATH>`, replies under `loupe:msgs:<THREAD_ID>`, and reactions under `loupe:rxn:<THREAD_ID>`:

- `<PROJECT_KEY>`: the `projectKey` you passed to `init()`.
- `<PAGE_PATH>`: the page's path and query string, without the host. For example, comments on `/checkout?step=2` in the demo project are stored under `loupe:pk_demo_acme:/checkout?step=2`.
- `<THREAD_ID>`: the ID of the comment that the replies or reactions belong to.

Offline mode has no shared board, no notifications, and no identity check, and it refuses attachments over 3,000,000 bytes.

To check which mode you are in:

1. Click the Loupe launcher button (◎, labeled **Open Loupe**) at the bottom-right of the page. If you hid the launcher, press <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> to show it again.
2. Click the **Settings** button (the gear icon) in the panel header.
3. Read the version line at the bottom of the menu. You should see `Loupe v<VERSION>` followed by `server` or `offline`.

To share comments with a team, add a backend: the [local server](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/run-local-server.md) or the [Laravel package](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md). See [Identity, access and privacy](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/explanation/auth-and-privacy.md#three-backends-three-identity-models).

## Does it work with React, Vue or another framework?

Yes. There is no framework adapter. The widget is one object for the whole page: call `init()` once when your app starts, and call `destroy()` when you want it gone. A second `init()` call does nothing. After `destroy()`, you can call `init()` again. You do not need a router hook, because the widget follows `history.pushState`, `history.replaceState` and `popstate` by itself.

```ts
import { init } from "@loupekit/sdk";

init({ projectKey: "<PROJECT_KEY>", user: { id: "<USER_ID>", name: "<USER_NAME>" } });
```

- `<PROJECT_KEY>`: your project key, for example `pk_demo_acme` for the demo.
- `<USER_ID>` and `<USER_NAME>`: the signed-in user, for example `u_92` and `Sara`.

`projectKey` and `user.id` are required. If either is missing, `init()` renders nothing and logs `[loupe] init requires a projectKey` or `[loupe] init requires user.id` to the browser console.

For React (`useEffect`) and Vue 3 (`onMounted`) examples, see [Install Loupe with npm](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/install-npm.md#3-place-the-call-in-your-framework). Without a bundler, use the [script tag](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/embed-script-tag.md).

## Which AI agents and MCP clients can read the feedback?

Any MCP (Model Context Protocol, a standard way for AI agents to call external tools) client that can start a stdio server. A stdio server runs as a child process of the client and talks to it over standard input and output. Claude Code (Anthropic's command-line coding agent) and other stdio clients use the same command and environment variables.

> **Known issue:** in 0.13.1 and 0.14.0, the published `@loupekit/mcp` package fails to start with `ERR_MODULE_NOT_FOUND`. This affects both the default `npx -y @loupekit/mcp`, which resolves to 0.13.1, and the pinned `npx -y @loupekit/mcp@0.14.0`. Run the server from source instead; see [Known issues in 0.14.0](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/troubleshooting.md#known-issues-in-0140).

There are two MCP servers, with different tool sets:

| Server | Tools | Start it with |
|---|---|---|
| `@loupekit/mcp` (Node) | 19 tools: the comment tools (`list_comments`, `get_comment`, `update_status`, `propose_change`) plus selection, element-context, source-lookup, thread, activity, companion-chat, dashboard, hook-install and pull-request tools. See the [MCP reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/mcp.md) for the full list. | From source in 0.14.0 (see the known issue above). |
| `loupekit/laravel` | 4 tools: `list-comments`, `get-comment`, `propose-change`, `update-status` | `php artisan mcp:start loupe`, after `composer require laravel/mcp:^0.8` |

The Laravel server registers only when `laravel/mcp` is installed. Until you run `composer require laravel/mcp:^0.8`, the `mcp:start loupe` command does not exist.

See [Connect MCP clients](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/connect-mcp-clients.md).

## Is there a hosted Loupe Hub?

No. Loupe Hub routes tickets between the projects of one organization (the top-level group in Hub that holds members and projects), and you run it yourself. The `@loupekit/hub` package is private and is not on npm. You run it from a clone of the repository, on any host with Node 24, or on Google Cloud with the scripts in `packages/hub/deploy/`. See [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md) and [How Loupe Hub works](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/explanation/hub.md).

## What data does a comment capture?

A comment stores what you type (title, description, priority, change type) and what the widget measures:

- **Author**: the `user` object you passed to `init()`, with its `id`, `name` and any `email`.
- **Anchor**: a fingerprint of the target element, that is, a set of signals that identify it, used to find it again after a redeploy. See [Re-anchoring](Re-anchoring).
- **Element context**: the element's `outerHTML`, cut at 6,000 characters (with a trailing `…`), plus up to 19 computed style values.
- **Screenshot**: element and region comments attach a screenshot by default. Untick **Attach screenshot** to skip it.
- **Recording**: a screen recording of up to 20 seconds, attached when you record one.
- **Attachments**: any files you add to the comment.
- **Viewport**: the window width and height, touch support, coarse-pointer support, whether the browser can share the screen, and the SDK version.
- **Page**: the path and query string of the page you commented on.

In screenshots, elements marked with the `data-loupe-redact` attribute are left out of element shots and painted over in region shots, and the widget never captures its own panel. Screen recordings are different: they capture whatever is on screen in the selected area, including Loupe's own interface and `data-loupe-redact` elements. See [What a comment captures](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/explanation/auth-and-privacy.md#what-a-comment-captures).

## How do comments survive a redeploy?

Each comment stores a fingerprint of several signals: the tag name, `data-testid`, a stable `id`, the CSS path, the text, key attributes, and the position. On load, the widget scores candidate elements against it. A match below a score of 0.5 detaches the pin and marks the comment as moved. See [Re-anchoring](Re-anchoring).

## Does the widget change my site's styles?

No. The widget renders inside a shadow root on `#loupe-root`. A shadow root is an isolated part of the page whose CSS does not leak in or out, so the widget's CSS and your page's CSS do not affect each other. When the panel is docked (attached to the left, right or bottom edge) on a wide screen, it sets margins on `<html>` to make room. It does not do this in float mode, where the panel floats over the page, or at 640 px wide and below.

## Can I use Loupe without installing anything in my site?

Yes, with the browser extension. It injects the same widget into a tab when you click **Start Loupe on this tab** or use a right-click menu. You build it from source, then load it unpacked in the browser. See [Browser Extension](Browser-Extension).

## Something does not work. Where do I look?

Open [Troubleshoot Loupe](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/troubleshooting.md). Find the part of Loupe that fails (widget, Laravel, local server, MCP, extension or Hub), then the row whose symptom matches. Loupe prefixes its browser console messages with `[loupe]`, so search the Troubleshoot Loupe page for the console message text.

## Next steps

- [Getting Started](Getting-Started): install Loupe and try the demo.
- [Tutorial: pin your first comment and hand it to Claude Code](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/first-comment-local.md).
- [Documentation index](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/README.md).
