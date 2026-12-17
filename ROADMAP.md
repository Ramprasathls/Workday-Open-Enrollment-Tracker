# Roadmap

Ideas for the next versions. If you want to take one on, open an issue first so we can agree on the approach (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## App

- [ ] **Track the rest of open enrollment configuration**: eligibility rules, coverage types and levels, plan costs and rate tables, enrollment event rules, benefits business processes and carrier integrations. Each follows the existing provider, plan and group pattern.

- [ ] **Keep `cycleId` in the URL after saves** so a browser refresh reloads the cycle instead of showing a Page Error.
- [ ] **Approvals through a Workday business process.** Today Approver and Approved On are recorded fields. A custom Extend business process would route each item to an approver and stamp both fields on approval.
- [ ] **Maker-checker warning** when the approver is the same worker as Assigned To.
- [ ] **Copy forward last year's cycle**: create a new cycle with the prior year's providers, plans and groups pre-filled as Not Started.
- [ ] **Dashboard card** on the cycle: counts by status and owner, and overdue items.
- [ ] **Due dates** on items, with a reminder notification.
- [ ] **Validate the cycle window**: end date after start date, one cycle per year.

## Claude and MCP

- [ ] **Create a cycle from Claude** (`oe_create_cycle`), with the same confirm-first rule.
- [ ] **Let Claude record approvals** only for users in the approver role.
- [ ] **Upload rate sheets through MCP**: Claude can't attach files to the tracker today.
- [ ] **In-app extraction**: an Extend orchestration that sends an uploaded renewal letter to an AI API and proposes items, so it works without Claude.

## Repo

- [ ] Short walkthrough GIFs per doc page.
- [ ] Postman collection for the Extend data API.
- [ ] Submit a version to the Workday Developer Program community examples.
