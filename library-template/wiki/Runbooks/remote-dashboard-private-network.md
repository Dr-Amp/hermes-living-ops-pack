---
title: Remote dashboard over private network
type: runbook
status: active
area: operations
subarea: remote-access
knowledge_layer: compiled-wiki
tags: [runbook, dashboard, remote-access, tailscale, auth, safety]
created: 2026-07-06
updated: 2026-07-06
related:
  - "[[Runbooks/route-card-before-side-effects]]"
confidence: medium
---
# Remote dashboard over private network

## Purpose

Expose an agent dashboard to another trusted device through a private network, while avoiding public exposure and keeping authentication mandatory.

## Preferred posture

```text
localhost-only by default → private-network bind only when needed → auth required → no public tunnel unless explicitly approved
```

## Safe setup checklist

1. **Confirm the private network address** on the host that will serve the dashboard.
2. **Bind only to the private address**, not `0.0.0.0`, unless there is a separate firewall policy and explicit approval.
3. **Enable authentication** before any non-loopback bind.
4. **Protect secrets** in local environment/config files; permissions should be owner-only where the OS supports it.
5. **Start manually first** and verify a read-only status endpoint from the serving machine.
6. **Verify from the client device** over the private network.
7. **Only then consider persistence** with a minimal user service scoped to that one dashboard.

Example shape:

```bash
agent dashboard --no-open --host <private-network-ip> --port <port>
curl -fsS http://<private-network-ip>:<port>/api/status
```

## Evidence required before saying “working”

- Non-secret command used to start the dashboard.
- Listening address and port.
- Auth mode enabled.
- Status endpoint success from the server.
- Status endpoint success from the client, or explicit note that client validation was not possible.
- Exact files changed, without printing secret values.

## Do not do

- Do not bind to all interfaces as the first attempt.
- Do not expose via public tunnel by default.
- Do not print tokens, passwords, OAuth secrets or full `.env` contents.
- Do not change unrelated models, providers, crons, gateway services or global config.
- Do not claim a desktop/client session is fixed just because the server is reachable; session/cookie/token validation is a separate check.

## Rollback

- Stop the manual process or user service.
- Revert the dashboard bind/auth environment changes.
- Confirm the port no longer responds from the client.
