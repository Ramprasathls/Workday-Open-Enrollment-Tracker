# Workato assets

This folder documents the Workato side as text: the skill definitions, the exact descriptions Claude reads, and the MCP server instruction. It is meant to be rebuilt by hand in 30–60 minutes by following [docs/06-workato-mcp.md](../docs/06-workato-mcp.md).

A recipe package export is not included because it would carry workspace-specific connection references. Building the skills yourself also teaches the parts that matter: OAuth to the Extend API, datapills, `.to_json` outputs and MCP tool descriptions.

| File | What it is |
|---|---|
| [`mcp-server-instruction.md`](mcp-server-instruction.md) | Server-level instruction: when Claude should use this server |
| [`skills/oe_list_enrollment_cycles.md`](skills/oe_list_enrollment_cycles.md) | Read: list cycles |
| [`skills/oe_get_cycle_items.md`](skills/oe_get_cycle_items.md) | Read: providers, plans and groups of one cycle |
| [`skills/oe_create_item.md`](skills/oe_create_item.md) | Write: create a provider, plan, group (or AccessCheck) record |
| [`skills/oe_update_item.md`](skills/oe_update_item.md) | Write: patch fields on an existing record |

## Writing tool descriptions for an LLM

* Say **what the tool returns** and **which tool to call first** ("Use the id with oe_get_cycle_items").
* List **allowed values** exactly as the API expects them (`In-Progress`, not "in progress").
* Put the **safety rule in the description**: "Always confirm the details with the user before calling."
* Say what **not** to send (`Do not send id or enrollmentCycle` on update).
