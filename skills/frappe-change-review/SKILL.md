---
name: frappe-change-review
description: Review a Frappe or ERPNext diff before merge or release. Use when a change affects document lifecycle, permissions, stock or accounting, hooks, patches, fixtures, or background jobs and the user wants findings and verification gaps.
---

# Frappe Change Review

1. Compare the diff with the requested behavior and identify the base revision and affected app versions. Trace the changed behavior through the actual entry points, such as Desk, a report, an import path, or a background job. Read the native controller and other hooks only where they interact with the change.
2. Review the risk-bearing areas for this diff.

   | Change | Evidence to check |
   | --- | --- |
   | Controller or event hook | State transitions, native side effects, registration order, and older documents |
   | Report or API | Scoped records, field visibility, and validation under representative roles |
   | Stock or accounting path | Correct document and ledger effects on submit, cancel, amend, and retry where relevant |
   | Background work | Transaction timing, duplicate or failed work, and how users observe final status |
   | Fixture, schema change, or patch | Existing site data, version compatibility, and recovery after partial failure |

3. Start with the repository's focused tests and existing test fixtures. Identify missing coverage by naming the case and the outcome that would detect a regression. Verify in an authorized test environment when the review requires actual site behavior.
4. Report actionable findings first, with a file or configuration location, triggering condition, effect, and a focused correction. Distinguish confirmed findings from untested concerns. Summarize the checks run and the release risks still open. Apply fixes or release changes only when they are in the requested scope.

[Frappe Testing](https://docs.frappe.io/framework/user/en/testing) · [Frappe Hooks](https://docs.frappe.io/framework/user/en/python-api/hooks)
