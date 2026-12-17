# Troubleshooting

## Extend app

| Symptom | Cause | Fix |
|---|---|---|
| **Page Error** when saving a form with a date | The date widget's raw value was sent to a DATE field | Format it: `date:format(widget.value, 'yyyy-MM-dd')` in every create and update body |
| Page Error after a save, but App Logs show POST 201 | The after-submit flow passes a name the target page doesn't read | Match the flow variable to the page's parameter (`cycleId`), or route back to `home` as the create-cycle flow does |
| Page Error after a **browser refresh** | The URL has no `cycleId` after a save | Use the app's navigation links; fix on the roadmap |
| **400** on the plan picker for partner users | The *All Benefit Plans* data source is secured by **Set Up: Benefits** | Add the partner group to that domain's view-only row and activate pending security changes |
| A partner can still see Delete | The AccessCheck row is missing, or the partner group is in `OpenEnrollmentDelete` | Seed one AccessCheck row; keep the delete domain admin-only |
| The delivered Benefits Partner group has no effect | Extend page security ignores constrained groups | Use an unconstrained user-based group |

## Workato and MCP

| Symptom | Cause | Fix |
|---|---|---|
| 401 or invalid token from the Extend API | The token came from a tenant API client, or the scope is not Workday-Owned | Use a Developer Site API client with scope Workday-Owned |
| OAuth window never asks for a tenant | Authorize URL is missing `?response_type=code` | Add it to the connection's Authorization URL |
| Connection name looks doubled | You typed after the default text | Select all in the field and retype |
| A field shows "Step N output" | A section header in Recipe data was clicked | Clear the field and click the individual pill |
| create returns **400** | Missing `enrollmentCycle`, or a status outside the allowed list | Send `{"enrollmentCycle":{"id":"…"}}` and an allowed status |
| Add tools lists none of your skills | The server lives in another project | Create the server in the skills' own project |
| Tools show **Inactive** | The skill recipes are stopped | Start each skill recipe |
| Claude follows an old tool description | The server kept the copy taken when the tool was added | Edit the description on the server, then reconnect the connector |
| Claude doesn't pick the tools | The server instruction or tool descriptions are too vague | Name the app, the collections and when to use each tool |
