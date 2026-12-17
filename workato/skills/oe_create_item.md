# Skill: oe_create_item

One generic write skill for every collection. Claude passes the collection name and a JSON body.

**Description**

```text
Creates a record in the Open Enrollment Tracker. collection = benefitsProviders | benefitsPlans | benefitGroups.
body_json examples:
  provider: {"providerName":"...","changes":"...","status":"Not Started","enrollmentCycle":{"id":"<cycle id>"}}
  plan and group bodies follow the same pattern with their own fields.
status = Not Started | In-Progress | Pending | Completed | No Longer Considered | Deferred. Omit assignedTo when there is no assignee.
Always confirm the details with the user before calling.
```

| | |
|---|---|
| Inputs | `collection`, `body_json` (strings, required) |
| Outputs | `status_code`, `record_json`, `error` |

**Steps**

1. **HTTP → Send request** (rename it `Create item`)
   * Method `POST`, Request URL = *Collection* pill
   * Request body: Raw JSON = *Body json* pill
   * Response content type: **Text**, so the raw body comes back as one string
2. **Return response:** open the 3 optional fields, then map *Status code* → `status_code`, *Body* → `record_json`, *Error* → `error`.

**Test:** collection `benefitsProviders`, body with a clearly labelled name like `TEST MCP Provider` and a real cycle id. Expect `201`. Delete the test record in the app afterwards.

**Example plan body**

```json
{
  "planName": "Harborline Copay Select",
  "planType": "Health Care",
  "changes": "New 2027 plan, no deductible. Copays $30 primary care, $60 specialist.",
  "status": "Not Started",
  "rateChange": "Yes",
  "enrollmentCycle": { "id": "<cycle id>" }
}
```
