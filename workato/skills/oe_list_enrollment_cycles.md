# Skill: oe_list_enrollment_cycles

**Description (Claude reads this)**

```text
Lists all enrollment cycles in the Open Enrollment Tracker Extend app. Returns total and cycles_json (a JSON array with id, name, plan year, owner, status). Use the id with oe_get_cycle_items.
```

| | |
|---|---|
| Inputs | none |
| Outputs | `total` (string), `cycles_json` (string) |

**Steps**

1. **HTTP → Send request** on connection `OE Tracker App API`
   * Method `GET`, Request URL `enrollmentCycles` (relative to the base URL)
   * Response: use guided setup once so Workato learns `{ total, data: [...] }`
2. **Return response**
   * `total` ← step 1 *Total*
   * `cycles_json` ← Formula mode: step 1 *Data* `.to_json`

**Test:** the job is Successful and `cycles_json` lists your cycles.
