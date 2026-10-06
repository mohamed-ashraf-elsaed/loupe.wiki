<!-- Publishing note: the docs/ links and the image URL on this page point at the main branch. They resolve only after docs/explanation/, docs/how-to/ and docs/images/ are merged to main. Push this wiki page after that merge. -->

# Authentication

This page is an overview. It explains how each Loupe backend decides who a user is and what that user may do, and it describes Loupe 0.14.0. One short how-to, [Sign a user for the local server](#sign-a-user-for-the-local-server), shows the steps for the local server. For the full explanation, with every source reference, read [Identity, access and privacy in Loupe](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/explanation/auth-and-privacy.md).

## Contents

- [Terms used on this page](#terms-used-on-this-page)
- [How each backend identifies users](#how-each-backend-identifies-users)
- [Local server: signed user id or admin key](#local-server-signed-user-id-or-admin-key)
- [Sign a user for the local server](#sign-a-user-for-the-local-server)
- [Laravel package: the session](#laravel-package-the-session)
- [Loupe Hub: signed projects and organization members](#loupe-hub-signed-projects-and-organization-members)
- [Screenshots and recordings](#screenshots-and-recordings)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)

## Terms used on this page

| Term | Meaning |
|---|---|
| `projectKey` | The public id of a Loupe project, for example `pk_demo_acme`. The widget sends it with every request. |
| Project secret | The private string the backend stores for a project. Only your servers may hold it. On the local server it is also the admin key. |
| `apiBase` | The URL of the backend the widget talks to, for example `http://localhost:8787`. Without it, the widget works offline. |
| HMAC | A hash-based message authentication code: a signature computed from a message and a secret key. Loupe uses HMAC-SHA256, written as lowercase hex. |
| Guard | A Laravel component that resolves the signed-in user for a request, such as `web`. |
| Gate | A named Laravel authorization check, defined with `Gate::define()`, that returns `true` or `false` for a user. |
| Ability | One of the two permissions the Laravel package checks: `use` (the widget and its API) and `admin` (the dashboard). |
| CSRF token | The per-session token Laravel requires on state-changing requests, to block cross-site request forgery. |
| Local shortcut | The Laravel setting `allow_in_local`. While it is `true`, any signed-in user may use Loupe in the `local` environment. |

## How each backend identifies users

The widget, also called the SDK, never decides who the user is. It sends what the host page gives it, and the backend decides whether to believe it. Each backend answers that question in its own way:

| Backend | How it identifies the user | How it identifies an admin |
|---|---|---|
| Local server (`@loupekit/server`) | A user id signed with the project secret (`X-Loupe-User` plus `X-Loupe-Hmac`) | The project secret itself, sent as `X-Loupe-Admin` |
| Laravel package (`loupekit/laravel`) | The Laravel session: the signed-in user | The `admin` ability: config key `authorize.dashboard`, gate `loupe:admin`, a closure, or the local shortcut |
| Loupe Hub | The email inside a request that a project signed | Google sign-in, then organization roles (owner or member) |
| No backend (offline mode) | None. Without `apiBase`, comments stay in the browser's `localStorage` and nothing is checked | None |

## Local server: signed user id or admin key

Every authenticated request names a project with `projectKey`. The server then accepts one of two credentials (`packages/server/auth.ts:29-43`):

```mermaid
flowchart TD
  R["request"] --> K{"projectKey given?"}
  K -- no --> E400["400 missing projectKey"]
  K -- yes --> P{"project found?"}
  P -- no --> E404["404 unknown project"]
  P -- yes --> ADM{"X-Loupe-Admin == project secret?"}
  ADM -- yes --> OKA["admin: dashboard, MCP"]
  ADM -- no --> USR{"X-Loupe-Hmac ==<br/>HMAC-SHA256(X-Loupe-User, secret)?"}
  USR -- yes --> OKU["user: SDK"]
  USR -- no --> E401["401 invalid or missing credentials"]
```

Three routes are public. They take no `projectKey` and no credentials: `GET /v1/health` (`packages/server/index.ts:123`), the reaction list `GET /v1/reactions/allowed` (`packages/server/index.ts:453-455`) and blob reads `GET /v1/blobs/{id}` (`packages/server/index.ts:473-480`).

- **User mode.** Your app's server computes `userHmac`, the hex HMAC-SHA256 of `user.id` keyed with the project secret, and passes it to `Loupe.init()`. The SDK always sends `X-Loupe-User` and adds `X-Loupe-Hmac` only when `userHmac` is set (`packages/sdk/src/http-adapter.ts:19-24`). The local server has no unsigned user mode, so a widget without `userHmac` cannot read or write comments.
- **Admin mode.** The project secret is also the admin key. The local dashboard reads it from `?key=` and keeps it in `localStorage` as `loupe_admin` (`packages/dashboard/app.ts:32-33`), so you open `http://localhost:8787/dashboard/?key=<ADMIN_KEY>` once. The MCP server reads it from the `LOUPE_ADMIN_KEY` environment variable (`packages/mcp/index.ts:93`), for example `LOUPE_ADMIN_KEY=<ADMIN_KEY>`. See [MCP Integration](MCP-Integration) for the full command.
- Both comparisons are constant-time (`packages/server/auth.ts:9-13`).
- A user may create a comment only under their own id. Anything else gets `403 cannot post as another user` (`packages/server/index.ts:519`).

The server has no HTTP endpoint that creates projects. On the local server, a project and its secret come from the seed script.

## Sign a user for the local server

This how-to signs one user id so the widget can read and write comments on the local server.

### Prerequisites

- Node.js and a clone of the repository, with `npm install` run in the repository root. See [Getting Started](Getting-Started).
- A terminal open in the repository root. The root `npm run seed` and `npm start` scripts delegate to `@loupekit/server` (`package.json:25-26`).

### Steps

1. Create the demo project:

   ```bash
   npm run seed
   ```

   You should see three lines like these (`packages/server/seed.ts:14-16`):

   ```text
   Seeded project: pk_demo_acme
     admin key   (dashboard ?key= / X-Loupe-Admin): sk_demo_acme_0f3b9c
     demo HMAC    (host-app-injected for u_92): <DEMO_HMAC>
   ```

   The project secret comes from the `LOUPE_DEMO_SECRET` environment variable. When it is unset, the secret is `sk_demo_acme_0f3b9c` (`packages/server/seed.ts:8`). To use your own secret, run `LOUPE_DEMO_SECRET=<PROJECT_SECRET> npm run seed`.

2. Start the server:

   ```bash
   npm start
   ```

   You should see `[loupe] API + static on http://localhost:8787  (dashboard: /dashboard/ · demo: /demo/)`. The port is 8787 unless you set `PORT` (`packages/server/index.ts:28`).

3. On your app's server, compute the HMAC for the signed-in user. Never compute it in the browser: browser code can be read, and the secret is the admin key.

   ```js
   // Runs on your app's server. The project secret never reaches the browser.
   import { createHmac } from "node:crypto";

   const userHmac = createHmac("sha256", "<PROJECT_SECRET>")
     .update("<USER_ID>")
     .digest("hex");
   ```

   - `<PROJECT_SECRET>`: the admin key that `npm run seed` printed. Read it from your server's environment in real code.
   - `<USER_ID>`: the signed-in user's id, as a string. It must be exactly the `user.id` you pass in the next step.

4. Render `userHmac` into the page and initialize the widget with it:

   ```js
   Loupe.init({
     projectKey: "pk_demo_acme",
     apiBase: "http://localhost:8787",
     user: { id: "<USER_ID>", name: "<USER_NAME>" },
     userHmac: "<USER_HMAC>",
   });
   ```

   - `<USER_ID>`: the same id you signed in step 3.
   - `<USER_NAME>`: the name Loupe shows on the user's comments.
   - `<USER_HMAC>`: the `userHmac` value from step 3.

### Verify

Ask the server for the project's comments as the demo user `u_92`, with the demo HMAC from step 1:

```bash
curl -s "http://localhost:8787/v1/comments?projectKey=pk_demo_acme" \
  -H "X-Loupe-User: u_92" \
  -H "X-Loupe-Hmac: <DEMO_HMAC>"
```

You should see a JSON array: `[]` on a new database, or the project's comments. If you see `{"error":"invalid or missing credentials"}`, see [Troubleshooting](#troubleshooting).

## Laravel package: the session

The Laravel package ignores `X-Loupe-User` and `X-Loupe-Hmac`, and it needs no `userHmac`. The SDK still sends `X-Loupe-User`; the package does not read it. The widget it renders sends the CSRF token and uses `credentials: 'same-origin'`, so the session cookie authenticates each call (`packages/laravel/resources/views/widget.blade.php:6-15`).

- **Who.** The package tries each guard in `config('loupe.guards')` (env `LOUPE_GUARDS`) in order, and the first signed-in user wins. An empty list means the default guard (`packages/laravel/src/Loupe.php:43-75`). `describeUser()` turns that user into `{id, name, email}`, or calls your `user_resolver` (`packages/laravel/src/Loupe.php:99-120`).
- **Identity check.** A new comment that carries a non-empty `author.id` different from `describeUser()['id']` gets `403 cannot post as another user`. A comment with no `author.id` is not refused by this check (`packages/laravel/src/Http/Controllers/CommentController.php:92-97`).
- **Access.** Two abilities are decided in this order (`packages/laravel/src/Loupe.php:173-195`). The `use` ability covers the widget and its API; its config key is `authorize.use` and its gate is `loupe:use`. The `admin` ability covers the dashboard; its config key is `authorize.dashboard` and its gate is `loupe:admin` (`packages/laravel/src/Loupe.php:91`).
  1. No signed-in user: denied.
  2. A closure in `config('loupe.authorize.use')` or `config('loupe.authorize.dashboard')`, in every environment.
  3. A closure registered with `Loupe::useWhen()` or `Loupe::adminWhen()` (`packages/laravel/src/Loupe.php:26,31`).
  4. In the `local` environment, any signed-in user, while `allow_in_local` is `true` (the default).
  5. The `loupe:use` or `loupe:admin` gate. The package defines both to deny until your app redefines them (`packages/laravel/src/LoupeServiceProvider.php:66-74`).

Outside `local`, every user gets `403` until you grant access. The smallest grant is a gate in a service provider:

```php
use Illuminate\Support\Facades\Gate;

Gate::define('loupe:use', fn ($user) => in_array($user->email, ['sara@acme.com']));
Gate::define('loupe:admin', fn ($user) => in_array($user->email, ['sara@acme.com']));
```

Put every dashboard user on both lists, because the dashboard reads its data through the `use` API. For the other methods, follow [Control who can use Loupe in Laravel](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-authorize.md).

## Loupe Hub: signed projects and organization members

Hub connects apps in one organization and routes tickets between them. See [Loupe Hub](Loupe-Hub). It has two separate identity paths.

**Apps.** A project signs each API request with its project secret. Hub project secrets start with `psk_` (`packages/hub/store.ts:164`). The headers are `X-Loupe-Project`, `X-Loupe-Timestamp` and `X-Loupe-Signature`, where the signature is hex HMAC-SHA256 over `<timestamp>.<raw body>` (`packages/hub/index.ts:154-171`). A timestamp more than 300 seconds from Hub's clock is refused (`packages/hub/crypto.ts:19`).

The reporter is the `user.email` inside that signed body. Hub accepts it only when the email's domain equals the organization's allowed domain, or when the email is an explicit member (`packages/hub/store.ts:151-155`). An owner sets the allowed domain, for example `acme.com`, when creating the organization or later on the organization page. Otherwise Hub answers `403 user not in organization` (`packages/hub/index.ts:214`). The secret proves which app sent the ticket; it does not prove who the person was, so Hub trusts each app to report its own users honestly.

Deliveries from Hub to a Laravel app are signed the same way, with `X-Loupe-Hub-*` headers. The app checks the headers, the project, the timestamp and the signature in its inbound receiver (`packages/laravel/src/Http/Middleware/VerifyHubSignature.php:31-60`).

**People.** The Hub dashboard uses Google sign-in. Hub verifies the ID token and requires a verified email (`packages/hub/google.ts:16-23`), then keeps the session in an `HttpOnly; Secure; SameSite=Lax` cookie named `hub_session` (`packages/hub/index.ts:14,93-95`).

![The Loupe Hub sign-in page](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/hub-signin.png)

Organization owners create projects in the dashboard. Hub shows a new project's secrets once, with the note "Copy now. These secrets are shown only once." (`packages/hub/views.ts:125-129`). To get a new secret later, rotate it. For the steps, see [Manage Hub organizations and projects](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-manage-projects.md).

## Screenshots and recordings

Uploads are stored under a random UUID. Reading one needs no credentials on either the local server (`packages/server/index.ts:473-480`) or Laravel (`packages/laravel/routes/loupe.php:18`). Both send `Cache-Control: public, max-age=31536000, immutable`, so the response is cached publicly for a year (`packages/server/index.ts:480`, `packages/laravel/src/Http/Controllers/BlobController.php:74`). Anyone who holds a blob URL can open it. The protection is that the URL cannot be guessed, not that it is private.

To keep sensitive parts of a page out of captures, add `data-loupe-redact` to them. The explanation page covers what a comment captures and what never leaves the page.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Local server: `400 missing projectKey` | The request has no `projectKey`. | Pass `projectKey` to `Loupe.init()`, or add `?projectKey=<PROJECT_KEY>` to the request. |
| Local server: `404 unknown project` | No project with that key exists. | Run `npm run seed`, or use the key it printed. |
| Local server: `401 invalid or missing credentials` | `userHmac` is missing, was computed with a different secret, or was computed over a different id than `user.id`. | Recompute the HMAC with the current project secret over the exact `user.id` string you pass to `Loupe.init()`. |
| Local server: `403 cannot post as another user` | The comment's `author.id` differs from the signed `X-Loupe-User`. | Post only as the user the HMAC was computed for. |
| Local dashboard says ``Not authorized. Open this page with ?key=<project secret> (from `npm run seed`).`` | The `?key=` value is missing or wrong (`packages/dashboard/app.ts:117-136`). | Open `http://localhost:8787/dashboard/?key=<ADMIN_KEY>` with the admin key that `npm run seed` printed. |
| Laravel: `403` outside `local` | The `loupe:use` or `loupe:admin` gate still denies everyone. | Define the gates, as shown in [Laravel package: the session](#laravel-package-the-session). |
| Laravel: `403 cannot post as another user` | The comment's `author.id` differs from `describeUser()['id']`. | Let the widget post the identity it was given, or align your `user_resolver` with the id the widget sends. |
| Hub: `401 timestamp out of range` | The sender's clock differs from Hub's by more than 300 seconds. | Sync the sender's clock, for example with NTP. |
| Hub: `401 invalid signature` | The body was signed with a different secret, or changed after signing. | Sign `<timestamp>.<raw body>` with the current `psk_` secret, and send the exact bytes you signed. |
| Hub: `403 user not in organization` | The reporter's email is not a member and its domain is not the organization's allowed domain. | Add the email as a member, or set the allowed domain on the organization page. |

## Next steps

- [Identity, access and privacy in Loupe](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/explanation/auth-and-privacy.md): the full explanation, including a who-may-do-what table per backend.
- [Control who can use Loupe in Laravel](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/laravel-authorize.md): gates, closures, the local shortcut and mention lists.
- [Getting Started](Getting-Started): run the local server and the demo.
- [Loupe Hub](Loupe-Hub): organizations, projects and ticket routing.
- [MCP Integration](MCP-Integration): how an agent connects with the admin key.
- [Browser Extension](Browser-Extension): the extension takes a project key, user id and optional HMAC in its popup.
