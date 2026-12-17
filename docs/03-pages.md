# 3. Pages and the user experience

The app has 15 PMD pages. Every page except the delete pages uses the `OpenEnrollmentData` security domain. The delete pages use `OpenEnrollmentDelete`.

| Page | Purpose |
|---|---|
| `home` | Lists every enrollment cycle (year, status, window, owner) with View / Edit / Delete, plus **Create Record**. |
| `createEnrollmentCycle`, `editEnrollmentCycle`, `deleteEnrollmentCycle` | Maintain cycles. |
| `viewEnrollmentCycle` | The working page for one cycle: Benefits Providers, Benefit Groups, and Benefits Plans in six tabs by plan type. Each row shows Assigned To, Status, Approver, Approved On, Rate Change and Rate Sheets. |
| `addBenefitsProvider`, `editBenefitsProvider`, `deleteBenefitsProvider` | Provider change items. |
| `addBenefitGroup`, `editBenefitGroup`, `deleteBenefitGroup` | Benefit group change items. |
| `addBenefitsPlan`, `editBenefitsPlan`, `deleteBenefitsPlan` | Plan change items. Add Plan offers **existing Workday plan** (WQL picker) or **new plan by name**. Edit Plan holds the rate sheet uploader. |
| `deleteRateSheet` | Removes one uploaded rate sheet. |

![View cycle](images/view-cycle.png)

## Patterns worth copying

**1. Live Workday data in a prompt (WQL).** `allBenefitPlans.wqlquery`:

```sql
SELECT benefitPlan, benefitPlanName, planType FROM allBenefitPlans ORDER BY benefitPlanName
```

Add Plan calls it through an endpoint and stores `workdayPlanId` and `workdayCoverageType` on the new item. The delivered **Set Up: Benefits** domain secures this data source, so every user of the page needs View on it (see [Security](04-security.md)).

**2. Child lists filtered by parent.** `viewEnrollmentCycle` reads each child collection with a query parameter, for example `benefitsPlans?enrollmentCycle=<cycleId>`, then splits plans into the six tabs by `planType`.

**3. Dates.** A date widget's `.value` is a date object, but a DATE business object field expects a `yyyy-MM-dd` string. Format the date in every create and update request body:

```js
'approvedOn': date:format(approvedOn.value, 'yyyy-MM-dd')
```

Sending the raw value fails with a generic **Page Error** on save.

**4. After-submit navigation with flows.** Child pages return to their cycle through AMD flows, and the cycle page reads `routeParams.cycleId ?? flowVariables.returnCycleId`. The names passed by a flow must match what the target page reads. A mismatch still saves the record (POST 201 in App Logs) but then shows a Page Error. The create-cycle flow keeps it simple and returns to the home list.

**5. Guarded deletes.** A plan with rate sheets can't be deleted. `deleteBenefitsPlan` checks for attached rate sheets and shows "Remove this plan's rate sheets first (Edit Plan > Delete on each file)" instead of leaving orphans.

![Delete guard](images/delete-guard.png)

**6. Role-aware buttons.** Delete columns and buttons render only when the `getAccessCheck` endpoint returns a row with `canDelete`. See [Security](04-security.md).

## Building the pages

* **Import:** copy the files in [`app/presentation/`](../app/presentation/) into your app and replace the app ID in the AMD and SMD.
* **Developer Agent:** describe one page at a time and point it at the business objects. For example: *"Create a page viewEnrollmentCycle that takes cycleId, shows the cycle header, and grids of benefitsProviders, benefitGroups and benefitsPlans filtered by enrollmentCycle, with plans split into tabs by planType."* Then validate.

Next: [4. Security](04-security.md)
