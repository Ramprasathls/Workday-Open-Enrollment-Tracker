# Skill: oe_get_cycle_items

**Description**

```text
Returns the benefits providers, plans and benefit groups for one enrollment cycle as JSON strings. Input cycle_id from oe_list_enrollment_cycles.
```

| | |
|---|---|
| Inputs | `cycle_id` (string, required) |
| Outputs | `providers_json`, `plans_json`, `groups_json` (strings) |

**Steps** (all on `OE Tracker App API`, method `GET`)

| Step | Request URL |
|---|---|
| 2 | `benefitsProviders?enrollmentCycle=` + *Cycle ID* pill |
| 3 | `benefitsPlans?enrollmentCycle=` + *Cycle ID* pill |
| 4 | `benefitGroups?enrollmentCycle=` + *Cycle ID* pill |

**Return response:** each output = that step's *Data* pill `.to_json` (Formula mode).
