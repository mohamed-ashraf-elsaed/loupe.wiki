# Getting Started

This page shows you how to run Loupe 0.14.0 on your machine and leave your first comment, then lists each way to add Loupe to your own app with its first steps and a link to the full guide.

**Contents**

- [Prerequisites](#prerequisites)
- [Try Loupe locally](#try-loupe-locally)
- [Verify](#verify)
- [Choose an integration](#choose-an-integration)
  - [Script tag](#script-tag)
  - [npm](#npm)
  - [Laravel](#laravel)
  - [Browser extension](#browser-extension)
  - [MCP server](#mcp-server)
  - [Local server](#local-server)
  - [Loupe Hub](#loupe-hub)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)

## Prerequisites

- **Node.js 24 or later.** The project's CI builds and tests on Node 24. Check your version:

  ```bash
  node --version
  ```

  You should see `v24` or a later major version, for example `v24.4.0`.

- **Git**, to clone the repository.
- **For the Laravel package only:** PHP 8.2 or later (8.3 or later for Laravel 13), a Laravel 11, 12 or 13 app, and Composer.

## Try Loupe locally

The local server stores data in PGlite, a Postgres database that runs inside the Node process, so you need no external services.

1. Clone the repository:

   ```bash
   git clone https://github.com/mohamed-ashraf-elsaed/loupe.git
   ```

   You should see Git create a `loupe` directory.

2. Go to the repository root. Run every later command on this page from here unless a step says otherwise:

   ```bash
   cd loupe
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

   You should see npm finish with an `added … packages` line.

4. Build the packages. The build runs in this order: shared, sdk, mcp, dashboard, extension.

   ```bash
   npm run build
   ```

   You should see each package build without errors.

5. Create the demo project:

   ```bash
   npm run seed
   ```

   You should see output that ends with these three lines:

   ```text
   Seeded project: pk_demo_acme
     admin key   (dashboard ?key= / X-Loupe-Admin): sk_demo_acme_0f3b9c
     demo HMAC    (host-app-injected for u_92): decb2c23961bbcea494b1034aad995b8f30c9a2e517598667b791b73e8752846
   ```

   The output contains three values:

   - **Project key** (`pk_demo_acme`): the public id of a Loupe project. The widget sends it with every request.
   - **Admin key** (`sk_demo_acme_0f3b9c`): the project's secret. The dashboard and the MCP server send it to read and change every comment in the project. Keep a real one private.
   - **Demo HMAC**: a signature of the user id `u_92`, made with the admin key. An HMAC (hash-based message authentication code) proves to the server that your app, which knows the secret, vouched for this user. In a real app your server computes it; the demo page has it built in.

   The admin key is `sk_demo_acme_0f3b9c` unless you set the `LOUPE_DEMO_SECRET` environment variable before you run the seed. Leave it unset for this walkthrough.

6. Start the server:

   ```bash
   npm start
   ```

   You should see `[loupe] API + static on http://localhost:8787  (dashboard: /dashboard/ · demo: /demo/)`. Leave this terminal open.

7. Open http://localhost:8787/demo/ in your browser.

   You should see the demo page with the Loupe launcher, the round button that opens the Loupe panel, in the corner.

   ![The demo page with the round Loupe launcher button in the bottom corner and the panel closed](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/sdk-launcher.png)

8. In a new tab, open the triage board, the dashboard where you sort comments by stage:

   ```text
   http://localhost:8787/dashboard/?key=sk_demo_acme_0f3b9c
   ```

   You should see a board with the columns Queue, To Do, In Progress, In Review and Resolved. The board opens project `pk_demo_acme` by default. It saves the key in your browser's localStorage, so later visits to `http://localhost:8787/dashboard/` do not need `?key=`.

For a guided walk through the same steps, follow the [tutorial: pin your first comment and hand it to Claude Code](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/first-comment-local.md).

## Verify

Leave one comment on the demo page and check that it reaches the board.

1. On the demo page, click the launcher.

   You should see the Loupe panel open.

2. Click **✛ Pin feedback on this page**.

   You should see the **Comments** tab, and the cursor changes to a crosshair.

3. Click any element on the page.

   You should see a small form open next to the element.

4. Enter a title and a description, then click **Comment**.

   You should see a numbered pin on the element.

5. Switch to the dashboard tab.

   You should see the comment in the **Queue** column within about 4 seconds. The board refreshes every 4 seconds.

## Choose an integration

Pick the integration that matches your app. Each section gives the first steps; the full guide has every option.

| Integration | Use it when | First command | Full guide |
|---|---|---|---|
| [Script tag](#script-tag) | You want the widget on a page without a build step. | `<script src="http://localhost:8787/sdk/index.global.js">` | [Embed the widget with a script tag](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/embed-script-tag.md) |
| [npm](#npm) | Your app uses a bundler. | `npm i @loupekit/sdk` | [Install the SDK from npm](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/install-npm.md) |
| [Laravel](#laravel) | Your app runs Laravel 11, 12 or 13. | `composer require loupekit/laravel` | [Install the Laravel package](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md) |
| [Browser extension](#browser-extension) | You want to comment on a site you cannot change. | `npm run build` | [Use the browser extension](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/browser-extension.md) |
| [MCP server](#mcp-server) | You want an AI agent to read and act on comments. | `.mcp.json` entry | [Connect MCP clients](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/connect-mcp-clients.md) |
| [Local server](#local-server) | You need the comment API for the script tag, npm or extension. | `npm start` | [Run the local server](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/run-local-server.md) |
| [Loupe Hub](#loupe-hub) | You want to route tickets between apps. | `node packages/hub/index.ts` | [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md) |

### Script tag

The local server already serves the browser build of the SDK at `http://localhost:8787/sdk/index.global.js`, so you can try the script tag without installing anything.

1. Keep the local server from [Try Loupe locally](#try-loupe-locally) running.
2. Add this before `</body>` in any HTML page:

   ```html
   <script src="http://localhost:8787/sdk/index.global.js"></script>
   <script>
     Loupe.init({
       projectKey: "pk_demo_acme",
       user: { id: "u_92", name: "Sara", email: "sara@acme.com" },
       // Demo value from `npm run seed`. In production your server computes this.
       userHmac: "decb2c23961bbcea494b1034aad995b8f30c9a2e517598667b791b73e8752846",
       apiBase: "http://localhost:8787",
     });
   </script>
   ```

3. Open the page in your browser.

   You should see the Loupe launcher. Comments you leave appear on the board at `http://localhost:8787/dashboard/`.

To host the file yourself, install the package and copy the build to your static folder:

```bash
npm i @loupekit/sdk
cp node_modules/@loupekit/sdk/dist/index.global.js <STATIC_DIR>/loupe.js
```

`<STATIC_DIR>` is the folder your web server serves as static files. Then change the `src` to `/loupe.js`. Full guide: [Embed the widget with a script tag](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/embed-script-tag.md).

### npm

1. In your app's directory, install the SDK:

   ```bash
   npm i @loupekit/sdk
   ```

   You should see npm finish with an `added … packages` line.

2. Call `init` once, after your app knows who the user is:

   ```ts
   import { init } from "@loupekit/sdk";

   init({
     projectKey: "pk_demo_acme",
     user: { id: "u_92", name: "Sara" },
     // Demo value from `npm run seed`. In production your server computes this.
     userHmac: "decb2c23961bbcea494b1034aad995b8f30c9a2e517598667b791b73e8752846",
     apiBase: "http://localhost:8787",
   });
   ```

   `apiBase` connects the widget to the local server from [Try Loupe locally](#try-loupe-locally). Without `apiBase`, comments are stored only in the browser's localStorage.

3. Start your dev server and open the app.

   You should see the Loupe launcher on the page.

Full guide: [Install the SDK from npm](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/install-npm.md). Every `init()` option, with its type and default, is in the [SDK reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/sdk.md).

### Laravel

The `loupekit/laravel` package stores comments in your app's database, adds access gates and a dashboard, and renders the widget with the `@loupeWidget` Blade directive. Run these steps in your Laravel app's directory.

1. Install the package:

   ```bash
   composer require loupekit/laravel
   ```

   You should see a line `loupekit/laravel ..... DONE` after `INFO  Discovering packages.`

2. Publish the config, migrations, assets and dashboard provider:

   ```bash
   php artisan loupe:install
   ```

   You should see the output end with `Loupe installed. Next steps:` and a numbered list that starts with `1. Run php artisan migrate`.

3. Create the Loupe tables:

   ```bash
   php artisan migrate
   ```

   You should see 13 Loupe migrations run.

4. Add `@loupeWidget` to your layout, just before the closing `</body>` tag:

   ```blade
       @loupeWidget
     </body>
   </html>
   ```

   Sign in to your app and open a page that uses the layout. You should see the Loupe launcher.

Full guides: [Install the Laravel package](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md) and [Authorize who can use Loupe](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-authorize.md). Wiki summary: [Laravel](Laravel).

### Browser extension

The extension runs Loupe on any site without installing the SDK. It is not in a store yet, so you load it from your clone.

1. Build the packages, if you have not already done so in [Try Loupe locally](#try-loupe-locally):

   ```bash
   npm run build
   ```

   You should see the extension build end with a `Build success` line.

2. Open `chrome://extensions` in Chrome.
3. Turn on **Developer mode** in the top-right corner.

   You should see the **Load unpacked** button.

4. Click **Load unpacked**, then select the `packages/extension` folder inside your clone.

   You should see a card named **Loupe — visual feedback** in the list.

5. Click the Loupe icon in the Chrome toolbar.

   You should see the popup with the **Save settings** and **Start Loupe on this tab** buttons.

6. Enter `pk_demo_acme` in **Project key** and `u_92` in **User id**. To send comments to the local server, also enter `http://localhost:8787` in **API base** and the demo HMAC from `npm run seed` in **User HMAC**.
7. Click **Save settings**.

   You should see **Saved ✓**.

8. Open the site you want to review, click the Loupe icon, and click **Start Loupe on this tab**.

   You should see the Loupe panel open on the page.

Full guide: [Use the browser extension](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/browser-extension.md). Wiki summary: [Browser Extension](Browser-Extension).

### MCP server

MCP (Model Context Protocol) is a protocol that lets an AI agent call tools that a separate program provides. `@loupekit/mcp` is such a program: it gives an agent like Claude Code tools to list, read and update your comments. The agent starts it for you; you do not run it in a terminal.

The published 0.14.0 package fails at start with `ERR_MODULE_NOT_FOUND`, so register the copy in your clone instead. `npm run build` in [Try Loupe locally](#try-loupe-locally) already built what it needs.

1. In the root of the project you work on with Claude Code, create a file named `.mcp.json`:

   ```json
   {
     "mcpServers": {
       "loupe": {
         "command": "node",
         "args": ["<ABSOLUTE_PATH_TO_CLONE>/packages/mcp/index.ts"],
         "env": {
           "LOUPE_API": "http://localhost:8787",
           "LOUPE_PROJECT_KEY": "pk_demo_acme",
           "LOUPE_ADMIN_KEY": "sk_demo_acme_0f3b9c"
         }
       }
     }
   }
   ```

   `<ABSOLUTE_PATH_TO_CLONE>` is the full path of the `loupe` directory you cloned. To print it, run `pwd` in that directory.

2. Start Claude Code from the same directory:

   ```bash
   claude
   ```

   You should see Claude Code ask whether to trust the project's MCP servers.

3. Approve `loupe`.
4. Run `/mcp` in Claude Code.

   You should see `loupe` listed as connected.

Full guide, including other MCP clients: [Connect MCP clients](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/connect-mcp-clients.md). Wiki summary: [MCP Integration](MCP-Integration).

### Local server

The local server is the comment API that the script tag, npm and extension integrations talk to. You started it in [Try Loupe locally](#try-loupe-locally). It listens on port 8787 unless you set the `PORT` environment variable, and it also serves the dashboard at `/dashboard/`, the demo at `/demo/` and the SDK build at `/sdk/`. Opening `/` redirects to `/dashboard/`.

Full guide: [Run the local server](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/run-local-server.md).

### Loupe Hub

Loupe Hub is a separate server that groups projects into organizations (an organization is a team's set of Loupe projects) and routes tickets from one project to another. It is not published to npm; you run it from the repository.

Sign-in to the Hub web pages uses Google only. Without the `GOOGLE_CLIENT_ID` environment variable, the sign-in page shows **GOOGLE_CLIENT_ID is not configured on this server.** The steps below run Hub without it, so you can use its signed API but not its web pages. To create the Google client, see [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md#create-the-google-oauth-client).

1. Create a demo organization and project:

   ```bash
   node packages/hub/seed.ts sara@acme.com http://127.0.0.1:8791/webhook acme.com
   ```

   The three arguments are, in order:

   - the owner's email address, which becomes the organization's owner;
   - the webhook URL, where Hub delivers tickets for this project;
   - the allowed email domain: anyone with an address on this domain may report into the organization.

   You should see the organization id and project id, followed by three lines:

   ```text
   LOUPE_PROJECT_ID=<PROJECT_ID>
   LOUPE_PROJECT_SECRET=<PROJECT_SECRET>
   WEBHOOK_SECRET=<WEBHOOK_SECRET>
   ```

   `LOUPE_PROJECT_ID` and `LOUPE_PROJECT_SECRET` identify the project and sign its requests to Hub. `WEBHOOK_SECRET` is what Hub signs its webhook deliveries with. Copy all three.

2. Start Hub:

   ```bash
   HUB_ALLOW_PRIVATE_URLS=1 node packages/hub/index.ts
   ```

   You should see `[hub] Loupe Hub on http://127.0.0.1:8790`.

   `HUB_ALLOW_PRIVATE_URLS=1` turns off the guard that stops Hub from sending webhooks to loopback and private addresses, so it can reach a receiver on `127.0.0.1`. Use it for local development only; never set it in production.

To send a ticket through Hub with these secrets, follow the [tutorial: route a ticket between two projects](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/hub-two-projects-local.md). Full guide: [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md). Wiki summary: [Loupe Hub](Loupe-Hub).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Comments on the demo page do not reach the board. | `LOUPE_DEMO_SECRET` was set when you ran `npm run seed`, so the project secret no longer matches the HMAC built into the demo page. | Run `unset LOUPE_DEMO_SECRET`, then `npm run seed` again, and reload the demo page. |
| The console shows `[loupe] init requires a projectKey` or `[loupe] init requires user.id`. | `init()` was called without `projectKey` or `user.id`. | Pass both. The widget does not start without them. |
| The dashboard says it is not authorized. | The `?key=` value is missing or wrong. | Open `http://localhost:8787/dashboard/?key=sk_demo_acme_0f3b9c`, or use the admin key that `npm run seed` printed. |
| `npx -y @loupekit/mcp` exits with `ERR_MODULE_NOT_FOUND` for `@loupekit/shared`. | The published 0.14.0 package does not declare `@loupekit/shared` as a runtime dependency. | Register the clone copy, as shown in [MCP server](#mcp-server). |
| The extension does nothing after **Start Loupe on this tab**. | The popup has no project key or user id, or the site was hidden from the right-click menu. | Fill in both fields and save. On a hidden site, right-click the page and choose **Show / hide Loupe on this page**. |
| The Hub page shows **GOOGLE_CLIENT_ID is not configured on this server.** | Hub was started without `GOOGLE_CLIENT_ID`. | Create a Google OAuth client and start Hub with `GOOGLE_CLIENT_ID=<GOOGLE_CLIENT_ID>`. See [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md). |

More fixes for every integration are in [Troubleshooting](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/troubleshooting.md).

## Next steps

- [Use the widget](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/use-the-widget.md): pin, record, reply and resolve feedback.
- [Authentication](Authentication): how the signed user identity (`userHmac`) works.
- [Features](Features): what the widget, board and agent tools do.
- [Documentation index](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/README.md): every guide, reference page and explanation.
