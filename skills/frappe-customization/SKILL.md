---
name: frappe-customization
description: Choose and implement an upgrade-friendly Frappe or ERPNext customization. Use for DocTypes, fields, workflows, validation, forms, reports, fixtures, or hooks. Inspect the installed version and existing app conventions before selecting an extension point.
---

# Frappe Customization

1. Identify the site or app, installed Frappe and ERPNext versions, target DocType, and affected roles. Read the deployed version of the native controller and the custom app's fields, fixtures, hooks, and tests. Record which native behavior already meets the requirement.
2. Choose the smallest supported extension. Use configuration for fields, permissions, document layouts, and workflows when it covers the rule. Use the app's existing form or report extension for presentation. Enforce mandatory business rules on the server so they also apply to the supported import and API paths.
3. Keep changes in the owning custom app. For document events, select the event that matches the required lifecycle and check what the native controller already does. Use class extension only on versions that support it. When an override is necessary, inspect how other installed apps affect the same DocType and preserve the native behavior on each affected path.
4. Determine how project-managed configuration reaches other sites. Inspect the scope of a fixture or customization export and what import will replace. Review the generated diff for unrelated rows, credentials, and site-specific links before saving it to version control.
5. Check the affected lifecycle states on a development or test site. Include a permitted actor and a disallowed actor when changing access or a workflow. Confirm that validation, audit fields, and stock or accounting side effects still behave as expected. Report the extension point, version evidence, and the checks actually run.

[Frappe Hooks](https://docs.frappe.io/framework/user/en/python-api/hooks) · [Exporting Customizations](https://docs.frappe.io/framework/user/en/guides/app-development/exporting-customizations) · [ERPNext Workflows](https://docs.frappe.io/erpnext/workflows)
