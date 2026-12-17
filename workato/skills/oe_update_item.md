# Skill: oe_update_item

A clone of `oe_create_item` with one extra input and a PATCH.

**Description**

```text
Use only when the user explicitly asks to change an existing benefits provider, benefits plan or benefit group change item.
Inputs: collection = benefitsProviders | benefitsPlans | benefitGroups; item_id = the record id from oe_get_cycle_items;
body_json = a JSON object with ONLY the fields to change, e.g. {"status":"In-Progress"}.
Allowed status values: Not Started, In-Progress, Pending, Completed, No Longer Considered, Deferred. Do not send id or enrollmentCycle.
Before calling, show the user the item and the exact changes and get confirmation.
Returns status_code (200 = updated), record_json and error.
```

| | |
|---|---|
| Inputs | `collection`, `item_id`, `body_json` (strings, required) |
| Outputs | `status_code`, `record_json`, `error` |

**Steps**

1. Open `oe_create_item` → **More actions → Clone**, keep it in the same project, and rename it `oe_update_item`.
2. Start step: replace the description and **Add Field** `item_id` (String, required).
3. Step 2: rename to `Update item`, method **PATCH**, Request URL = *Collection* pill + `/` + *Item ID* pill.
4. Body, response type and Return mapping stay as cloned.

**Test:** the test record's id with body `{"status":"In-Progress"}`. Expect `200`.
