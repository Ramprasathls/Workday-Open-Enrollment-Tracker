# 5. Deploy and test

1. In App Builder choose **Validate** and fix any errors. The Validations tab lists them per file.
2. Choose **Save and Deploy** and pick your tenant.
3. In the tenant, search for the app name and open it. The home page lists cycles; it's empty on first deploy.

## Smoke test

| # | Do | Expect |
|---|---|---|
| 1 | Create a cycle: year 2027, window dates, status, owner | Saved and listed on home |
| 2 | View the cycle → Add Provider | Provider row appears with status Not Started |
| 3 | Add Plan → *existing Workday plan* | Plan picker lists your tenant's plans; row shows **Linked** |
| 4 | Add Plan → *new plan*, type Additional Benefits | Row appears under the Additional Benefits tab |
| 5 | Edit Plan → upload a PDF from [`samples/rate-sheets`](../samples/rate-sheets/) | File appears in Rate Sheets and opens on click |
| 6 | Edit an item: Approver and Approved On | Values show in the cycle grid |
| 7 | Try to delete a plan that has a rate sheet | Blocked with a clear message |
| 8 | Proxy as a partner user | No Delete buttons; edit still works |

## Debugging

* **App Logs** (bottom panel in App Builder) show every API call with its status. A POST 201 followed by a Page Error means the save worked and the problem is in navigation or rendering after it.
* After a save, the app leaves the URL without `cycleId`, so a browser refresh shows a generic Page Error. Use the app's own navigation ("Back to all enrollment cycles") instead. A fix is on the [roadmap](../ROADMAP.md).

Next: [6. Workato MCP](06-workato-mcp.md)
