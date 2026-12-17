# 6. Workato: connection, skills and MCP server

Claude calls tools on a **Workato MCP server**. Each tool is a Workato **skill**, a small recipe with typed inputs and outputs. Each skill calls the Extend app's REST data API over OAuth 2.0.

```
Claude ──MCP──▶ Workato MCP server ──▶ skill (recipe) ──HTTP + OAuth──▶ Extend data API ──▶ business objects
```

> Build everything in a **new Workato project**, so that existing projects, connections and recipes stay untouched.

## 6.1 Create the Developer Site API client

The Extend data API only accepts tokens from a **Developer Site** API client. A tenant API client (Register API Client in the tenant) does not work on this gateway.

1. On the Workday Developer Site, open your app → **API Clients** → **Create API Client**.
2. Fill the form:
   * Name: `Workato OE Tracker MCP`
   * Grant type: **Authorization Code**
   * Scope: **Workday-Owned**. Similar-looking scopes in the list will not work.
   * Redirect URI: `https://www.workato.com/oauth/callback`
   * Allowed CORS domain: your Workato host, e.g. `https://app.trial.workato.com`
3. Save. Note the Client ID. Copy the Client Secret straight into a password manager; it is shown once.

## 6.2 Project and HTTP connection

1. Workato → Projects → **Create → Project**: `Open Enrollment Tracker`.
2. In it, **Create → Connection → HTTP**:

| Setting | Value |
|---|---|
| Connection name | `OE Tracker App API` (select all and retype if the field has default text) |
| Authentication type | OAuth 2 (authorization code grant) |
| Authorization URL | `https://api.odp.wcp.workday.com/auth/v1/authorize?response_type=code` |
| Token URL | `https://api.odp.wcp.workday.com/auth/v1/token` |
| Client ID / secret | From 6.1. The person configuring the connection types the secret into Workato. |
| Send client credentials via | Header (basic auth) |
| Base URL | `https://api.odp.wcp.workday.com/apps/<your app id>/v1/` |

3. **Connect**. A Workday window asks for your tenant alias, then your tenant sign-in. The connection shows **Connected**.

## 6.3 The four skills

Create each one with **Create → Skill (Agent Studio)**. The full descriptions, which Claude reads, are in [`workato/skills/`](../workato/skills/).

| Skill | Inputs | HTTP | Outputs |
|---|---|---|---|
| [`oe_list_enrollment_cycles`](../workato/skills/oe_list_enrollment_cycles.md) | none | `GET enrollmentCycles` | `total`, `cycles_json` |
| [`oe_get_cycle_items`](../workato/skills/oe_get_cycle_items.md) | `cycle_id` | 3 × GET `<collection>?enrollmentCycle=<cycle_id>` | `providers_json`, `plans_json`, `groups_json` |
| [`oe_create_item`](../workato/skills/oe_create_item.md) | `collection`, `body_json` | `POST <collection>` | `status_code`, `record_json`, `error` |
| [`oe_update_item`](../workato/skills/oe_update_item.md) | `collection`, `item_id`, `body_json` | `PATCH <collection>/<item_id>` | `status_code`, `record_json`, `error` |

**Design choices**

* **JSON strings out.** Map each step's Data pill with `.to_json` in Formula mode instead of mapping every field. Claude reads a JSON string as easily as nested fields, and you skip a lot of mapping.
* **Two generic write skills.** Instead of one skill per collection, Claude passes the collection name and a JSON body. Four tools cover the whole app.
* **No delete skill.** On purpose. See [Security 4.5](04-security.md#45-known-limit).
* **Confirm-before-write in the descriptions.** The write skills tell Claude to show the exact change and get a yes first.

**Datapill tip:** click inside the field first, then click the pill in the Recipe data panel. Clicking a section header such as "Step 4 output" inserts the whole output by mistake.

## 6.4 The MCP server

1. **Enterprise MCP → Custom servers → Create an MCP server → New MCP server.**
2. Source: **Project assets**, location `Open Enrollment Tracker`. Select all four skills. A server can only add tools from its own project.
3. Name: `Open Enrollment Tracker MCP` → **Start building**.
4. **Details → Server instruction → Edit**: paste [`workato/mcp-server-instruction.md`](../workato/mcp-server-instruction.md).
5. **Settings → User access → Edit access method → Workato Identity**, authentication method Email & password. Then **End users → Add end users**: add yourself with All tools.
6. Tools show **Inactive** until each skill recipe is started. Open each skill → **Start recipe**.
7. Copy the **Remote MCP URL** from the Details tab. Treat it as private.

> **Gotcha:** the server copies each skill's description when the tool is added. A later edit to the skill doesn't reach Claude. Also edit it on the server (pencil icon in the tool's row), then reconnect the connector in Claude.

**Cost note:** skills called through MCP count as billable Workato tasks.

Next: [7. Connect Claude](07-connect-claude.md)
