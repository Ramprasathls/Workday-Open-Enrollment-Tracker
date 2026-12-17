# Open Enrollment Tracker

**A Workday Extend app that gives a benefits team one place to plan and run annual open enrollment, plus a Claude connection over a Workato MCP server, so the team can ask questions about the tracker and update it in plain English.**

[![Demo video](https://img.shields.io/badge/Demo-YouTube-red?logo=youtube)](https://youtu.be/Gg2GGcdNHLc)
![Workday Extend](https://img.shields.io/badge/Workday-Extend-0875E1)
![Workato](https://img.shields.io/badge/Workato-Enterprise%20MCP-6B2BD9)
![Claude](https://img.shields.io/badge/Claude-MCP%20client-D97757)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

▶️ **Watch the 8-minute demo on YouTube:** [Open Enrollment Tracker | Workday Extend + Claude via Workato MCP](https://youtu.be/Gg2GGcdNHLc)

## Scope

Open enrollment in Workday spans far more than one app can show: eligibility rules, coverage types and levels, plan costs and rate tables, enrollment event rules, the benefits business processes and carrier integrations. A production tracker would cover all of them, and building that is a team effort over many months.

This personal project deliberately focuses on the three areas at the center of every annual renewal: **Benefits Providers**, **Benefit Groups** and **Benefits Plans**. They were enough to prove the full pattern end to end (data model, pages, security, live Workday data, file uploads and an AI assistant over MCP) while keeping the demo easy to follow. Each further area is the same pattern applied again, and the roadmap lists them.

## Architecture

![Architecture: benefits team and Claude both work on one Workday Extend app; Claude reaches it through a Workato MCP server and four skills calling the Extend REST data API](docs/images/architecture.png)

* **Workday Extend app**: 5 business objects plus a rate-sheet attachment, 15 pages, 2 security domains, 1 WQL query and 1 report. See [data model](docs/02-data-model.md) and [pages](docs/03-pages.md).
* **Workato**: an HTTP connection (OAuth 2.0 authorization code) to the Extend REST data API, four Agent Studio skills, and one Enterprise MCP server that exposes them as tools.
* **Claude**: a custom connector pointing at the MCP server. No AI key or AI code runs inside the Extend app; Claude does the reading and reasoning.

---

## The problem

Every year a benefits team rebuilds open enrollment. They have to work through carrier renewal letters, rate changes, new and retired plans, benefit group eligibility and deadlines. This work usually lives in spreadsheets and email threads outside Workday. Ownership is unclear, last year's decisions are hard to find, and nobody can quickly answer "what's still open?"

## What this app does

| | |
|---|---|
| **One record per enrollment cycle** | Year, enrollment window, status (Planning → Configuration → Testing → Open Enrollment Live → Closed) and owner. Every past cycle stays for reference. |
| **Change items under each cycle** | Benefits providers, benefit groups, and plans across six plan types (Health Care, HSA, Spending Account, Insurance, Retirement Savings, Additional Benefits). |
| **Workflow fields on every item** | Assigned To (a Workday worker), status, change notes, rate-change flag, approver and approved-on date. |
| **Live Workday data** | Existing plans are picked from the tenant's real benefit plans through a WQL data source. |
| **Rate sheets** | Upload carrier PDFs against a plan, and open them from the plan row. |
| **Role-based security** | Benefits Administrators can do everything. Benefits Partners can view, add and edit, but can't delete. |
| **Claude, through MCP** | Ask "what's still open in 2027?" and Claude answers from live data. Attach a carrier renewal letter and Claude logs every change. It can also draft a status email or compare a plan across five years. Claude has no delete tool, by design. |

| Home: every cycle | Cycle view |
|---|---|
| ![Home](docs/images/home.png) | ![View cycle](docs/images/view-cycle.png) |
| **Claude reads a renewal letter** | **Year-over-year history from Claude** |
| ![Claude renewal](docs/images/claude-renewal.png) | ![Claude history](docs/images/claude-history.png) |
| **Delete guardrails in the app** | **No delete tool for Claude** |
| ![Delete guard](docs/images/delete-guard.png) | ![No delete](docs/images/claude-no-delete.png) |

## Build it yourself

You need a Workday Extend environment, such as a personal tenant from the [Workday Developer Program](https://developer.workday.com), a Workato workspace (a trial works) and Claude. Follow the guides in order:

| Step | Guide | Time |
|---|---|---|
| 1 | [Prerequisites and accounts](docs/01-prerequisites.md) | 15 min |
| 2 | [Data model: business objects](docs/02-data-model.md) | 30 min |
| 3 | [Pages and the user experience](docs/03-pages.md) | 2–4 h |
| 4 | [Security: who can add, edit and delete](docs/04-security.md) | 30 min |
| 5 | [Deploy and test](docs/05-deploy-and-test.md) | 20 min |
| 6 | [Workato: connection, skills and MCP server](docs/06-workato-mcp.md) | 1 h |
| 7 | [Connect Claude and run the demo prompts](docs/07-connect-claude.md) | 15 min |
| – | [Troubleshooting](docs/troubleshooting.md) | |

The full Extend app source is in [`app/`](app/), with the app ID replaced by the placeholder `APPID`. The fastest route is to import it into your own Extend app and rename the app ID. You can also hand the docs to the Workday **Developer Agent** and build it step by step. The skill descriptions and the MCP server instruction are in [`workato/`](workato/). Synthetic renewal letters and rate sheets for testing are in [`samples/`](samples/).

## Skills this project shows

* **Workday Benefits domain**: open enrollment cycles, benefit plan types, benefit groups, carrier renewals and rate changes, from 4 years of Workday HCM and Benefits implementation work.
* **Workday Extend**: business objects, PMD pages, AMD flows, WQL data sources, attachments, security domains and field-level security, and tenant security configuration.
* **Integration**: OAuth 2.0 against the Extend REST API, Workato recipes and Agent Studio skills, and Workato Enterprise MCP.
* **AI agent design**: tool descriptions written for an LLM, confirm-before-write rules, a deliberately missing delete tool, and a human approving every change.
* **AI-assisted development**: built with the Workday Developer Agent and Claude.

## Roadmap and contributing

Ideas and known gaps are in [ROADMAP.md](ROADMAP.md): approvals through a business process, cycle creation from Claude, a copy-forward of last year's items and more. Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Notes

* This is a personal project built in a Workday Developer Program personal tenant. It is not a Workday, Workato or Anthropic product, and it is not endorsed by them. Workday, Workato and Claude are trademarks of their respective owners.
* All people, carriers, rates and documents in the samples and screenshots are fictional demo data.
* No tenant names, client IDs, secrets or MCP URLs are in this repo. Use your own.

## Author

**Ram Loganda**
[LinkedIn](https://www.linkedin.com/in/ramprasathls) · [GitHub](https://github.com/Ramprasathls)

Licensed under the [MIT License](LICENSE).
