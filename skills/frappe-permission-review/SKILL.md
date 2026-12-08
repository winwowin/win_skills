---
name: frappe-permission-review
description: Review and verify access controls for Frappe or ERPNext DocTypes, workflows, reports, exports, and custom methods. Use for role or field permission changes, unexpected access or denial, and approval rules involving company, warehouse, owner, or document state.
---

# Frappe Permission Review

1. Establish intended access from the user or a verified rule. Build a small matrix with actor and actual roles, document state, owner or company/warehouse scope, action, and expected allow or deny. Keep uncertain entries open. Cover users with combined roles where those combinations exist.
2. Trace enforcement for each affected entry point. Inspect DocType role permissions, User Permissions and link scope, ownership rules, field permission levels, and workflow transitions. For lists, reports, exports, and custom server methods, verify the code that selects records and exposes fields. Visibility in Desk is a separate check from server authorization.
3. Verify each changed rule using an authorized test site, representative test roles, and minimal fixtures. Pair an allowed case with a denied case across the relevant boundary, such as a different warehouse or a missing approval role. Check that the denied action leaves the document and linked records unchanged. Use actual application paths for the affected UI, report, or API. Keep production checks read-only unless the user authorizes a specific change.
4. Distinguish list filtering from access to one document. A Frappe list query and your custom report can use different permission paths. Inspect the installed version and the exact data access API. In particular, review code using `frappe.db.get_all` for an explicit authorization boundary since the call does not apply normal `get_list` permission filters.
5. Make the narrowest authorized correction to the actual server rule. Rerun the affected allowed and denied cases and report the role, scope, action, observed result, and any unverified path.

[Frappe Users and Permissions](https://docs.frappe.io/framework/user/en/basics/users-and-permissions) · [Frappe Database API](https://docs.frappe.io/framework/user/en/api/database) · [ERPNext Workflows](https://docs.frappe.io/erpnext/workflows)
