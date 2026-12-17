# 4. Security: who can add, edit and delete

**Goal:** Benefits Administrators can do everything. Benefits Partners can view, add and edit, but can't delete.

## 4.1 Why a new security group

Extend page security only honors **unconstrained** security groups. The delivered Benefits Partner group is built from a constrained (supervisory) group, so Extend pages ignore it. Create a **user-based** group for partners instead.

## 4.2 App components

| Component | Setting |
|---|---|
| Security domain `OpenEnrollmentData` | Page security on. Used by every page except deletes, and as the default domain of every business object. |
| Security domain `OpenEnrollmentDelete` | Label "Open Enrollment Tracker: Delete", page security on. Used by the 5 delete pages. |
| Pages | `"securityDomains": ["OpenEnrollmentDelete"]` on the delete pages, `["OpenEnrollmentData"]` on all others. |
| Business object `AccessCheck` | One BOOLEAN field `canDelete`, field-secured to `OpenEnrollmentDelete`. |
| Endpoint `getAccessCheck` on home and viewEnrollmentCycle | `GET accessChecks` |

Each Delete column or button gets:

```js
"render": "<% !empty(getAccessCheck.data) && getAccessCheck.data.size() > 0 && !empty(getAccessCheck.data[0].canDelete) %>"
```

A user outside the delete domain can't read `canDelete`, so the buttons stay hidden. A user who opens a delete page by URL gets "You are not authorized to access this page".

## 4.3 Tenant configuration

1. **Create User-Based Security Group**: `Open Enrollment Tracker Partners`, unconstrained. Add the partner users (the demo uses Beth Liu).
2. **App Manager → your app → Configure → Security Domains:**
   * `OpenEnrollmentData`: Benefits Administrator and Open Enrollment Tracker Partners, View and Modify.
   * `OpenEnrollmentDelete`: Benefits Administrator only, View and Modify.
3. Edit the delivered **Set Up: Benefits** domain policy and add Open Enrollment Tracker Partners to its view-only row. The plan picker reads the *All Benefit Plans* data source, which this domain secures. Without it, partners get a 400 on the WQL endpoint. Run **View Security for Securable Item** to find the domain for any data source.
4. **Activate Pending Security Policy Changes**.
5. Seed one AccessCheck row with `canDelete: true`. For example, ask Claude to run `oe_create_item` with collection `accessChecks` and body `{"canDelete": true}`, or POST it with any REST client.

## 4.4 Test

* **As an administrator:** Delete columns and buttons appear.
* **Start Proxy as a partner:** no Delete anywhere. A delete page opened by URL is refused. Add and edit still save.

## 4.5 Known limit

At the REST API level, Modify on a business object includes DELETE. So delete is enforced on the app pages, not on the API. That is one reason the MCP server has **no delete tool**: Claude can't delete either.

Next: [5. Deploy and test](05-deploy-and-test.md)
