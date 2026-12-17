# 2. Data model

The app stores everything in Extend business objects. One **Enrollment Cycle** is the parent. **Providers**, **Plans** and **Benefit Groups** are change items that point to a cycle. Rate sheets are attachments on a plan.

```mermaid
erDiagram
    EnrollmentCycle ||--o{ BenefitsProvider : "has"
    EnrollmentCycle ||--o{ BenefitsPlan : "has"
    EnrollmentCycle ||--o{ BenefitGroup : "has"
    BenefitsPlan ||--o{ PlanRateSheet : "has files"
    EnrollmentCycle }o--|| WORKER : "owner"
    BenefitsPlan }o--o| WORKER : "assignedTo / approver"
```

## Business objects

All objects use the `OpenEnrollmentData` security domain by default (see [Security](04-security.md)).

### EnrollmentCycle (collection `enrollmentCycles`)

| Field | Type | Notes |
|---|---|---|
| `year` | TEXT | Plan year, e.g. `2027` |
| `enrollmentWindowStart` | DATE (day) | |
| `enrollmentWindowEnd` | DATE (day) | |
| `status` | TEXT | Planning, Configuration, Testing, Open Enrollment Live, Closed |
| `owner` | WORKER reference | |

### BenefitsProvider (`benefitsProviders`)

| Field | Type | Notes |
|---|---|---|
| `providerName` | TEXT | Display field |
| `changes` | TEXT | Free-text change notes |
| `assignedTo` | WORKER reference | Who does the work |
| `status` | TEXT | Not Started, In-Progress, Pending, Completed, No Longer Considered, Deferred |
| `enrollmentCycle` | EnrollmentCycle reference | Parent |
| `approver` | WORKER reference | Who signed off |
| `approvedOn` | DATE | Must be sent as `yyyy-MM-dd` |

### BenefitsPlan (`benefitsPlans`)

Same workflow fields as the provider (`changes`, `assignedTo`, `status`, `enrollmentCycle`, `approver`, `approvedOn`), plus:

| Field | Type | Notes |
|---|---|---|
| `planName` | TEXT | Display field |
| `planType` | TEXT | Health Care, Health Savings Account, Spending Account, Insurance, Retirement Savings, Additional Benefits. This drives the six tabs on the cycle page. |
| `workdayPlanId` | TEXT | Set when the plan was picked from Workday's existing plans (shown as "Linked") |
| `workdayCoverageType` | TEXT | From the same WQL row |
| `rateChange` | TEXT | Yes / No |

### BenefitGroup (`benefitGroups`)

`groupName` (display) plus the same workflow fields as the provider.

### PlanRateSheet (attachment, `planRateSheets`)

An Extend **attachment** object with one field, `benefitsPlan` (reference to BenefitsPlan). Each record holds one uploaded file, such as a carrier PDF.

### AccessCheck (`accessChecks`)

A one-row sentinel used for UI security. The field `canDelete` (BOOLEAN) is secured to the `OpenEnrollmentDelete` domain. Users without delete rights get no row back, and the pages use that to hide Delete buttons. See [Security](04-security.md).

## Why status is TEXT, not a list object

The status values are fixed and short. The pages offer them through a static list in [`app/presentation/scripts/lists.script`](../app/presentation/scripts/lists.script), so Claude can send plain strings like `"In-Progress"` through the API. If you prefer reference data, a small `Status` business object works too. The trade-off is that Claude then has to send IDs.

## Building it

In App Builder choose **Create a Component → Business Object**, or ask the Developer Agent, for example:

> Create a business object BenefitsPlan with fields planName (text, display), planType (text), changes (text), assignedTo (worker reference), status (text), enrollmentCycle (reference to EnrollmentCycle), workdayPlanId (text), workdayCoverageType (text), rateChange (text), approver (worker reference), approvedOn (date). Default security domain OpenEnrollmentData.

Or copy the files from [`app/model/`](../app/model/).

Next: [3. Pages](03-pages.md)
