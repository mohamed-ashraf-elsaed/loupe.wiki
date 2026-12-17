# Laravel

The Laravel package `loupekit/laravel` stores Loupe comments in your app's own database, serves the widget's API under your app's authentication, and adds a *triage dashboard*: a board where you sort comments into stages. This page is a short how-to for each Laravel task. Each section links to the full guide for that task. Every config key, route and event is in the [Laravel package reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/LARAVEL.md).

Package page: [loupekit/laravel on Packagist](https://packagist.org/packages/loupekit/laravel).

## Contents

- [Prerequisites](#prerequisites)
- [Install](#install)
- [Verify](#verify)
- [Authorize users](#authorize-users)
- [Keep screenshots private (optional)](#keep-screenshots-private-optional)
- [Connect to Loupe Hub (optional)](#connect-to-loupe-hub-optional)
- [Connect Claude Code (optional)](#connect-claude-code-optional)
- [Upgrade](#upgrade)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)

## Prerequisites

- PHP 8.2 or later. Laravel 13 itself needs PHP 8.3 or later.
- Laravel 12 or 13. Loupe 0.14 and earlier also support Laravel 11.
- An authentication system with a route named `login`. The widget appears only for a signed-in user, and the dashboard sits behind your app's authentication. Laravel 11 and later ship no authentication scaffolding, so a new app has no `login` route.
- A database connection that `php artisan migrate` can write to. Loupe creates its tables there.
- Composer, and a terminal open in your app's root directory.
- `APP_ENV=local` in your `.env` file for the first run. In the `local` environment, any signed-in user can use Loupe, so you can test before you set up access. In any other environment, nobody has access until you [authorize users](#authorize-users).

## Install

The full guide, with custom prefixes, asset hosts and multiple guards, is [Install Loupe in a Laravel app](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md).

1. Require the package:

   ```bash
   composer require loupekit/laravel
   ```

   You should see Composer finish with `INFO  Discovering packages.` and a line `loupekit/laravel ..... DONE`. Laravel discovers the service provider and the `Loupe` facade automatically.

2. Run the installer:

   ```bash
   php artisan loupe:install
   ```

   You should see `Loupe installed. Next steps:`. The installer publishes the config, the migrations, the JavaScript assets (to `public/vendor/loupe`) and `app/Providers/LoupeServiceProvider.php`.

   - If `bootstrap/providers.php` exists, the installer adds the provider to it and prints `Registered LoupeServiceProvider`. Otherwise it prints `Could not auto-register the provider. Add App\Providers\LoupeServiceProvider::class to your providers list.` Add that class to your providers list by hand.
   - If your app has no route named `login`, the installer prints a warning. Add authentication before you continue.

   > **Warning:** `php artisan loupe:install --force` publishes every file again and overwrites `config/loupe.php` and `app/Providers/LoupeServiceProvider.php`. Any gate you edited in that provider is lost.

3. Create the tables:

   ```bash
   php artisan migrate
   ```

   You should see 13 Loupe migrations run, from `2024_01_01_000000_create_loupe_comments_table` to `2024_01_01_000012_create_loupe_notifications_table`.

4. Open the Blade layout that wraps your pages, for example `resources/views/layouts/app.blade.php`.

5. Add the `@loupeWidget` directive just before the closing `</body>` tag:

   ```blade
       @loupeWidget
     </body>
   </html>
   ```

   A *Blade directive* is a keyword that starts with `@`, which Laravel replaces with generated output when it renders the view.

6. Start the app:

   ```bash
   php artisan serve
   ```

   You should see `Server running on [http://127.0.0.1:8000].` Set `APP_URL` in `.env` to that exact URL, because Loupe builds the widget script URL from `APP_URL`.

7. Sign in to your app in the browser.

8. Open a page that uses the layout.

   You should see the Loupe launcher, a round button near the edge of the page.

9. Click the launcher, and leave a comment on an element. The widget's steps are in [Use the Loupe widget](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/use-the-widget.md#comment-on-an-element).

10. Open `/loupe/dashboard` in the same browser.

    You should see your comment as a card on the board.

    ![The Loupe dashboard served by a Laravel app at /loupe/dashboard, showing comments as cards on the board](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/laravel-dashboard.png)

To serve Loupe under a different prefix, set `LOUPE_PATH` (default `loupe`). The dashboard then moves to `/<LOUPE_PATH>/dashboard`.

## Verify

1. List Loupe's routes:

   ```bash
   php artisan route:list --name=loupe
   ```

   You should see routes named `loupe.comments.index`, `loupe.comments.store`, `loupe.blobs.store`, `loupe.hub.inbound` and `loupe.dashboard`, among others, all under your `LOUPE_PATH` prefix.

2. Sign in, open a page with `@loupeWidget`, and view the page source.

   You should see a script tag whose URL contains `vendor/loupe/sdk/loupe.js?v=`, followed by a call to `window.Loupe.init`.

3. Open `/loupe/dashboard`.

   You should see the comment you left as a card on the board.

## Authorize users

Loupe checks two *gates*, which are Laravel `Gate` abilities: `loupe:use` (the widget and its API) and `loupe:admin` (the dashboard). For each check, Loupe applies the first rule that matches:

1. A closure in `config('loupe.authorize.*')`, in every environment.
2. A closure registered with `Loupe::useWhen()` or `Loupe::adminWhen()`, in every environment.
3. Any signed-in user, when `APP_ENV=local` and `allow_in_local` in `config/loupe.php` is `true` (the default).
4. The gates in `app/Providers/LoupeServiceProvider.php`. As published, they deny everyone.

To give named people access with the gates:

1. Open `app/Providers/LoupeServiceProvider.php`.

   You should see a `gate()` method that defines `loupe:use` and `loupe:admin`, each with an empty email list.

2. Add emails to the lists. Put every dashboard user on both lists, because the dashboard reads its data through the `loupe:use` API:

   ```php
   protected function gate(): void
   {
       Gate::define('loupe:use', function ($user) {
           return in_array($user->email, [
               'sara@acme.com',
           ]);
       });

       Gate::define('loupe:admin', function ($user) {
           return in_array($user->email, [
               'sara@acme.com',
           ]);
       });
   }
   ```

3. Deploy the change.

   You should see `sara@acme.com` get the widget and the dashboard, and other signed-in users get a 403 `You are not authorized to use Loupe.` from Loupe's routes.

For closures in config, `Loupe::useWhen()`, turning off the local shortcut, and who appears in *@mention lists* (the people the widget suggests when you type `@`), see [Control who can use Loupe in Laravel](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-authorize.md).

## Keep screenshots private (optional)

By default, anyone who holds a screenshot link can open it: the read route `GET {path}/v1/blobs/{id}` is public and the answer is cached for a year. From 0.17.0 you can require a signed-in user who may use Loupe.

1. In `config/loupe.php`, set the blob middleware and a private disk:

   ```php
   'middleware' => [
       'api' => ['web', 'loupe.auth'],
       'dashboard' => ['web', 'loupe.auth'],
       'blobs' => ['web', 'loupe.auth'],
   ],

   'disk' => env('LOUPE_DISK', 'local'),
   ```

   Loupe adds `loupe.authorize:use` to the `blobs` stack for you.

2. Move the files already on the `public` disk (`storage/app/public/loupe/screenshots`) to the private disk under the same path, so the saved links keep working.

   You should see a guest get 401 (or the login page), a signed-in user without the `use` ability get 403, and an allowed user get the file with `Cache-Control: private, no-store, max-age=0`.

Apps that receive your tickets through Loupe Hub download the screenshot without a session, so they cannot fetch a protected one.

## Connect to Loupe Hub (optional)

Loupe Hub routes tickets from your app to another app in your organization. The full guide is [Connect apps to Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-connect-apps.md). See also [Loupe Hub](Loupe-Hub).

### Prerequisites

- A project in your Hub, with its Project ID and Project Secret. Hub shows the secret only once.
- Users with an email address. When the signed-in user has no email, the comment stays local.

### Steps

1. Add the three Hub variables to `.env`:

   ```dotenv
   LOUPE_HUB_URL=https://hub.example.com
   LOUPE_PROJECT_ID=<PROJECT_ID>
   LOUPE_PROJECT_SECRET=<PROJECT_SECRET>
   ```

   Replace `<PROJECT_ID>` (it starts with `prj_`) and `<PROJECT_SECRET>` (it starts with `psk_`) with the values Hub showed when you created the project. The package sends comments to Hub only when all three are set.

   | Env var | Config key | Type | Default | Value |
   |---|---|---|---|---|
   | `LOUPE_HUB_URL` | `loupe.hub.url` | string | `null` | The base URL of your Hub, for example `https://hub.example.com` |
   | `LOUPE_PROJECT_ID` | `loupe.hub.project_id` | string | `null` | The project's ID from the Hub dashboard |
   | `LOUPE_PROJECT_SECRET` | `loupe.hub.project_secret` | string | `null` | The project's secret from the Hub dashboard |

2. If your app's default queue connection (`queue.default`, which a stock app reads from `QUEUE_CONNECTION`) is not `sync`, start a worker:

   ```bash
   php artisan queue:work
   ```

   You should see `INFO  Processing jobs from the [default] queue.` On `sync`, the package sends each comment after the response, and you need no worker.

3. To receive tickets from other projects, set the project's inbound URL in Hub to:

   ```text
   https://<YOUR_APP_HOST>/<LOUPE_PATH>/v1/hub/inbound
   ```

   `<YOUR_APP_HOST>` is your app's public host, or the value of `LOUPE_DOMAIN` if you set it. `<LOUPE_PATH>` is `loupe` unless you set `LOUPE_PATH`.

### Verify

1. Leave a comment through the widget.
2. Open your project's page in Hub and find **Last 20 deliveries**.

   You should see a row for the comment with **Status** `ok`.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The log shows `[loupe] not sending comment to Hub: the user has no email`. | The signed-in user has no email. | Give the user an email, or return one from `loupe.user_resolver`. |
| Nothing reaches Hub, and the log has no Loupe line. | The queue is not `sync` and no worker runs. | Run `php artisan queue:work`. |
| Hub shows delivery error `HTTP 404` for your inbound URL. | The path does not match `LOUPE_PATH`, or the host does not match `LOUPE_DOMAIN`. | Fix the inbound URL as in step 3. |

More rows are in the [Hub guide's troubleshooting table](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-connect-apps.md#troubleshooting).

## Connect Claude Code (optional)

The package includes a local *MCP server* named `loupe`. MCP (Model Context Protocol) lets an AI agent such as Claude Code call tools. The server reads your database directly and gives the agent four tools: `list-comments`, `get-comment`, `propose-change` and `update-status`. It is a *stdio* server: the MCP client starts it and talks to it over standard input and output. The package registers it only when `laravel/mcp` is installed.

1. In your app's root directory, install `laravel/mcp`:

   ```bash
   composer require laravel/mcp:^1.2.1 --dev
   ```

   You should see Composer finish with a line `laravel/mcp ..... DONE`.

2. Add the server to `.mcp.json` in your project's root:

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

   `<ABSOLUTE_PATH_TO_APP>` is the full path of your Laravel app, for example `/srv/shop`. Claude Code runs this command itself, so you do not start the server by hand.

3. Restart Claude Code and run `/mcp`.

   You should see `loupe` listed as connected, with the tools `list-comments`, `get-comment`, `propose-change` and `update-status`.

For other clients, see [MCP Integration](MCP-Integration) and [Connect MCP clients](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/connect-mcp-clients.md#procedure-c-connect-the-laravel-server).

## Upgrade

The per-version notes are in [Upgrade Loupe](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/upgrade.md#laravel-package).

1. Require the new version. Replace `<VERSION>` with the version you want, for example `0.14.1`:

   ```bash
   composer require loupekit/laravel:^<VERSION>
   ```

   You should see `Upgrading loupekit/laravel (v<OLD> => v<NEW>)`.

2. Copy the new widget and dashboard JavaScript:

   ```bash
   php artisan vendor:publish --tag=loupe-assets --force
   ```

   You should see a `Copying directory` line that ends in `DONE`. If you skip this step, users keep the old widget, and its settings menu shows the package version highlighted next to the bundle version.

3. Copy any new migrations into your app:

   ```bash
   php artisan vendor:publish --tag=loupe-migrations
   ```

   You should see a `Copying directory` line that ends in `DONE`. Do not pass `--force`: without it, Laravel copies only the migration files you do not have yet. The package does not load migrations from `vendor/`, so a migration you do not publish never runs.

4. Run the migrations:

   ```bash
   php artisan migrate
   ```

   You should see one line per new migration, or `Nothing to migrate.` when the release added none.

5. If you cache config, routes or views, rebuild the caches:

   ```bash
   php artisan optimize:clear
   php artisan optimize
   ```

   You should see each command print an `INFO` line, then one line per cache that ends in `DONE`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The widget does not appear and the page has no `loupe.js` script tag. | Nobody is signed in, the user is not authorized, or `LOUPE_ENABLED=false`. | Sign in, grant access (see [Authorize users](#authorize-users)), and check `LOUPE_ENABLED`. |
| A Loupe route answers 403 `You are not authorized to use Loupe.` | No rule grants this user access. Outside `local`, the published gates deny everyone. In `local`, an authorize closure, a `Loupe::useWhen()` or `Loupe::adminWhen()` closure, or `allow_in_local` set to `false` can also deny the user. | Add the user to the gates in `app/Providers/LoupeServiceProvider.php`, or fix the closure. See [Authorize users](#authorize-users). |
| The dashboard answers 403 `Unauthenticated. This app has no [login] route…` | You are not signed in and the app has no `login` route. | Add authentication with a `login` route, then sign in. |
| The log shows `[loupe] loupe_comments is missing …` | A newer package writes columns your database lacks. The log line says to run `migrate`, but `migrate` finds nothing until you publish the new migrations. | Run `php artisan vendor:publish --tag=loupe-migrations`, then `php artisan migrate`. |

More causes and fixes are in the [install guide's troubleshooting table](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md#troubleshooting).

## Next steps

- [Install Loupe in a Laravel app](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-install.md): the full guide, including custom domains, asset hosts and multiple guards.
- [Control who can use Loupe in Laravel](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-authorize.md)
- [Laravel package reference (LARAVEL.md)](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/LARAVEL.md)
- [Upgrade Loupe](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/upgrade.md)
- [loupekit/laravel on Packagist](https://packagist.org/packages/loupekit/laravel)
