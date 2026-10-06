# Loupe Hub

This page is an overview: it explains what Loupe Hub does and how its parts fit together in Loupe 0.14.0. It is not a setup guide. To set up Hub for the first time, start with the tutorial [Route a ticket between two projects with a local Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/hub-two-projects-local.md). To install and run Hub on a server, follow [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md).

Loupe Hub is a self-hosted server that moves feedback between the apps of one organization. A *comment* is feedback that a person files in a Loupe app. A comment becomes a *ticket* when Hub sends it to another app, where it appears as a card on that app's board. Two security behaviors are newer than 0.14.0 and are marked **Unreleased**.

Hub is the private package `@loupekit/hub`. It is not published to npm; you run it from a checkout of the repository.

For exact request shapes and error codes, see the [Loupe Hub reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/hub.md).

The examples on this page use two projects: **Shop**, which sends tickets, and **Tracker**, which receives them. The screenshots show the sending project as **Demo Project**.

## Contents

- [Concepts](#concepts)
- [Run Hub](#run-hub)
- [Create an organization and a project](#create-an-organization-and-a-project)
- [Routing](#routing)
- [Responses](#responses)
- [Two-way updates](#two-way-updates)
- [Security](#security)
- [Laravel](#laravel)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)

## Concepts

| Term | Meaning |
|---|---|
| **Organization** | The top-level group. It holds members, an optional allowed domain, and projects. The person who creates it becomes its first **owner**. |
| **Owner / member** | Owners change everything: members, the allowed domain, projects, URLs, routes and secrets. Members can view the organization and project pages but change nothing. |
| **Allowed domain** | An optional email domain such as `acme.com`. Anyone whose email domain matches it exactly may submit tickets without being a listed member. |
| **Project** | One app connected to Hub, with an ID that starts with `prj_`. |
| **Comment** | Feedback filed in a Loupe app. It stays in that app. |
| **Ticket** | A comment that Hub has delivered to another project or to a webhook. |
| **Project secret** | `psk_…`. The app signs what it sends to Hub with it, and Hub signs deliveries *to* that app with it. The app stores it as `LOUPE_PROJECT_SECRET`. |
| **Webhook signing secret** | `whs_…`. Hub signs deliveries to the project's external webhook with it. |
| **Inbound URL** | Where a project receives tickets and updates from other projects, for example `https://tracker.example.com/loupe/v1/hub/inbound`. A project with an inbound URL *receives*. |
| **Destination** | The project that this project's tickets go to. It must be in the same organization, must not be the project itself, and must have an inbound URL. |
| **Webhook URL** | An optional external URL that gets tickets when no destination project is set. |
| **`reply_url`** | The URL that the sending app gives Hub with each ticket. Hub posts the receiver's updates on that ticket back to it. |
| **Stage** | A ticket's status on a Loupe app's board: `queue`, `todo`, `in_progress`, `in_review` or `resolved`, in board order. Each stage is a board column; `queue` is the **Queue** column. |

Secrets are shown once, when they are created or rotated. Rotation takes effect at once, with no overlap.

## Run Hub

Hub needs Node 24, which runs Hub's TypeScript files directly, so there is no build step. From the repository root:

1. Install the dependencies:

   ```bash
   npm install
   ```

2. Start Hub:

   ```bash
   GOOGLE_CLIENT_ID=<GOOGLE_CLIENT_ID> node packages/hub/index.ts
   ```

   - `<GOOGLE_CLIENT_ID>` is the client ID of a Google OAuth client of type *Web application*. The dashboard sign-in needs it.

   You should see `[hub] Loupe Hub on http://127.0.0.1:8790`.

These environment variables change how Hub runs:

| Variable | Default | Effect |
|---|---|---|
| `PORT` | `8790` | The port Hub listens on. |
| `HOST` | `127.0.0.1` | The address Hub binds to. |
| `GOOGLE_CLIENT_ID` | none | Required for dashboard sign-in. Without it, sign-in answers `503 GOOGLE_CLIENT_ID not configured`. |
| `HUB_SESSION_SECRET` | a random value per process | Signs the session cookie. Required when `NODE_ENV=production`; without it, Hub does not start. |
| `DATABASE_URL` | none | A Postgres connection string. When set, Hub uses that server. |
| `HUB_PG_DIR` | `packages/hub/data/pg` | The folder for the embedded Postgres (PGlite), used when `DATABASE_URL` is not set. |

For a production host, follow [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md). For every variable, see the [Loupe Hub reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/hub.md#environment-variables).

## Create an organization and a project

1. Open `http://localhost:8790` and sign in with Google.
2. Under **New organization**, type a name and click **Create**.
3. Open the organization. Under **New project**, type a name in **Project name** and click **Create project**.

   You should see the project page with a card that says **Copy now. These secrets are shown only once.** It holds the project secret (`psk_…`) and the webhook signing secret (`whs_…`).
4. Copy both secrets now. Hub never shows them again; to get a new value, rotate the secret.

For members, the allowed domain, routes and rotation, see [Manage Hub organizations and projects](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-manage-projects.md).

The project page shows where tickets go, the install values for the app, and the last 20 outgoing deliveries:

![Loupe Hub project page for Demo Project showing the Project ID, the line Tickets go to Tracker, the install block with LOUPE_HUB_URL, LOUPE_PROJECT_ID and LOUPE_PROJECT_SECRET, and a Last 20 deliveries table with an ok row](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/hub-project.png)

## Routing

An app sends each new comment to `POST /v1/issues`, signed with its project secret. Hub checks the signature and that the reporter's email is a member or matches the allowed domain. It then picks **one** route, in this order:

1. **Destination project.** If the project has a destination and that destination has an inbound URL, Hub posts the ticket there, signed with the *destination's* project secret, and adds the header `X-Loupe-Hub-Project: <destination id>`.
2. **Webhook.** Otherwise, if the project has a webhook URL, Hub posts the ticket there, signed with the source project's webhook signing secret.
3. **None.** Otherwise Hub delivers nothing and answers `delivery: "none"`.

```mermaid
sequenceDiagram
  participant A as Shop app
  participant Hub as Loupe Hub
  participant B as Tracker app (inbound URL)
  participant WH as External webhook
  A->>Hub: POST /v1/issues {user, issue, reply_url}  [Shop psk_]
  alt reporter not allowed
    Hub-->>A: 403 user not in organization
  else destination set and receives
    Hub->>B: POST {project_id, organization_id, source, user, issue, received_at}  [Tracker psk_]
    Hub-->>A: 202 {id, delivery, destination}
  else webhook URL set
    Hub->>WH: POST same payload  [Shop whs_]
    Hub-->>A: 202 {id, delivery}
  else neither
    Hub-->>A: 202 {id, delivery: "none"}
  end
```

You choose the route on the project page. Only an organization owner sees the **Routing** section. In it, the **Send tickets to** select lists only projects in the same organization that have an inbound URL:

![Loupe Hub project settings forms: the Send tickets to select listing Tracker, the Inbound URL field with the placeholder https://app.example.com/loupe/v1/hub/inbound, the Webhook URL field, and the rotate secret buttons](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/hub-project-routing.png)

The read-only line **Tickets go to** at the top of the page shows the route that is saved.

Clearing a project's inbound URL also clears every route that points at it.

## Responses

`POST /v1/issues` answers `202` whenever the request is valid and the reporter is allowed, even when delivery failed. Delivery is synchronous: Hub answers after its attempts finish.

| `delivery` | Meaning | Row under **Last 20 deliveries** |
|---|---|---|
| `ok` | The receiver answered 2xx. | Yes, status `ok`. |
| `failed` | All three attempts failed. | Yes, status `failed`, with the last error. |
| `none` | No destination and no webhook. Hub records nothing. | No row appears. |

A project-to-project delivery that succeeds answers:

```json
{ "id": "dlv_<ID>", "delivery": "ok", "destination": { "id": "prj_<ID>", "name": "Tracker" } }
```

`destination` appears only on a project-to-project delivery. A webhook delivery has no `destination`. For every response body, see [POST /v1/issues](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/hub.md#post-v1issues) in the reference.

Each delivery gets up to 3 attempts, with a 10-second timeout each and waits of 1 s and 4 s between them. Any 2xx is success; redirects are not followed. Every attempt carries the same `X-Loupe-Hub-Delivery` ID, so a receiver can drop duplicates.

## Two-way updates

After a project-to-project delivery succeeds, both apps can send updates on that ticket to `POST /v1/issues/{id}/updates`. An update has a `kind` of `status` or `message`, for example:

```json
{ "kind": "status", "status": "in_review", "label": "Ready for testing", "reference": "TCK-42" }
```

Hub forwards it to the other side:

- **From the source:** to the destination's current inbound URL, signed with the destination's secret.
- **From the destination:** to the `reply_url` the source sent with the ticket, signed with the source's secret.

The project that received the ticket owns its status. When it moves the ticket's card to another stage, the sender sees that stage on its own copy. Replies travel in both directions. Webhook deliveries cannot carry updates. For the full update and response bodies, see [POST /v1/issues/{id}/updates](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/hub.md#post-v1issuesidupdates) in the reference.

## Security

- Every API request from an app (`GET /v1/projects`, `POST /v1/issues`, `POST /v1/issues/{id}/updates`) is signed. It carries `X-Loupe-Project` (the project ID), `X-Loupe-Timestamp` and `X-Loupe-Signature`. The signature is a hex HMAC-SHA256 (a keyed hash) of `timestamp + "." + rawBody`, keyed with the project secret. A request without all three headers is refused with `401`. `GET /v1/health` needs no authentication.
- Every delivery from Hub carries `X-Loupe-Hub-Delivery`, `X-Loupe-Hub-Timestamp` and `X-Loupe-Hub-Signature`, signed the same way. A delivery to a project also carries `X-Loupe-Hub-Project`.
- Timestamps more than 300 seconds off, in either direction, are refused. Signatures are compared in constant time.
- There is no replay cache: a signed request can be replayed inside the 300-second window.
- A project can route only to a project in its own organization.
- The dashboard does not use signatures. It uses Google sign-in, an `HttpOnly; Secure; SameSite=Lax` session cookie, and an `Origin` check on every form post.
- **Unreleased:** Hub refuses to deliver to addresses that are not public: loopback, private, link-local (`169.254.0.0/16`), carrier-grade NAT (`100.64.0.0/10`), multicast and reserved addresses. It checks IP literals before connecting and hostnames inside the connection's own DNS lookup. `HUB_ALLOW_PRIVATE_URLS=1` turns the check off, for local development only.
- **Unreleased:** Hub keeps a `reply_url` only when its path ends in `/v1/hub/inbound`, it has no credentials, and, when the source project has an inbound URL, it shares that origin. Hub checks it again before each update.

## Laravel

### Prerequisites

- A Laravel app with the `loupekit/laravel` package installed. See the [Laravel package reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/LARAVEL.md).
- A Hub project for the app, with its project ID and project secret. See [Create an organization and a project](#create-an-organization-and-a-project).
- Users with an email address. The package does not send a comment whose author has no email.

### Steps

1. Add the three keys to the app's `.env`. The package talks to Hub only when all three are set:

   ```env
   LOUPE_HUB_URL=<HUB_URL>
   LOUPE_PROJECT_ID=<PROJECT_ID>
   LOUPE_PROJECT_SECRET=<PROJECT_SECRET>
   ```

   - `<HUB_URL>` is Hub's base URL, for example `https://hub.example.com`.
   - `<PROJECT_ID>` is the `prj_…` value from the project page.
   - `<PROJECT_SECRET>` is the `psk_…` value shown once when the project was created.

2. If the app receives tickets, set its inbound URL in Hub to the package's receiver, `POST /loupe/v1/hub/inbound` (route `loupe.hub.inbound`, under your `LOUPE_PATH` prefix), for example `https://tracker.example.com/loupe/v1/hub/inbound`.

Each **new** comment is sent to Hub by a `SendToHub` job, with the reporter's email and a `reply_url` that points at the app's own receiver. When the app's default queue connection (`queue.default`) is `sync`, or the job cannot be queued, the job runs after the response; otherwise a queue worker must run it. The outcome is stored on the comment's `forwarded` field and never breaks comment creation.

The receiver checks Hub's signature, stores incoming tickets in the **Queue** column, fires the `TicketReceived` event, and applies status and message updates. A repeated ticket ID answers `202` with `duplicate: true`.

### Verify

1. Create a comment in the app.

   You should see the Activity feed entry `Sent “<TITLE>” to <PROJECT>`, where `<TITLE>` is the comment title and `<PROJECT>` is the destination project.
2. Open the project page in Hub.

   You should see a row with status `ok` under **Last 20 deliveries**.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No row under **Last 20 deliveries**, and the app log shows `[loupe] not sending comment to Hub: the user has no email`. | The comment's author has no email, so the package skips it. | Give the user an email address. |
| No row under **Last 20 deliveries**, and nothing in the app log. | The default queue connection is not `sync` and no queue worker is running. | Start a queue worker, for example `php artisan queue:work`. |
| The comment's `forwarded` field has status `rejected` and error `user not in organization`. | The reporter's email is not a member and does not match the allowed domain. | Add the reporter as a member, or set the allowed domain. |
| Hub answers `delivery: "none"` and no row appears. | The project has no destination and no webhook URL. | Choose a project under **Send tickets to**, or set a webhook URL. |
| A local delivery to `127.0.0.1` shows `failed` with an error that starts `refused:` (**Unreleased** builds). | Hub refuses private addresses. | For local development only, start Hub with `HUB_ALLOW_PRIVATE_URLS=1`. |

## Next steps

- Tutorial: [Route a ticket between two projects with a local Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/tutorials/hub-two-projects-local.md)
- How-to: [Self-host Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-self-host.md)
- How-to: [Manage Hub organizations and projects](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-manage-projects.md)
- How-to: [Connect apps to Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/hub-connect-apps.md)
- How-to: [Verify Hub webhook signatures](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/verify-hub-webhooks.md)
- Reference: [Loupe Hub](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/hub.md)
- Reference: [Laravel package](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/LARAVEL.md)
- Explanation: [How Loupe Hub works](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/explanation/hub.md)
- Wiki: [Architecture](Architecture) · [Authentication](Authentication)
