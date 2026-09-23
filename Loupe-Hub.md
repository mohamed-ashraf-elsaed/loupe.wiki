# Loupe Hub

An optional, minimal hosted service (`packages/hub`, private) that routes feedback from Loupe
installs to your team's tools, gated by organization membership.

```mermaid
sequenceDiagram
  participant App as Loupe install (e.g. Laravel)
  participant Hub as Loupe Hub
  participant WH as Project webhook
  App->>Hub: POST /v1/issues {user.email, issue}  [project HMAC]
  alt email not in organization
    Hub-->>App: 403 user not in organization
  else member or allowed domain
    Hub->>WH: POST {project_id, organization_id, user, issue, received_at}  [webhook HMAC]
    Hub-->>App: 202 {id, delivery}
  end
```

## Dashboard
- **Sign in with Google.** The ID token is verified server side (`aud` = our client ID,
  `email_verified`). Session cookie: HttpOnly, Secure, SameSite=Lax, signed; form POSTs also
  need a matching `Origin`.
- **Organizations.** The creator becomes the **owner**. Only owners change members, the
  allowed domain, projects, webhooks and secrets. Members can view. Non-members see nothing.
- **Allowed members.** Google emails, and/or one email domain (e.g. `acme.com`).
- **Projects.** Each has a Project ID (`prj_…`), a Project Secret (`psk_…`), a webhook URL
  and a webhook signing secret (`whs_…`). Secrets are shown once and can be rotated.
- **Deliveries.** Each project shows its last 20 deliveries with status, HTTP code, attempts and error.

## Ingest API

```
POST /v1/issues
X-Loupe-Project:   prj_…
X-Loupe-Timestamp: <unix seconds>
X-Loupe-Signature: hex(HMAC-SHA256(timestamp + "." + rawBody, project_secret))

{ "user": { "email": "sara@acme.com", "name": "Sara" }, "issue": <Loupe Comment> }
```

- Timestamps more than 5 minutes off are rejected; signatures are compared in constant time.
- The email must be an org member, or its domain must equal the org's allowed domain.
  Otherwise: `403 { "error": "user not in organization" }`.
- Success: `202 { id, delivery: "ok" | "failed" }`.

## Webhook
Hub POSTs `{ project_id, organization_id, user, issue, received_at }` with
`X-Loupe-Hub-Timestamp` and `X-Loupe-Hub-Signature` = hex(HMAC-SHA256(timestamp + "." + body,
webhook_secret)). Any 2xx is success; otherwise it retries after 1 s and 4 s (3 attempts,
10 s timeout each).

## Laravel
Set all three keys in `.env` (forwarding is off otherwise):

```env
LOUPE_HUB_URL=https://hub.example.com
LOUPE_PROJECT_ID=prj_…
LOUPE_PROJECT_SECRET=psk_…
```

Each **new** comment dispatches a queued `SendToHub` job (after the response on the `sync`
queue). Hub failures are logged and never break comment creation.

## Deploy
`packages/hub/deploy/` has idempotent scripts for a Google Cloud e2-micro VM: Node 24,
Postgres 16 on localhost, Caddy for automatic HTTPS, a hardened systemd service, SSH through
IAP only. Full details:
[packages/hub/README.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/packages/hub/README.md).
