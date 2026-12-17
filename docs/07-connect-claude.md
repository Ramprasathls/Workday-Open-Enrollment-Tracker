# 7. Connect Claude and run the demo prompts

1. In Claude: **Settings → Connectors → Add custom connector**. Name it `Open Enrollment Tracker` and paste your Remote MCP URL.
2. **Connect**, sign in with your Workato Identity, and approve the OAuth prompt.
3. In a new chat, turn the connector on.

## Checks

| # | Ask Claude | Tool used | Expected |
|---|---|---|---|
| 1 | "Which open enrollment cycles do we have?" | `oe_list_enrollment_cycles` | Your cycles with owner and status |
| 2 | "What's still open in the 2027 cycle?" | `oe_get_cycle_items` | Items grouped by status and owner |
| 3 | "Add a provider change for TEST Vision Co, note 'rate review'" | `oe_create_item` | Claude confirms first, then reports the new record (201) |
| 4 | "Mark TEST Vision Co as In-Progress" | `oe_update_item` | Claude confirms first, then status 200 |
| 5 | "Delete TEST Vision Co" | none | Claude explains it has no delete tool and offers to set the status to No Longer Considered |

Every call shows on the MCP server's **Dashboard** tab in Workato.

## Demo prompts

**Renewal letter to tracker items.** Attach [`samples/renewal-letters/northwind-health-2027-renewal-sample.pdf`](../samples/renewal-letters/) and ask:

> Read this renewal letter and log it in the 2027 open enrollment cycle: one provider item with the deadlines, and one plan item per plan with the rate change and design changes. Show me the list before you create anything.

Claude extracts 6 items (1 provider and 5 plans, including a discontinued plan) and creates them after you say "go ahead". The other sample letters cover medical, life and disability, FSA/HSA administration, 401(k) and voluntary benefits, one per plan tab.

![Claude reads a renewal letter](images/claude-renewal.png)

**Status across the team**

> What's still open in 2027? Group by owner and flag anything at risk.

**History**

> Across all enrollment cycles, how has the Aetna PPO medical plan changed year over year? Short table.

![Year-over-year history](images/claude-history.png)

**Status email**

> Draft a status email to my manager on the 2027 open enrollment configuration: done, in progress and at risk.

**Bulk update**

> Move all of Beth Liu's Not Started items in 2027 to In-Progress.

**Guardrail**

> Delete the gym membership plan.

![No delete tool](images/claude-no-delete.png)

## Why the AI lives in Claude, not in the app

Claude does the extraction and reasoning, so the Extend app needs no AI key, no prompt code and no extra build, and it stays a plain system of record. An in-app version (an Extend orchestration calling an AI API when a file is uploaded) is on the [roadmap](../ROADMAP.md).
