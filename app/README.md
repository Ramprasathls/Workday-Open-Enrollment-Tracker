# Extend app source

The complete source of the Open Enrollment Tracker, as exported from App Builder. The app ID suffix is replaced by the placeholder `APPID`.

```
app/
├── appManifest.example.json                 # shape of the manifest; App Builder generates the real one
├── model/
│   ├── EnrollmentCycle.businessobject
│   ├── BenefitsProvider.businessobject
│   ├── BenefitsPlan.businessobject
│   ├── BenefitGroup.businessobject
│   ├── AccessCheck.businessobject           # sentinel for role-aware Delete buttons
│   ├── PlanRateSheet.attachment             # rate sheet files on a plan
│   ├── AllEnrollmentCycles.report
│   ├── OpenEnrollmentData.securitydomain
│   └── OpenEnrollmentDelete.securitydomain
└── presentation/
    ├── openEnrollmentTracker_APPID.amd      # routes, flows, data providers
    ├── openEnrollmentTracker_APPID.smd      # site metadata
    ├── home.pmd, viewEnrollmentCycle.pmd     # + create/edit/delete pages (15 PMDs)
    ├── scripts/lists.script                 # status and plan type options
    ├── wqlQueries/allBenefitPlans.wqlquery  # live Workday benefit plans
    └── testing/                             # mock config and responses for preview
```

## Use it in your own app

1. In App Builder, create a new Extend app named *Open Enrollment Tracker*. Note the app ID it generates, for example `openEnrollmentTracker_k3x9ab`.
2. Replace every `APPID` with your suffix, in file contents and in the two file names:
   ```bash
   grep -rl APPID app | xargs sed -i 's/APPID/k3x9ab/g'
   for f in app/presentation/*APPID*; do mv "$f" "${f/APPID/k3x9ab}"; done
   ```
3. Add the files to your app: open a local Extend project in VS Code with the Workday extension and copy the `model/` and `presentation/` folders in, or recreate each component in App Builder and paste its contents.
4. **Validate**, then **Save and Deploy**.
5. Configure tenant security: [docs/04-security.md](../docs/04-security.md).
