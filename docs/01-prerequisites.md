# 1. Prerequisites and accounts

## What you need

| Need | Why | Notes |
|---|---|---|
| A Workday Extend environment | Hosts the app and its business objects | A **Workday Developer Program** personal tenant works. Sign up at [developer.workday.com](https://developer.workday.com). |
| Access to **App Builder** on the Developer Site | Create the app, deploy it, create API clients | The Developer Agent in App Builder (or in VS Code) can build most components from a prompt. |
| A tenant user with security admin rights | Configure security domains and groups (Part 4) | In a personal tenant your own user, or a proxy as Logan McNeil, usually has these rights. |
| Benefits data in the tenant | The plan picker reads live benefit plans | Demo tenants come with delivered benefit plans. |
| A **Workato** workspace | Hosts the connection, skills and MCP server | A free trial works. You need **Agent Studio** (skills) and **Enterprise MCP**. |
| **Claude** with custom connectors | The MCP client | Settings → Connectors → Add custom connector. |

You can skip Workato and Claude (Parts 6–7) and still have a working Extend app.

## Values to collect as you go

Keep these in a private note, never in the repo.

| Value | Where it comes from | Example shape |
|---|---|---|
| Extend app ID | App Builder → app settings | `openEnrollmentTracker_abc123` |
| Tenant alias | Your tenant sign-in URL | `yourtenant_extdev` |
| Extend data API base URL | Built from the app ID | `https://api.odp.wcp.workday.com/apps/<app id>/v1/` |
| OAuth authorize URL | Fixed | `https://api.odp.wcp.workday.com/auth/v1/authorize` |
| OAuth token URL | Fixed | `https://api.odp.wcp.workday.com/auth/v1/token` |
| API client ID and secret | Developer Site → your app → API Clients (Part 6) | Put the secret straight into a password manager. |
| Workato MCP server URL | Workato → Enterprise MCP → your server → Details | `https://<id>.apim.mcp.trial.workato.com/` |

> **Do not commit** tenant names, client IDs, secrets or MCP URLs. If you fork this repo, check your commits before pushing.

Next: [2. Data model](02-data-model.md)
