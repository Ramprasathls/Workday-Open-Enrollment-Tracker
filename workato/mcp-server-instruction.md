# MCP server instruction

Paste this into **Enterprise MCP → Open Enrollment Tracker MCP → Details → Server instruction**.

```text
Use this MCP server for the Open Enrollment Tracker, a Workday Extend app that benefits teams use to plan an annual open enrollment cycle.
Each enrollment cycle holds benefits provider changes, benefits plan changes and benefit group changes, each with a status
(Not Started, In-Progress, Pending, Completed, No Longer Considered, Deferred), an optional assignee and change notes.
Start with oe_list_enrollment_cycles to get a cycle id, then oe_get_cycle_items to read its items.
Use oe_create_item and oe_update_item only when the user explicitly asks to add or change an item,
and always confirm the exact details with the user first. There is no delete tool.
Do not use this server for employee self-service, time off, worker profiles or benefit elections of individual workers.
```
